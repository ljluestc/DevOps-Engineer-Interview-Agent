# 大模型推理 / 服务化 on Kubernetes 面试题（12 题）

> 模板见 [../../docs/STANDARD.md](../../docs/STANDARD.md)。与 [gpu-ai-questions.md](gpu-ai-questions.md)（CUDA/调度/驱动）互补，本篇聚焦 **LLM 推理引擎、KV cache、量化、网关、K8s 上的伸缩与微调**。
> 题目取自社区真实未答问题（discuss.kubernetes.io / Stack Overflow / Hugging Face 论坛「AI & ML Workloads」「Debugging & Observability」主题）与主流开源栈（vLLM / SGLang / llm-d / LMCache / llm-compressor / kubeflow-trainer / LlamaFactory / semantic-router / litellm）。
> 难度图例：🟢 初级 · 🟡 中级 · 🔴 高级 · ⚫ 资深

---

### Q1. vLLM 为什么比朴素 HF `generate` 吞吐高一个量级？PagedAttention 与 continuous batching？
- **难度**：🔴 高级
- **关键词**：vLLM, PagedAttention, continuous batching, KV cache
- **概念速记**：KV cache 像虚拟内存一样「分页」管理，消除碎片；请求在 token 级别动态拼批，而非等整批跑完。
- **参考答案**：
  1. **PagedAttention**：把每个序列的 KV cache 切成固定大小的 block（页），非连续存储，用「块表」映射。消除预留 `max_seq_len` 造成的显存碎片与浪费，显存利用率接近 100%，从而能放下更大 batch。
  2. **Continuous（in-flight）batching**：调度以 token 为粒度——某条序列生成完立即让位，新请求插入空档，GPU 几乎不空转；对比 static batching 必须等最长序列结束。
  3. 二者叠加把吞吐从「显存受限 + GPU 空泡」中解放出来；这是 vLLM/TGI/SGLang 共同的基础。
- **易错点**：以为只是「批大一点」；忽略真正瓶颈是 KV cache 显存与调度空泡。
- **延伸**：Q2、Q12；[gpu-ai-questions.md](gpu-ai-questions.md) Q1

### Q2. KV cache 显存怎么估算？大并发/长上下文下如何优化？（对应 HF「balance KV cache size, batching, throughput」）
- **难度**：🔴 高级
- **关键词**：KV cache, 显存估算, KV 量化, KV offload, LMCache
- **概念速记**：KV ≈ `2 × layers × kv_heads × head_dim × seq_len × batch × dtype`；它（而非权重）常是并发上限。
- **参考答案**：
  1. **估算**：每 token 每层存 K、V 两份；总量 `2 × num_layers × num_kv_heads × head_dim × seq_len × batch × bytes`。FP16 下 70B 级模型长上下文可达数十 GB，经常先于权重打满显存。
  2. **优化**：① **GQA/MQA**（减少 kv_heads）；② **KV 量化**（FP8/Int8 KV，vLLM `kv_cache_dtype`）；③ **PagedAttention** 消碎片；④ **前缀复用**（prefix caching / RadixAttention）；⑤ **KV offload / 分层缓存**（LMCache 把冷 KV 下沉到 CPU DRAM/NVMe，命中即省去重算 prefill）。
  3. **吞吐权衡**：batch 越大吞吐越高但 KV 越吃显存、TTFT 越长；按 SLO（TTFT/TPOT）定 `max_num_seqs` 与 `gpu_memory_utilization`。
- **易错点**：只盯权重显存；忽略 KV 随 batch×seq 线性膨胀；盲目调大 batch 导致 OOM 或首 token 延迟飙升。
- **延伸**：Q1、Q3、Q8

### Q3. Prefill 与 decode 两阶段有何本质差异？为什么要 disaggregated serving（llm-d）？
- **难度**：🔴 高级
- **关键词**：prefill, decode, disaggregation, llm-d, TTFT/TPOT
- **概念速记**：prefill 算力密集（并行处理整段 prompt）、decode 访存密集（逐 token、吃 KV 带宽）；混在一张卡会互相拖累。
- **参考答案**：
  1. **Prefill**：一次性并行计算 prompt 的所有 token，compute-bound，决定 **TTFT**。**Decode**：自回归逐 token，memory-bandwidth-bound，决定 **TPOT**。
  2. **混跑的问题**：长 prompt 的 prefill 会阻塞其他请求的 decode，尾延迟抖动。
  3. **Disaggregation**：把 prefill 与 decode 拆到不同 Pod/GPU 池，各自独立扩缩，prefill 产出的 KV 通过高速链路（RDMA/NIXL）传给 decode 节点。**llm-d** 在 K8s 上编排这套（prefill/decode 分池 + KV 传输 + 前缀感知路由）。
  4. 代价：架构复杂、需要高速 KV 搬运；中小规模未必划算。
- **易错点**：以为所有流量一视同仁；不区分 TTFT/TPOT 两类 SLO。
- **延伸**：Q2、Q4、Q8

### Q4. 大模型多卡推理的并行方式：张量并行 TP / 流水并行 PP / 专家并行 EP 怎么选？
- **难度**：🔴 高级
- **关键词**：tensor parallel, pipeline parallel, expert parallel, NCCL
- **概念速记**：装不下→先 TP（单机多卡、NVLink 内）；跨机再 PP；MoE 用 EP 分发专家。
- **参考答案**：
  1. **TP**：把每层权重按维度切到多卡，每步都要 all-reduce，**通信重**，务必在 NVLink/同机内；vLLM `tensor_parallel_size`。
  2. **PP**：按层切成多段跨机流水，通信轻但有气泡，适合跨节点扩展；vLLM `pipeline_parallel_size`。
  3. **EP**：MoE 模型把专家分到不同卡，按 token 路由（all-to-all）。
  4. **选型**：单卡放得下就别并行；放不下优先 TP（同机）；再不够叠 PP（跨机）。依赖 NCCL + IB/RDMA，网络差时通信会成为瓶颈。
- **易错点**：跨机硬上 TP 被网络拖垮；TP size 设成非注意力头整除数。
- **延伸**：[gpu-ai-questions.md](gpu-ai-questions.md) Q5（NCCL/RDMA）；Q3

### Q5. 量化部署：GPTQ / AWQ / FP8 / KV8 有何区别？对 vLLM 吞吐与精度的影响？（llm-compressor）
- **难度**：🔴 高级
- **关键词**：量化, GPTQ, AWQ, FP8, llm-compressor
- **概念速记**：权重量化省显存、提吞吐；FP8 需 Hopper+；KV 量化单独省 KV 显存。
- **参考答案**：
  1. **GPTQ / AWQ**：训练后权重量化到 Int4/Int8，显存≈减半或更多、decode 更快；AWQ 保护重要通道通常精度更稳。用 **llm-compressor** 产出 vLLM 可直接加载的量化权重。
  2. **FP8**：W8A8，需 Hopper（H100）/Ada 的 FP8 支持，精度损失小、吞吐高。
  3. **KV8**：只量化 KV cache（见 Q2），与权重量化正交。
  4. **影响**：显存↓、吞吐↑、成本↓，但精度可能轻微回退——上线前要用业务评测集回归；校准数据的代表性决定量化质量。
- **易错点**：在不支持 FP8 的卡上开 FP8；量化后不做精度回归；校准集太小/偏。
- **延伸**：Q1、Q2

### Q6. K8s 上 GPU 推理服务如何自动扩缩容？为什么 CPU HPA 不够？
- **难度**：🔴 高级
- **关键词**：autoscaling, KEDA, 队列深度, 冷启动, HPA
- **概念速记**：按「请求/队列深度/并发」扩，而非 CPU%；GPU 冷启动以分钟计，要预热与缩容下限。
- **参考答案**：
  1. **指标选择**：LLM 推理瓶颈在 GPU 与 KV，不在 CPU；应按 **队列深度 / 在途请求数 / p95 TTFT** 扩缩——用 **KEDA**（订阅 Prometheus 指标或消息队列长度）或自定义指标 HPA。
  2. **冷启动**：拉几十 GB 镜像/权重 + 加载进显存可达数分钟；缓解：镜像与权重预拉到节点/PVC、保留 `minReplicas>0` 的温副本、权重放高速存储、必要时 node 预扩（Karpenter/Cluster Autoscaler 配 GPU 节点池）。
  3. **缩容保护**：`stabilizationWindow`、PodDisruptionBudget，避免抖动把温副本杀光又冷启动。
- **易错点**：用默认 CPU HPA（永远不触发）；`minReplicas=0` 导致每次首请求分钟级延迟。
- **延伸**：[gpu-ai-questions.md](gpu-ai-questions.md) Q3；Q10

### Q7. 多模型路由与 LLM 网关：semantic-router 与 litellm 各解决什么问题？
- **难度**：🟡 中级
- **关键词**：模型路由, LLM 网关, litellm, semantic-router, 成本治理
- **概念速记**：网关统一 API + 计费 + 限流 + 负载均衡；语义路由按意图把请求送到合适/最省的模型。
- **参考答案**：
  1. **litellm（网关）**：用 OpenAI 兼容格式统一调 100+ 后端（自建 vLLM、Bedrock、Azure…），提供 **成本追踪、限流、重试、负载均衡、密钥管理、日志**，是多模型的统一入口。
  2. **semantic-router**：基于请求语义/嵌入把流量路由到不同规格模型（简单问题走小模型，复杂走大模型），即 Mixture-of-Models，省成本、降延迟。
  3. 二者常叠加：语义路由决定「调哪个」，网关负责「怎么调 + 计费 + 兜底」。
- **易错点**：把网关当负载均衡器却不做配额/熔断；路由规则无回退，误判时无降级。
- **延伸**：Q8

### Q8. 推理服务该监控哪些指标？TTFT / TPOT / 吞吐 / KV 利用率怎么联动排障？
- **难度**：🔴 高级
- **关键词**：可观测性, TTFT, TPOT, throughput, Prometheus, Grafana
- **概念速记**：延迟拆成首 token（TTFT）与每 token（TPOT）；再叠加吞吐、排队、KV/GPU 利用率定位瓶颈。
- **参考答案**：
  1. **核心指标**：TTFT、TPOT（inter-token latency）、端到端延迟、吞吐（tokens/s、req/s）、**排队时间 / 在途请求数**、**KV cache 利用率**、GPU 利用率/显存、量化后精度抽检。
  2. **采集**：vLLM/TGI 暴露 Prometheus 指标 → Amazon Managed Prometheus / Managed Grafana；GPU 用 DCGM-exporter；网关侧（litellm）出成本与错误率。
  3. **排障联动**：TTFT 高 + 排队长 → prefill/并发不足，考虑扩容或 disaggregation（Q3）；TPOT 高 + KV 利用率高 → KV 吃满、batch 过大（Q2）；吞吐低但 GPU 利用率低 → 调度空泡/批太小。
- **易错点**：只看平均延迟不拆 TTFT/TPOT；不监控 KV 利用率，OOM 前无预警。
- **延伸**：Q2、Q3、[gpu-ai-questions.md](gpu-ai-questions.md)（监控部分）

### Q9. 在 K8s 上微调大模型：全量 vs LoRA/QLoRA？kubeflow-trainer 与 LlamaFactory 如何分工？
- **难度**：🔴 高级
- **关键词**：fine-tuning, LoRA, QLoRA, kubeflow-trainer, LlamaFactory
- **概念速记**：LoRA 只训练低秩旁路、显存小；trainer 管「分布式作业编排」，LlamaFactory 管「微调配方」。
- **参考答案**：
  1. **全量微调**：更新所有权重，显存/算力巨大、需多卡并行（Q4）。**LoRA**：冻结原权重，只训练注入的低秩矩阵，显存与 checkpoint 大幅下降；**QLoRA**：底座 4bit 量化 + LoRA，单/少卡即可微调大模型。
  2. **分工**：**kubeflow-trainer**（原 Training Operator）在 K8s 上编排分布式训练作业（多 Pod、gang 调度、容错、与 PVC/数据管道集成）；**LlamaFactory** 提供统一的微调/对齐配方（SFT/LoRA/DPO、数据格式、超参）。常见组合：LlamaFactory 定义训练逻辑，trainer 负责在集群里分布式拉起。
  3. **产物**：LoRA adapter 可在 vLLM 以 multi-LoRA 方式热插拔上线。
- **易错点**：无 gang 调度导致多卡作业部分 Pod 卡 Pending 死锁；全量微调上小卡直接 OOM。
- **延伸**：Q4、Q5；[gpu-ai-questions.md](gpu-ai-questions.md) Q3

### Q10. 几十 GB 权重如何高效分发与加载？冷启动慢怎么治？（对应「在 EKS 上一步步部署」类问题）
- **难度**：🟡 中级
- **关键词**：权重分发, 冷启动, PVC, 镜像瘦身, 模型缓存
- **概念速记**：别把权重塞进镜像；用共享存储 + 预热 + 懒加载缩短「拉取→入显存」。
- **参考答案**：
  1. **存储**：权重放只读共享卷（EFS/FSx/S3 + CSI 或 node 本地缓存），镜像只装运行时，缩小镜像、加速调度。
  2. **加载**：用 safetensors（mmap、快）、按需/并行加载；多副本共享同一 PVC 避免各自重复下载。
  3. **冷启动**：预拉镜像与权重到节点、保留温副本（Q6）、权重走高带宽存储；大规模可用模型缓存/分发层（如 run:ai streamer、S3 分片并行拉取）。
  4. **一步步（EKS）**：GPU 节点池 + device-plugin（Q11）→ 权重卷 → vLLM Deployment（设 `tensor_parallel_size`、`gpu_memory_utilization`）→ Service/Ingress → KEDA 扩缩 → Prometheus 指标。
- **易错点**：把 40GB 权重打进镜像导致拉取数分钟、节点磁盘爆；每副本各自下载权重。
- **延伸**：Q6、Q11

### Q11. GPU 在 K8s 里不被识别 / 多块异构 GPU 与多驱动怎么排障？（对应「18 个 worker 的 GPU 未检测」「管理 4 块 GPU 的多个驱动」）
- **难度**：🟡 中级
- **关键词**：device-plugin, nvidia-container-toolkit, 节点标签, GFD, 异构 GPU
- **概念速记**：驱动→toolkit→device-plugin 三件套缺一不可；异构卡靠标签/污点分池调度。
- **参考答案**：
  1. **排查链路**：节点 `nvidia-smi` 是否正常（驱动）→ `nvidia-container-toolkit` 是否装并配好 runtime → **device-plugin DaemonSet** 是否在该节点 Running 并上报 `nvidia.com/gpu` → `kubectl describe node` 看 `Capacity/Allocatable`。某些 worker 未检测，多半是这些节点缺 device-plugin / 驱动 / 运行时未切 nvidia。
  2. **多驱动 / 异构**：同机多卡共用一套驱动；跨节点不同型号（如 3080Ti vs 1660）用 **NVIDIA GPU Operator** 统一装驱动/toolkit/plugin，用 **GPU Feature Discovery** 打型号/显存标签，再用 `nodeSelector`/`affinity`/`taint` 把大模型调度到合适的卡池。
  3. 老卡（如 1660，算力 7.5）可能不被某些镜像/算子支持，注意 Compute Capability 下限。
- **易错点**：以为装了驱动就行，漏 device-plugin；异构卡不分池，导致大模型被排到小显存卡 OOM。
- **延伸**：[gpu-ai-questions.md](gpu-ai-questions.md) Q3、Q4；Q10

### Q12. SGLang 的 RadixAttention 与 vLLM 有何不同？何时选哪个？
- **难度**：🔴 高级
- **关键词**：SGLang, RadixAttention, 前缀缓存, vLLM
- **概念速记**：RadixAttention 用基数树自动复用共享前缀的 KV；适合高前缀重合的结构化/多轮负载。
- **参考答案**：
  1. **RadixAttention**：把已计算的 KV 按前缀组织成基数树，不同请求若共享前缀（system prompt、few-shot、树搜索分支、多轮会话）可直接命中、免重复 prefill，省算力降 TTFT。
  2. **vLLM**：以 PagedAttention + continuous batching 为核心，生态与量化/硬件支持广，通用服务化成熟；也支持 prefix caching。
  3. **选型**：前缀高度重合、agent/多轮/程序化生成（SGLang 的前端 DSL 也利于编排）→ SGLang 常更优；通用高吞吐在线服务、要广硬件/量化生态 → vLLM。两者都在快速迭代，建议用自己的负载基准实测。
- **易错点**：无共享前缀的场景硬套 RadixAttention 收益有限；拿单条请求测不出前缀复用价值。
- **延伸**：Q1、Q2
