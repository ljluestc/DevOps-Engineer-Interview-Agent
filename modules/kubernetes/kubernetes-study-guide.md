# Kubernetes 深度专题学习指南（Study Guide）

> 与 [kubernetes-questions.md](kubernetes-questions.md)（52 题快问快答）互补：本文按**知识域**组织，
> 每域给出「概念地图 → 高频面试题（遵循 [../../docs/STANDARD.md](../../docs/STANDARD.md) 模板）→ 排障套路 → 延伸」，
> 用于**系统性复盘**而非零散刷题。共 **18 个知识域、105 道题**，另附常见错误速查表与 kubectl / crictl 命令速查（附录 B）。
>
> 内容基于官方文档（kubernetes.io）、Jimmy Song《Kubernetes Handbook》、kubernetes-sigs 仓库、社区排障资料与用户自有笔记等来源综合整理，
> 2026-10-07 全面扩充（原 10 域 14 题）。商业书籍只用作主题与目录参考，不引用原文；资料中的过时写法已在正文标注并给出当前等价物。
> 版本相关结论（特性门控成熟度、默认值）已抽查核对 kubernetes.io 与 Helm 官方文档，但仍**以你集群的实际版本为准**。
> 文末 [附录 A](#附录-a资料来源) 列出来源。核心对象模型见 [../../basics/04-kubernetes-concepts.md](../../basics/04-kubernetes-concepts.md)。

---

## 目录

1. [集群架构与控制面](#1-集群架构与控制面)
2. [Pod 生命周期与工作负载控制器](#2-pod-生命周期与工作负载控制器)
3. [调度：亲和性、污点、拓扑](#3-调度亲和性污点拓扑)
4. [自动伸缩：HPA、VPA、KEDA、节点弹性](#4-自动伸缩hpavpakeda节点弹性)
5. [GPU / 设备管理与拓扑感知](#5-gpu--设备管理与拓扑感知)
6. [网络：CNI、Service、DNS](#6-网络cniservicedns)
7. [从 Ingress 迁移到 Gateway API](#7-从-ingress-迁移到-gateway-api)
8. [服务网格与 mTLS（K8s 视角）](#8-服务网格与-mtlsk8s-视角)
9. [存储：CSI、卷与有状态应用](#9-存储csi卷与有状态应用)
10. [安全：认证、授权、准入、Secret](#10-安全认证授权准入secret)
11. [可观测性与运行时诊断](#11-可观测性与运行时诊断)
12. [扩展 Kubernetes：CRD、控制器与 Operator](#12-扩展-kubernetescrd控制器与-operator)
13. [集群生命周期与日常运维](#13-集群生命周期与日常运维)
14. [CI/CD 与应用交付上 K8s](#14-cicd-与应用交付上-k8s)
15. [排障方法论](#15-排障方法论)
16. [常见错误速查手册](#16-常见错误速查手册)
17. [AI 原生 / 大模型推理上 K8s](#17-ai-原生--大模型推理上-k8s)
18. [多集群：Karmada、k0rdent 与故障切换](#18-多集群karmadak0rdent-与故障切换)
19. [附录 A：资料来源](#附录-a资料来源)
20. [附录 B：kubectl / crictl 高频命令速查](#附录-bkubectl--crictl-高频命令速查)

---

## 1. 集群架构与控制面

**概念地图**：一个集群 = **控制面（control plane）** + 若干 **工作节点（node）**。控制面做全局决策（调度、响应事件），节点跑 Pod。

- 控制面组件：`kube-apiserver`（唯一读写 etcd 的入口，REST 前端）、`etcd`（一致性 KV 存储，集群唯一事实源）、`kube-scheduler`（绑定 Pod→Node）、`kube-controller-manager`（各类 reconcile 循环）、`cloud-controller-manager`（对接云厂商）。
- 节点组件：`kubelet`（管理本节点 Pod，经 CRI 调运行时）、`kube-proxy`（实现 Service 的 L4 转发，部分 CNI 自带代理可省略）、容器运行时（containerd / CRI-O）。
- 核心思想：**声明式 + 控制器 reconcile**——用户声明期望态（spec），控制器持续把实际态（status）拉向期望态。
- **hub-and-spoke 通信**：节点与 Pod 的所有 API 调用都终止在 apiserver；控制面其他组件不对外暴露服务。apiserver→kubelet 只在 `logs/exec/attach/port-forward` 时反向连接（跨网络时用 Konnectivity 代替已废弃的 SSH 隧道）。
- **协调原语**：`coordination.k8s.io/v1` 的 **Lease** 对象同时承担两件事——节点心跳（`kube-node-lease` 命名空间，每节点一个）与控制面组件 leader 选举（`kube-system` 下的 `kube-scheduler` / `kube-controller-manager`）。
- **控制面挂了≠业务挂了**：已运行的 Pod 由各节点 kubelet 本地看护，控制面只负责「变化」（调度、扩缩、摘流量、故障迁移）。

### Q1. 画出并解释 Kubernetes 的整体架构；etcd 为什么是集群的「单点真相」？
- **难度**：🔴 高级
- **关键词**：control plane, apiserver, etcd, controller, reconcile
- **概念速记**：
  - **apiserver**：所有组件的通信枢纽，唯一直接读写 etcd 者；其余组件通过它 watch/更新。
  - **etcd**：基于 Raft 的强一致 KV，存放全部集群状态；丢了 etcd 约等于丢了集群。
  - **reconcile loop**：控制器「观察实际态→对比期望态→执行差异」的无限循环。
- **问题**：请求 `kubectl apply` 一个 Deployment 后，各控制面组件如何协作把它变成 Running 的 Pod？
- **参考答案**：
  1. `kubectl`→apiserver：认证（authn）→鉴权（authz, RBAC）→准入（admission，含 mutating/validating webhook）→schema 校验→写入 etcd。
  2. Deployment 控制器 watch 到新对象→创建 ReplicaSet→ReplicaSet 控制器创建 Pod（此时 Pod 无节点，Pending）。
  3. scheduler watch 到未绑定 Pod→按过滤（predicates）+ 打分（priorities）选节点→写回 `nodeName`。
  4. 目标节点 kubelet watch 到属于自己的 Pod→经 CRI 拉镜像、建 sandbox/容器→CNI 配网络、CSI 挂卷→探针通过→Running。
  5. 每一步都是**异步、经 apiserver、以 etcd 为真相**；任一控制器崩溃重启后可从 etcd 恢复继续 reconcile。
- **易错点 / 面试官关注**：
  - 以为 scheduler「创建」Pod（它只做绑定，创建来自 controller）。
  - 忽略 admission 阶段（LimitRanger、PodSecurity、webhook 都可能拦截）。
  - 不清楚 etcd 备份/恢复（`etcdctl snapshot save`）是灾备关键。
- **延伸**：Q77（CRI 与 crictl 节点排查）、[kubernetes-questions.md](kubernetes-questions.md) Q3
### Q2. 控制面高可用怎么做？apiserver 无状态而 etcd 有状态，各自的 HA 策略有何不同？
- **难度**：⚫ 资深
- **关键词**：HA, etcd quorum, leader election, load balancer
- **概念速记**：
  - **apiserver 无状态**：可水平多副本，前面挂 LB（或 kube-vip / haproxy+keepalived）即可。
  - **etcd 有状态**：奇数节点（3/5），靠 Raft 多数派（quorum）；`n` 节点容忍 `(n-1)/2` 故障。
  - **leader election**：controller-manager、scheduler 多副本时只有 leader 干活，避免重复 reconcile。
- **问题**：3 节点 etcd 挂 1 台还能写吗？挂 2 台呢？为什么 controller-manager 要 leader 选举而 apiserver 不用？
- **参考答案**：
  1. 3 节点 quorum=2：挂 1 台仍有 2 台达成多数派，可读写；挂 2 台只剩 1 台无法过半，集群**只读甚至不可用**。故生产用 3 或 5，不用偶数（4 台容错仍是 1，性价比差）。
  2. apiserver 无本地状态，多副本可同时服务、经 LB 分流，天然可并行。
  3. controller/scheduler 若多副本同时 reconcile 会产生竞态（重复建 Pod、重复调度），故用 `leases` 做 leader election，同一时刻只有一个活跃。
- **易错点**：混淆「apiserver 多活」与「controller 主备」；用偶数 etcd 节点。
- **延伸**：Q1；observability 模块（etcd 监控）
### Q3. apiserver 的 List/Watch 是怎么服务的？watch cache、resourceVersion 与「410 Gone」分别是什么？
- **难度**：🔴 高级
- **关键词**：watch cache, resourceVersion, 410 Gone, bookmark, API Priority and Fairness
- **概念速记**：
  - **resourceVersion（RV）**：对象/集合的版本号，底层来自 etcd 的全局 revision（MVCC 修订号）；客户端只能把它当**不透明字符串**比较相等，不能做大小运算。
  - **watch cache（cacher）**：apiserver 为每种资源在内存里维护一份「全量对象 + 最近一段事件窗口」，由一条到 etcd 的 watch 喂数据；成千上万个客户端 watch 实际只对应 etcd 上的一条 watch。
  - **410 Gone（too old resource version）**：客户端要求从某个 RV 继续 watch，但这个 RV 已经滑出 watch cache 的事件窗口或已被 etcd compaction 删掉，只能重新 List。
  - **API Priority and Fairness（APF）**：apiserver 的并发准入机制，按 `FlowSchema` 把请求分流到 `PriorityLevelConfiguration` 的队列里公平排队，防止单个「吵闹」客户端拖垮全体。
- **问题**：一个 DaemonSet 形式的 agent 在 5000 节点集群里每个实例都 `LIST pods --all-namespaces`，apiserver 内存和 etcd 延迟同时飙升，为什么？怎么改？
- **参考答案**：
  1. **一次请求的路径**：认证→审计→APF 排队→鉴权→（写请求）mutating admission→schema 校验→validating admission→写 etcd；读请求在鉴权后决定**走 watch cache 还是穿透到 etcd**。
  2. **List 的 RV 语义决定数据源**：
     - 不带 `resourceVersion`：要求**一致性读（consistent read）**。老版本必穿透 etcd 做 quorum read；v1.31 起 `ConsistentListFromCache` 默认开启，apiserver 先向 etcd 取当前 revision、等 watch cache 追平后从缓存返回，大幅降低 etcd 压力。
     - `resourceVersion=0`：「任意版本都行」，直接从 watch cache 返回，可能略旧但最便宜——**informer 的首次 List 就是这么做的**。
     - 指定 RV + `resourceVersionMatch=Exact/NotOlderThan`：分页/精确读取场景。
  3. **Watch 断线重连**：客户端带上最后看到的 RV 续 watch；若 RV 太旧→`410 Gone`→必须 relist。`allowWatchBookmarks=true` 让 apiserver 定期发 `BOOKMARK` 事件推进客户端 RV（不带对象），即使该客户端关心的对象长期无变化，重连时也不容易 410。
  4. **案例的病因**：5000 个实例同时**无 RV 全量 List** + 各自过滤 → 每次都是大对象序列化、内存翻倍，旧版本还穿透 etcd；agent 重启风暴时更糟。改法：
     - 用 informer（`RV=0` 首次 List + Watch），并用 **field selector `spec.nodeName=<本节点>`** 只看本节点 Pod（服务端过滤，apiserver 的 cacher 对 `spec.nodeName` 有专门索引）。
     - 分页（`limit`/`continue`）避免单次巨型响应；较新版本还有 **WatchList（流式 List）**，以 watch 方式交付初始全量，进一步压低内存峰值。
     - 给 agent 配专用 `FlowSchema` + 低优先级 `PriorityLevelConfiguration`，即使它失控也只占自己的并发份额。
  5. **观测**：`apiserver_request_duration_seconds`、`apiserver_flowcontrol_rejected_requests_total`、`apiserver_flowcontrol_current_inqueue_requests`、`etcd_request_duration_seconds`；`kubectl get flowschemas,prioritylevelconfigurations` 看分流配置。
- **易错点 / 面试官关注**：
  - 把 RV 当递增整数做比较或拿来排序（官方明确要求视为不透明）。
  - 以为 watch 是 apiserver 直接把 etcd watch 透传给每个客户端——实际是 cacher 扇出。
  - 只调 `--max-requests-inflight` / `--max-mutating-requests-inflight`：开启 APF 后它们只决定**总并发容量**，真正的隔离靠 FlowSchema。
  - 遇到 410 不 relist 而是死循环重试同一个 RV。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q41（client-go Informer：客户端侧缓存）、Q51（大规模控制面）；本章 Q1；observability 模块（apiserver 指标）

### Q4. etcd 日常运维：compaction、defrag、空间配额和 NOSPACE 告警分别是什么关系？
- **难度**：🔴 高级
- **关键词**：MVCC, compaction, defrag, quota-backend-bytes, NOSPACE alarm
- **概念速记**：
  - **MVCC 修订（revision）**：etcd 每次写都生成新 revision，旧版本保留在 bbolt 后端里，用来支撑 watch 历史与按版本读。
  - **compaction（压缩）**：在逻辑上丢弃某个 revision 之前的历史版本；**只释放 bbolt 内部的空闲页，不缩小数据库文件**。K8s 下由 apiserver 定期触发（`--etcd-compaction-interval`，默认 5 分钟）。
  - **defrag（碎片整理）**：重写 bbolt 文件，把 compaction 腾出的空闲页真正还给文件系统，文件才会变小；执行期间该成员**阻塞读写**。
  - **quota-backend-bytes**：后端 DB 大小上限（默认 2 GiB，官方建议不超过 8 GiB）；超限触发 `NOSPACE` 告警，集群进入**只允许读和删除**的保护状态。
- **问题**：某天 apiserver 所有写请求报 `etcdserver: mvcc: database space exceeded`，你怎么恢复？如何避免再发生？
- **参考答案**：
  1. **确认现状**（kubeadm 集群证书路径示例）：
     ```bash
     export ETCDCTL_API=3   # etcd 3.4+ 已默认 v3，可省略
     E="--endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
        --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key"
     etcdctl $E endpoint status --cluster -w table   # DB SIZE / DB SIZE IN USE / RAFT INDEX
     etcdctl $E alarm list                           # 看到 alarm:NOSPACE
     ```
     `DB SIZE` 远大于 `DB SIZE IN USE` = 碎片多，defrag 有效；两者都接近配额 = 真实数据膨胀（多半是某类对象暴涨，如 Event、失败的 Job Pod、超大 CRD/ConfigMap）。
  2. **恢复三步**：
     ```bash
     rev=$(etcdctl $E endpoint status -w json | grep -o '"revision":[0-9]*' | head -1 | cut -d: -f2)
     etcdctl $E compact $rev                          # 若 apiserver 已在定期压缩，此步通常可省
     etcdctl --endpoints=https://<member>:2379 ... defrag   # 逐个成员做，先 follower 后 leader
     etcdctl $E alarm disarm                          # 必须手动解除告警，否则仍拒写
     ```
     defrag 会阻塞该成员，**不要用 `--cluster` 一次性对所有成员同时 defrag**；成员离线时可用 `etcdutl defrag --data-dir` 离线整理。
  3. **找根因**：`etcdctl get /registry --prefix --keys-only | awk -F/ '{print $3}' | sort | uniq -c | sort -rn | head` 统计各资源键数量；常见元凶是 Event（调 `--event-ttl`）、CronJob 残留 Job（设 `ttlSecondsAfterFinished`/历史上限）、Operator 写入的巨大 status。
  4. **预防**：监控 `etcd_mvcc_db_total_size_in_bytes` 与 `etcd_server_quota_backend_bytes` 比值（>80% 告警）、`etcd_disk_wal_fsync_duration_seconds`（p99 应 <10ms）、`etcd_server_leader_changes_seen_total`；把 defrag 做成低峰期的轮转任务；必要时调大 `--quota-backend-bytes`（同步评估内存与快照时长）。
  5. **边界**：etcd 只适合存「元数据」，单对象上限约 1.5 MiB（`--max-request-bytes`）；把业务大文件塞进 ConfigMap/CR 是在透支整个集群的稳定性。
- **易错点 / 面试官关注**：
  - 以为 compaction 后磁盘就会变小（必须 defrag）。
  - defrag 完忘了 `alarm disarm`，集群依然只读。
  - 在 leader 上先做 defrag，或对全部成员同时 defrag 造成整体停顿。
  - 直接用 `etcdctl put/del` 改 `/registry` 下的数据「修复」对象——会绕过 apiserver 的校验与编码，极易造成不可恢复的不一致。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q40（Raft 原理与调优）；「集群生命周期与日常运维」章「etcd 备份与恢复演练」；observability 模块（etcd 指标）

### Q5. Lease 对象在集群里承担了哪些职责？节点心跳和 leader 选举的超时参数怎么影响故障感知速度？
- **难度**：🟡 中级
- **关键词**：Lease, kube-node-lease, leader election, node-monitor-grace-period, tolerationSeconds
- **概念速记**：
  - **Lease**：`coordination.k8s.io/v1` 的轻量对象，核心字段 `holderIdentity`（谁持有）、`leaseDurationSeconds`（租期）、`renewTime`（最近续约时间）。
  - **节点 Lease**：每个 Node 在 `kube-node-lease` 命名空间有一个同名 Lease，kubelet 周期续约；比频繁更新整个 `Node.status` 便宜得多，是大集群心跳的主路径。
  - **leader 选举 Lease**：`kube-system/kube-scheduler`、`kube-system/kube-controller-manager`，持有者才干活，其余热备。
  - **apiserver 身份 Lease**：v1.26 起每个 apiserver 在 `kube-system` 下发布 `apiserver-<hash>` Lease，可数出当前有几个 apiserver 实例。
- **问题**：一个节点突然断电，从断电到它上面的 Pod 在别处重建，中间经过哪几个计时器？controller-manager leader 宕机多久后备机接管？
- **参考答案**：
  1. **节点故障时间线**：
     - kubelet 默认每 ~10s 续约节点 Lease（租期 40s）；
     - node lifecycle controller 每 `--node-monitor-period`（默认 5s）检查一次，超过 `--node-monitor-grace-period`（默认 40s，较新版本调为 50s）没续约 → 把 `Ready` 条件置为 `Unknown`，并打上 `node.kubernetes.io/unreachable:NoExecute` 污点；
     - Pod 默认被 `DefaultTolerationSeconds` 准入插件注入对该污点 **300s** 的容忍 → 约 5 分钟后被驱逐；
     - Deployment/ReplicaSet 再在健康节点重建。整体约 **5～6 分钟**，关键服务可把 `tolerationSeconds` 调小（如 30s），代价是网络抖动时更容易误迁移。
  2. **StatefulSet 的例外**：节点只是失联时，控制面无法确认旧 Pod 已死，StatefulSet **不会**在别处起同名 Pod（避免双写）；需确认节点真的宕机后 `kubectl delete pod --force --grace-period=0`，或给节点打 `node.kubernetes.io/out-of-service:NoExecute` 污点触发非优雅关机处理。
  3. **驱逐限速保护**：`--node-eviction-rate`（默认 0.1/s，即每 10s 一个节点）；某可用区不健康节点比例 ≥ `--unhealthy-zone-threshold`（0.55）时降速或停止驱逐；**所有区都不健康时完全不驱逐**——控制面判断是自己和节点之间的网络出了问题，而不是全集群宕机。
  4. **leader 选举参数**：`--leader-elect-lease-duration=15s`、`--leader-elect-renew-deadline=10s`、`--leader-elect-retry-period=2s`。leader 进程崩溃后，备机最多等一个租期（≈15s）即可抢到锁；新版本 controller-manager 在正常退出时会主动释放锁，进一步缩短切换。
  5. **查看**：
     ```bash
     kubectl -n kube-node-lease get lease                      # 每节点一个，看 RENEW TIME
     kubectl -n kube-system get lease kube-controller-manager -o yaml   # holderIdentity
     kubectl -n kube-system get lease -l apiserver.kubernetes.io/identity=kube-apiserver
     ```
  6. **自研控制器也可复用**：client-go 的 `leaderelection` 包 + 一个以产品命名的 Lease，避免多副本 Operator 同时 reconcile。
- **易错点 / 面试官关注**：
  - 以为节点一 NotReady 就立刻迁移 Pod（实际默认要等 300s 容忍期）。
  - 把 leader 选举租期调得过短：apiserver 稍有抖动就频繁换主，反而造成 reconcile 中断。
  - 不知道 StatefulSet 在节点失联时「宁可不可用也不双写」的设计。
- **延伸**：本章 Q2（HA）；[kubernetes-questions.md](kubernetes-questions.md) Q7（节点 NotReady）、Q20（kubelet 驱逐）；「Pod 生命周期与工作负载控制器」章 StatefulSet 题

### Q6. 控制面整体宕机（apiserver 或 etcd 不可用）时，业务会受什么影响？什么还能工作、什么会失效？
- **难度**：🔴 高级
- **关键词**：控制面故障, static pod, 数据面独立, 自愈失效, 恢复风暴
- **概念速记**：
  - **数据面独立运行**：Pod 进程、容器网络、kube-proxy 已写好的 iptables/IPVS 规则都在节点本地，不依赖控制面实时在线。
  - **static pod**：kubelet 直接读取 `/etc/kubernetes/manifests/` 启动的 Pod，不需要 apiserver；kubeadm 的控制面组件本身就是 static pod，所以可以「自举」。
  - **自愈 = 控制面能力**：重新调度、扩缩容、Endpoints 更新、滚动发布都需要 apiserver + controller。
- **问题**：凌晨 etcd 三节点中两节点磁盘故障，apiserver 全部返回 5xx。值班同学问：「线上服务挂了吗？我们有多少时间？」你怎么回答、先做什么？
- **参考答案**：
  1. **仍在工作**：
     - 已运行的容器继续运行；容器崩溃后 kubelet 仍会按 `restartPolicy` **本地重启**（这是 kubelet 的能力，不需要 apiserver）。
     - 已建立的 Service 转发规则继续生效；CoreDNS 继续用内存里最后一次同步的记录应答。
     - static pod 照常被 kubelet 看护。
  2. **会失效 / 逐步劣化**：
     - 无法调度新 Pod、无法扩缩容（HPA 失效）、无法发布或回滚，`kubectl` 不可用。
     - **Endpoints 冻结**：某个 Pod 挂了或 readiness 失败，不会被摘出 EndpointSlice → 流量继续打到坏实例。
     - 节点宕机不会触发迁移，该节点上的副本数永久减少。
     - 准入 webhook、Operator、cert-manager 等依赖 API 的组件全部停摆；投影 ServiceAccount token 到期后无法续签，依赖它访问 API 或云 IAM 的工作负载会陆续失败（时间窗取决于 token 有效期）。
     - kubelet 无法上报状态；**控制面恢复瞬间**大量节点状态、Lease、Pod status 集中写入，叠加所有 informer 重新 List，可能形成「恢复风暴」，要让 APF 和 etcd 先稳住。
  3. **结论给值班**：「存量流量大概率还在，但失去自愈能力；任何节点/Pod 故障都不会被修复，时间越长风险越高」。
  4. **先做什么**：
     - 判断是 etcd 失去 quorum（3 挂 2）还是 apiserver 自身问题：在控制面节点 `crictl ps -a | grep -E 'etcd|apiserver'`、`crictl logs <id>`、`journalctl -u kubelet`。
     - etcd 失去 quorum 且坏盘无法短时修复：用最近的快照**重建集群**（见「集群生命周期与日常运维」章演练），或在仅剩的健康成员上 `--force-new-cluster` 起单节点集群后再逐个加回成员——两者都会丢失快照/最后提交之后的数据，需要评估。
     - 冻结所有变更（CI/CD、Operator 写操作），避免恢复后大量积压请求冲击。
  5. **事后**：etcd 独立磁盘与 5 节点跨故障域、定期快照+恢复演练、对 apiserver 可用性与 etcd 磁盘延迟设 SLO 告警。
- **易错点 / 面试官关注**：
  - 回答「控制面挂了整个集群就挂了」——混淆控制面与数据面。
  - 忽略 Endpoints 冻结带来的「坏实例持续接流量」风险。
  - 用 `kubectl logs` 排查 apiserver——此时 kubectl 本身不可用，要上节点用 `crictl` / 查看 `/var/log/pods/`。
  - 没意识到恢复后的 relist 风暴。
- **延伸**：本章 Q2（HA）、etcd 运维题；「集群生命周期与日常运维」章 crictl 题、etcd 备份恢复演练；sre-reliability 模块（故障复盘）

**排障套路**（`kubectl` 报 `The connection to the server ... was refused` / 超时）：
1. 先分清是客户端问题还是服务端问题：`kubectl config current-context`、`kubectl cluster-info`；证书报 `x509: certificate signed by unknown authority` 多半是 kubeconfig 用错，`export KUBECONFIG=/etc/kubernetes/admin.conf` 对比。
2. 上控制面节点看 static pod：`sudo crictl ps -a | grep -E 'kube-apiserver|etcd|scheduler|controller'`，对反复 `Exited` 的容器 `sudo crictl logs <container-id>`。
3. 看 kubelet 是否在拉起 static pod：`systemctl status kubelet`、`journalctl -u kubelet -n 200 --no-pager`；核对 `/etc/kubernetes/manifests/*.yaml` 最近是否被改坏（YAML 语法错误时 kubelet 只会在日志里报错）。
4. 证书：`sudo kubeadm certs check-expiration`；过期则走「集群生命周期与日常运维」章证书续期流程。
5. etcd：`etcdctl endpoint health --cluster`、`endpoint status -w table`、`alarm list`；失去 quorum 或 NOSPACE 分别处理。
6. 端口与资源：`ss -lntp | grep -E '6443|2379|2380|10250'`，`df -h /var/lib/etcd`（磁盘满）、`dmesg | grep -i oom`。
7. 恢复后：`kubectl get --raw='/readyz?verbose'`、`kubectl get --raw='/livez?verbose'` 逐项确认，再放开变更。

---

---

## 2. Pod 生命周期与工作负载控制器

**概念地图**：Pod 是最小调度单位；上层控制器管理 Pod 集合——**Deployment**（无状态、滚动更新）、**StatefulSet**（有状态、稳定网络/存储、有序）、**DaemonSet**（每节点一个）、**Job/CronJob**（批处理/定时）。

- **Pod 内部结构**：pause（sandbox）容器持有共享的 network/IPC/UTS namespace → **init 容器**按顺序逐个跑完 → **原生 sidecar**（`initContainers` 里 `restartPolicy: Always` 的容器）先于主容器启动并一直运行 → **应用容器**并行启动。
- **三层状态**：Pod `phase`（Pending/Running/Succeeded/Failed/Unknown，粗粒度）→ Pod `conditions`（PodScheduled/Initialized/ContainersReady/Ready 等）→ 每个容器的 `state`（Waiting/Running/Terminated + reason + exitCode）。`kubectl get pods` 的 STATUS 列是拼出来的「显示值」，不是 phase。
- **健康信号三件套**：startupProbe（启动完成前屏蔽另外两个）→ livenessProbe（失败则重启容器）→ readinessProbe（失败则摘出 EndpointSlice）。
- **配置注入**：ConfigMap/Secret 以卷挂载可被 kubelet 原子更新，以环境变量注入则启动时固化。
- **所有权链**：Deployment → ReplicaSet → Pod，CronJob → Job → Pod，全靠 `ownerReferences` 串起来，删除默认级联（后台 GC）。

### Q7. Deployment / StatefulSet / DaemonSet 各自解决什么问题？StatefulSet 的三大「稳定性」保证是什么？
- **难度**：🟡 中级
- **关键词**：Deployment, StatefulSet, DaemonSet, 稳定标识, headless service
- **概念速记**：
  - **Deployment**：无状态副本，Pod 可互换、随机名、滚动更新经 ReplicaSet。
  - **StatefulSet**：稳定网络标识（`pod-0/1/2`）+ 稳定存储（每副本独立 PVC）+ 有序创建/删除/滚动。
  - **DaemonSet**：保证每个（或符合选择器的）节点运行一份，如日志/监控/CNI agent。
- **问题**：什么场景必须用 StatefulSet 而非 Deployment？它靠什么给每个副本稳定的网络名？
- **参考答案**：
  1. 需要**稳定标识 + 独占持久卷 + 顺序**时用 StatefulSet：如 etcd/ZooKeeper/MySQL 主从、Kafka——副本间不对等，需知道「我是谁、我的盘是哪块」。
  2. 稳定网络名靠**Headless Service**（`clusterIP: None`）：DNS 为每个 Pod 生成 `pod-0.svc.ns.svc.cluster.local`，Pod 重建后名字/DNS 不变。
  3. 存储稳定靠 `volumeClaimTemplates`：为每个序号生成独立 PVC，Pod 重建后重新绑定同一 PV。
  4. 有序性：默认 `OrderedReady`——`pod-0` Ready 才建 `pod-1`；删除逆序。可用 `podManagementPolicy: Parallel` 放宽。
- **易错点 / 面试官关注**：
  - 用 Deployment 挂共享 PVC 跑数据库（多副本写同盘→数据损坏）。
  - 忘了 StatefulSet 需要配套 Headless Service 才有稳定 DNS。
  - 缩容 StatefulSet 不会自动删 PVC（防误删数据，需手动清）。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) 相关；storage 章 Q24
### Q8. 滚动更新（RollingUpdate）的 maxSurge / maxUnavailable 如何影响可用性？回滚怎么做？
- **难度**：🟡 中级
- **关键词**：RollingUpdate, maxSurge, maxUnavailable, revisionHistory, rollback
- **概念速记**：`maxSurge` 允许超出期望副本数多创建几个新 Pod；`maxUnavailable` 允许更新期间不可用几个旧 Pod。
- **问题**：`replicas=10, maxSurge=25%, maxUnavailable=0` 时更新过程最多有多少 Pod？如何回滚到上一个版本？
- **参考答案**：
  1. `maxUnavailable=0` 保证**任何时刻至少 10 个可用**；`maxSurge=25%`→最多额外 3 个（向上取整），即峰值 13 个 Pod。这是「零中断」但更耗资源的配置。
  2. 回滚：`kubectl rollout undo deployment/x`（可 `--to-revision=N`）；`kubectl rollout history` 看历史；Deployment 靠保留旧 ReplicaSet（`revisionHistoryLimit`）实现快速回滚。
  3. 结合 `readinessProbe`：新 Pod 未 Ready 不接流量、不推进更新，避免把坏版本放量。
- **易错点**：`maxUnavailable` 与 `maxSurge` 同时为 0 会导致更新卡死；无 readiness 探针时滚动更新会「假成功」。
- **延伸**：Q7；cicd-iac 模块（渐进式发布/金丝雀）
### Q9. `kubectl get pods` 显示 `CrashLoopBackOff`，它是 Pod 的 phase 吗？phase、condition、容器 state 三者怎么对应？
- **难度**：🟡 中级
- **关键词**：Pod phase, container state, PodConditions, restartPolicy, CrashLoopBackOff
- **概念速记**：
  - **phase**：Pod 的五值粗粒度阶段——`Pending`（已接受但容器未全部创建，含调度与拉镜像）、`Running`（已绑定节点、至少一个容器在运行/启动/重启中）、`Succeeded`、`Failed`、`Unknown`（与节点失联）。
  - **容器 state**：`Waiting`（带 reason：`ContainerCreating`/`ImagePullBackOff`/`CrashLoopBackOff`/`CreateContainerConfigError`）、`Running`、`Terminated`（带 `exitCode` 和 reason：`Completed`/`Error`/`OOMKilled`）。
  - **conditions**：`PodScheduled` → `PodReadyToStartContainers`（sandbox 与网络就绪，较新版本）→ `Initialized`（init 容器全部完成）→ `ContainersReady` → `Ready`（还需满足 `readinessGates`）。
- **问题**：一个 Pod 显示 `CrashLoopBackOff`，它的 phase 是什么？为什么重启间隔越来越长？如何从 API 字段而不是 STATUS 列判断问题出在哪一层？
- **参考答案**：
  1. `CrashLoopBackOff` 是**容器 `state.waiting.reason`**，Pod 的 phase 通常仍是 `Running`（只要 restartPolicy 允许重启，Pod 就没「结束」）。STATUS 列是 kubectl 按「最值得关注的原因」拼出来的，比如 `Init:1/3`、`Init:CrashLoopBackOff`、`Terminating`（其实是 `metadata.deletionTimestamp` 被设置了，根本不是 phase）。
  2. **退避**：kubelet 对反复退出的容器按 10s、20s、40s… 指数退避，上限 5 分钟；容器稳定运行一段时间（约 10 分钟）后计时器重置。这是为了防止崩溃容器把节点和镜像仓库打爆。
  3. **按字段定位**：
     ```bash
     kubectl get pod p -o jsonpath='{.status.phase}{"\n"}'
     kubectl get pod p -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
     kubectl get pod p -o jsonpath='{range .status.containerStatuses[*]}{.name} restarts={.restartCount} last={.lastState.terminated.reason}/{.lastState.terminated.exitCode}{"\n"}{end}'
     kubectl logs p -c app --previous      # 上一次崩溃的日志
     ```
     - `PodScheduled=False` → 调度层（资源、亲和、污点）；
     - `PodReadyToStartContainers=False` / 卡在 `ContainerCreating` → sandbox、CNI、卷挂载、pause 镜像；
     - `Initialized=False` → init 容器；
     - `ContainersReady=False` 且 `restartCount` 递增 → 应用本身或 liveness；不递增 → readiness。
  4. **exitCode 速查**：`137` = 被 SIGKILL（OOMKilled 或 liveness 失败后超出宽限期）、`143` = SIGTERM 正常终止、`1/2` = 应用自身报错、`126/127` = 命令不可执行/找不到（镜像 entrypoint 写错）。
  5. **restartPolicy 与 phase**：`Always`（Deployment 只能用它）永远不会进入 Succeeded；Job 只能用 `OnFailure`/`Never`，此时才会出现终态 phase。
- **易错点 / 面试官关注**：
  - 把 `CrashLoopBackOff`、`Terminating`、`ImagePullBackOff` 当成 phase。
  - 看 `kubectl logs` 而不加 `--previous`，看到的是刚重启、还没来得及报错的新容器。
  - `Unknown` 的 Pod 不一定死了——只是控制面联系不上节点。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q5（Pending/CrashLoop/OOM 排查）；本章探针设计题；「排障方法论」章

### Q10. init 容器、pause 容器和原生 sidecar 容器在 Pod 启停顺序里分别处在什么位置？为什么要有原生 sidecar？
- **难度**：🟡 中级
- **关键词**：initContainers, pause, native sidecar, restartPolicy: Always, 启停顺序
- **概念速记**：
  - **init 容器**：在应用容器之前**按定义顺序逐个**运行到成功退出；任一失败则按 Pod 的 `restartPolicy` 重试该 init 容器（`Never` 时 Pod 直接 Failed）；不支持 readiness/liveness 探针。
  - **pause 容器**：每个 Pod 的 sandbox，最先启动、持有共享 namespace，使业务容器重启时 Pod IP 不变。
  - **原生 sidecar**：写在 `initContainers` 里、设置 `restartPolicy: Always` 的容器；它在后续 init/应用容器之前启动、**不需要退出就放行下一个**，在整个 Pod 生命周期内持续运行，并在所有应用容器退出后才被终止。v1.29 起默认开启（beta），v1.33 GA。
- **问题**：用 Istio/日志采集器做 sidecar 时，「普通容器写法」的 sidecar 会带来哪些问题？原生 sidecar 如何解决？给出写法。
- **参考答案**：
  1. **完整顺序**：调度 → kubelet 创建 sandbox（pause + CNI 分配 IP）→ 依次运行 init 容器（每个必须退出码 0）→ 原生 sidecar 按位置启动（若配了 `startupProbe`，要等它通过才继续）→ 应用容器并行启动 → 运行 → 删除时先停应用容器、**再逆序**停 sidecar → 最后销毁 sandbox。
  2. **旧写法（sidecar 当普通容器）的三个老问题**：
     - **启动竞态**：应用比代理先起，启动时连不上网（Istio 曾用 `holdApplicationUntilProxyStarts` 之类的 hack 绕开）。
     - **Job 永不结束**：主容器跑完退出，sidecar 还在跑，Pod 无法进入 Succeeded，Job 卡住。
     - **停止竞态**：删除时 sidecar 和应用同时收到 SIGTERM，代理先退出导致应用优雅退出期间的请求失败；日志 agent 先退则丢最后一批日志。
  3. **原生 sidecar 写法**：
     ```yaml
     spec:
       initContainers:
       - name: log-shipper
         image: fluent-bit:3
         restartPolicy: Always        # 关键：变成 sidecar
         startupProbe:
           httpGet: {path: /api/v1/health, port: 2020}
       - name: migrate              # 普通 init，在 sidecar 之后运行，可以用 sidecar 的能力
         image: myapp:1.2
         command: ["./migrate"]
       containers:
       - name: app
         image: myapp:1.2
     ```
     sidecar 可配 probe 与 lifecycle；其 readiness 会计入 Pod Ready；资源计算时 sidecar 的 requests 与应用容器**相加**（因为它们同时运行），而普通 init 容器取最大值。
  4. **init 容器适用场景**：等待依赖（但别无限等待，带超时）、DB schema 迁移、下载配置/模型、`chown` 卷权限；它们和应用镜像解耦，可以带应用镜像里不该有的工具（git、curl）。
  5. **pause 相关坑**：离线环境 pause 镜像拉不到会让所有 Pod 卡在 `ContainerCreating`（`failed to create pod sandbox`），containerd 里由 `sandbox_image`（containerd 2.x 为 `sandbox`）配置项指定。
- **易错点 / 面试官关注**：
  - 以为 init 容器失败会「重启整个 Pod」——实际重试的是该 init 容器本身；Pod 只有在 `restartPolicy: Never` 时才会因此 Failed。
  - init 容器做非幂等操作（如重复插入数据）——init 容器可能因节点重启、sandbox 重建而**再次执行**。
  - 认为原生 sidecar 是新的 `sidecarContainers` 字段——实际是 `initContainers` + `restartPolicy: Always`。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q47（pause 容器）、Q12（Service Mesh）；本章 Job 题；service-mesh 模块

### Q11. 给一个启动慢（JVM 冷启动 90s）、依赖数据库的服务设计 startup / liveness / readiness 探针，参数怎么算？
- **难度**：🔴 高级
- **关键词**：startupProbe, livenessProbe, readinessProbe, failureThreshold, 优雅停机
- **概念速记**：
  - **探针机制**：`exec`（退出码 0 为成功）、`httpGet`（200–399 成功）、`tcpSocket`（端口可连）、`grpc`（标准 gRPC Health Checking 协议，v1.27 GA）。
  - **时间预算**：某探针「判死」所需时间 ≈ `initialDelaySeconds + periodSeconds × failureThreshold`（每次探测最长再加 `timeoutSeconds`）。
  - **readinessGates**：让外部控制器（如云 LB 控制器）写入自定义 condition，Pod 只有在它也为 True 时才算 Ready。
- **问题**：给出三个探针的配置与理由；并说明 liveness 检查数据库连接会出什么事故，以及滚动发布/缩容时如何做到零 5xx。
- **参考答案**：
  1. **startupProbe 兜住冷启动**：`periodSeconds: 10, failureThreshold: 18` → 最多容忍 180s（冷启动 P99 的 2 倍），期间 liveness/readiness 都不执行。这样就不必给 liveness 设巨大的 `initialDelaySeconds`——后者会让运行期的真故障也晚很久才被发现。
  2. **liveness 只检查「进程自身是否卡死」**：如 `/livez` 只验证事件循环/线程池能响应，`periodSeconds: 10, failureThreshold: 3, timeoutSeconds: 2`。**不要检查数据库**：DB 一抖，所有副本的 liveness 同时失败 → 全部被重启 → 冷启动 90s × 全部副本 = 自造全站故障（级联重启）。
  3. **readiness 反映「此刻能否接流量」**：`/readyz` 可以包含关键依赖与本地预热状态，`periodSeconds: 5, failureThreshold: 2`。依赖故障时大家一起变 NotReady，Service 没有可用后端 → 返回快速失败，比把请求打进一个必然超时的实例更好；但如果依赖只是部分功能需要，应降级而非整体 NotReady。
  4. **零 5xx 的停止路径**：Pod 删除时「从 EndpointSlice 摘除」与「向容器发 SIGTERM」是**并行**的，kube-proxy/Ingress 生效有延迟。做法：
     ```yaml
     lifecycle:
       preStop:
         sleep: {seconds: 10}     # 较新版本原生 sleep 动作；旧版本用 exec: ["sh","-c","sleep 10"]
     terminationGracePeriodSeconds: 45   # 必须 > preStop + 应用排空时间
     ```
     应用收到 SIGTERM 后停止接新连接、处理完存量再退出。
  5. **其他边界**：
     - exec 探针每次 fork 进程，高频 + 大量 Pod 时会明显吃 CPU，优先用 httpGet/grpc。
     - `timeoutSeconds` 对 exec 探针自 v1.20 起真正生效，老配置里的「超时 1s」可能突然开始误杀。
     - 探针级 `terminationGracePeriodSeconds` 可以让 liveness 失败后的重启比正常删除更快。
     - 探针请求不带业务鉴权，要么免鉴权路径，要么用 tcp/grpc；同时不要把 `/readyz` 暴露到公网。
- **易错点 / 面试官关注**：
  - liveness 和 readiness 指向同一个包含依赖检查的端点（最常见的级联重启根因）。
  - 用超长 `initialDelaySeconds` 代替 startupProbe。
  - 以为 readiness 失败会重启容器，或以为 liveness 失败会摘流量。
  - 不知道摘流量与 SIGTERM 是并行发生的，所以「应用处理了 SIGTERM」不等于零中断。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q4（探针基础）；本章滚动更新题；linux 模块（信号与优雅停机）；sre-reliability 模块（级联故障）

### Q12. Job 失败重试和 CronJob 漏跑分别由哪些字段控制？`backoffLimit`、`concurrencyPolicy`、`startingDeadlineSeconds` 如何配合？
- **难度**：🔴 高级
- **关键词**：backoffLimit, podFailurePolicy, activeDeadlineSeconds, concurrencyPolicy, startingDeadlineSeconds
- **概念速记**：
  - **Job**：保证指定数量（`completions`）的 Pod 成功退出；`parallelism` 控制并发；`restartPolicy` 只能是 `OnFailure` 或 `Never`。
  - **backoffLimit**（默认 6）：Job 级失败重试上限，失败的 Pod 按 10s、20s、40s… 指数退避重建，上限 6 分钟。
  - **activeDeadlineSeconds**：Job 总运行时长上限，**优先级高于 backoffLimit**，到点就把所有运行中的 Pod 终止并标记 Failed（reason `DeadlineExceeded`）。
  - **CronJob**：按 `schedule` 周期创建 Job；`concurrencyPolicy` 决定上一次还没跑完时怎么办：`Allow`（默认，并发）/`Forbid`（跳过本次）/`Replace`（杀掉旧的换新的）。
- **问题**：一个每 5 分钟运行的对账 CronJob，偶尔一次要跑 12 分钟；某次控制面维护停了 3 小时，恢复后发现它没再运行，日志里有 `too many missed start times`。解释原因，并给出一套生产配置。
- **参考答案**：
  1. **漏跑原因**：CronJob 控制器恢复后会统计「上次调度以来错过的调度点」，若超过 **100** 个就不再补跑并记录该错误。没设 `startingDeadlineSeconds` 时是从上次调度时间开始数（本例 3 小时 / 5 分钟 = 36 次，单独不会触发；但若 CronJob 长时间被 `suspend` 或控制面停机更久就会）。设置 `startingDeadlineSeconds: 200` 后只统计最近 200 秒内错过的点，既避免 100 次上限，也明确表达「错过太久就别补了」。
  2. **生产配置**：
     ```yaml
     apiVersion: batch/v1
     kind: CronJob
     spec:
       schedule: "*/5 * * * *"
       timeZone: "Asia/Shanghai"          # v1.27 GA；不要在 schedule 里写 CRON_TZ=
       concurrencyPolicy: Forbid           # 对账不能并发
       startingDeadlineSeconds: 200
       successfulJobsHistoryLimit: 3
       failedJobsHistoryLimit: 3
       jobTemplate:
         spec:
           backoffLimit: 2
           activeDeadlineSeconds: 1500     # 防止卡死的 Job 永远占着 Forbid 的坑
           ttlSecondsAfterFinished: 3600
           podFailurePolicy:               # v1.31 GA
             rules:
             - action: FailJob             # 业务明确失败（如数据校验不通过）不重试
               onExitCodes: {containerName: recon, operator: In, values: [42]}
             - action: Ignore              # 节点驱逐/抢占不计入 backoffLimit
               onPodConditions: [{type: DisruptionTarget}]
           template:
             spec:
               restartPolicy: Never
     ```
  3. **`OnFailure` vs `Never`**：`OnFailure` 在同一 Pod 内原地重启容器，日志会被覆盖、失败计数不直观；`Never` 每次失败建新 Pod，便于保留现场（配合 history limit 清理）。用 `podFailurePolicy` 时必须是 `Never`。
  4. **大规模并行任务**：`completionMode: Indexed` 给每个 Pod 一个 `JOB_COMPLETION_INDEX`，适合分片处理；`backoffLimitPerIndex`（v1.33 GA）让某个分片的失败不拖累整个 Job；`successPolicy` 可声明「哪些索引成功即算成功」（如 leader-worker 训练任务）。
  5. **语义边界**：CronJob 只保证「大约」每个调度点创建一次 Job，极端情况下可能创建两次或一次都没有 → **任务必须幂等**。`Forbid` 只约束同一个 CronJob 创建的 Job。删除 CronJob 时，它创建的 Job/Pod 通过 `ownerReferences` **默认级联删除**；只有 `kubectl delete cronjob x --cascade=orphan` 才会保留（部分旧资料说「删除 CronJob 不会删除 Job」已不准确）。
- **易错点 / 面试官关注**：
  - 以为 `backoffLimit` 是「容器重启次数」——它统计的是 Job 层面的失败（`OnFailure` 时容器重启也计入）。
  - `Forbid` + 无 `activeDeadlineSeconds`：一次卡死的 Job 让后续所有调度被跳过，且无人察觉。
  - 时区：未设 `timeZone` 时按 kube-controller-manager 所在时区解释 schedule。
  - 不设 `ttlSecondsAfterFinished`/history limit，完成的 Job 和 Pod 长期堆积，拖慢 etcd 与 apiserver。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q29（工作负载对比）；本章原生 sidecar 题（sidecar 让 Job 无法结束）；「集群架构与控制面」章 etcd 运维题（对象堆积）；gpu-ai 模块（分布式训练 Job）

### Q13. ConfigMap 被更新后，从 etcd 到容器里的文件经历了什么？如何把「改配置」做成可审计、可回滚的发布？
- **难度**：🟡 中级
- **关键词**：AtomicWriter, ..data 符号链接, configMapAndSecretChangeDetectionStrategy, immutable, rollout restart
- **概念速记**：
  - **原子更新（AtomicWriter）**：kubelet 把卷内容写进一个带时间戳的新目录 `..2026_10_07_...`，再把 `..data` 符号链接**原子地**切过去；你看到的 `app.conf` 本身是指向 `..data/app.conf` 的符号链接，所以应用永远不会读到「写了一半」的文件。
  - **变更检测策略**：kubelet 配置 `configMapAndSecretChangeDetectionStrategy`，默认 `Watch`（对被引用的对象逐个 watch），另有 `Cache`（TTL 缓存）与 `Get`（每次同步直接读 API）。
  - **immutable: true**：声明 ConfigMap/Secret 不可变后，kubelet 不再 watch 它，大集群可明显降低 apiserver 负载。
- **问题**：开发反馈「改了 ConfigMap，有的 Pod 生效了有的没生效，还有的永远不生效」。解释可能的原因，并设计一个配置发布流程。
- **参考答案**：
  1. **传播链路**：`kubectl apply` 写 etcd → kubelet 通过 watch/缓存感知 → 在下一次 Pod 同步周期内（`syncFrequency` 默认 1 分钟 + 缓存传播延迟）重写卷 → 符号链接切换。不同节点同步时刻不同，所以「有的先生效有的后生效」是正常现象，量级为分钟。
  2. **永远不生效的三种情况**：
     - 用 `env`/`envFrom` 注入：启动时固化，只能重建 Pod。
     - 用 `subPath` 挂单个文件：是对具体 inode 的 bind mount，不跟随 `..data` 切换。
     - 文件变了但进程不重读：应用没有 watch 机制。注意用 inotify 监听时要监听**目录**或处理 `IN_DELETE_SELF`/符号链接替换，直接监听文件本身常常收不到事件。
  3. **推荐发布流程（不可变配置 + 滚动更新）**：
     - Kustomize `configMapGenerator` 或 Helm 生成带内容哈希后缀的 ConfigMap 名（如 `app-config-7f9c2b`），并设 `immutable: true`；
     - Deployment 引用新名字 → 自动触发滚动更新，享受 readiness 门控与 `kubectl rollout undo` 回滚；
     - Helm 的常见写法是给 Pod 模板加注解 `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`；
     - 临时手段：`kubectl rollout restart deployment/app`（本质是改了 Pod 模板里的 `kubectl.kubernetes.io/restartedAt` 注解）。
  4. **何时仍用热更新**：确实需要不重启生效的场景（如日志级别、特性开关）——挂目录 + 应用 watch，并接受最终一致与可能的节点间短暂不一致；需要强一致的开关应放到专门的配置中心。
  5. **排查命令**：
     ```bash
     kubectl exec p -- ls -la /etc/app/          # 看 ..data 指向的时间戳目录
     kubectl exec p -- cat /etc/app/app.conf
     kubectl get cm app-config -o jsonpath='{.metadata.resourceVersion}'
     ```
- **易错点 / 面试官关注**：
  - 以为热更新是实时的，或以为所有 Pod 会同时切换。
  - 混淆「文件更新了」和「应用已加载新配置」。
  - 给可变 ConfigMap 加 `immutable: true` 后再想修改——只能删除重建，且已挂载它的 Pod 需重建。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q48（热更新延迟与 Secret 风险）、Q28（ConfigMap/Secret 管理）、Q31（Helm 与 Kustomize）；cicd-iac 模块（GitOps 配置发布）

**排障套路**（Pod 卡在 `Init:*` / `CrashLoopBackOff` / `ContainerCreating`）：
1. `kubectl get pod p -o wide` 看 STATUS、RESTARTS、所在节点；`kubectl describe pod p` 从下往上读 Events（`FailedScheduling` / `FailedCreatePodSandBox` / `FailedMount` / `BackOff` / `Unhealthy`）。
2. 卡在 `Init:N/M`：`kubectl logs p -c <init-name>`（`--previous` 看上一次）；常见是等待的 Service DNS 不存在、依赖未就绪、迁移脚本失败。
3. `CrashLoopBackOff`：`kubectl logs p -c app --previous`；用上文 jsonpath 取 `lastState.terminated.exitCode/reason`，137 + `OOMKilled` 查 limits，137 无 OOM 多半是 liveness 杀的（Events 中有 `Unhealthy`/`Killing`）。
4. 入口命令可疑时：`kubectl debug p -it --copy-to=p-debug --container=app -- sh`（复制一个 Pod 并替换命令），或 `kubectl debug p -it --image=busybox --target=app`（临时容器共享进程命名空间）。
5. 卡在 `ContainerCreating`：上节点 `crictl pods --name p`、`crictl inspectp <pod-id>`，`journalctl -u kubelet | grep -i p`；检查 CNI（`/etc/cni/net.d/`）、pause/sandbox 镜像、卷挂载（PVC 是否 Bound、Secret/ConfigMap 是否存在→`CreateContainerConfigError`）。
6. 探针误杀：`kubectl get events --field-selector involvedObject.name=p`，对照探针时间预算调整 startupProbe，确认 liveness 不依赖下游。
7. 定位修复后用 `kubectl rollout status deploy/x` 验证，并补充告警（重启次数 `kube_pod_container_status_restarts_total` 增速）。

---

---

## 3. 调度：亲和性、污点、拓扑

**概念地图**：调度 = **过滤（能不能放）+ 打分（放哪最好）**。约束手段：`nodeSelector`、节点/Pod 亲和与反亲和（affinity/anti-affinity）、污点与容忍（taint/toleration）、拓扑分布约束（topologySpreadConstraints）。

- **流水线**：Pod 进入调度队列（`PrioritySort` 按优先级出队）→ 调度周期（PreFilter → Filter → PostFilter[抢占] → Score → Reserve → Permit）→ 绑定周期（PreBind → Bind → PostBind）。每一步都是 Scheduler Framework 的插件。
- **输入**：调度器只看 **requests**（不看实际用量、不看 limits）和节点 `allocatable`；QoS、驱逐由 kubelet 在节点侧执行，与调度是两套循环。
- **定制手段**由轻到重：调参（`KubeSchedulerConfiguration` 的 profile / pluginConfig）→ 多 profile → scheduler extender（HTTP 回调）→ out-of-tree 插件编译进自定义调度器 → 完全独立的第二调度器（Volcano、KAI 等）。
- **调度是一次性决策**：Pod 绑定后，集群再变化调度器也不会回头修正，所以有 **descheduler** 做「事后再平衡」，有 **优先级与抢占** 处理资源争用。
- **版本提示**：2017 年的老资料把亲和/污点/多调度器写成 beta，拓扑键用 `failure-domain.beta.kubernetes.io/zone`；该标签早已废弃，现在用 `topology.kubernetes.io/zone` / `topology.kubernetes.io/region`。与本域相关的快问快答见 kubernetes-questions.md Q9、Q18–Q20、Q42。

### Q14. nodeAffinity、podAffinity/anti-affinity、taint/toleration、topologySpread 分别解决什么？会不会冲突？
- **难度**：🔴 高级
- **关键词**：nodeAffinity, podAntiAffinity, taint, toleration, topologySpreadConstraints
- **概念速记**：
  - **nodeAffinity**：Pod 倾向/必须落在带某标签的节点（硬 `required` / 软 `preferred`）。
  - **podAffinity / anti-affinity**：按「已有 Pod 的位置」聚拢或打散（如同应用副本互斥到不同节点/机架）。
  - **taint/toleration**：节点「排斥」不容忍它的 Pod（污点在节点，容忍在 Pod）；`NoSchedule/PreferNoSchedule/NoExecute`。
  - **topologySpreadConstraints**：按拓扑域（zone/node）均匀分布，控制 `maxSkew`。
- **问题**：要让一个 3 副本服务「跨可用区打散、且不与某批 Pod 同节点、且只落在 GPU 节点」，怎么组合？
- **参考答案**：
  1. 只落 GPU 节点：`nodeAffinity.required` 匹配 `accelerator=nvidia` 标签（或用 GPU 节点的污点 + 对应 toleration）。
  2. 跨 AZ 打散：`topologySpreadConstraints` 以 `topology.kubernetes.io/zone` 为 key、`maxSkew=1`、`whenUnsatisfiable: DoNotSchedule`。
  3. 与某批 Pod 互斥：`podAntiAffinity.required` 以 `topologyKey: kubernetes.io/hostname` + 匹配那批 Pod 的 label。
  4. 冲突可能：约束太硬（全 required）会导致无节点可选→Pending；生产常「关键约束 required + 优化项 preferred」。
- **易错点 / 面试官关注**：
  - 把污点/容忍当亲和性用（容忍只是「允许」调度到污点节点，不代表「倾向」）。
  - `podAntiAffinity` 用 `required` + 副本数 > 节点数 → 永远 Pending。
  - 忘了 `topologySpread` 的 `whenUnsatisfiable: ScheduleAnyway`（软）与 `DoNotSchedule`（硬）差异。
- **延伸**：Q24（GPU 调度）、[kubernetes-blog-2017-03-advanced-scheduling](#附录-a资料来源)
### Q15. 想改变调度行为，scheduler profile、scheduler extender、out-of-tree 插件、第二个调度器该怎么选？
- **难度**：🔴 高级
- **关键词**：KubeSchedulerConfiguration, profiles, schedulerName, extender, scheduler-plugins, 多调度器竞争
- **概念速记**：
  - **Scheduler profile**：同一个 kube-scheduler 进程里定义多套插件组合，每套有自己的 `schedulerName`；Pod 用 `spec.schedulerName` 选择。共享一份缓存，不会互相抢节点。
  - **Scheduler extender**：调度器在 Filter / Prioritize / Preempt / Bind 阶段通过 **HTTP/JSON** 回调外部服务。不用重编译，但每个 Pod 多一次网络往返。
  - **Out-of-tree 插件**：按 Framework 接口写 Go 插件，与上游代码一起**编译成自定义调度器二进制**（如 `kubernetes-sigs/scheduler-plugins`），不是运行时动态加载。
  - **第二调度器**：独立进程（Volcano、KAI Scheduler 等），只处理 `schedulerName` 指向它的 Pod。
- **问题**：平台组要实现两件事：在线服务按 spread 打分、离线批处理按 bin-packing 打分；另外要接入一个按 GPU 显存精细调度的第三方组件。你会怎么落地？各方案的代价是什么？
- **参考答案**：
  1. **两种打分策略 → 一个调度器、两个 profile**，不要起两个调度器：
     ```yaml
     apiVersion: kubescheduler.config.k8s.io/v1
     kind: KubeSchedulerConfiguration
     profiles:
     - schedulerName: default-scheduler          # 在线：默认 LeastAllocated（打散）
     - schedulerName: binpack-scheduler          # 离线：MostAllocated（装箱）
       pluginConfig:
       - name: NodeResourcesFit
         args:
           scoringStrategy:
             type: MostAllocated
             resources: [{name: cpu, weight: 1}, {name: memory, weight: 1}]
     ```
     离线 Job 写 `schedulerName: binpack-scheduler`。所有 profile 必须用同一个 `queueSort` 插件（共享一个队列）。`RequestedToCapacityRatio` 可以给更细的分段打分曲线。
  2. **第三方精细调度 → 看它提供什么形态**：
     | 方式 | 优点 | 代价 |
     |---|---|---|
     | extender（HAMi 的 hami-scheduler 就是 extender + webhook） | 不改调度器二进制，语言无关 | 每次调度多一跳 HTTP；只能挂 Filter/Prioritize/Preempt/Bind，拿不到 `CycleState` 和 Reserve/Permit；extender 挂了，`ignorable: false` 时相关 Pod 全部调度失败 |
     | out-of-tree 插件 | 进程内调用，所有扩展点可用，性能最好 | 要维护一个自定义调度器镜像，每次 K8s 升级都要跟着重编译、回归 |
     | 第二调度器 | 能力最全（gang、队列、公平分享） | 两个调度器各有一份缓存，**会同时把 Pod 放到同一节点的最后一点资源上**，由 kubelet admission 拒掉一方（`OutOfcpu` / `UnexpectedAdmissionError`）；需要靠节点池隔离或只让一个调度器管 GPU 节点 |
  3. **选择顺序**：先调参 / profile；不够再用现成的 out-of-tree 插件（coscheduling、NodeResourceTopologyMatch、Trimaran 负载感知等）；第三方产品给什么形态就用什么形态；自研 extender 只适合低 QPS 场景。
  4. **验证**：`kubectl get pod -o jsonpath='{.spec.schedulerName}'` 确认 Pod 进了对的 profile；`schedulerName` 写错的 Pod 会**永远 Pending 且没有任何 FailedScheduling 事件**（没有调度器认领它）。
- **易错点 / 面试官关注**：
  - 说 extender「已废弃」。它仍在 `KubeSchedulerConfiguration.extenders` 里受支持，只是官方推荐优先用 Framework 插件；HAMi 这类项目在生产上仍大量用 extender。
  - 把 out-of-tree 插件理解成可以热插拔加载的动态库。
  - 为了换个打分策略起第二个调度器，引入节点资源竞争。
  - extender 设置 `nodeCacheCapable: false` 时每次请求都带完整 Node 对象，大集群下请求体巨大。
- **延伸**：kubernetes-questions.md Q42（扩展点细节与 GPU 插件）、Q?（优先级与抢占）、GPU 域 Q?（拓扑感知调度）、[Scheduler Framework / scheduler-extension](#附录-a资料来源)

### Q16. 优先级与抢占是怎么工作的？怎样防止「人人都设最高优先级」和抢占引发的事故？
- **难度**：🔴 高级
- **关键词**：PriorityClass, preemptionPolicy, nominatedNodeName, PDB, DefaultPreemption, ResourceQuota scopeSelector
- **概念速记**：
  - **PriorityClass**：集群级对象，`value` 越大越重要；`globalDefault: true` 的那个作为未指定 Pod 的默认值。内置 `system-cluster-critical`、`system-node-critical` 留给系统组件。
  - **抢占（preemption）**：高优先级 Pod 找不到节点时，`DefaultPreemption`（PostFilter 插件）寻找「驱逐若干低优先级 Pod 后能放下」的节点，驱逐受害者并在 Pod 上写 `status.nominatedNodeName`。
  - **preemptionPolicy: Never**：Pod 在队列里排在低优先级 Pod 前面，但**不会驱逐别人**——适合「重要但可以等」的批任务。
- **问题**：一次大促前，在线服务扩容时把同节点的数据处理 Job 大面积驱逐，Job 重跑浪费了几小时 GPU。复盘一下机制，并给出治理方案。
- **参考答案**：
  1. **机制**：在线 Pod 优先级高 → Filter 全部失败 → PostFilter 进入抢占 → 为每个候选节点模拟「移除哪些低优先级 Pod 就能放下」，优先选择违反 PDB 最少、受害者优先级最低、受害者数量最少的节点 → 受害者走优雅终止（`terminationGracePeriodSeconds`），期间高优 Pod 处于 `nominatedNodeName` 状态，**并不保证最终一定落在这个节点**。
  2. **PDB 只是尽力而为**：抢占会尽量选不违反 PDB 的方案，找不到时**仍会违反 PDB 驱逐**。指望 PDB 挡抢占是误解。
  3. **治理**：
     - 分层 PriorityClass：系统组件 > 在线核心 > 在线普通 > 批处理（批处理设 `preemptionPolicy: Never` 或低 value）。
     - 用 `ResourceQuota` 的 `scopeSelector`（`PriorityClass` 作用域）限制每个命名空间能用多少高优先级配额，防止所有团队都写最高值：
       ```yaml
       spec:
         hard: {pods: "50"}
         scopeSelector:
           matchExpressions:
           - {operator: In, scopeName: PriorityClass, values: ["online-critical"]}
       ```
     - 长时间训练类任务要么放独立节点池（污点隔离），要么做 checkpoint，让被抢占的代价可控。
     - AI 批处理的配额与排队交给 Kueue / Volcano 的队列，而不是靠 Pod 优先级硬抢。
  4. **已知限制**：被抢占节点上的低优先级 Pod 若与高优 Pod 有 inter-pod affinity 关系，抢占可能无效；DRA 管理的设备**目前不支持抢占**（官方文档 Limitations 明确写出），高优 Pod 只能等设备释放。
  5. **观测**：`kubectl get events --field-selector reason=Preempted -A`；`kubectl get pod <p> -o jsonpath='{.status.nominatedNodeName}'`；scheduler 指标 `scheduler_preemption_attempts_total`、`scheduler_preemption_victims`。
- **易错点 / 面试官关注**：
  - 认为优先级只影响调度顺序、不会杀 Pod。
  - 认为 PDB 能阻止抢占。
  - 把 `system-node-critical` 给业务 Pod 用。
  - 混淆「调度抢占」和「kubelet 节点压力驱逐」：后者也参考优先级，但触发者是节点资源压力，不是调度器。
- **延伸**：Q?（requests/limits/QoS）、kubernetes-questions.md Q20（驱逐）、Q?（GPU 共享与 DRA 现状）

### Q17. 节点实际用量只有 40%，新 Pod 却报 Insufficient cpu；另一台节点上没超 limit 的 Pod 却被驱逐了。requests / limits / QoS 到底怎样影响调度和驱逐？
- **难度**：🟡 中级
- **关键词**：requests, limits, allocatable, QoS, eviction ranking, oom_score_adj, CFS throttling
- **概念速记**：
  - **allocatable** = capacity − `kube-reserved` − `system-reserved` − 硬驱逐阈值；调度器用「已分配 requests 之和 + 新 Pod requests ≤ allocatable」判断，**完全不看实际用量**。
  - **QoS**：Guaranteed（每个容器 cpu/memory 的 requests==limits）、Burstable（至少一个设了 requests 或 limits）、BestEffort（都没设）。
  - **CPU 是可压缩资源**：超 limit 被 CFS quota 限流（throttling），不会被杀；**内存不可压缩**：超 limit 被 cgroup OOM kill。
- **问题**：解释上面两个现象，并给出资源配置建议。
- **参考答案**：
  1. **现象一（低用量却调度不上）**：各 Pod 的 requests 写得比真实需求大很多，`kubectl describe node` 的 `Allocated resources` 中 requests 已接近 100%。调度器按 requests 记账，所以 Pending。解决：根据 VPA 推荐或历史 P95 下调 requests；用 `LimitRange` 给默认值，避免开发者「随手写 2 核」。
  2. **现象二（没超 limit 也被驱逐）**：节点 `memory.available` 低于驱逐阈值时，kubelet 按以下顺序挑受害者：**① 用量是否超过 requests → ② Pod 优先级 → ③ 用量超出 requests 的幅度**。一个 Burstable Pod 用量远超自己的 requests（即使没到 limit）就会被优先驱逐。
  3. **内核 OOM 与 kubelet 驱逐是两层**：kubelet 来不及驱逐时由内核 OOM killer 按 `oom_score_adj` 杀进程——Guaranteed 为 -997，BestEffort 为 1000，Burstable 介于两者之间、按内存 requests 占节点容量比例计算。
  4. **配置建议**：
     - 内存：`requests == limits`（或接近），避免节点内存超卖带来的驱逐与 OOM。
     - CPU：requests 按真实用量设；延迟敏感服务很多团队**不设 CPU limit** 以避免 CFS 限流引发的尾延迟（但要靠 requests 保证份额，并做好命名空间配额）。
     - 关键组件用 Guaranteed + 整数 CPU，配合 CPU Manager `static` 拿独占核。
     - 新版本：Pod 级 resources（`spec.resources`，1.34 beta）允许整个 Pod 共享一份预算；原地调整资源（`InPlacePodVerticalScaling`，1.35 GA）可通过 `kubectl patch pod <p> --subresource resize ...` 改 requests/limits 而不重建 Pod。
  5. 观测限流：`container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`；看驱逐：`kubectl get events -A --field-selector reason=Evicted`。
- **易错点 / 面试官关注**：
  - 以为调度看实际负载（默认不看；负载感知要用 Trimaran 等插件）。
  - 以为「没超 limit 就安全」。
  - 以为 CPU 超 limit 会被杀。
  - 不设 `kube-reserved`/`system-reserved`，kubelet 和 containerd 自己被饿死，节点 NotReady。
- **延伸**：kubernetes-questions.md Q18（QoS 三等级）、Q19（超卖）、Q20（驱逐信号）、自动伸缩域 Q?（VPA）

### Q18. 调度是一次性决策，集群跑久了失衡怎么办？descheduler 怎么用，和 Cluster Autoscaler 怎么配合？
- **难度**：🟡 中级
- **关键词**：descheduler, LowNodeUtilization, HighNodeUtilization, RemovePodsViolatingTopologySpreadConstraint, eviction API, PDB
- **概念速记**：
  - **descheduler**（kubernetes-sigs 项目）：按策略找出「现在看来放错了位置」的 Pod，通过 **Eviction API** 驱逐，让工作负载控制器重建、默认调度器重新放置。它自己**不选节点**。
  - 常用插件：`RemoveDuplicates`（同一控制器的副本挤在一个节点）、`LowNodeUtilization`（从高水位节点驱逐到低水位节点）、`HighNodeUtilization`（把低利用率节点腾空，配合缩容）、`RemovePodsViolatingNodeAffinity` / `...NodeTaints` / `...InterPodAntiAffinity` / `...TopologySpreadConstraint`、`RemovePodsHavingTooManyRestarts`、`PodLifeTime`。
- **问题**：一次 AZ 故障恢复后，所有副本挤在两个 AZ，新加的节点空着。怎么让集群自己恢复均衡？有什么风险？
- **参考答案**：
  1. 原因：`topologySpreadConstraints` / 反亲和只在**调度时**生效；节点恢复后已运行的 Pod 不会自动迁回。
  2. 部署 descheduler（Helm chart，以 CronJob 或 Deployment 周期运行），策略用 `v1alpha2` profile 格式，启用 `RemovePodsViolatingTopologySpreadConstraint` + `LowNodeUtilization`（阈值例如 cpu/memory/pods 低于 20% 为低水位、高于 50% 为高水位）。
  3. **安全阀**：descheduler 走 Eviction API，**遵守 PDB**；默认不驱逐 DaemonSet、static/mirror Pod、没有控制器的裸 Pod、`system-*-critical` Pod、使用 `emptyDir` 本地存储的 Pod（可配置）；用 `evictionLimits` / `maxNoOfPodsToEvictPerNode` 控制每轮驱逐数量。先用 `--dry-run` 看它会驱逐谁。
  4. **与 Cluster Autoscaler 配合**：CA 缩容只发生在节点利用率低于阈值且 Pod 可迁走时。组合 `HighNodeUtilization`（descheduler）+ `MostAllocated` 打分（调度器）可以把 Pod 集中，腾出空节点给 CA / Karpenter 回收；**不要**同时用 `LowNodeUtilization`，两者目标相反会来回搬。Karpenter 自带 consolidation，一般不再需要 descheduler 做装箱。
  5. 风险：驱逐 = 重启，对冷启动慢的服务（JVM、大模型推理）代价高；要给这类服务配 PDB 或排除命名空间。
- **易错点 / 面试官关注**：
  - 以为调度器会周期性重新调度已运行 Pod。
  - 没有 PDB 就开 descheduler，一轮把同一服务的副本全驱逐。
  - `LowNodeUtilization` 依据的是 requests 而不是实际用量（新版本可选 metrics 实际用量），和用户感知的「负载」可能不同。
- **延伸**：Q?（拓扑约束）、自动伸缩域 Q?（Cluster Autoscaler vs Karpenter）、kubernetes-questions.md Q38（大规模集群）

**排障套路**（Pod 一直 Pending）：
1. `kubectl describe pod <p>`，看 Events 中的 `FailedScheduling`，例如 `0/12 nodes are available: 3 Insufficient cpu, 4 node(s) had untolerated taint {dedicated: gpu}, 5 node(s) didn't match pod topology spread constraints. preemption: 0/12 nodes are available: ...`——按原因逐项归类。
2. 没有任何 FailedScheduling 事件：检查 `kubectl get pod <p> -o jsonpath='{.spec.schedulerName}'` 是否对应一个存在的调度器 / profile；检查调度器本身 `kubectl -n kube-system get pod -l component=kube-scheduler`。
3. 资源不足：`kubectl describe node <n> | sed -n '/Allocated resources/,/Events/p'` 看 requests 合计；`kubectl get pod -A -o wide --field-selector spec.nodeName=<n>` 找大户。
4. 污点 / 亲和：`kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints`；`kubectl get nodes -L topology.kubernetes.io/zone,<your-label>` 核对标签。
5. 拓扑约束 / 反亲和：确认 `labelSelector` 选中了预期 Pod，副本数 ≤ 可用拓扑域数 × 允许数量。
6. PVC 相关：`WaitForFirstConsumer` 的卷 + 节点亲和不匹配会报 `volume node affinity conflict`，查 PV 的 `nodeAffinity` 与 StorageClass 的 `allowedTopologies`。
7. 抢占是否在发生：`kubectl get pod <p> -o jsonpath='{.status.nominatedNodeName}'`；`kubectl get events -A --field-selector reason=Preempted`。
8. 仍不明：临时提高调度器日志级别（`-v=4`）查看每个插件的 Filter 结果，或用 scheduler 指标 `scheduler_pending_pods`、`scheduler_unschedulable_pods{plugin=...}` 定位是哪个插件拒绝。

---

---

## 4. 自动伸缩：HPA、VPA、KEDA、节点弹性

**概念地图**：伸缩分三层，**互相依赖、各管一层**：

- **副本数（水平）**：HPA（内置，`autoscaling/v2`）按指标调 `scale` 子资源；KEDA 在 HPA 之上补「事件源 + 缩到零」；自定义 autoscaler（如 Custom Pod Autoscaler 框架）在内置算法不够时自己写决策逻辑。
- **单 Pod 规格（垂直）**：VPA 根据历史用量推荐并改写 requests/limits；1.35 起原地调整资源（in-place resize）GA，VPA 可以不重建 Pod 就生效。
- **节点数（集群）**：Cluster Autoscaler 按节点组扩缩；Karpenter 不依赖节点组，按待调度 Pod 的需求直接选机型开机，并做 consolidation（合并装箱）。
- **指标管道**：`metrics.k8s.io`（metrics-server，CPU/内存）、`custom.metrics.k8s.io`（与 Kubernetes 对象关联的指标，如每 Pod QPS，常由 prometheus-adapter 提供）、`external.metrics.k8s.io`（集群外指标，如队列长度，KEDA 提供）——均通过 API 聚合层（APIService）注册。
- **链路时延**：指标采集（15–60s）→ HPA 计算（默认每 15s）→ 新 Pod 调度 → 若无空闲节点则开新机（数十秒到几分钟）→ 镜像拉取与应用启动。弹性设计的核心是**让这条链路短于业务突增的时间尺度**。

### Q19. HPA 的算法、指标处理和 behavior 是怎么工作的？为什么会「抖动」或「扩得太慢」？
- **难度**：🟡 中级
- **关键词**：autoscaling/v2, desiredReplicas, tolerance, stabilizationWindowSeconds, policies, selectPolicy, ContainerResource, 未就绪 Pod 处理
- **概念速记**：
  - **公式**：`desiredReplicas = ceil(currentReplicas × currentMetricValue / desiredMetricValue)`；比值落在 1±0.1（默认 tolerance）内不动作。
  - **多指标**：每个指标各算一个副本数，**取最大值**。
  - **Utilization 是相对 requests 的百分比**：容器没设 requests，CPU 利用率类指标无法计算，HPA 显示 `<unknown>`。
  - **behavior**：`scaleUp` / `scaleDown` 各自的稳定窗口（`stabilizationWindowSeconds`，默认扩容 0s、缩容 300s）和速率策略（`policies`：`Pods` 或 `Percent` / `periodSeconds`，`selectPolicy: Max|Min|Disabled`）。
- **问题**：某 API 服务在整点出现 2 分钟的流量尖峰，HPA 一会儿扩到 30 个、一会儿缩回 5 个，尖峰开始时又扩得不够快导致超时。请解释原因并给出调整。
- **参考答案**：
  1. **扩得慢的来源**：metrics-server 采样窗口与抓取间隔（几十秒）+ HPA 15s 周期 + 新 Pod 启动和就绪时间；且新 Pod 在 CPU 初始化期（`--horizontal-pod-autoscaler-cpu-initialization-period`，默认 5 分钟）和就绪延迟（`--horizontal-pod-autoscaler-initial-readiness-delay`，默认 30s）内的 CPU 样本会被特殊处理，防止启动时的 CPU 尖刺误导扩容。
  2. **缺失指标与未就绪 Pod 的处理**：扩容方向上，缺指标的 Pod 按 0% 计、未就绪 Pod 按 0% 计（保守扩容）；缩容方向上，缺指标的 Pod 按 100% 计（保守缩容）。所以大量 Pod 未就绪时，HPA 扩容幅度会比你直觉的小。
  3. **抖动**：缩容稳定窗口太短或策略太激进。调整：
     ```yaml
     behavior:
       scaleUp:
         stabilizationWindowSeconds: 0
         policies:
         - {type: Percent, value: 100, periodSeconds: 15}
         - {type: Pods, value: 8, periodSeconds: 15}
         selectPolicy: Max
       scaleDown:
         stabilizationWindowSeconds: 600
         policies:
         - {type: Percent, value: 10, periodSeconds: 60}
     ```
     缩容窗口取过去 600s 内推荐值的**最大值**，尖峰之间不会缩下去。
  4. **换更早的信号**：CPU 是滞后指标。对请求驱动的服务，用每 Pod QPS 或并发数（`type: Pods`，经 prometheus-adapter）或 P95 延迟作为指标；有 sidecar 的 Pod 用 `type: ContainerResource` 只看业务容器的 CPU。
  5. **整点尖峰是可预测的**：提前扩容（KEDA cron 触发器，或调高 `minReplicas` 的定时任务），而不是指望被动响应。
  6. **GitOps 冲突**：Deployment 清单里写死 `spec.replicas`，每次同步都会把 HPA 的结果覆盖回去。清单中去掉 `replicas`，或让 Argo CD 忽略该字段。
- **易错点 / 面试官关注**：
  - 认为 HPA 无法限速扩容或渐进缩容——`autoscaling/v2` 的 `behavior` 从 1.18 起就支持；一些文章把这说成 HPA 的局限，是过时说法。
  - 多指标时以为取平均。
  - `minReplicas: 0` 不可用（需 alpha 特性门 `HPAScaleToZero`），缩到零要用 KEDA 或 Knative。
  - 只调 HPA 不看节点弹性：扩出来的 Pod Pending，HPA 再怎么调都没用。
- **延伸**：kubernetes-questions.md Q6（HPA 基础）、Q?（KEDA）、Q?（自定义 / 预测式伸缩）

### Q20. VPA 有哪几种模式？它和 HPA 为什么会冲突，怎样组合使用？
- **难度**：🟡 中级
- **关键词**：VPA recommender, updater, admission controller, updateMode, InPlaceOrRecreate, controlledResources, minAllowed/maxAllowed
- **概念速记**：
  - **三个组件**：recommender（读历史用量，算推荐值写进 VPA 的 `status.recommendation`）、updater（发现 Pod 的 requests 偏离推荐时驱逐它）、admission controller（Pod 重建时由 webhook 把 requests 改成推荐值）。
  - **updateMode**：`Off`（只出推荐）、`Initial`（只在 Pod 创建时设置）、`Recreate`（偏离时驱逐重建）、`InPlaceOrRecreate`（优先原地调整，失败再重建，依赖原地调整资源特性）；旧的 `Auto` 等同于 `Recreate`，已在逐步废弃。
- **问题**：团队想对同一个 Deployment 同时开 HPA（CPU 70%）和 VPA（Auto），会发生什么？应该怎么组合？
- **参考答案**：
  1. **冲突机制**：HPA 的 CPU 利用率 = 用量 / requests。VPA 发现 CPU 不够就调高 requests → 利用率下降 → HPA 缩容 → 每个 Pod 负载上升 → VPA 再调高……两个控制器围绕同一个信号互相抵消，副本数和规格来回摆动。
  2. **安全组合**：
     - HPA 用**非 CPU/内存**指标（QPS、队列长度），VPA 管 CPU/内存规格。
     - 或 VPA 只管内存（`resourcePolicy.containerPolicies[].controlledResources: ["memory"]`），HPA 管 CPU。
     - 或 VPA 设为 `Off`，只把推荐值当作人工调 requests 的依据（最常见、最稳）。
  3. **生产注意**：用 `minAllowed` / `maxAllowed` 给推荐值上下限，防止推荐值超过节点规格导致 Pod 调度不上；`Recreate` 模式会驱逐 Pod，需配 PDB，副本数为 1 的服务慎用；JVM 等自管堆大小的应用，改了容器内存还要同步改堆参数，否则无效。
  4. **原地调整**：1.35 起原地调整资源 GA（`kubectl patch pod <p> --subresource resize`），容器可通过 `resizePolicy` 指定改 CPU/内存时是否需要重启容器；VPA 的 `InPlaceOrRecreate` 利用它减少驱逐。
  5. **VPA 不管 GPU 这类扩展资源**，也不能调副本数。
- **易错点 / 面试官关注**：
  - HPA 和 VPA 同时作用于 CPU。
  - 以为 VPA 改的是 limits 为主——它主要改 requests，limits 默认按原有比例同步缩放。
  - 没设 `maxAllowed`，推荐值大到任何节点都放不下。
- **延伸**：Q?（HPA）、调度域 Q?（requests/limits/QoS）、kubernetes-questions.md Q18

### Q21. KEDA 和原生 HPA 是什么关系？什么时候必须用 KEDA，缩到零有什么代价？
- **难度**：🟡 中级
- **关键词**：KEDA, ScaledObject, ScaledJob, scaler, activationThreshold, cooldownPeriod, external metrics, scale to zero, TriggerAuthentication
- **概念速记**：
  - **KEDA（Kubernetes Event-driven Autoscaling，CNCF 毕业项目）**：operator + metrics API server + admission webhook。你写 `ScaledObject`，KEDA 自动生成并管理一个名为 `keda-hpa-<name>` 的 HPA，并以 `external.metrics.k8s.io` 提供指标。
  - **分工**：**0 ↔ 1 由 KEDA operator 自己做**（按 `activationThreshold` 判断是否激活），**1 ↔ N 交给它生成的 HPA**。
  - **scaler**：几十种事件源（Kafka lag、RabbitMQ、SQS、Prometheus 查询、Redis、cron 等）。
  - **ScaledJob**：每个事件起一个 Job，适合长时间处理、不能被缩容中途打断的任务。
- **问题**：一个 Kafka 消费者服务，白天积压大、夜里几乎没消息；另有一个 GPU 推理服务想夜里缩到零省钱。分别怎么配置？要注意什么？
- **参考答案**：
  1. **Kafka 消费者**：
     ```yaml
     apiVersion: keda.sh/v1alpha1
     kind: ScaledObject
     metadata: {name: order-consumer}
     spec:
       scaleTargetRef: {name: order-consumer}
       minReplicaCount: 0
       maxReplicaCount: 24          # 不超过 topic 分区数，多了也分不到分区
       pollingInterval: 30
       cooldownPeriod: 300          # 最后一次活跃后多久缩到 0
       triggers:
       - type: kafka
         metadata:
           bootstrapServers: kafka:9092
           consumerGroup: order
           topic: orders
           lagThreshold: "100"
           activationLagThreshold: "10"
         authenticationRef: {name: kafka-auth}   # TriggerAuthentication 引用 Secret
     ```
     副本上限按分区数设；`fallback`（`failureThreshold` + `replicas`）防止指标源故障时被缩到 0 或乱扩。
  2. **GPU 推理缩到零**：
     - 指标用 Prometheus scaler 查网关或引擎的排队数（如 `vllm:num_requests_waiting` 之和）。
     - **HTTP 服务缩到零后没有 Pod 产生指标，也没有 Pod 接请求**，需要在入口缓冲请求并触发激活：KEDA HTTP Add-on（拦截器）或 Knative 的 activator。
     - 代价是冷启动：GPU 节点开机 + 驱动就绪 + 镜像拉取 + 权重加载，往往几分钟。对外 SLA 服务通常保留 `minReplicaCount: 1`，只对内部 / 批量服务缩到零。
  3. **与原生 HPA 的取舍**：只需 CPU/内存或已有 prometheus-adapter 的简单场景，原生 HPA 足够；需要事件源、缩到零、按事件起 Job、或想避免手写 adapter 规则时用 KEDA。
  4. **坑**：`external.metrics.k8s.io` 在一个集群里只能注册**一个** APIService，KEDA 与另一个提供 external metrics 的 adapter 会冲突（prometheus-adapter 只用 custom metrics 则无冲突）；不要再为同一个工作负载手工创建 HPA；用 `kubectl get scaledobject` 的 `READY` / `ACTIVE` 列和 `kubectl describe hpa keda-hpa-<name>` 排查。
- **易错点 / 面试官关注**：
  - 以为 KEDA 替代了 HPA——它是在 HPA 之上加了一层。
  - 消费者副本数超过分区数。
  - HTTP 服务直接 `minReplicaCount: 0` 却没有任何入口缓冲组件。
  - `cooldownPeriod` 只作用于缩到 0，1↔N 的缩容节奏仍由 HPA 的 `behavior` 控制（可在 `advanced.horizontalPodAutoscalerConfig.behavior` 中设置）。
- **延伸**：Q?（HPA）、AI 原生域 Q?（vLLM 指标）、kubernetes-questions.md Q36（Knative）

### Q22. Cluster Autoscaler 和 Karpenter 有什么本质区别？节点弹性跟不上 Pod 弹性时怎么办？
- **难度**：🔴 高级
- **关键词**：Cluster Autoscaler, node group, expander, scale-down, Karpenter, NodePool, NodeClaim, consolidation, disruption budget, overprovisioning
- **概念速记**：
  - **Cluster Autoscaler（CA）**：看到因资源不足而 Pending 的 Pod，**模拟调度**判断扩哪个节点组（ASG / MIG / 节点池）能放下，然后把节点组的期望数加一；节点利用率低于阈值（`--scale-down-utilization-threshold`，默认 0.5）持续一段时间（`--scale-down-unneeded-time`，默认 10m）且其 Pod 可迁走时缩容。
  - **Karpenter**（kubernetes-sigs 项目）：不依赖预定义节点组，按 Pending Pod 的整体需求直接向云 API 申请最合适的机型（`NodePool` 约束机型 / 架构 / 竞价或按需，`NodeClass` 描述云上配置，每台机器对应一个 `NodeClaim`），并持续做 **consolidation**（删除空节点、把多个低利用率节点合并到更便宜的机器上）。
- **问题**：EKS 上有 40 个节点组（各种机型 × 可用区 × 竞价/按需），CA 扩容慢、碎片多、成本高。是否迁 Karpenter？迁的话有哪些风险控制？
- **参考答案**：
  1. **CA 的结构性问题**：节点组越多，模拟和 expander（`least-waste`、`priority`、`price` 等）越复杂；每个节点组只有一种机型，碎片大；扩容要经过 ASG，速度受限。
  2. **Karpenter 的收益**：直接按 Pod 需求选机型、一次批量开多台、竞价实例中断处理、consolidation 持续降本。
  3. **风险与控制**：
     - consolidation 会主动驱逐 Pod：关键服务配 PDB，必要时 Pod 注解 `karpenter.sh/do-not-disrupt: "true"`；`NodePool.spec.disruption.budgets` 限制同时中断的节点比例与时间窗（例如工作时间只允许 10%）。
     - `consolidationPolicy: WhenEmptyOrUnderutilized` 激进，`WhenEmpty` 保守；`consolidateAfter` 防止刚开的节点马上被回收。
     - `expireAfter` 定期轮换节点（打补丁），配合 drift 检测让 AMI/配置变更自动滚动。
     - `NodePool.spec.limits` 设 CPU/内存总上限，防止异常 Pod 把账单拉爆。
     - 迁移期 CA 与 Karpenter 不要同时管理同一批节点；系统组件放一个小的托管节点组兜底。
  4. **两者共同的前提**：Pod 的 requests 要准确（两者都按 requests 算）；有 `nodeSelector` / 亲和性与节点标签一致；PDB 不要写成 `maxUnavailable: 0`，否则节点永远缩不掉。CA 中阻止缩容的注解是 `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`。
  5. **节点弹性跟不上**：开机到 Ready 通常 1–3 分钟，GPU 节点更久。用 **overprovisioning**：部署一批只占 requests 的 pause Pod，PriorityClass 设为负值（如 -1，高于 CA 的 `--expendable-pods-priority-cutoff` 默认 -10，因而仍会触发扩容）；真实 Pod 到来时抢占它们立即调度，被挤出的 pause Pod 再触发后台扩容。缓冲大小 = 「开机时长内的预期增量」。
  6. **裸机集群没有节点弹性**：只能靠容量规划、优先级抢占和离线任务混部来吸收峰值；有公开测试显示同等规格下裸机节点的 CPU、内存和存储性能明显优于虚拟机，但这类厂商测试的 vCPU 与物理核并不对等，评估时要自己复测。
- **易错点 / 面试官关注**：
  - 以为 CA 看节点 CPU 实际用量扩容——它只在有 Pending Pod 时扩，缩容也按 requests 算利用率。
  - 引入 Karpenter 后不设 disruption budget，大促期间被 consolidation 驱逐。
  - PDB 配置过严导致节点无法排空，成本居高不下。
  - 忘了 overprovisioning Pod 要有比业务 Pod 低的优先级。
- **延伸**：调度域 Q?（优先级与抢占）、Q?（descheduler）、kubernetes-questions.md Q37（FinOps）、Q38（大规模集群）

### Q23. 内置 HPA 不够用时，怎样设计自定义或预测式的伸缩器？边缘场景有什么特殊之处？
- **难度**：⚫ 资深
- **关键词**：Custom Pod Autoscaler, 预测式伸缩, CPU headroom, 延迟 SLO, 启动时间补偿, 防抖, 边缘计算
- **概念速记**：
  - **Custom Pod Autoscaler（CPA）框架**：开源控制器框架，用户提供 `metric` 脚本（采集指标，输出 JSON）和 `evaluate` 脚本（算出期望副本数），框架负责按间隔执行并调用 `scale` 子资源。
  - **预测式（proactive）伸缩**：在负载到来之前扩容——依据是时间规律（定时）、趋势外推，或上游信号（如设备注册量、开局人数）。
- **问题**：边缘节点上跑 IoT 网关和游戏服务，资源少、镜像拉取慢、流量突发短而猛。HPA 经常扩过头把小节点挤爆，或者扩晚了。请设计一个伸缩方案，并说明什么时候值得自己写伸缩器。
- **参考答案**：
  1. **先用尽内置能力**：`behavior` 限速与稳定窗口、更早的指标（QPS / 连接数 / P95 延迟）、KEDA 的事件源与 cron 定时、`scalingModifiers` 组合多个指标的公式。很多「HPA 不灵活」的问题到这一步就解决了。
  2. **值得自研的情况**：决策需要多信号组合与业务逻辑（如「延迟超 SLO 且 CPU 高则大步扩容，只有一个信号超标则小步扩容」）、需要把 Pod 启动时间计入决策、需要预测模型。此时用 CPA 框架或自写 controller，只操作 `scale` 子资源，**不要与 HPA 同时管理同一个工作负载**。
  3. **边缘伸缩器的设计要点**（公开案例的思路）：
     - **CPU 余量（headroom）**：目标利用率留在 70–80%，用余量吸收突发，而不是等 CPU 打满再扩。
     - **延迟 SLO 感知**：P95/P99 接近 SLO 就按违反程度成比例扩容，延迟往往比 CPU 更早反映过载。
     - **启动时间补偿**：边缘节点磁盘慢、镜像常是冷的，按「当前增长速率 × 启动时长」提前扩容。
     - **扩快缩慢**：单次扩容步长设上限（防止小节点被挤爆、引发驱逐风暴），缩容要求指标稳定一段时间。
     - **区分短尖峰与持续负载**：对极短的突发先用余量与队列吸收，不急于扩容。
  4. **边缘环境约束**：节点少且固定，「扩容」的上限是本节点 / 本站点的容量，需要配合优先级（关键服务能抢占次要服务）；与中心云的回传带宽有限，指标采集要在本地闭环（本地 Prometheus 或轻量采集），不能依赖中心的 metrics 管道；镜像预拉取（DaemonSet 预热）降低启动时间。
  5. **验证**：用回放的真实流量做离线评估（比较 SLO 违约次数、Pod 小时数、扩缩次数），上线先 shadow 模式（只计算不执行）对比 HPA 的决策。
  6. **自研的代价**：要自己负责高可用、指标源故障时的兜底副本数、审计与可观测性（每次决策的输入与结果都要记录），否则排障时无从下手。
- **易错点 / 面试官关注**：
  - 一上来就写自定义伸缩器，没用 `behavior` / KEDA 解决就自研。
  - 自定义伸缩器与 HPA 同时写同一个 `replicas`。
  - 预测模型没有兜底：模型错误或数据缺失时应退化到保守的规则。
  - 只扩 Pod 不看节点容量，在边缘尤其致命。
- **延伸**：Q?（HPA behavior）、Q?（KEDA）、kubernetes-questions.md Q11（Operator / Reconcile）、sre-reliability 模块（SLO）

**排障套路**（HPA 不扩容 / TARGETS 显示 `<unknown>`）：
1. `kubectl get hpa <h>` 看 TARGETS；`kubectl describe hpa <h>` 看 Conditions：`AbleToScale`、`ScalingActive`（为 False 时原因如 `FailedGetResourceMetric`）、`ScalingLimited`（被 min/max 或 behavior 限制）。
2. 资源指标：`kubectl top pods -n <ns>` 能否出数；`kubectl get apiservice v1beta1.metrics.k8s.io` 是否 `Available=True`；`kubectl -n kube-system logs deploy/metrics-server`（常见是 kubelet 证书校验问题）。
3. Utilization 类指标：确认目标容器设置了 `resources.requests`。
4. 自定义 / 外部指标：`kubectl get apiservice | grep -E 'custom.metrics|external.metrics'`；`kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1/namespaces/<ns>/pods/*/<metric>"` 或 `kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1/namespaces/<ns>/<metric>"` 直接查值。
5. KEDA：`kubectl get scaledobject -n <ns>`（READY/ACTIVE），`kubectl -n keda logs deploy/keda-operator`，检查 TriggerAuthentication 引用的 Secret。
6. 扩出来的 Pod Pending：转到调度域排障套路，并查 CA / Karpenter 日志（`kubectl -n kube-system logs deploy/cluster-autoscaler`，或 `kubectl get nodeclaims` 与 Karpenter controller 日志）。
7. 副本被改回：检查 GitOps 工具是否在同步 `spec.replicas`，或是否有两个控制器（HPA + KEDA / 自定义伸缩器）同时管理同一目标。

---

---

## 5. GPU / 设备管理与拓扑感知

**概念地图**：K8s 自 v1.26 起**稳定**支持 AMD/NVIDIA GPU，经 **Device Plugin** 暴露为可请求资源（如 `nvidia.com/gpu`）。更细粒度/共享/拓扑诉求由 **Dynamic Resource Allocation（DRA）**、**Topology Manager**、以及第三方（HAMi、MPS/MIG）满足。

- **分层看 GPU 控制面**：驱动 / 容器工具链（GPU Operator 打包安装）→ 设备上报（Device Plugin 或 DRA 驱动 + `ResourceSlice`）→ 节点内对齐（Topology Manager、CPU/Memory Manager）→ 集群调度（kube-scheduler + NodeResourceTopology 插件、Kueue / Volcano / KAI 的队列与 gang）→ 设备注入（CDI）→ 观测（DCGM exporter）。
- **GPU 和 CPU 最大的不同**：没有 GPU cgroup，内核看不到 GPU 上的调度和显存，隔离只能靠硬件分区（MIG）、虚拟化（vGPU）或用户态拦截（HAMi-core）。
- **标签发现**：Node Feature Discovery（NFD）+ GPU Feature Discovery 自动给节点打 GPU 型号、显存、MIG 能力标签，供亲和性使用。
- **两点更正**：GPU 只能写在 `limits`（或 requests 与 limits 相等），只写 requests 会被拒绝；早期（经典）DRA 用 `ResourceClass` 对象，当前 GA 的结构化参数模型用 `DeviceClass`（见下方 DRA 现状题）。对象模型细节见 kubernetes-questions.md Q45，Topology Manager 的 scope/policy 见 Q46。

### Q24. Pod 如何请求 GPU？Device Plugin 与 Dynamic Resource Allocation（DRA）有何区别？
- **难度**：🔴 高级
- **关键词**：device plugin, nvidia.com/gpu, DRA, MIG, 资源共享
- **概念速记**：
  - **Device Plugin**：厂商 DaemonSet 向 kubelet 注册设备，GPU 变成可 `requests/limits` 的整数资源；**不可超卖、不可小数**（一个容器整卡或整数卡）。
  - **DRA（Dynamic Resource Allocation）**：更通用的设备申请模型（ResourceClaim/ResourceClass），支持按参数申请、共享、复杂拓扑，弥补 device plugin「只能整数」的短板。
- **问题**：为什么裸 device plugin 难做「多容器共享一张 GPU」？DRA 或 HAMi 怎么补？
- **参考答案**：
  1. device plugin 模型下 GPU 是不可分割整数资源：`limits: nvidia.com/gpu: 1` 独占整卡，无法原生按显存/算力切分，利用率低。
  2. 共享方案：**MIG**（A100/H100 硬件分区，装置为多个更小的 GPU 实例）、**MPS**（进程级时分复用）、**HAMi** 等（软件层显存/算力配额 + 语义校验）。
  3. **DRA** 从 K8s 层给出标准化的「结构化设备申请」：用 ResourceClaim 描述需要什么样的设备（含共享/拓扑），调度器与驱动协作分配，比 device plugin 表达力强。
  4. 拓扑：跨 NUMA/PCIe 的 GPU-CPU-网卡亲和影响性能，用 **Topology Manager**（`single-numa-node` 等策略）对齐，避免跨 NUMA 拖慢。
- **易错点 / 面试官关注**：
  - 以为 `nvidia.com/gpu: 0.5` 能小数申请（原生不行）。
  - 不装厂商驱动 + device plugin 就想调度 GPU（会一直 Pending，`describe` 见 Insufficient nvidia.com/gpu）。
  - 忽略拓扑：GPU 分到了但跨 NUMA，训练/推理带宽掉。
- **延伸**：第 17 章（AI 推理）、[topology-manager / scheduling-gpus / DRA 文档](#附录-a资料来源)
### Q25. 为什么「分到了 GPU」训练仍然慢 30%？拓扑感知调度从节点内到跨节点分别要解决什么？
- **难度**：🔴 高级
- **关键词**：NUMA, PCIe switch, NVLink, GPUDirect RDMA, Topology Manager, NodeResourceTopology, Kueue TAS, Multus
- **概念速记**：
  - **NUMA / PCIe 亲和**：双路服务器每个 CPU socket 有自己的内存和 PCIe 通道；GPU 与 RDMA 网卡若挂在不同 socket，数据要跨 UPI/Infinity Fabric，GPUDirect RDMA 的直通路径失效。
  - **NVLink / NVSwitch 域**：同一 NVLink 域内的 GPU 之间带宽远高于走 PCIe；多卡任务应拿「互联最好的那几张」。
  - **调度器不感知拓扑**：kube-scheduler 只看节点上还有几张卡，不知道它们挂在哪个 NUMA；Topology Manager 只在 kubelet admission 时对齐，不满足就拒绝 Pod，**官方文档把这列为已知限制**。
- **问题**：8 卡 H100 集群跑分布式训练，Pod 都 Running、GPU 利用率看着正常，但比裸机基准慢 30–40%。你如何定位，并从节点内、节点选择、跨节点三层给出方案？
- **参考答案**：
  1. **定位**：在 Pod 内 `nvidia-smi topo -m` 看分到的 GPU 之间是 `NV#`（NVLink）还是 `SYS`/`NODE`（跨 socket / 跨 PCIe host bridge）；看 NIC 与 GPU 的关系是否为 `PIX`/`PXB`（同一 PCIe switch，最好）；NCCL 开 `NCCL_DEBUG=INFO` 看是否走了 `NET/IB` + GDRDMA 还是退化为 socket；对比 `nccl-tests` 的 `all_reduce_perf` 带宽。
  2. **节点内**：
     - kubelet 设 `topologyManagerPolicy: single-numa-node`（或 `restricted`）+ `topologyManagerScope: pod` + `cpuManagerPolicy: static` + `memoryManagerPolicy: Static`，Pod 必须 Guaranteed QoS 且 CPU 为整数。
     - 多卡选择：NVIDIA device plugin 实现了 `GetPreferredAllocation`，会优先给出 NVLink 连通更好的卡组合；DRA 下可以在 ResourceClaim 里用 `constraints.matchAttribute` 要求多个设备共享同一拓扑属性（如同一 PCIe root）。
     - RDMA 网卡：NVIDIA Network Operator 部署 OFED、RDMA/SR-IOV device plugin、Multus；Pod 通过 `k8s.v1.cni.cncf.io/networks` 注解挂第二张网卡，并选与 GPU 同 PCIe switch 的那张。
  3. **节点选择（解决「调度器不知道 NUMA」）**：部署 NFD topology-updater（或 Resource Topology Exporter）把每个节点的 NUMA 级可用资源写进 `NodeResourceTopology` CRD，调度器启用 scheduler-plugins 的 `NodeResourceTopologyMatch` 插件，在 Filter 阶段就排除「总量够但单 NUMA 不够」的节点，避免「调度成功 → kubelet 拒绝 → `TopologyAffinityError`」的循环。
  4. **跨节点**：多机训练要把 Pod 放在同一机架 / 同一 InfiniBand leaf 交换机下。Kueue 的 Topology Aware Scheduling 用节点上的分层标签（如 block → rack → hostname）配合 `kueue.x-k8s.io/podset-required-topology` / `podset-preferred-topology` 注解；Volcano 也有 network-topology-aware 调度。前提是节点标签如实反映物理拓扑。
  5. **代价**：对齐越严，可用碎片越多、Pending 越多；要按任务类型分池（训练池严格对齐，推理池放宽）。
- **易错点 / 面试官关注**：
  - 以为 Topology Manager 会让调度器「选对节点」——它只在节点上拒绝，裸 Pod 被拒后不会重试（详见 kubernetes-questions.md Q46）。
  - 以为 Kueue 负责挑选节点内哪几张卡；它管的是工作负载准入与跨节点拓扑域，节点内卡的挑选由 device plugin / DRA 驱动完成。
  - 只对齐 GPU 不对齐网卡，GPUDirect RDMA 仍跨 socket。
  - 在虚拟机上跑训练却不检查 vNUMA 是否透传；虚拟化层可能把拓扑信息抹掉（裸机 vs VM 的性能差距很大一部分来自这里）。
- **延伸**：kubernetes-questions.md Q46（Topology Manager scope/policy）、Q45（DRA）、调度域 Q?（调度器定制）、basics/ 中的 AI/GPU 文档

### Q26. GPU 共享有哪几种方式？time-slicing、MPS、MIG、vGPU、HAMi 的隔离强度和适用场景怎么比？
- **难度**：🔴 高级
- **关键词**：time-slicing, MPS, MIG, vGPU, HAMi-core, LD_PRELOAD, 故障隔离, 信任模型
- **概念速记**：
  - **Time-slicing**：NVIDIA device plugin 把一张卡「复制」成 N 个 `nvidia.com/gpu` 副本，多个进程靠 GPU 自身的上下文切换轮流执行。**没有显存隔离、没有故障隔离**，一个进程 OOM 或出错可能影响同卡其他进程。
  - **MPS（Multi-Process Service）**：多个进程的 kernel 并发跑在同一 GPU 上，吞吐高；可限制每个客户端的活跃线程百分比和显存，但一个客户端致命错误会波及同一 MPS server 下的所有客户端。
  - **MIG（Multi-Instance GPU）**：A100/H100 等卡在硬件层切成最多 7 个实例，每个实例有独立 SM、显存、L2 缓存与带宽，**硬件级隔离**；切法由固定 profile 决定（如 `1g.10gb`、`3g.40gb`）。
  - **vGPU**：NVIDIA 商业方案，按虚拟机切分，隔离最强但需要许可证与特定卡，性能有损耗。
  - **HAMi**：CNCF Sandbox 项目，webhook + scheduler extender + device plugin + 容器内 `libvgpu.so`（通过 `LD_PRELOAD` 拦截 CUDA/NVML 调用），按 MB 限显存、按百分比限算力，支持 NVIDIA 与多种国产加速卡。属于**软件层强制**。
- **问题**：公司有三类负载：研发 notebook、在线小模型推理（每个只要 4–8GB 显存）、有 SLA 的大客户推理。你会分别选哪种共享方式？为什么？
- **参考答案**：
  1. **按信任与 SLA 选，而不是按「哪个最先进」选**：
     | 方式 | 显存隔离 | 算力隔离 | 故障隔离 | 硬件要求 | 适合 |
     |---|---|---|---|---|---|
     | time-slicing | 无 | 无（轮转） | 无 | 任意 | 研发、notebook、高信任环境 |
     | MPS | 可限额 | 线程百分比 | 弱 | 任意（Volta+） | 同一团队的高吞吐小推理 |
     | HAMi | 软件硬限（拦截分配） | 令牌桶限流 | 无（同一物理上下文） | 任意 / 多厂商 | 多团队共享、异构卡、需要按 MB 计费 |
     | MIG | 硬件 | 硬件 | 有 | A100/H100/H200 等 | 多租户、有 SLA 的推理 |
     | vGPU | VM 级 | VM 级 | 有 | 许可证 + 指定卡 | 强隔离的虚拟化平台 |
     | 独占整卡 | 完全 | 完全 | 完全 | 任意 | 训练、受监管/敌对租户 |
  2. **研发 notebook**：time-slicing（device plugin 配置 `sharing.timeSlicing.resources[].replicas: 4`）或 HAMi，配合 notebook 空闲回收。
  3. **在线小模型推理**：HAMi 按显存切（`nvidia.com/gpumem: 6000`、`nvidia.com/gpucores: 30`），或 MIG `1g.10gb` / `2g.20gb`；要考虑 HAMi 的算力限流是统计意义上的，P99 延迟会受邻居影响。
  4. **SLA 大客户**：MIG（硬件隔离、指标可按实例计）或独占整卡；跨租户不应只靠软件拦截。
  5. **MIG 运维细节**：GPU Operator 的 MIG manager 通过节点标签 `nvidia.com/mig.config=all-1g.10gb` 切换配置，**重切需要卡上无进程**（实际要排空节点）；`mixed` 策略下资源名变为 `nvidia.com/mig-1g.10gb`，`single` 策略下仍为 `nvidia.com/gpu`；切法固定，容易产生碎片。
  6. **DRA 的位置**：DRA 的 partitionable devices（v1.36 beta）和 consumable capacity（v1.36 beta）正在把「动态切分 / 按容量共享」变成 K8s 原生语义；HAMi 也提供了把 device plugin 风格声明转换成 DRA 的兼容层，迁移是渐进的。
- **易错点 / 面试官关注**：
  - 把 time-slicing 当成「每人 1/4 张卡」——它不限显存，一个进程可以吃光显存让别人 OOM。
  - 认为 HAMi 是硬件隔离。它拦截的是 CUDA 用户态 API，绕过拦截（静态链接、直接调驱动）或驱动级错误仍会影响邻居。
  - 忘了 MIG 只在特定数据中心卡上有，且切换配置需要排空。
  - 共享后监控仍按整卡看，无法把用量归属到 Pod（见 DCGM 题）。
- **延伸**：Q?（Device Plugin vs DRA）、Q?（DRA 现状）、Q?（DCGM 监控）、AI 原生域推理题、kubernetes-questions.md Q35（多租户）

### Q27. DRA 现在到了什么状态？哪些能力能在生产上依赖，从 Device Plugin 迁移要注意什么？
- **难度**：🔴 高级
- **关键词**：structured parameters, resource.k8s.io/v1, DeviceClass, ResourceClaimTemplate, CEL, extended resource allocation, partitionable devices, consumable capacity
- **概念速记**：
  - **结构化参数（structured parameters）**：驱动把设备和属性发布成 `ResourceSlice`，**由 kube-scheduler 自己**根据 CEL 选择器做分配；取代了 1.26 时代「调度器要和驱动控制器来回协商」的经典 DRA（经典模型在 1.32 被移除）。
  - **时间线**：结构化参数 1.30 alpha → 1.32 beta → 1.34 GA（`resource.k8s.io/v1`）；当前文档标注 DRA 核心为 stable 且特性门已锁定不可关闭。
  - **扩展能力的成熟度（以 1.37 文档为准）**：prioritized list（`firstAvailable`）GA；admin access GA；**通过 DRA 满足扩展资源请求**（Pod 仍写 `nvidia.com/gpu: 1`，由 DRA 驱动供给）GA；device taints/tolerations GA；partitionable devices、consumable capacity、device binding conditions 为 beta；workload（PodGroup 级）ResourceClaims 为 beta 且默认关闭。
- **问题**：团队想把 GPU 集群从 NVIDIA device plugin 迁到 DRA。请说明收益、现在能依赖什么、迁移步骤和风险。
- **参考答案**：
  1. **收益**：按属性申请（型号、显存、驱动版本、拓扑）；多个容器 / Pod 共享一个 Claim；Claim 里携带每个工作负载的设备配置；DeviceClass 让平台组定义「便宜卡」「高性能卡」等类别。
  2. **最小例子**：
     ```yaml
     apiVersion: resource.k8s.io/v1
     kind: ResourceClaimTemplate
     metadata: {name: one-big-gpu}
     spec:
       spec:
         devices:
           requests:
           - name: gpu
             exactly:
               deviceClassName: gpu.nvidia.com
               selectors:
               - cel:
                   expression: device.capacity["gpu.nvidia.com"].memory.compareTo(quantity("40Gi")) >= 0
     ```
     Pod 里 `spec.resourceClaims[].resourceClaimTemplateName: one-big-gpu`，容器里 `resources.claims[].name` 引用。
  3. **迁移步骤**：确认集群版本与 DRA 驱动（NVIDIA 的 `k8s-dra-driver-gpu` 等）的支持矩阵 → 新建节点池只跑 DRA 驱动（**同一节点不要让 device plugin 和 DRA 驱动同时管理同一批卡**）→ 先用「DRA 满足扩展资源」让旧 YAML 不改就能跑 → 逐步把需要属性选择 / 共享的工作负载改写为 ResourceClaim → 观测稳定后下线旧池。
  4. **现阶段的坑**：
     - **DRA 资源不支持抢占**：高优先级 Pod 等不到被 DRA 占住的设备，只能等释放（官方文档 Limitations）。
     - 直接写 `spec.nodeName` 的 Pod 绕过调度器，Claim 不会被分配。
     - 分配是 first-fit，大集群复杂 CEL 选择器会拖慢调度。
     - 依赖驱动成熟度：partitionable（动态 MIG）、consumable capacity 等需要驱动实现，beta 特性升级时字段可能变化。
     - 监控、配额（`ResourceQuota` 对 DeviceClass 计数）、成本分摊工具链都要跟着改。
  5. **排查命令**：`kubectl get deviceclasses`、`kubectl get resourceslices -o wide`、`kubectl get resourceclaims -A`、`kubectl describe resourceclaim <c>`（看 `status.allocation` 和 `reservedFor`）。
- **易错点 / 面试官关注**：
  - 还在说 `ResourceClass` / `resource.k8s.io/v1alpha2`——那是已移除的经典 DRA。
  - 以为 DRA GA 就等于所有子特性 GA。
  - 忽略「不支持抢占」对多优先级 GPU 集群的影响。
- **延伸**：kubernetes-questions.md Q45（DRA 对象模型）、Q?（GPU 共享方式）、调度域 Q?（优先级与抢占）

### Q28. GPU 集群怎么监控？为什么「GPU 利用率 100%」和「GPU 分配率 100%」都可能骗人？
- **难度**：🟡 中级
- **关键词**：DCGM, dcgm-exporter, DCGM_FI_DEV_GPU_UTIL, DCGM_FI_PROF_SM_ACTIVE, FB_USED, XID, allocation vs utilization
- **概念速记**：
  - **DCGM（Data Center GPU Manager）**：NVIDIA 的数据中心 GPU 管理与遥测库；**dcgm-exporter** 以 DaemonSet 形式运行（GPU Operator 默认带），在 `:9400/metrics` 暴露 Prometheus 指标，并通过 kubelet 的 pod-resources API 给指标打上 `pod`/`namespace`/`container` 标签。
  - **GPU_UTIL**：采样周期内「有任意 kernel 在跑」的时间比例，一个只占几个 SM 的 kernel 也会让它显示 100%。
  - **PROF_SM_ACTIVE / PROF_PIPE_TENSOR_ACTIVE**：SM 实际活跃比例、Tensor Core 活跃比例，更接近真实算力利用。
- **问题**：老板说「GPU 全部分配完了要再买 100 张卡」，你怎么用数据回答？要搭哪些监控和告警？
- **参考答案**：
  1. **分配率 vs 利用率**：分配率来自 kube-state-metrics 的 `kube_pod_container_resource_requests{resource="nvidia_com_gpu"}` 对比节点 allocatable；利用率来自 DCGM。两者的差距就是「占着不用」的浪费：
     ```promql
     # 按命名空间看分到了卡但平均利用率 < 10% 的 Pod（过去 6 小时）
     avg_over_time(DCGM_FI_DEV_GPU_UTIL[6h]) < 10
     ```
     找出 notebook、调试 Pod、卡住的训练任务等「囤卡者」，比买卡便宜。
  2. **看对指标**：`DCGM_FI_DEV_GPU_UTIL` 只说明忙不忙；用 `DCGM_FI_PROF_SM_ACTIVE`、`DCGM_FI_PROF_PIPE_TENSOR_ACTIVE` 看是否真的用满算力；`DCGM_FI_DEV_FB_USED` / `FB_FREE` 看显存；`DCGM_FI_DEV_MEM_COPY_UTIL` 判断是否卡在显存带宽；PCIe / NVLink 吞吐判断通信瓶颈。PROF 类指标需要 DCGM profiling 支持，部分卡型或虚拟化环境不可用。
  3. **健康告警**：`DCGM_FI_DEV_XID_ERRORS`（XID 错误，如 79「GPU 掉卡」、48 双比特 ECC 错误）、温度 / 功耗 / 降频原因、ECC 计数、retired pages；把严重 XID 与节点污点联动（自动 cordon）。
  4. **共享场景的归属**：time-slicing 下多个 Pod 共用一个 GPU UUID，DCGM 的设备级指标无法精确拆到 Pod；MIG 下指标按 MIG 实例给出，可以归属；HAMi 自带按容器的显存 / 算力指标。
  5. **僵尸进程**：容器已退出但驱动里还残留上下文，显存不释放；`nvidia-smi --query-compute-apps=pid,used_memory --format=csv` 对照 `crictl ps` 找孤儿进程。
  6. 落地：GPU Operator 打开 dcgm-exporter + ServiceMonitor，Grafana 用 NVIDIA 提供的 DCGM 仪表盘，再加一张「分配 vs 利用」的成本面板。
- **易错点 / 面试官关注**：
  - 用 `nvidia-smi` 的 Volatile GPU-Util 判断「卡已经满了」。
  - 只看分配率就扩容。
  - 不监控 XID，硬件故障表现为训练莫名 hang 或 NCCL 超时。
  - 把 dcgm-exporter 部署在没有 GPU 的节点上（没意义且报错），应只调度到 GPU 节点。
- **延伸**：Q?（GPU 共享方式）、AI 原生域（推理可观测）、observability 模块、kubernetes-questions.md Q37（FinOps）

**排障套路**（GPU Pod Pending 或容器里看不到 GPU）：
1. `kubectl describe pod <p>`：`Insufficient nvidia.com/gpu` → 资源层问题；`UnexpectedAdmissionError` / `TopologyAffinityError` → kubelet 拒绝（拓扑或设备分配失败）。
2. 节点是否上报 GPU：`kubectl get nodes -o custom-columns=NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu`；为 0 或缺失 → 查 device plugin。
3. GPU Operator 组件：`kubectl -n gpu-operator get pods`（driver、container-toolkit、device-plugin、dcgm-exporter、validator 都应 Running）；`kubectl -n gpu-operator logs ds/nvidia-device-plugin-daemonset`。
4. 节点上：`nvidia-smi`（驱动是否正常）、`dmesg | grep -i xid`（硬件错误）、`journalctl -u kubelet | grep -i -E 'device|topology'`。
5. 运行时：containerd 配置中是否有 `nvidia` runtime / CDI 是否启用（`/etc/containerd/config.toml`、`/etc/cdi/` 或 `/var/run/cdi/`）；Pod 是否需要 `runtimeClassName: nvidia`。
6. 容器内：`kubectl exec <p> -- nvidia-smi`；`NVIDIA_VISIBLE_DEVICES` 环境变量；看不到卡多半是运行时注入问题。
7. DRA 集群：`kubectl get resourceclaims -A`、`kubectl describe resourceclaim <c>`、`kubectl get resourceslices` 确认驱动发布了设备。
8. MIG：`nvidia-smi -L` 看实例；节点标签 `nvidia.com/mig.config.state` 是否为 `success`。

---

---

## 6. 网络：CNI、Service、DNS

**概念地图**：K8s 网络三定律——① 每 Pod 一 IP；② Pod 间无 NAT 直连；③ 节点与 Pod 可互通。实现交给 **CNI 插件**（Calico/Cilium/Flannel）。四层暴露用 **Service**（ClusterIP/NodePort/LoadBalancer），七层/路由用 **Ingress** 或新一代 **Gateway API**。

- 地址分三段且不能重叠：Pod CIDR（CNI/IPAM 分配）、Service CIDR（apiserver `--service-cluster-ip-range` 分配）、Node IP（kubelet / cloud-controller-manager 上报）。
- 四类通信各有归属：容器↔容器（同 Pod 共享 netns，`localhost`）、Pod↔Pod（CNI：overlay 或 native routing）、Pod↔Service（kube-proxy 或 eBPF 做 VIP→Pod 的 DNAT，DNS 由 CoreDNS 提供）、外部↔Service（NodePort / LoadBalancer / Ingress / Gateway）。
- 两个容易被忽略的「隐形组件」：**NetworkPolicy 的执行者是 CNI**（不支持就静默失效）；**出站 SNAT**（MASQUERADE / ip-masq-agent / Egress Gateway）决定外部看到的源 IP。

### Q29. Service 的 ClusterIP 是怎么生效的？kube-proxy 的 iptables 与 IPVS 模式差在哪？
- **难度**：🔴 高级
- **关键词**：Service, kube-proxy, iptables, IPVS, Endpoints
- **概念速记**：
  - **Service**：一组 Pod 的稳定虚拟入口；`selector` 关联的就绪 Pod IP 进入 `Endpoints/EndpointSlice`。
  - **kube-proxy**：把访问 ClusterIP 的流量 DNAT 到某个后端 Pod IP；iptables 模式用规则链，IPVS 模式用内核 LVS 哈希表。
- **问题**：一个有 2000 个 Service 的大集群，为什么建议 kube-proxy 用 IPVS 而非 iptables？
- **参考答案**：
  1. ClusterIP 是虚 IP，不在任何网卡；kube-proxy watch Service/Endpoints，编排转发规则实现「访问 VIP→随机/轮询到后端 Pod」。
  2. **iptables 模式**：规则线性匹配，随 Service 数量增长规则数暴涨，更新与匹配 O(n)，大规模下时延与 reload 抖动明显。
  3. **IPVS 模式**：基于内核 LVS 哈希表 O(1) 查找，支持 rr/lc/sh 等算法，大规模转发性能与更新效率显著更好。
  4. 现代趋势：**Cilium** 用 eBPF 直接替代 kube-proxy，进一步降开销、支持更丰富策略。
- **易错点 / 面试官关注**：
  - 以为 ClusterIP 能 ping（多数实现只转发 TCP/UDP，不响应 ICMP）。
  - 只看 Service 不看 Endpoints——`selector` 没匹配到就绪 Pod 时 Service「通但无后端」。
  - readiness 失败的 Pod 会被摘出 EndpointSlice（Service 层的「摘流量」）。
- **延伸**：Q30；service-mesh 模块；[networking / cilium / calico 文档](#附录-a资料来源)
### Q30. Ingress 与 Gateway API 有什么区别？为什么社区在往 Gateway API 迁移？
- **难度**：🟡 中级
- **关键词**：Ingress, Gateway API, 角色分离, 表达力
- **概念速记**：
  - **Ingress**：老的 L7 路由 API，能力有限、厂商靠 annotation 各自扩展，可移植性差。
  - **Gateway API**：新一代，`GatewayClass/Gateway/HTTPRoute` 分层，**角色分离**（平台管 Gateway、应用团队管 Route），原生支持更丰富的流量语义。
- **问题**：Ingress 的痛点是什么？Gateway API 如何解决？
- **参考答案**：
  1. Ingress 痛点：功能靠 annotation 堆砌（不同 controller 不通用）、无标准的流量拆分/头部匹配/多协议、权限粒度粗。
  2. Gateway API：用 CRD 表达路由、跨命名空间引用、按角色拆分资源；标准字段支持 header/method/权重路由；面向多协议（HTTP/TCP/gRPC）。
  3. 迁移：官方有 `ingress2gateway` 工具辅助转换；服务网格（Istio ambient 等）也以 Gateway API 为一等公民。
- **易错点**：以为 Gateway API 只是「新版 Ingress」（它是可扩展的分层模型，不止 HTTP）。
- **延伸**：[ingress2gateway / migrating-from-ingress-to-gateway 文档](#附录-a资料来源)
### Q31. 同一集群里 Pod A（node1）访问 Pod B（node2），数据包走了哪些设备？overlay 与 native routing 两种 CNI 的路径差在哪？
- **难度**：🔴 高级
- **关键词**：veth pair, cni0/cbr0, VXLAN, flannel.1, host-gw, BGP, MTU
- **概念速记**：
  - **veth pair**：一对虚拟网卡，一端在 Pod netns 里叫 `eth0`，另一端留在宿主机（`vethXXX` / Calico 的 `caliXXX` / Cilium 的 `lxcXXX`），是 Pod 出入节点的唯一通道。
  - **overlay（VXLAN / IPIP / Geneve）**：把「Pod IP → Pod IP」的原始包整个装进「Node IP → Node IP」的外层包，底层网络只需要节点互通，看不到 Pod IP。
  - **native routing（host-gw / BGP / 云 VPC 路由）**：不封装，靠路由表告诉内核「10.244.2.0/24 的下一跳是 node2」，底层网络（或云路由表）必须认识 Pod 网段。
- **问题**：请按设备顺序讲一遍跨节点 Pod-to-Pod 的转发过程，并说明 Flannel VXLAN 和 Calico BGP 在这条路径上的区别；上线后出现「小请求正常、大响应卡住」最可能是什么问题？
- **参考答案**：
  1. **出 Pod**：Pod 内路由表默认路由指向网关 → 包从 `eth0` 出、从宿主机侧 veth 冒出来，进入宿主机网络栈（Pod 与宿主机是两个 netns）。
  2. **宿主机上的第一跳**：
     - Flannel/bridge 类：宿主机侧 veth 挂在 `cni0` 网桥上，网桥 IP 就是 Pod 网关。
     - Calico：没有网桥，`cali*` 接口上开 proxy ARP，Pod 的默认网关是一个假地址 `169.254.1.1`，所有包都直接交给宿主机路由表（纯 L3）。
     - Cilium：eBPF 程序挂在 `lxc*` 接口的 tc 钩子上，在这里就完成策略检查、Service 负载均衡和转发决策，很多包不再经过 iptables。
  3. **查路由表**（`ip route`）决定怎么出节点：
     - **Flannel VXLAN**：`10.244.2.0/24 via 10.244.2.0 dev flannel.1 onlink` → 交给 VXLAN 设备 `flannel.1`，它查 FDB（`bridge fdb show dev flannel.1`）得到对端 VTEP 的节点 IP，封装成 UDP（Flannel 默认端口 **8472**，IANA 标准是 4789）从物理网卡发出。
     - **Flannel host-gw**：`10.244.2.0/24 via <node2-IP> dev eth0`，直接以 node2 为下一跳，不封装——前提是所有节点**二层相邻**（同一子网），跨三层就不通。
     - **Calico BGP**：每个节点的 BIRD 通过 BGP 把本节点 Pod 网段（IPAM block，默认 /26）通告出去，路由形如 `10.244.2.64/26 via <node2-IP> dev eth0 proto bird`；若底层跨网段，可用 `ipipMode/vxlanMode: CrossSubnet`：同子网走裸路由、跨子网才封装。
     - **云 VPC 原生**（AWS VPC CNI、Azure CNI）：Pod 直接拿 VPC 地址（ENI 辅助 IP），由云路由负责，代价是每实例可分配 IP 数受 ENI 上限约束。
  4. **到达 node2**：overlay 先在 VXLAN/IPIP 设备解封装，然后与 native routing 一样查本机路由 → 进 `cni0`/`cali*`/`lxc*` → veth → Pod B 的 `eth0`。全程源、目的都是 Pod IP，**没有 NAT**（这是 K8s 网络模型的要求）。
  5. **「小请求正常、大响应卡住」= MTU 问题**：VXLAN 每包多 50 字节、IPIP 多 20 字节、WireGuard 多 60（IPv4）字节。若 Pod 网卡 MTU 仍是 1500，大包封装后超过物理 MTU，又遇到中间设备丢 ICMP「需要分片」报文（PMTUD 失效），TCP 握手和小包都正常、大包黑洞。排查：`kubectl exec <pod> -- cat /sys/class/net/eth0/mtu`、`ip -d link show flannel.1`、在 Pod 里 `ping -M do -s 1422 <对端PodIP>` 逐步加大包长；修复是把 CNI 的 MTU 配成「物理 MTU − 封装开销」（多数 CNI 有自动探测，但云上 jumbo frame / VPN 链路常需手配）。
- **易错点 / 面试官关注**：
  - 把 overlay 说成「一定慢很多」——现代网卡有 VXLAN offload，差距主要在 MTU 与 CPU 开销；真正的硬约束是底层网络能否路由 Pod 网段。
  - 以为 Pod 间通信经过 kube-proxy——kube-proxy 只处理访问 **Service VIP** 的流量，Pod IP 直连完全不经过它。
  - 只会画图，说不出排查命令（`ip route`、`bridge fdb`、`tcpdump -i eth0 udp port 8472`）。
  - 手册里 Flannel 示例还是 `docker0` + etcd v2 `etcdctl ls`：那是 dockershim 时代的部署方式；现在 Flannel 通常以 DaemonSet 运行、用 Kubernetes API（`--kube-subnet-mgr`）存子网，网桥是 `cni0`，容器运行时是 containerd/CRI-O。
- **延伸**：本域「CNI 选型与 NetworkPolicy 生效」题；kubernetes-questions.md Q14、Q16、Q47（pause 容器持有 netns）；[../../basics/02-network-osi.md](../../basics/02-network-osi.md)；network 模块的 VXLAN / MTU 题

### Q32. Calico、Cilium、Flannel 的本质差异是什么？为什么说「NetworkPolicy 写了不一定生效」？
- **难度**：🔴 高级
- **关键词**：BGP Route Reflector, IPIP/VXLAN CrossSubnet, eBPF, kube-proxy replacement, Hubble, Canal, NetworkPolicy enforcement
- **概念速记**：
  - **NetworkPolicy 只是 API**：apiserver 只负责存储，真正把它编译成 iptables/ipset/eBPF 规则的是 CNI 插件；CNI 不支持，对象照样能 `kubectl apply` 成功但**完全不生效**，也不会报错。
  - **kube-proxy replacement**：Cilium（以及 Calico eBPF 数据面）用 eBPF 在 socket/tc 层直接做 Service 负载均衡，可以不部署 kube-proxy。
  - **Canal**：Flannel 负责连通 + Calico 的 Felix 负责策略的组合方案，用来补 Flannel 不支持 NetworkPolicy 的短板。
- **问题**：三者各自的数据面和控制面是什么？给一个 300 节点、需要租户隔离和流量可观测的自建机房集群做选型，并说明怎么验证 NetworkPolicy 真的在执行。
- **参考答案**：
  1. **三者对比**：
     | 维度 | Flannel | Calico | Cilium |
     |---|---|---|---|
     | 连通方式 | VXLAN（默认）/ host-gw / WireGuard | BGP 纯路由，可选 IPIP/VXLAN（CrossSubnet） | VXLAN/Geneve 或 native routing（含 BGP） |
     | 数据面 | 内核路由 + 封装 | iptables / nftables / eBPF 可选 | eBPF（tc/XDP/socket 钩子） |
     | NetworkPolicy | **不支持**（需 Canal） | 支持，且有 `GlobalNetworkPolicy`、顺序、Deny 等扩展 | 支持，`CiliumNetworkPolicy` 可做 L7（HTTP/gRPC/Kafka）和 FQDN 出口策略 |
     | 替代 kube-proxy | 否 | eBPF 模式可以 | 可以（`kubeProxyReplacement=true`） |
     | 可观测 | 基本没有 | 流日志（企业版更全） | Hubble：按身份/标签看每条流、drop 原因 |
     | 运维复杂度 | 最低 | 中（BGP 需要和网络团队协作） | 较高（内核版本、eBPF 排障门槛） |
  2. **Calico 的规模要点**：默认节点间 BGP **full mesh**，连接数 O(n²)，官方建议百节点级以上改用 **Route Reflector**；数据存储用 Kubernetes API 时超过约 50 节点建议部署 **Typha** 给 Felix 做扇出缓存，减轻 apiserver watch 压力。看状态：`calicoctl node status`、`calicoctl get ippool -o wide`。
  3. **Cilium 的要点**：策略基于**身份（identity，由标签计算）**而不是 IP，Pod 重建换 IP 不用刷大量规则；安装时 `--set kubeProxyReplacement=true --set k8sServiceHost=<apiserver> --set k8sServicePort=6443`（替换 kube-proxy 后 agent 不能再靠 ClusterIP 找 apiserver）；内核版本要求明显高于另外两者。节点内调试命令现在叫 `cilium-dbg`（旧资料里的 `kubectl exec ... cilium service list` 在 1.15 起改名）。
  4. **选型（300 节点、自建机房、要隔离 + 可观测）**：Calico（BGP + RR，与机房交换机对接）或 Cilium（eBPF + Hubble）都合理；如果团队有内核/eBPF 能力且要 L7/FQDN 策略和流量可视化 → Cilium；若网络团队熟悉 BGP、想要最平稳的 iptables 路线 → Calico。Flannel 只适合不需要策略的小集群/实验环境——**后期补策略要换 CNI，换 CNI 基本等于重建 Pod 网络**，这是最贵的决定之一。
  5. **NetworkPolicy 语义要点**（与 kubernetes-questions.md Q15 互补）：策略是**加法（并集）**，没有显式 deny（原生 API）；一旦某个 Pod 被任一 Ingress 策略选中，它的入站就变成「默认拒绝 + 白名单」；Egress 同理——**写默认拒绝 Egress 时最常忘记放行 DNS**（到 `kube-system` 中 CoreDNS 的 UDP/TCP 53），结果全部服务「连不上」，其实是解析失败。`hostNetwork: true` 的 Pod 多数 CNI 不按 Pod 策略管。
  6. **验证策略真的生效**：
     - 先确认 CNI 支持：`kubectl get pods -n kube-system -o wide | grep -E 'calico|cilium|flannel'`，只有 Flannel 就不用往下查了。
     - 用一次性 Pod 做正反两个用例：`kubectl run t --rm -it --image=nicolaka/netshoot -n <ns> -- curl -m 3 http://<svc>:8080`，被拒应超时而非 `connection refused`。
     - 看执行点：Calico 在节点 `iptables-save | grep cali-` 能看到策略链；Cilium 用 `hubble observe --verdict DROPPED --namespace <ns>` 直接看到被哪条策略丢弃。
- **易错点 / 面试官关注**：
  - 「我写了 default-deny，安全了」——如果 CNI 是 Flannel，这条策略是摆设，而且没有任何报错。
  - 以为 Cilium 一定比 Calico 快——差异取决于数据面模式、内核和规模；Calico 也有 eBPF 数据面。
  - 只讲功能表，不讲**迁移成本**和**团队能力**（谁来排 BGP、谁来排 eBPF）。
- **延伸**：kubernetes-questions.md Q14（CNI 选型速答）、Q15（NetworkPolicy 默认语义）、Q34（eBPF/Hubble）；本指南安全域；cloud-security 模块零信任题

### Q33. 为什么 Pod 里访问外部域名比在节点上慢？`ndots:5` 和 search 域到底做了什么？CoreDNS 怎么扛住大集群？
- **难度**：🟡 中级
- **关键词**：CoreDNS, resolv.conf, ndots, search domain, NodeLocal DNSCache, conntrack, dnsConfig
- **概念速记**：
  - **search 域**：Pod 的 `/etc/resolv.conf` 默认有 `search <ns>.svc.cluster.local svc.cluster.local cluster.local`（外加节点自己的 search），让 `my-svc` 这种短名能被补全。
  - **ndots:5**：查询名里的点少于 5 个时，解析器**先依次拼 search 后缀查询**，全部 NXDOMAIN 后才查原名。
  - **NodeLocal DNSCache**：每节点一个 DaemonSet 缓存（常用监听地址 `169.254.20.10`），Pod 先问本机缓存，未命中再走 TCP 到 CoreDNS。
- **问题**：一个 Pod 请求 `api.example.com`，实际发出了多少个 DNS 查询？这会带来什么问题？你会怎么优化？
- **参考答案**：
  1. **放大效应**：`api.example.com` 只有 2 个点 < 5，解析器先查 `api.example.com.<ns>.svc.cluster.local`、`api.example.com.svc.cluster.local`、`api.example.com.cluster.local`（再加节点 search 域，如云上的 `*.internal`），全部 NXDOMAIN 后才查真名；且 glibc 默认 **A 和 AAAA 并行各发一次** → 一次外部调用可能变成 **8～10 个查询**，CoreDNS QPS 被放大数倍，延迟叠加。
  2. **为什么默认是 5**：要保证 `svc.ns.svc`、`pod-ip.ns.pod` 这类集群内名字和 StatefulSet 的 `web-0.nginx.ns.svc` 不用写全也能解析，是「集群内友好」与「外部名代价」的折中。
  3. **应用侧优化**：
     - 外部域名写成 **FQDN 带结尾点**：`api.example.com.` → 直接查，不走 search。
     - 按 Pod 调低 ndots：
       ```yaml
       spec:
         dnsConfig:
           options:
             - name: ndots
               value: "2"
       ```
       （集群内服务名仍可用 `svc.ns` 形式；`dnsPolicy` 保持 `ClusterFirst`。）
  4. **平台侧优化**：
     - 部署 **NodeLocal DNSCache**：命中率高时大部分查询不出节点；它到 CoreDNS 用 TCP，顺带避开 UDP conntrack 问题。
     - CoreDNS 扩副本（`cluster-proportional-autoscaler` 按节点/核数伸缩）并调 `cache` 插件 TTL；对内网域名用 `forward` / stub zone 指向内网 DNS。
     - 可选 CoreDNS `autopath` 插件（服务端替客户端走 search 链，需 `pods verified`，会增加 CoreDNS 内存与 apiserver watch）。
  5. **经典「DNS 偶发 5 秒超时」**：A/AAAA 两个 UDP 请求从同一 socket 几乎同时发出，经 kube-proxy DNAT 时 conntrack 插入竞争导致其一被丢，解析器等满 5 秒超时重试。缓解：NodeLocal DNSCache（最根本）、glibc 的 `options single-request-reopen`（**musl/Alpine 不支持**）、升级到修复了该竞争的较新内核。
- **易错点 / 面试官关注**：
  - 以为 `dnsPolicy: Default` 是「默认值」——它是**继承节点 resolv.conf**，Pod 会解析不了集群内服务；真正的默认是 `ClusterFirst`；`hostNetwork` Pod 要用 `ClusterFirstWithHostNet`。
  - Alpine 镜像里 `nslookup` 正常、应用解析失败——musl 与 glibc 对 search/ndots/AAAA 的处理不同。
  - 排查只看应用日志，不看 CoreDNS 指标（`coredns_dns_requests_total`、`coredns_dns_responses_total{rcode="NXDOMAIN"}`、`coredns_forward_request_duration_seconds`）。
- **延伸**：本域「ClusterIP 与 kube-proxy」题；kubernetes-questions.md Q8；本域排障套路；observability 模块（DNS 指标告警）

### Q34. 自建机房没有云 LB，`type: LoadBalancer` 一直 `<pending>`，怎么办？MetalLB L2、BGP 与 Cilium BGP/LB IPAM 怎么选？`externalTrafficPolicy` 又会影响什么？
- **难度**：🔴 高级
- **关键词**：LoadBalancer, MetalLB, L2 announcement, BGP, ECMP, Cilium LB IPAM, externalTrafficPolicy, 源 IP
- **概念速记**：
  - **LoadBalancer 类型只是「请求」**：K8s 自己不造 LB；云上由 cloud-controller-manager 调云 API，裸金属必须装 MetalLB / Cilium LB IPAM / kube-vip 等来**分配 IP 并让外部网络找到它**，否则 `EXTERNAL-IP` 永远 `<pending>`。
  - **L2 模式**：选一个节点用 ARP/NDP 应答该 VIP，相当于浮动 IP。
  - **BGP 模式**：节点作为 BGP speaker 向机房路由器通告 VIP（/32），路由器用 **ECMP** 把流量分摊到多个节点。
  - **externalTrafficPolicy**：`Cluster`（默认，任意节点接流量再转发，源 IP 被 SNAT 成节点 IP）/ `Local`（只有本机有后端的节点接流量，保留客户端源 IP）。
- **问题**：给出裸金属集群暴露 LoadBalancer 服务的方案对比，以及为什么开了 `externalTrafficPolicy: Local` 后有些节点的流量全挂、负载还不均？
- **参考答案**：
  1. **方案对比**：
     | 方案 | 原理 | 优点 | 代价 |
     |---|---|---|---|
     | MetalLB L2 | 一个节点应答 ARP，故障时由其他节点接管 | 不需要网络设备配合 | **单节点吞吐瓶颈**；故障切换要等 ARP 更新，秒级抖动 |
     | MetalLB BGP | 所有节点通告 VIP，路由器 ECMP | 真正多节点分担 | 要和网络团队配 BGP；节点增减时 ECMP 重新哈希会打断部分长连接 |
     | Cilium LB IPAM + BGP Control Plane | `CiliumLoadBalancerIPPool` 分配 VIP，BGP 资源通告 | 与 eBPF 数据面一体，可配合 kube-proxy replacement、DSR | 绑定 Cilium；版本间 API 有变化 |
     | Cilium L2 Announcements | 与 MetalLB L2 类似，基于 Lease 选主 | 无需 BGP | 同样单节点承载 |
  2. **配置要点**：MetalLB v0.13 起用 CRD（`IPAddressPool` + `L2Advertisement` / `BGPPeer` + `BGPAdvertisement`），旧的 ConfigMap 配置方式已废弃；Cilium 早期（1.10）的 BGP 是内嵌 MetalLB 实现，后来被 **BGP Control Plane** 取代，新版本用 `CiliumBGPClusterConfig` / `CiliumBGPPeerConfig` / `CiliumBGPAdvertisement`（旧的 `CiliumBGPPeeringPolicy` 已弃用）——看资料时要先对版本。验证：路由器上 `show ip bgp` / `ip route` 能看到 VIP 有多条 nexthop；集群侧 `cilium bgp peers` 或 MetalLB speaker 日志。
  3. **VIP 为什么 ping 不通**：eBPF/IPVS 只为 Service 的端口建了映射，ICMP 不在其中，不代表服务不可用——测试要用 `curl`/`nc`。
  4. **`externalTrafficPolicy` 的取舍**：
     - `Cluster`：流量打到任意节点，若本机没有后端就**再转发一跳**，并 SNAT 成节点 IP（否则回包不对称）→ 负载均匀，但**后端看不到真实客户端 IP**。
     - `Local`：只转发给本节点后端，**不 SNAT、保留源 IP、少一跳**；没有后端的节点会让 `healthCheckNodePort` 返回失败，云 LB / MetalLB BGP（会撤回通告）据此不把流量发过去。
     - 「有些节点挂、负载不均」的原因：外部 LB 若不做健康检查（或 L2 模式选中了一个没有后端的节点），流量就黑洞；ECMP 按节点均分而非按 Pod 均分 → 节点 A 有 3 个 Pod、节点 B 有 1 个时，B 上那个 Pod 承担一半流量。对策：配合 `topologySpreadConstraints` 让后端均匀分布、确认 LB 侧健康检查打到 `healthCheckNodePort`。
  5. **要源 IP 又要均衡的其它路径**：L7 入口用 `X-Forwarded-For` / PROXY protocol；Cilium 的 DSR 模式可在 `Cluster` 下保留源 IP（回包直接从后端节点返回）。
- **易错点 / 面试官关注**：
  - 以为装了 Ingress Controller 就不需要 LoadBalancer——Ingress Controller 自己的 Service 也得有外部入口。
  - L2 模式当成负载均衡——它只是高可用的浮动 IP。
  - 不知道 `Local` 依赖外部 LB 的健康检查，裸用 NodePort + `Local` 就会出现部分节点不通。
- **延伸**：本域「ClusterIP 与 kube-proxy」题；kubernetes-questions.md Q8（Service 四种类型）、Q10（Ingress 与 Service）；《从 Ingress 迁移到 Gateway API》域；network 模块 BGP / ECMP 题

### Q35. Pod 访问集群外部时源 IP 是什么？ip-masq-agent 解决什么问题？什么场景必须「不做 SNAT」或「固定出口 IP」？
- **难度**：🟡 中级
- **关键词**：SNAT, MASQUERADE, ip-masq-agent, nonMasqueradeCIDRs, natOutgoing, Egress Gateway, conntrack
- **概念速记**：
  - **MASQUERADE**：iptables 的一种 SNAT，把源地址改成出接口（节点）的 IP，回程靠 conntrack 还原。
  - **ip-masq-agent**：一个 DaemonSet，在 `nat` 表维护 `IP-MASQ-AGENT` 链：目的地址落在 `nonMasqueradeCIDRs` 里的流量 `RETURN`（保持 Pod IP），其余 `MASQUERADE`。
  - **Egress Gateway**：把某些 Pod 的出站流量引到指定节点、用固定 IP 出去（Cilium / Calico 都有实现），用于对端白名单。
- **问题**：数据库在机房另一个网段，防火墙按源 IP 白名单；集群 Pod 访问它时有时通有时不通。你怎么分析源 IP 的变化，又怎么设计？
- **参考答案**：
  1. **默认行为**：Pod IP 通常只在集群内可路由，所以访问「集群外」时 CNI 会做 MASQUERADE，源 IP 变成**所在节点的 IP**——Pod 漂到哪个节点，出口 IP 就变成哪个，这就是「有时通有时不通」：白名单里只有部分节点 IP。
  2. **谁来决定伪装与否**：
     - Calico：IPPool 的 `natOutgoing: true`；目的地在其它 IPPool 内则不伪装。
     - Cilium：`enableIPv4Masquerade`（推荐 eBPF masquerade），也可开 `ipMasqAgent.enabled` 用同样的 `nonMasqueradeCIDRs` 语义。
     - 通用：ip-masq-agent，ConfigMap 名 `ip-masq-agent`、键名 `config`，字段 `nonMasqueradeCIDRs`、`masqLinkLocal`、`resyncInterval`；验证 `iptables -t nat -L IP-MASQ-AGENT -n -v`。
  3. **三种设计选择**：
     - **把节点网段整体加白**：最简单，但等于任何 Pod 都能访问数据库，安全上粗糙。
     - **不做 SNAT、让 Pod IP 直接可路由**：Pod 网段通过 BGP 宣告给机房，或在 `nonMasqueradeCIDRs` 里加入对端网段——对端看到真实 Pod IP，可以做更细的审计；前提是回程路由也得指回集群。注意默认表只覆盖 RFC1918 + 链路本地等内网段：如果机房用的是 `100.64.0.0/10` 这类非常规地址，**一定要显式加进去**，否则会被意外伪装。
     - **Egress Gateway 固定出口 IP**：只让指定命名空间/标签的 Pod 从 1～2 个固定 IP 出去，白名单最精确；代价是出口节点成为瓶颈与单点，需要做 HA。
  4. **SNAT 的另一类故障**：大量短连接访问同一外部 `IP:port` 时，节点上 SNAT 源端口耗尽或 conntrack 表满（`dmesg` 里 `nf_conntrack: table full`），表现为随机连接超时。看 `conntrack -S` 的 `insert_failed`、`nf_conntrack_count` 与 `nf_conntrack_max`；对策是连接池/长连接、调大 conntrack、分散出口 IP。
- **易错点 / 面试官关注**：
  - 混淆入向与出向：`externalTrafficPolicy` 管的是**进来**的流量是否 SNAT，ip-masq-agent 管的是**出去**的流量。
  - 把 ip-masq-agent 的 ConfigMap 键名写错（不是 `config`）导致「配置不生效」。
  - 手册里的安装命令指向 `kubernetes/kubernetes` 仓库的 `cluster/addons` 路径，那是历史位置；现在以 `kubernetes-sigs/ip-masq-agent` 仓库和所用 CNI 的内置开关为准，且很多 CNI 已自带同等能力，不必再单独部署。
- **延伸**：上一题（入向源 IP）；本指南安全域（出口管控）；network 模块 NAT / conntrack 题；cloud-security 模块零信任出口题

**排障套路**（「服务 A 调不通服务 B」，由近及远逐层排除）：
1. **先定位是名字还是连通**：`kubectl run dbg --rm -it --image=nicolaka/netshoot -n <ns> -- bash`，在里面依次 `nslookup <svc>`、`curl -m 3 http://<svc>:<port>`、`curl -m 3 http://<podIP>:<targetPort>`。解析失败 → 第 2 步；直连 Pod 通而 Service 不通 → 第 3 步；直连 Pod 也不通 → 第 4 步。
2. **DNS**：`kubectl exec <pod> -- cat /etc/resolv.conf`（看 nameserver、search、ndots）；`kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide`；`kubectl -n kube-system logs -l k8s-app=kube-dns --tail=50`；有 Egress 默认拒绝策略时确认放行了到 CoreDNS 的 53/UDP+TCP。
3. **Service → Endpoints**：`kubectl get svc <svc> -o wide`、`kubectl get endpointslices -l kubernetes.io/service-name=<svc> -o wide`——为空就查 selector 与 Pod 标签、readiness；`targetPort` 是否与容器实际监听端口一致（`kubectl exec <pod> -- ss -lntp`）。节点上看转发规则：`iptables-save -t nat | grep <svc>`（iptables 模式）、`nft list table ip kube-proxy`（nftables 模式）、`ipvsadm -Ln`（IPVS 模式）、`kubectl -n kube-system exec ds/cilium -- cilium-dbg service list`（Cilium）。
4. **Pod 网络与策略**：`kubectl get networkpolicy -A`；Cilium 用 `hubble observe --to-pod <ns>/<pod> --verdict DROPPED`；Calico 看 `calicoctl node status`（BGP 邻居是否 Established）。在节点上 `ip route get <podIP>` 看下一跳，`tcpdump -ni any host <podIP>` 看包是否到达；overlay 再抓 `udp port 8472`（Flannel）或 `proto 4`（IPIP）。
5. **大包/偶发问题**：`ping -M do -s 1422 <podIP>` 测 MTU；`conntrack -S`、`dmesg | grep conntrack` 看 conntrack 丢包；`kubectl -n kube-system get pods -o wide | grep -E 'kube-proxy|calico|cilium|flannel'` 确认目标节点的网络组件没在 CrashLoop。
6. **外部入口**：`kubectl get svc <svc>` 的 `EXTERNAL-IP` 是否 `<pending>`（没有 LB 实现）；`externalTrafficPolicy: Local` 时检查有后端的节点与 LB 健康检查；从集群外 `curl -v` 而不是 `ping` VIP。

---

---

## 7. 从 Ingress 迁移到 Gateway API

**概念地图**：Gateway API 是 SIG-Network 维护的一组 **CRD**（不在 K8s 核心里，需要单独安装），用多个强类型资源替代单一 Ingress。

- 资源分层：`GatewayClass`（集群级，选择哪个控制器实现）→ `Gateway`（一个入口实例：地址 + 若干 `listeners`）→ `HTTPRoute` / `GRPCRoute` / `TLSRoute` / `TCPRoute` / `UDPRoute`（路由规则，经 `parentRefs` 挂到 Gateway 的某个 listener）→ `backendRefs`（通常是 Service）。
- 跨命名空间一律要求**双向握手**：Route 挂到别的命名空间的 Gateway 需要 listener 的 `allowedRoutes` 放行；Route 引用别的命名空间的 Service、Gateway 引用别的命名空间的证书 Secret 需要目标命名空间里有 `ReferenceGrant`。
- 角色分离：基础设施提供方管 GatewayClass，集群运维管 Gateway 与证书，应用团队管自己命名空间里的 Route。
- 稳定性靠两条轴：**发布通道**（standard / experimental）和**支持级别**（Core / Extended / Implementation-specific）；实现是否合格看 **conformance 报告**。状态全部写在对象的 `status.conditions`（`Accepted` / `Programmed` / `ResolvedRefs`）。
- 迁移的三个难点：注解与控制器全局配置不可直接翻译、新 Gateway 会拿到新的入口地址、各实现的默认行为（重定向、路径匹配、超时）并不完全一致。

### Q36. 一个请求从进入 Gateway 到命中某个 HTTPRoute，中间经过哪些「绑定」判断？HTTPRoute 不生效时怎么从 status 看出原因？
- **难度**：🟡 中级
- **关键词**：parentRefs, sectionName, allowedRoutes, hostname intersection, ReferenceGrant, Accepted, Programmed, ResolvedRefs, observedGeneration
- **概念速记**：
  - **Route attachment（路由附着）**：Route 通过 `parentRefs`（可用 `sectionName` 指定 listener）申请挂到 Gateway；Gateway 侧 listener 的 `allowedRoutes`（命名空间、Route 类型）决定是否接受。双方都同意才算挂上。
  - **hostname 交集**：listener 的 `hostname` 与 Route 的 `hostnames` 必须有交集，最终生效的是交集；没有交集则 Route 不会挂到该 listener。
  - **`Accepted` / `Programmed` / `ResolvedRefs`**：分别表示「语法语义合法并被控制器接受」「已下发到数据面」「引用的对象都存在且被允许引用」。
- **问题**：开发同学说「HTTPRoute 建好了，访问一直 404」。请按顺序讲你会检查哪些绑定条件，以及每种失败在 status 上长什么样。
- **参考答案**：
  1. **GatewayClass 是否被控制器认领**：`kubectl get gatewayclass` 看 `ACCEPTED` 是否为 `True`；`controllerName` 写错或控制器没装时 GatewayClass 不会被接受，下面的一切都不会发生。
  2. **Gateway 是否就绪**：`kubectl get gateway -n <ns>` 看 `PROGRAMMED` 和 `ADDRESS`；`kubectl get gateway <gw> -n <ns> -o yaml` 看 `status.listeners[]`——每个 listener 有自己的 conditions 和 `attachedRoutes` 计数，证书 Secret 引用失败会在对应 listener 上显示 `ResolvedRefs=False`（reason 如 `InvalidCertificateRef` / `RefNotPermitted`）。
  3. **Route 是否挂上**：`kubectl get httproute <r> -n <ns> -o yaml` 看 `status.parents[]`：
     - `Accepted=False, reason=NotAllowedByListeners`：listener 的 `allowedRoutes` 不放行该命名空间（默认 `from: Same`，只接受同命名空间的 Route）。
     - `Accepted=False, reason=NoMatchingListenerHostname`：listener hostname 与 Route hostnames 无交集。
     - `Accepted=False, reason=NoMatchingParent`：`sectionName`/`port` 指向不存在的 listener。
     - `ResolvedRefs=False, reason=RefNotPermitted`：跨命名空间引用 Service 缺 `ReferenceGrant`；`BackendNotFound`：Service 名或端口写错。
  4. **一个反直觉的坑**：如果 `parentRefs` 指向的 Gateway **根本不存在或不归任何控制器管**，Route 的 status 会是**空的**——控制器只更新「在自己范围内」的对象，它无法判断一个指向未知 Gateway 的 Route 是否属于自己。所以「status 为空」本身就是线索：检查 parentRefs 的名字、命名空间。
  5. **状态是否过期**：比较 `status.parents[].conditions[].observedGeneration` 与 `metadata.generation`，不一致说明控制器没处理最新版本（控制器卡住或对象出了它的管辖范围）。
  6. **全部 True 仍 404**：数据面层面——匹配优先级（更精确的 path / 更多 header 匹配优先，同等时按创建时间更早者优先）、是否被另一个 Route 以相同 hostname 抢先；用实现自带的工具看下发的配置（如 Envoy 系的 config dump）。
- **易错点 / 面试官关注**：
  - 用 `kubectl get httproute` 的表格判断成功——表格基本不展示 conditions，必须 `-o yaml` 或 `describe`（也可用 `gwctl`）。
  - 忘了 `allowedRoutes` 默认是 `Same`，跨命名空间挂 Route 必失败。
  - 把 `ReferenceGrant` 建在了**来源**命名空间——它必须建在**被引用对象所在的命名空间**。
- **延伸**：网络域「Ingress 与 Gateway API 区别」题；service-mesh 模块 Q18（角色模型）；本域排障套路

### Q37. 多团队共享一个 Gateway 时，怎么防止 A 团队的 HTTPRoute「劫持」B 团队的域名？角色分离在 RBAC 上具体怎么落地？
- **难度**：🔴 高级
- **关键词**：hostname hijacking, first-come-first-served, allowedRoutes selector, kubernetes.io/metadata.name, ValidatingAdmissionPolicy, ReferenceGrant 管控, ListenerSet, 64 listeners
- **概念速记**：
  - **冲突规则**：多个 Route 声明同一 hostname + 同一匹配条件时，控制器一般按**创建时间先到先得**；于是一个更早创建的 Route 只要在 `hostnames` 里**追加**别人的域名，就能把流量抢走。
  - **`kubernetes.io/metadata.name`**：apiserver 自动给每个 Namespace 打的、值等于命名空间名的标签，不能被用户随意改成别的值，适合做 `allowedRoutes` 选择器。
- **问题**：平台团队提供一个共享 Gateway，给 30 个业务团队用。请设计域名归属、RBAC 和准入策略，使「每个团队只能发布自己的域名」，并说明 Ingress 时代为什么更难做到。
- **参考答案**：
  1. **Ingress 时代的问题**：任何能在自己命名空间创建 Ingress 的人，都可以写任意 `host`，控制器把所有 Ingress 合并成一份配置——权限模型里没有「谁拥有哪个域名」的概念，只能靠控制器私有的准入或注解。
  2. **方案一：域名下放到 listener（适合域名少）**：每个域名一个 listener，`hostname: app-a.example.com`，`allowedRoutes.namespaces.from: Selector` 且选择器用 `kubernetes.io/metadata.name: team-a`。Route 写别的域名时与该 listener 无交集，挂不上。**不要用 `env=prod` 这类自定义标签做选择器**——谁能给命名空间打标签，谁就能把自己的命名空间加进白名单。
  3. **方案二：listener 不写 hostname、由准入限制 Route（适合域名多）**：单个 Gateway 最多 **64 个 listener**，域名多时改为一个通配 listener，再用 **ValidatingAdmissionPolicy**（或 Kyverno/Gatekeeper）校验「命名空间 X 的 HTTPRoute 只能声明匹配 `*.team-x.example.com` 的 hostnames」。实验通道的 **ListenerSet** 允许不拥有 Gateway 的团队自带 listener，同样需要准入限制它能声明的域名。
  4. **RBAC 三层模型**：
     | 角色 | 可写资源 |
     |---|---|
     | 基础设施/平台 | GatewayClass（集群级）、Gateway 所在的基础设施命名空间 |
     | 集群运维 | Gateway、证书 Secret、ReferenceGrant |
     | 应用团队 | 仅本命名空间的 HTTPRoute/GRPCRoute |
     应用团队**不应有** Gateway 和 ReferenceGrant 的写权限——ReferenceGrant 等于「允许别人引用我的 Service/Secret」，也应由准入策略限制哪些命名空间、哪些 kind 能创建它。
  5. **证书与「自助式」团队**：Ingress 时代很多团队在自己命名空间里自管证书（Ingress 上加 cert-manager 注解，`tls.secretName` 指向本命名空间 Secret）；而 Gateway API 里证书挂在 **listener** 上，属于 Gateway 所有者——这是 ingress-nginx 退役后迁移中最常见的摩擦。可选做法：平台统一管理通配证书（最简单，但团队失去自主）；每个团队一个 Gateway（自主性最好，代价是更多 LB 地址与代理实例）；在 Gateway 上为团队域名建 listener，用 ReferenceGrant 精确到 `name` 引用团队命名空间里的证书 Secret；或采用实验通道的 ListenerSet 让团队自带 listener。配合 cert-manager 的 Gateway 支持自动签发。
  6. **审计与可见性**：定期列出每个 Gateway 上已附着的 Route 与其 hostnames（`kubectl get httproute -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,HOSTS:.spec.hostnames`），对新增 hostname 告警。
- **易错点 / 面试官关注**：
  - 以为用了 Gateway API 就天然防劫持——只有在 `allowedRoutes`/准入策略配好时才成立，`from: All` + 无 hostname 的 listener 与 Ingress 一样危险。
  - 用可变的自定义标签做命名空间选择器。
  - 把 ReferenceGrant 当成无害对象随意授权。
- **延伸**：上一题；本指南安全域（RBAC、准入）；kubernetes-questions.md Q25、Q26；service-mesh 模块 Q18

### Q38. ingress2gateway 能自动转换什么、转换不了什么？用它做迁移时你会怎么跑、怎么复核？
- **难度**：🔴 高级
- **关键词**：ingress2gateway print, providers, emitters, notifications, configuration-snippet, controller ConfigMap, 冲突解决, experimental fields
- **概念速记**：
  - **provider → IR → emitter**：provider 读取 Ingress 和某个控制器的私有资源/注解（ingress-nginx、nginx、istio、kong、traefik、apisix、cilium、gce、openapi3 等）转成中间表示；emitter 输出标准 Gateway API 资源，或额外输出特定实现的扩展资源（如 Envoy Gateway 的 `BackendTrafficPolicy`、GKE 的 `HealthCheckPolicy`）。
  - **它不是注解复制器**：项目明确声明不会把注解原样搬到 Gateway API；翻译不了的会在输出里以通知（notification）的形式报告。
- **问题**：你们有 400 个 ingress-nginx 的 Ingress，大量使用注解。说明 ingress2gateway 的用法、能覆盖的范围、覆盖不了的部分，以及你如何证明转换前后行为一致。
- **参考答案**：
  1. **用法**（v1.x）：
     ```bash
     # 从集群读取（使用当前 kubeconfig）
     ingress2gateway print --providers=ingress-nginx -A > gw-draft.yaml
     # 从导出的清单读取，可重复传多个文件/目录
     kubectl get ingress -A -o yaml > ingress.yaml
     ingress2gateway print --providers=ingress-nginx --input-file=ingress.yaml \
       --emitter=envoy-gateway -o yaml > gw-draft.yaml
     ```
     `--allow-experimental-gw-api` 会输出实验通道字段；`--ingress-nginx-ingress-class` 选择要转换的 IngressClass（默认 `nginx`）。手册里 `kubectl get ingress -o yaml | ingress2gateway --gateway-class-name=prod` 的写法与现行 CLI 不符，以项目 README 为准。
  2. **基础映射**：`ingressClassName` → Gateway 的 `gatewayClassName`；每个 `tls[].hosts` → 一个 HTTPS listener（443，`Terminate`，`certificateRefs` 指向原 `secretName`）；每个不同的 `rules[].host` → 一个 HTTP listener + 同 hostname 的 HTTPRoute；`Prefix` → `PathPrefix`，`Exact` → `Exact`；`defaultBackend` → 无 hostname 的 listener + catch-all Route。多个 Ingress 冲突时按**创建时间最早者优先**，后来者报错。
  3. **能翻译的 ingress-nginx 注解**（随版本增加）：canary（权重 / by-header / cookie）、`rewrite-target`、永久/临时重定向与 `ssl-redirect`、请求头改写、超时、body size、`backend-protocol`（gRPC）、`use-regex`、CORS、来源 IP 白/黑名单、后端 TLS（转为 `BackendTLSPolicy`）、ssl-passthrough（转为 TLSRoute）。
  4. **翻译不了或只能部分翻译的**（迁移工作量的大头）：
     - `configuration-snippet` / `server-snippet` 这类直接注入 NGINX 配置的注解——Gateway API 没有、也不应该有对应物，需要逐条理解意图后改写为实现方的 Policy 或下沉到应用。
     - 外部认证（`auth-url` 等）、限流（`limit-rps` 等）、WAF/ModSecurity、自定义 Lua——落到实现方的扩展资源（如 SecurityPolicy、RateLimit 类 Policy），不可移植。
     - **控制器全局 ConfigMap** 里的行为（默认超时、`use-forwarded-headers`、真实 IP 处理、日志格式、HSTS 等）——它们根本不在 Ingress 对象上，工具看不到，必须单独盘点。
     - 正则与路径语义差异：ingress-nginx 的 `ImplementationSpecific` 在开启 regex 时按正则匹配，Gateway API 的 `RegularExpression` 匹配属于 Implementation-specific 支持级别，各实现的正则方言不同。
  5. **复核与证明一致**：
     - 把工具输出的通知清单变成待办表，每条「unsupported/unparsed」都要有处理结论。
     - 从现网访问日志抽取真实请求（host、path、header、方法）组成**黄金用例集**，分别打旧入口和新入口，对比状态码、重定向 `Location`、关键响应头和后端命中——差异即缺陷。
     - 输出的 YAML 进 Git 走评审，按命名空间分批，而不是一次性 apply 400 个。
- **易错点 / 面试官关注**：
  - 认为「工具跑完没报错就迁完了」——snippet 和全局 ConfigMap 恰恰是工具看不见的。
  - 不区分 Core 字段与实现扩展资源，导致迁移后又被某个实现锁定。
  - 没有行为对比测试，只做 YAML 对比。
- **延伸**：service-mesh 模块 Q19（双跑 + DNS 灰度切流）、Q20（实现选型）；下一题；cicd-iac 模块（配置评审与分批发布）

### Q39. 制定一份生产迁移计划：CRD 怎么管、新旧入口如何并行、怎么切流和回滚、什么时候算迁完？
- **难度**：🔴 高级
- **关键词**：Gateway API CRD, standard/experimental channel, server-side apply, 双跑, 新入口地址, external-dns, cert-manager, 回滚, ingress-nginx 退役
- **概念速记**：
  - **CRD 归属**：Gateway API 的 CRD 是集群级共享资源，可能由多个实现（网关、网格、CNI）同时依赖；谁来安装、升级哪个版本必须有唯一负责人。
  - **通道保护**：官方安装包带有 ValidatingAdmissionPolicy，防止把 experimental CRD 覆盖到 standard 上，并阻止未加注解地使用实验字段。
- **问题**：ingress-nginx 项目已宣布退役（官方博客 2025 年 11 月公告，2026 年 3 月后停止维护），公司需要在一个季度内把核心集群的入口迁到 Gateway API。请给出分阶段计划和每阶段的退出标准。
- **参考答案**：
  1. **阶段 0：盘点**：`kubectl get ingress -A -o yaml` 导出全部对象；统计注解使用频次（`jq` 聚合 `.metadata.annotations` 的键）；导出控制器全局 ConfigMap 与启动参数；梳理域名、证书、外部 DNS 与上游 LB/WAF 的依赖。退出标准：每个注解与全局配置都有「标准字段 / 实现扩展 / 应用改造 / 废弃」四选一的结论。
  2. **阶段 1：选实现与装 CRD**：按 conformance 报告与所需 Extended 特性挑实现（见下一题）；CRD 由平台团队统一安装：
     ```bash
     kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/<version>/standard-install.yaml
     kubectl get crd | grep gateway.networking.k8s.io
     ```
     默认只用 **standard 通道**；若某实现的 Helm chart 自带 CRD，关掉其 CRD 安装，避免多个 chart 互相覆盖版本。新版本里 `ReferenceGrant` 已是 `v1`，老资料中的 `v1beta1` 写法注意按集群 CRD 版本调整。
  3. **阶段 2：双跑**：新建 Gateway（会拿到**新的 LB 地址**），用 ingress2gateway 草稿 + 人工补齐生成 Route；新旧入口指向同一批 Service。确认 cert-manager、external-dns 等集成已改为从 Gateway/HTTPRoute 读取（否则证书不续签、DNS 不更新）。用黄金用例集对新入口逐域名验证。退出标准：行为差异清零或被签字接受。
  4. **阶段 3：切流**：按域名、从低风险到高风险，用 DNS 权重或上游 LB 权重 1% → 10% → 50% → 100%，提前把 TTL 调低；同步把监控/告警/仪表盘切到新数据面的指标（指标名、标签和日志格式都会变）。
  5. **回滚**：在旧 Ingress 删除前，回滚只是把权重调回旧入口；因此**旧控制器至少保留到一个完整业务周期后**再下线。
  6. **阶段 4：收尾**：删除旧 Ingress 与控制器，回收旧 LB 地址；用准入策略禁止新建 `Ingress`（或仅允许特定 IngressClass），避免「迁完又长回来」；更新 runbook 与新人文档。
  7. **低风险捷径**：若选定的实现同时支持 Ingress 和 Gateway API，可先让它接管现有 Ingress（换控制器但不换 API），再逐步把对象改写为 Route——把「换数据面」和「换 API」两个风险拆开。
- **易错点 / 面试官关注**：
  - 忽略 CRD 所有权，网格和网关各装一版 CRD，升级时互相覆盖。
  - 忘了周边集成（cert-manager、external-dns、WAF、监控）也要迁。
  - 没有「禁止新建 Ingress」的收尾动作。
- **延伸**：上一题；service-mesh 模块 Q19（DNS 灰度切流细节）；sre-reliability 模块（变更管理与回滚）；cicd-iac 模块（GitOps 管理 CRD）

### Q40. Gateway API 的发布通道、支持级别和 conformance 报告分别是什么？如何据此在多个实现里做选型？
- **难度**：🟡 中级
- **关键词**：standard channel, experimental channel, Core, Extended, Implementation-specific, conformance profile, Gateway profile, Mesh profile, GAMMA
- **概念速记**：
  - **发布通道**：standard 只含已毕业（GA/Beta）的资源与字段，承诺向后兼容；experimental 额外包含 alpha 资源和新字段，可能有破坏性变更甚至被移除。新特性先进 experimental，长期没有进展会被自动丢弃。
  - **支持级别**：Core（所有实现都应支持，可移植）、Extended（可移植但非所有实现都支持，支持的实现语义必须一致）、Implementation-specific（不可移植、无 conformance 测试）。
  - **Profile**：Gateway profile（南北向入口）与 Mesh profile（东西向，GAMMA：把 HTTPRoute 挂到 Service 上）。
- **问题**：团队在 Envoy Gateway、Istio、Cilium、NGINX Gateway Fabric 之间犹豫。你如何用 Gateway API 自身的机制来做客观比较？
- **参考答案**：
  1. **先列需求再映射到支持级别**：例如「按 header 路由、权重灰度」是 HTTPRoute Core；「URL 重写、请求镜像、后端 TLS、GRPCRoute」多为 Extended；「限流、外部认证、WAF」属于实现扩展。需求落在 Core 越多，越不容易被锁定。
  2. **看 conformance 报告而不是宣传页**：官方实现列表把实现分为 **Conformant**（在最近两个版本之一，对至少一个 Profile + Route 类型通过全部 Core 测试，且通过其声称的全部 Extended 特性）、**Partially Conformant**、**Stale**；报告里列出了具体通过了哪些 Extended 特性。核对「我需要的 Extended 特性」是否都在报告里。
  3. **可以自己跑测试验证**（在测试集群）：
     ```bash
     go test ./conformance -run TestConformance -args \
       --gateway-class=<your-class> --supported-features=Gateway,HTTPRoute
     ```
     使用会强制执行 NetworkPolicy 的 CNI 时，可能需要额外放行策略才能让测试流量到达。
  4. **其它选型维度**：是否同时需要 Mesh profile（统一南北/东西向路由 API）；数据面（Envoy / NGINX / eBPF+Envoy）与团队熟悉度；扩展 Policy 的成熟度；支持的 Gateway API 版本（各实现会说明支持到哪个 bundle 版本）；控制面规模表现和多租户隔离方式（每个 Gateway 一套独立代理，还是共享代理）。
  5. **对使用者的约束**：生产默认只装 standard 通道；确需实验字段时明确记录，并接受未来升级可能需要改清单。
- **易错点 / 面试官关注**：
  - 把「支持 Gateway API」当成二元属性——关键是支持哪个版本、哪个 Profile、哪些 Extended 特性。
  - 生产集群装 experimental CRD 却不知道其兼容性没有承诺。
  - 混淆 Gateway API（K8s 路由 API 规范）与「API 网关」产品（鉴权、计费、开发者门户等）——前者可以由后者实现，但不是一回事。
- **延伸**：service-mesh 模块 Q20（Nginx Ingress / Istio Gateway / Envoy Gateway 选型）；《服务网格与 mTLS》域；本指南 AI 原生域（Gateway API Inference Extension）

**排障套路**（Gateway API 路由不生效 / 迁移后 404、503）：
1. **CRD 与控制器**：`kubectl get crd | grep gateway.networking.k8s.io`（版本是否为预期 bundle）；`kubectl get gatewayclass`（`ACCEPTED=True`）；控制器 Pod 是否正常、日志里有无 CRD 版本不匹配报错。
2. **Gateway**：`kubectl get gateway -A`（`PROGRAMMED`、`ADDRESS`）；`kubectl get gateway <gw> -n <ns> -o jsonpath='{range .status.listeners[*]}{.name}{"\t"}{.attachedRoutes}{"\t"}{.conditions[*].reason}{"\n"}{end}'` 逐 listener 看附着数与原因；`ADDRESS` 为空先查 LoadBalancer Service（见网络域裸金属 LB 题）。
3. **Route**：`kubectl get httproute <r> -n <ns> -o yaml` 看 `status.parents[].conditions`；status 为空 → 查 `parentRefs` 名称/命名空间；`NotAllowedByListeners` → 查 `allowedRoutes`；`RefNotPermitted` → 在**目标命名空间**补 `ReferenceGrant`；比对 `observedGeneration` 与 `metadata.generation`。
4. **后端**：`kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>` 确认有就绪端点；Route 里 `port` 是 **Service 端口**而不是容器端口。
5. **数据面**：带 Host 头直打新入口做 A/B 对比：`curl -sv -H 'Host: app.example.com' http://<新地址>/path` 与旧入口逐条比较状态码与 `Location`；HTTPS 用 `curl --resolve app.example.com:443:<新地址> https://app.example.com/`；必要时查看实现的代理配置转储与访问日志中的路由名。
6. **周边**：证书未签发看 cert-manager 的 `Certificate` / `CertificateRequest`；DNS 未更新看 external-dns 是否开启了 Gateway 相关 source。

---

---

## 8. 服务网格与 mTLS（K8s 视角）

**概念地图**：本域只讨论服务网格「落在 Kubernetes 上」的部分——它用哪些 K8s 机制实现、改变了 Pod 和节点的什么、给集群容量和排障带来什么；Istio 的 xDS、Envoy 内部与流量治理细节见 service-mesh 模块。

- **为什么要 mTLS**：同时提供**身份认证**（双方证明自己是谁）、**机密性**（防窃听）、**完整性**（防篡改），是零信任和合规（如 FIPS、内部安全基线）的常见硬要求。在 K8s 里身份通常由 **ServiceAccount** 推导（SPIFFE ID：`spiffe://<trust-domain>/ns/<ns>/sa/<sa>`），而不是 IP。
- **四种落地方式**：应用自己做（cert-manager / SPIRE 发证 + 改代码）→ sidecar 网格（每 Pod 一个代理，经 mutating webhook 注入）→ 节点级 / ambient 网格（每节点 ztunnel 做 L4 mTLS，按需 waypoint 做 L7）→ CNI 加密（WireGuard / IPsec，**不是 mTLS**，身份是节点而不是工作负载）。
- **网格依赖的 K8s 机制**：Mutating Admission Webhook（注入）、init 容器或 CNI 插件（流量劫持规则）、DaemonSet（节点代理）、Gateway API（入口与 waypoint）、ServiceAccount（身份）、原生 sidecar 容器（启动/退出顺序）。
- **代价**：每 Pod 的额外 requests（影响调度容量与 HPA）、额外跳数带来的延迟、控制面推送开销、升级时是否需要重启业务 Pod。

### Q41. 「我只想让集群内所有流量 mTLS，但不要网格的复杂度」——有哪些方案？WireGuard / IPsec / NetworkPolicy / Cilium 的 Mutual Authentication 能算 mTLS 吗？
- **难度**：🔴 高级
- **关键词**：mTLS, 零信任, SPIFFE, cert-manager, SPIRE, WireGuard, IPsec, Mutual Authentication, PERMISSIVE→STRICT 迁移
- **概念速记**：
  - **mTLS**：客户端也出示证书并被服务端校验的 TLS；三要素是认证、机密性、完整性，且身份绑定到**工作负载**。
  - **节点级加密（WireGuard/IPsec）**：节点之间的隧道加密，身份是节点；同一节点上的 Pod 间流量、以及「哪个工作负载发的」都不在其保证范围内。
  - **Cilium Mutual Authentication**：受 mTLS 启发、借助 SPIRE 身份在带外完成双方认证，但数据面本身**不是 TLS**；需要机密性时还得叠加 WireGuard/IPsec。
- **问题**：安全团队要求「集群内东西向流量全部 mTLS」，平台团队不想引入全功能网格。请比较可选方案，给出推荐与迁移路径。
- **参考答案**：
  1. **自己做（证书 + 改应用）**：用 cert-manager（含 csi-driver）或 SPIRE 发证。难点不在发证而在落地：集群无法原子切换，过渡期明文与 TLS 并存怎么处理；如何确认**所有**入口出口都走了 TLS；各语言的对端校验逻辑是否一致；证书轮换有没有每个应用都实现（证书过期是经典的凌晨事故）；第三方软件根本改不了。适合要求非常精确、工程能力很强的组织，是**最后选项**。
  2. **sidecar 网格（Istio / Linkerd）**：不改代码，代理自动发证、轮换、校验；关键优势是**迁移期自动兼容明文与 mTLS**（Istio 的 PERMISSIVE），全部纳管后再收紧为 STRICT。这是目前生产中最主流的做法；代价是它附带大量 mTLS 以外的功能和资源开销。
  3. **ambient / 节点级网格**：为「只要 mTLS」这一诉求专门设计，每节点 ztunnel 负责 L4 mTLS 与基于身份的 L4 授权，默认不改变 HTTP 语义；有公开测试显示在只用 mTLS 的场景下资源消耗可降到 sidecar 方案的极小比例、额外延迟显著降低——但这是「网格开销」的减少，不是应用整体变快，收益大小取决于应用本身的延迟量级。以后需要 L7 再按命名空间加 waypoint。
  4. **CNI 方案**：NetworkPolicy 只是 L3/L4 访问控制，既不加密也不认证；WireGuard/IPsec 提供节点间加密，满足「链路加密」但不满足「工作负载级双向认证」；Cilium Mutual Authentication 提供认证但不是 TLS。若需求原文就是「mutual TLS」（合规条文常这样写），这些都不达标；若需求是「传输加密 + 访问控制」，它们可能够用——**先澄清需求的真实措辞**。
  5. **推荐**：只要 mTLS → ambient 起步；已有 sidecar 网格或很快需要 L7 治理 → sidecar；两者都不接受 → CNI 加密 + NetworkPolicy，并明确告知安全团队它与 mTLS 的差距。
  6. **迁移路径（以 Istio 为例）**：分命名空间纳管 → 全局 PERMISSIVE 观察（看指标中连接是否已是 mTLS）→ 逐命名空间 `PeerAuthentication` STRICT → 用 `AuthorizationPolicy` 基于 SA 身份做最小授权 → 监控证书轮换与签发失败。
- **易错点 / 面试官关注**：
  - 把「开了 WireGuard」等同于「实现了 mTLS」。
  - 只谈加密不谈**身份**：mTLS 真正的价值是让授权基于工作负载身份（SA）而不是 IP。
  - 忽略过渡期：没有 PERMISSIVE 阶段就直接 STRICT，未纳管的客户端全部断连。
- **延伸**：service-mesh 模块 Q7（PeerAuthentication STRICT/PERMISSIVE）、Q8（SPIFFE/SVID 证书轮换）、Q14（ambient 架构）；网络域「CNI 选型与 NetworkPolicy」题；本指南安全域；cloud-security 模块零信任题

### Q42. sidecar 模式和 ambient 模式分别动了 Kubernetes 的哪些东西？对 Pod 规格、Job、节点维护和升级有什么不同影响？
- **难度**：🔴 高级
- **关键词**：mutating webhook, istio-injection, istio-init, istio-cni, native sidecar, restartPolicy: Always, ztunnel DaemonSet, istio.io/dataplane-mode, waypoint, Gateway API
- **概念速记**：
  - **sidecar 注入**：命名空间打标签（`istio-injection=enabled` 或修订版标签 `istio.io/rev=<rev>`）后，Pod 创建时 mutating webhook 改写 Pod 规格，加入代理容器和流量劫持（`istio-init` init 容器写 iptables，或由 istio-cni 节点插件完成，免去 `NET_ADMIN` 权限）。
  - **原生 sidecar 容器**：`initContainers` 中设置 `restartPolicy: Always` 的容器，先于业务容器启动、在业务容器退出后才停止，并且不阻塞 Job 完成（1.29 起默认启用，1.33 GA）。
  - **ambient 纳管**：命名空间打 `istio.io/dataplane-mode=ambient`，**不修改 Pod 规格**；istio-cni 在 Pod 的网络命名空间内配置重定向，把流量交给本节点的 ztunnel（DaemonSet）；waypoint 本身是一个 `gatewayClassName: istio-waypoint` 的 Gateway API 资源，用 `istio.io/use-waypoint` 标签让服务走它。
- **问题**：从 K8s 运维的角度，对比两种模式在 Pod 规格、批处理任务、启动顺序、节点排空、网格升级上的差异，并说明各自的典型故障。
- **参考答案**：
  1. **Pod 规格与权限**：sidecar 模式每个 Pod 多一个容器（加上 init 容器），`kubectl get pod` 显示 `2/2`；若用 `istio-init`，Pod 需要 `NET_ADMIN`/`NET_RAW`，与严格的 Pod Security（restricted）冲突——生产更推荐 istio-cni。ambient 模式 Pod 规格不变，安全基线更容易满足。
  2. **启动/退出顺序**：传统 sidecar 是普通容器，业务进程可能在代理就绪前发请求而失败、Job 主容器结束后代理不退出导致 Job 永不完成。缓解手段曾是 `holdApplicationUntilProxyStarts` 和 Job 结束时调用代理的退出接口；原生 sidecar 从机制上解决了这两个问题（新版本 Istio 可使用原生 sidecar 方式注入）。ambient 没有这类问题，但要注意 Pod 终止时连接排空的行为与 sidecar 不同（作者专门写过 ambient 终止行为的分析）。
  3. **资源与调度**：sidecar 的 requests 计入每个 Pod，1000 个 Pod 就是 1000 份代理预留；ambient 的开销集中在每节点 ztunnel 与按需的 waypoint Deployment。
  4. **节点维护**：sidecar 的故障域是单 Pod；ztunnel 是节点级组件，它异常会影响整个节点上已纳管 Pod 的流量——节点排空和 ztunnel 升级要按节点滚动，并监控 ztunnel 就绪。
  5. **升级**：sidecar 网格升级数据面需要**重启业务 Pod**才能换上新代理（常用修订版 `istio.io/rev` 金丝雀升级控制面，再按命名空间滚动重启）；ambient 升级 ztunnel 不需要改业务 Pod 规格，但要处理节点上长连接的切换。
  6. **典型故障**：
     - 注入失败：命名空间标签缺失、webhook 的 `namespaceSelector` 不匹配、webhook 服务不可达且 `failurePolicy` 导致 Pod 创建被拒（`kubectl get mutatingwebhookconfiguration` 查看）。
     - 劫持失效：istio-cni DaemonSet 未在新节点就绪就调度了业务 Pod → 流量绕过代理或 Pod 起不来。
     - ambient 下服务没有经过 waypoint：没给服务/命名空间打 `istio.io/use-waypoint`，L7 策略「不生效」。
- **易错点 / 面试官关注**：
  - 只会说「ambient 更省资源」，说不出它对 Pod 规格、权限、升级流程的具体影响。
  - 不知道原生 sidecar 容器是 K8s 自身的特性，任何 sidecar 模式（日志、代理）都能受益。
  - 认为 sidecar 升级控制面就完成了全部升级（数据面还在旧版本）。
- **延伸**：service-mesh 模块 Q5（注入与 iptables）、Q14（ambient 取舍）、Q23（启动/停止顺序）；本指南 Pod 生命周期域；kubernetes-questions.md Q43（webhook 风险）、Q27（Pod 安全）

### Q43. 怎么调试跑在 Kubernetes 里的微服务？proxy、sidecar、服务网格三类工具各解决什么问题？
- **难度**：🟡 中级
- **关键词**：kubectl debug, ephemeral container, port-forward, Telepresence, mirrord, dev container, istioctl analyze, istioctl proxy-config, ztunnel-config, 分布式追踪
- **概念速记**：
  - **proxy 模式**：在本地与集群之间建立双向代理（如 Telepresence），让本地进程能访问集群服务、并把集群流量拦截到本地进程。
  - **sidecar / dev 容器模式**：把 Pod 的业务容器替换为开发镜像，并注入同步代码的辅助容器（如 Nocalhost），在集群内「热改热跑」。
  - **服务网格模式**：所有服务都有代理时，可以获得全局的指标、拓扑、访问日志与分布式追踪，适合定位「哪一跳慢/错」。
- **问题**：一个下单链路涉及 8 个服务，测试环境偶发 503。请给出从「单个 Pod」到「整条链路」的调试工具箱，并说明每种工具的边界。
- **参考答案**：
  1. **K8s 原生手段（先用）**：
     - `kubectl logs <pod> -c <container> --previous`、`kubectl describe pod`、`kubectl get events --sort-by=.lastTimestamp`。
     - 镜像里没有调试工具时用临时容器：`kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>`（共享目标容器的进程命名空间）；需要改启动参数复现时用 `kubectl debug <pod> --copy-to=<pod>-dbg --container=<c> -- sh` 复制一个副本；节点问题用 `kubectl debug node/<node> -it --image=busybox`。
     - `kubectl port-forward svc/<svc> 8080:80` 本地直连单个服务。
  2. **proxy 模式**：Telepresence（或同类的 mirrord）让本地 IDE 里的进程「仿佛在集群里」：能解析集群 DNS、读到 Pod 的环境变量与挂载，还能拦截某个服务的流量到本地断点。边界：需要在集群里装代理组件、受网络环境限制（VPN/隧道可能建不起来）、多人共用环境时要按 header 做个人拦截以免影响他人。
  3. **sidecar/dev 容器模式**：在集群里直接替换开发镜像并同步代码，免去「构建镜像 → 推送 → 发布」的循环；适合依赖多、本地难以复刻的服务。边界：一次只调一个服务，需要命名空间隔离与权限管控（不要给开发者集群 admin）。注意其中一些工具已不再活跃，选型前确认维护状态。
  4. **服务网格模式（看全链路）**：
     - `istioctl analyze -n <ns>`：静态检查配置错误（端口命名、缺失的目标规则等）。
     - `istioctl proxy-config cluster|listener|route|endpoint <pod> -n <ns>`：看该 Pod 的代理实际收到的配置；`istioctl proxy-config secret <pod>` 看证书是否加载且未过期。
     - `istioctl x describe pod <pod>`：汇总该 Pod 受哪些路由/策略影响。
     - ambient 下用 `istioctl ztunnel-config workloads` 看节点 ztunnel 认识的工作负载。
     - 访问日志的响应标志（如上游连接失败、无健康上游）+ 分布式追踪定位是哪一跳返回 503，Kiali 看拓扑与错误率。
  5. **把三者串起来**：网格指标/追踪先确定「哪个服务、哪一跳」→ K8s 原生手段看该 Pod 与 Endpoints → 需要改代码复现时再用 proxy 或 dev 容器把那个服务拉到本地/开发镜像里调。
- **易错点 / 面试官关注**：
  - 一上来就 `exec` 进生产 Pod 装工具——优先临时容器，且要审计。
  - 引入网格只为调试——网格的可观测性是附带收益，代价要按全局评估。
  - 旧资料的过时说法：早期文章称「自动注入要先用 Helm 发布应用」，实际是命名空间标签 + mutating webhook；Linkerd 1.x 的 Java 实现早已被 Linkerd2（Go 控制面 + Rust 代理）取代。
- **延伸**：service-mesh 模块 Q17（503 排查顺序）；本指南排障方法论域、可观测性域；kubernetes-questions.md Q23（kubectl 调试）

### Q44. 「Podless Kubernetes」和「脱离 Kubernetes 运行的 Istio Gateway」这两个实验说明了什么？什么时候值得把网关或网格能力放到 K8s 之外？
- **难度**：⚫ 资深
- **关键词**：k3s, ztunnel 替代 kube-proxy, DNS proxy, 单二进制, Istiod file config source, ServiceEntry, 控制面与 apiserver 解耦
- **概念速记**：
  - **Podless 实验**：在 k3s 基础上把 Istiod、istio-cni、ztunnel 直接编译进单个二进制，关掉 kube-proxy、CoreDNS、servicelb、traefik、local-storage、metrics-server 等组件，集群里除了业务 Pod 一个系统 Pod 都没有，Service 转发、DNS 和 mTLS 全由 ztunnel 承担（作者明确标注为实验，勿用于生产）。
  - **K8s 之外的 Istio Gateway**：Istiod 的 `configSources` 指向本地文件目录（`fs://...`）而非 apiserver，用 docker-compose 跑 Istiod + 网关，配置写成 Gateway / VirtualService / ServiceEntry 文件，改文件即热生效。
- **问题**：从这两个实验出发，讨论 K8s 中哪些组件是「必需」的、哪些只是某种实现；以及在边缘、VM 或混合环境里，把网关/网格能力放到 K8s 之外的收益与代价。
- **参考答案**：
  1. **组件边界的启示**：kube-proxy 和 CoreDNS 是「Service 抽象」和「名字解析」的**一种实现**，不是 API 本身——Cilium（eBPF）和 ztunnel 都能接管 Service 转发，网格的 DNS 代理能接管解析。面试中能区分「API/契约」与「实现」，是判断能否安全替换组件的前提（替换后谁负责 ClusterIP、NodePort、会话保持、`internalTrafficPolicy` 等语义要逐条核对）。
  2. **单体化的取舍**：组件拆分利于大规模、独立升级与故障隔离；但对小规模、IoT/边缘场景，运维多个微服务本身就是负担——这正是 k3s 打包成单二进制、Istio 当年合并控制面组件为 istiod 的原因。代价是故障域合并（一个进程挂了，网络、DNS、mTLS 一起挂）和升级耦合。
  3. **控制面与 apiserver 解耦**：Istiod 本质是「配置源 → xDS」的翻译器，配置源可以是 apiserver，也可以是文件。这让同一套网关配置模型可用于没有 K8s 的环境（边缘站点、单机、VM 群），服务发现靠 ServiceEntry（`resolution: DNS`）而不是 K8s Service。
  4. **什么时候值得放到 K8s 外**：
     - 入口必须部署在 K8s 集群之外（DMZ、边缘 PoP、裸机前置层），又希望与集群内网关用**同一配置模型与同一套代理**，减少 nginx + Envoy 双栈的认知负担。
     - VM 与容器混布的过渡期，需要统一的身份与 mTLS（Istio 的 VM 接入是正式支持路径，比文件配置源更适合生产）。
  5. **代价**：失去 K8s 的声明式对象、RBAC、准入、status 反馈与 Operator 生态；配置分发、证书、高可用、升级都要自己解决；文件配置源模式在官方文档中没有作为支持路径记录，生产使用要自担风险。
- **易错点 / 面试官关注**：
  - 把实验当成推荐架构——要明确「教学/思考价值」与「生产可用」的区别。
  - 只说「可以替代 kube-proxy」，不讨论替代后的语义兼容与故障域。
  - 认为服务网格必须依赖 K8s——控制面只依赖一个配置源和服务发现源。
- **延伸**：网络域「CNI 选型」题（kube-proxy replacement）；本指南集群架构域（组件职责）；service-mesh 模块 Q25（K8s 与 VM 混布迁移）、Q22（多集群）

### Q45. 怎么量化服务网格对集群容量、HPA 和延迟的影响？给出一个上线前的评估方法。
- **难度**：🔴 高级
- **关键词**：sidecar requests, 调度容量, HPA Resource vs ContainerResource, p99 延迟, 控制面推送, discoverySelectors, Sidecar 资源, 基准测试
- **概念速记**：
  - **sidecar 的容量税**：代理容器的 requests 计入每个 Pod，直接减少节点能放下的 Pod 数（Istio 默认代理 requests 为 100m CPU / 128Mi，常按实际调整）。
  - **HPA 的口径**：`type: Resource` 的 CPU 利用率是按 Pod 内**所有容器**的用量与 requests 之和计算的；`type: ContainerResource` 可以只看业务容器。
- **问题**：一个 2000 Pod 的集群准备上 sidecar 网格，老板问「要多花多少钱、会慢多少」。你怎么回答，又怎么验证？
- **参考答案**：
  1. **静态估算（调度容量）**：额外预留 ≈ Pod 数 × 代理 requests（例：2000 × 100m = 200 核 CPU、2000 × 128Mi ≈ 250Gi 内存的预留），再加控制面副本与入口网关；对比 ambient：每节点一个 ztunnel + 按需 waypoint，预留通常低一个数量级。注意这是 requests（调度预留），真实用量取决于 QPS 和连接数，要实测。
  2. **HPA 的隐性变化**：引入 sidecar 后，Pod 级 CPU 利用率的分子分母都变了——代理 CPU 低而 requests 固定时会**拉低**利用率导致扩容变慢，代理繁忙时则相反。对业务容器使用 `ContainerResource` 指标，或重新校准目标值。VPA/requests 推荐也要分别看业务容器与代理容器。
  3. **延迟**：sidecar 模式每次调用经过「客户端代理 + 服务端代理」两跳，增加的主要是尾延迟（p99）而非中位数；L4-only 的 ambient 开销更小，加 waypoint 后多一跳。用同一负载、同一版本，在**纳管与不纳管**两组 Pod 上做 A/B 压测（固定 QPS 看 p50/p99、固定延迟目标看最大 QPS），而不是引用厂商数据。
  4. **控制面成本**：服务和 Pod 越多，配置推送越大、越频繁；用 `discoverySelectors`（只发现需要的命名空间）、`Sidecar` 资源限制每个工作负载可见的服务，能显著降低 istiod 与代理内存。监控 istiod 的推送耗时与代理内存，作为扩容依据。
  5. **评估流程**：选 2～3 个代表性服务 → 建立未纳管基线 → 纳管后压测与对比资源 → 估算全量成本与 SLO 影响 → 决定 sidecar / ambient / 只做部分命名空间 → 设定回退条件（如 p99 上升超过某阈值即撤回）。
- **易错点 / 面试官关注**：
  - 只算 CPU 不算内存（代理内存随集群服务数增长，大集群里往往先撞内存）。
  - 忽略 HPA 口径变化，上线后出现「扩不起来」或「频繁扩缩」。
  - 用平均延迟回答「会慢多少」。
- **延伸**：service-mesh 模块 Q16（大规模控制面优化）、Q24（网格代价与何时不上）；kubernetes-questions.md Q6（HPA）、Q18（requests/limits）；observability 模块（延迟分位数）

**排障套路**（「上网格后服务间调用失败 / 某些 Pod 不在网格里」）：
1. **纳管状态**：`kubectl get ns -L istio-injection -L istio.io/rev -L istio.io/dataplane-mode`；sidecar 模式看 Pod 是否有代理容器：`kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name} {.spec.initContainers[*].name}'`。
2. **注入链路**：`kubectl get mutatingwebhookconfiguration | grep -i istio`，核对 `namespaceSelector`/`objectSelector`；`kubectl get events -n <ns> | grep -i webhook` 看 Pod 是否被 webhook 拒绝；istio-cni / ztunnel DaemonSet 在该节点是否就绪：`kubectl -n istio-system get pods -o wide | grep -E 'cni|ztunnel'`。
3. **配置与证书**：`istioctl analyze -n <ns>`；`istioctl proxy-status` 看各代理是否与控制面同步（`SYNCED`）；`istioctl proxy-config secret <pod> -n <ns>` 看证书有效期；ambient 下 `istioctl ztunnel-config workloads | grep <pod>` 确认 ztunnel 已识别工作负载及其身份。
4. **mTLS 模式冲突**：`kubectl get peerauthentication -A`；STRICT 的服务端被未纳管客户端访问会被拒绝——先确认客户端是否在网格中，过渡期用 PERMISSIVE。
5. **授权与 L7**：`kubectl get authorizationpolicy -A`；ambient 下 L7 策略需要 waypoint：`kubectl get gateway -n <ns>`（`istio-waypoint` 类）与服务上的 `istio.io/use-waypoint` 标签。
6. **数据面日志**：sidecar `kubectl logs <pod> -c istio-proxy --tail=100`；ambient `kubectl -n istio-system logs ds/ztunnel --tail=100`（多节点时到目标节点对应的 ztunnel Pod 上看）；对照访问日志中的响应标志判断是连接失败、无健康上游还是被策略拒绝。

---

## 9. 存储：CSI、卷与有状态应用

**概念地图**：**CSI（Container Storage Interface）** 解耦 K8s 与存储后端。声明式三件套：**StorageClass**（怎么造盘）→ **PVC**（要多大盘）→ **PV**（真实盘）。`volumeBindingMode: WaitForFirstConsumer` 让盘随 Pod 落到同一拓扑域。

- 一块卷的生命周期 = 供应（provision）→ 绑定（bind）→ 挂接（attach，卷到节点，`VolumeAttachment`）→ 挂载（stage/publish，节点到容器）→ 释放与回收（`reclaimPolicy`）。每一步对应不同组件：external-provisioner、PV controller、attach-detach controller + external-attacher、kubelet + CSI node plugin。
- 卷的三类生命周期：随 Pod（`emptyDir`、`configMap`、`secret`、`downwardAPI`、projected、generic ephemeral）、随 PVC（持久卷）、随节点（local PV / hostPath）。
- 高级能力都是 CSI 的可选能力，要看驱动是否实现：扩容（external-resizer）、快照（external-snapshotter，需单独安装 CRD 和 snapshot-controller）、克隆、容量跟踪（`CSIStorageCapacity`）、卷健康监控。

### Q46. PV / PVC / StorageClass 的关系？动态供给（dynamic provisioning）流程是怎样的？
- **难度**：🟡 中级
- **关键词**：PV, PVC, StorageClass, CSI, WaitForFirstConsumer
- **概念速记**：PVC 是「用户对存储的申请」，PV 是「真实存储」，StorageClass 是「按需造 PV 的模板 + 制备器」。
- **问题**：用户建了 PVC 后，一块云盘是怎么被自动创建并挂到 Pod 的？`WaitForFirstConsumer` 解决什么问题？
- **参考答案**：
  1. PVC 引用某 StorageClass→CSI external-provisioner watch 到→调用云厂商创建卷→生成 PV 并与 PVC 绑定。
  2. Pod 调度到节点后，kubelet 经 CSI `NodeStage/NodePublish` 把卷挂进容器。
  3. `WaitForFirstConsumer`：**延迟绑定**到 Pod 被调度时再造盘，确保盘创建在 Pod 实际所在的可用区（否则可能盘在 AZ-a、Pod 在 AZ-b 无法挂载）。
  4. 回收策略 `reclaimPolicy`：`Delete`（删 PVC 连带删盘）/`Retain`（保盘防丢数据）。
- **易错点 / 面试官关注**：
  - 跨 AZ 绑定失败（未用 WaitForFirstConsumer）。
  - `Delete` 回收策略误删生产数据；StatefulSet 缩容不自动删 PVC。
  - `accessModes`（RWO/ROX/RWX）与后端能力不匹配（块存储通常只 RWO）。
- **延伸**：Q7（StatefulSet）、[storage-overview 文档](#附录-a资料来源)
### Q47. RWO、RWOP、RWX 的真实语义是什么？`WaitForFirstConsumer` 在调度器里具体怎么和拓扑、容量配合？
- **难度**：🔴 高级
- **关键词**：accessModes, ReadWriteOncePod, volumeBindingMode, allowedTopologies, PV nodeAffinity, CSIStorageCapacity, volume node affinity conflict
- **概念速记**：
  - **RWO（ReadWriteOnce）**：**单节点**读写——同一节点上的多个 Pod 仍可同时挂载；不是「单 Pod」。
  - **RWOP（ReadWriteOncePod）**：真正的**单 Pod** 独占，仅 CSI 卷支持（1.29 GA）；第二个 Pod 会因抢不到卷而无法调度。
  - **RWX（ReadWriteMany）**：多节点读写，需要文件存储（NFS / CephFS / 云 NAS）；云块盘一般不支持。
  - **PV 的 `nodeAffinity`**：卷自带的拓扑约束（如所在可用区、local PV 所在节点），调度器必须把 Pod 放到满足它的节点上。
- **问题**：一个 3 可用区集群，StatefulSet 的 Pod 一直 Pending，事件写着 `volume node affinity conflict`。解释原因，并说明 `WaitForFirstConsumer` 的完整决策过程与它管不到的情况。
- **参考答案**：
  1. **原因**：用了 `Immediate` 绑定的 StorageClass，PVC 一创建就在某个可用区（假设 zone-a）造好盘，PV 带上 `nodeAffinity: zone-a`；而 Pod 由于反亲和、资源或污点只能去 zone-b/c → 卷和 Pod 拓扑冲突。另一种常见情形是**节点被缩掉/换掉**后，原来 zone-a 已没有可调度节点，旧 PVC 永远调度不了。
  2. **`WaitForFirstConsumer` 的流程**：PVC 创建后保持 `Pending`（事件 `WaitForFirstConsumer`）→ 引用它的 Pod 进入调度 → 调度器的 **VolumeBinding 插件**在 Filter 阶段把「哪些节点能满足这个 PVC」一起纳入（StorageClass 的 `allowedTopologies`、已有 PV 的 `nodeAffinity`、开启容量跟踪时的 `CSIStorageCapacity`）→ 选定节点后在 PVC 上写注解 `volume.kubernetes.io/selected-node` → external-provisioner 按该节点拓扑去造盘 → PV 绑定 → kubelet 挂载。也就是**先选节点，再按节点造盘**。
  3. **容量跟踪**：CSIDriver 设 `storageCapacity: true` 后，驱动按拓扑段上报 `CSIStorageCapacity` 对象，调度器避开空间不足的拓扑（对 local/LVM 类存储尤其有用）；查看：`kubectl get csistoragecapacities -A`。
  4. **它管不到的**：
     - 已经绑定的 PV 不会「迁移」——WaitForFirstConsumer 只影响**首次**造盘；之后 Pod 只能回到盘所在的拓扑。
     - 节点可挂载卷数上限（`kubectl get csinode <node> -o yaml` 里的 `allocatable.count`），超过时 Pod 卡在调度或 attach。
     - 手动设置 `spec.nodeName` 的 Pod 会绕过调度器，WaitForFirstConsumer 的 PVC 可能永远等不到。
  5. **访问模式选型**：数据库/有状态单写 → RWO（或 RWOP 防止误把同一 PVC 挂给第二个 Pod 导致双写）；多副本共享只读模型文件 → ROX 或 RWX 文件存储；需要多写共享目录时先问「真的需要共享文件系统吗」，很多时候对象存储更合适。
- **易错点 / 面试官关注**：
  - 把 RWO 理解成「只能一个 Pod 挂」——同节点的两个 Pod 都能写，滚动更新时新旧 Pod 落在同节点会同时挂载，应用层要防双写。
  - 以为 `accessModes` 会被强制校验后端能力——它是**匹配条件**，存储后端不支持时表现为造盘/挂载失败。
  - 跨可用区调度问题只盯 Pod 亲和性，不看 PV 的 `nodeAffinity`。
- **延伸**：本域「PV/PVC/StorageClass 与动态供给」题；本指南调度域（拓扑分布）；kubernetes-questions.md Q17、Q9

### Q48. 线上 PVC 快满了，怎么在线扩容？卷快照（VolumeSnapshot）能不能当备份？
- **难度**：🟡 中级
- **关键词**：allowVolumeExpansion, ControllerExpandVolume, NodeExpandVolume, FileSystemResizePending, VolumeSnapshot, VolumeSnapshotClass, dataSource
- **概念速记**：
  - **卷扩容**：StorageClass 设 `allowVolumeExpansion: true` 后，直接调大 PVC 的 `spec.resources.requests.storage`；先由 CSI 控制器扩后端卷，再由节点上的 kubelet 扩文件系统。
  - **VolumeSnapshot 三件套**：`VolumeSnapshotClass`（怎么拍）→ `VolumeSnapshot`（用户请求）→ `VolumeSnapshotContent`（真实快照），结构与 StorageClass/PVC/PV 对称。
- **问题**：给出一次在线扩容的完整步骤和检查点；StatefulSet 的 `volumeClaimTemplates` 怎么扩？快照和备份有什么区别？
- **参考答案**：
  1. **在线扩容**：
     ```bash
     kubectl get sc <sc> -o jsonpath='{.allowVolumeExpansion}'      # 必须为 true
     kubectl patch pvc data-db-0 -p '{"spec":{"resources":{"requests":{"storage":"200Gi"}}}}'
     kubectl get pvc data-db-0 -o jsonpath='{.status.conditions}'    # 观察 Resizing / FileSystemResizePending
     kubectl exec db-0 -- df -h /var/lib/data                        # 最终以容器内文件系统大小为准
     ```
     两段式：external-resizer 调 `ControllerExpandVolume` 扩后端卷 → PVC 出现 `FileSystemResizePending` → 卷处于挂载状态时 kubelet 调 `NodeExpandVolume` 在线 `resize2fs`/`xfs_growfs` → `status.capacity` 更新。驱动不支持在线扩文件系统时，需要重启 Pod 触发。
  2. **限制**：**不能缩容**；扩容失败后，较新版本允许把请求改回一个仍大于当前容量的值重试（早期版本只能人工处理 PV）；云盘常有「两次修改间隔」限制（例如数小时内只能改一次）。
  3. **StatefulSet**：`volumeClaimTemplates` 不允许原地修改（apiserver 拒绝）。做法：逐个 patch 现有 PVC（`data-db-0/1/2`）→ 为了让模板与现实一致，`kubectl delete sts db --cascade=orphan`（只删控制器，保留 Pod 与 PVC）→ 用新模板重新 apply StatefulSet，它会接管现有 Pod。
  4. **快照**：快照 CRD 和 `snapshot-controller` **不在 K8s 核心里**，要单独安装（kubernetes-csi/external-snapshotter），驱动也要实现快照能力。恢复是新建 PVC 并用 `spec.dataSource` 指向 `VolumeSnapshot`；`VolumeSnapshotClass.deletionPolicy` 决定删 VolumeSnapshot 时是否连带删掉后端快照。
  5. **快照 ≠ 备份**：
     - 快照通常与源卷在**同一存储系统/同一区域**，存储系统坏了或账号被删，快照一起没。
     - 默认是**崩溃一致**（相当于拔电源），数据库需要应用一致性：先 `fsfreeze` / 数据库 flush 或用 Velero 等工具的 pre/post hook。
     - 备份 = 快照（或逻辑导出）+ **复制到另一故障域**（对象存储/异地）+ **定期恢复演练**。
- **易错点 / 面试官关注**：
  - 只改了后端云盘大小、没改 PVC，K8s 侧容量不变，文件系统也不会自己长。
  - 认为 `kubectl edit sts` 改模板就能扩容。
  - 把「每天有快照」当成有备份，从没做过恢复。
- **延伸**：本域「PV/PVC/StorageClass 与动态供给」题、「StatefulSet 存储故障」题；sre-reliability 模块（备份与 RPO/RTO）；kubernetes-questions.md Q52（块存储选型）

### Q49. 节点突然宕机，StatefulSet 的 Pod 卡在 Terminating、新 Pod 报 `Multi-Attach error`，为什么不自动恢复？怎么安全处理？
- **难度**：🔴 高级
- **关键词**：StatefulSet at-most-one, VolumeAttachment, Multi-Attach, attach-detach controller, out-of-service taint, force delete, persistentVolumeClaimRetentionPolicy
- **概念速记**：
  - **at-most-one 语义**：StatefulSet 保证同一序号（如 `db-0`）在集群里最多只有一个 Pod；只要旧 `db-0` 对象没删掉，新的就不会被创建。
  - **VolumeAttachment**：记录「哪个 CSI 卷挂在了哪个节点」的集群级对象，由 attach-detach controller 和 external-attacher 维护。
  - **out-of-service 污点**：`node.kubernetes.io/out-of-service`，管理员确认节点已关机后手动打上，让系统强制删除其上 Pod 并解除卷挂载（非优雅关机处理，1.28 GA）。
- **问题**：节点 NotReady 后，Deployment 的 Pod 会在别处重建，StatefulSet 为什么不会？卷为什么挂不到新节点？给出你的处置步骤和风险点。
- **参考答案**：
  1. **为什么卡住**：节点失联后，控制面无法确认节点上的进程是否还活着（可能只是网络分区）。默认约 5 分钟后（`tolerationSeconds: 300`）Pod 被标记删除，但 kubelet 无法回报「容器已停止」，Pod 对象停在 `Terminating`。StatefulSet 遵守 at-most-one，不会创建新的 `db-0`——这是**防双写**的刻意设计，而不是 bug。
  2. **为什么 Multi-Attach**：RWO 块盘在后端仍挂在旧节点上，VolumeAttachment 没被清理；attach-detach controller 在无法确认卸载的情况下会等待（存在最长约 6 分钟的强制卸载等待，且很多云盘在后端仍显示 attached），新节点 attach 失败，事件里就是 `Multi-Attach error for volume ... Volume is already exclusively attached to one node`。
  3. **安全处置步骤**：
     1. **先确认节点真的死了**（带外管理/云控制台看到已关机），这是一切操作的前提。
     2. 推荐：给节点打污点 `kubectl taint nodes <node> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute` → 系统强制删除其上 Pod 并立即走卷 detach → StatefulSet 在别处重建 `db-0` 并挂上卷。节点恢复后要**手动移除该污点**。
     3. 旧版本/无此能力时：`kubectl delete pod db-0 --grace-period=0 --force`，再检查 `kubectl get volumeattachment | grep <pv>`，必要时在云侧确认卷已 detach。
  4. **风险**：如果节点其实没死（网络分区），强删后旧进程仍在写盘，新 Pod 也开始写 → **数据损坏**。所以 K8s 把这一步交给人确认；有 fencing 能力的环境（云 API 强制关机、IPMI）应先 fence 再强删。
  5. **其它存储相关故障**：
     - PVC 删不掉一直 `Terminating`：有 Pod 仍在用（`kubernetes.io/pvc-protection` finalizer 生效中），先找到使用者：`kubectl describe pvc <pvc> | grep -i "used by"`。
     - StatefulSet 缩容/删除后 PVC 默认**保留**；1.32 起 GA 的 `persistentVolumeClaimRetentionPolicy`（`whenDeleted` / `whenScaled`: `Retain|Delete`）可以显式声明，生产库建议保持 `Retain`。
- **易错点 / 面试官关注**：
  - 一上来就 `--force` 删 Pod，不先确认节点状态（面试官最想听到的是对「双写风险」的敬畏）。
  - 以为 Deployment 的行为也适用于 StatefulSet。
  - 只删 Pod 不看 VolumeAttachment，新 Pod 依旧 ContainerCreating。
- **延伸**：本指南 Pod 生命周期域（StatefulSet 稳定性保证）、排障方法论域（节点 NotReady）；kubernetes-questions.md Q7、Q29

### Q50. Local PV 与网络存储（云盘 / Ceph / NAS）怎么选？为什么 Kafka、Elasticsearch 常用本地盘而 MySQL 单实例不建议？
- **难度**：🔴 高级
- **关键词**：local PV, hostPath, nodeAffinity, local-static-provisioner, TopoLVM, 应用层复制, 故障域
- **概念速记**：
  - **local PV**：把节点本地盘/分区声明成 PV，带强制 `nodeAffinity`，Pod 被**钉死**在该节点；必须配合 `WaitForFirstConsumer` 的 StorageClass（`provisioner: kubernetes.io/no-provisioner` 表示静态，或用 TopoLVM / OpenEBS LocalPV 等做动态）。
  - **hostPath**：直接挂宿主机目录，无容量管理、无调度感知，还有逃逸风险，**只适合系统级 DaemonSet**，不适合业务数据。
- **问题**：比较本地盘和网络存储在性能、可用性、运维上的差异，并说明在 K8s 上使用 local PV 时必须做哪些配套设计。
- **参考答案**：
  1. **对比**：
     | 维度 | Local PV（NVMe/SSD） | 网络块存储（云盘/Ceph RBD） | 网络文件存储（NFS/CephFS/NAS） |
     |---|---|---|---|
     | 性能 | 延迟最低、吞吐最高 | 有网络往返，云盘按规格限速 | 元数据操作慢，小文件差 |
     | 节点故障 | **数据随节点不可用**，Pod 无法漂移 | 卷可 detach 后挂到别的节点 | 天然多节点共享 |
     | 访问模式 | RWO（且绑定单节点） | RWO | RWX |
     | 适合 | 自带复制的分布式系统 | 单实例数据库、通用有状态服务 | 共享目录、模型/静态文件 |
  2. **为什么 Kafka/ES/Cassandra 用本地盘**：它们在**应用层**做多副本，丢一个节点只是丢一个副本，系统自己再平衡；本地盘的性能收益远大于「节点挂了卷不能漂移」的代价。MySQL 单实例没有应用层副本，节点挂了数据就不可用，应选网络块存储（或上主从/MGR 后再谈本地盘）。
  3. **local PV 的配套设计**：
     - StorageClass 必须 `volumeBindingMode: WaitForFirstConsumer`，否则 PVC 可能先绑到一个 Pod 根本调度不过去的节点。
     - 副本间 **Pod 反亲和 / 拓扑分布**，保证同一分区的副本不落在同一节点/机架。
     - **节点下线流程**：先在应用层迁移数据（ES 排除节点、Kafka 分区重分配），再 drain；PDB 限制同时下线的副本数。
     - 节点永久故障：删除 PVC/PV，让 StatefulSet 在新节点上用新盘重建，由应用层补数据——这一步要写进 runbook。
     - 磁盘发现与清理：local-static-provisioner 按目录发现磁盘，PV 释放后会清理数据再重新上架，注意别把含数据的盘误纳管。
  4. **折中方案**：DRBD/LINSTOR、Longhorn 等在多个节点的本地盘之间做块级复制，兼顾本地性能和节点故障时的漂移能力（代价是复制带宽与运维复杂度）。
- **易错点 / 面试官关注**：
  - 用 hostPath 存业务数据，Pod 重调度到别的节点后「数据没了」。
  - 只讲性能不讲故障域：local PV 的核心问题是**可用性要靠应用层兜底**。
  - 云上「本地 NVMe 实例盘」在实例停止/替换时数据会丢，不能当持久盘用。
- **延伸**：kubernetes-questions.md Q52（DRBD/LINSTOR/Piraeus 与 Ceph、Longhorn 对比）；middleware 模块（Kafka/ES 运维）；本指南调度域

### Q51. ConfigMap / Secret 以卷挂载时，kubelet 在节点上到底做了什么？projected 卷、`defaultMode`、`optional` 各解决什么问题？
- **难度**：🟡 中级
- **关键词**：atomic writer, ..data 符号链接, tmpfs, projected volume, defaultMode, optional, subPath, immutable
- **概念速记**：
  - **原子更新（AtomicWriter）**：kubelet 把内容写进带时间戳的隐藏目录（如 `..2026_10_07_...`），再把 `..data` 符号链接**原子地**切过去；你看到的 `app.conf` 实际是指向 `..data/app.conf` 的符号链接。
  - **Secret 卷用 tmpfs**：Secret 内容只写在节点内存文件系统里，不落盘。
  - **projected 卷**：把 `configMap`、`secret`、`downwardAPI`、`serviceAccountToken`、`clusterTrustBundle` 等多个来源合并到同一目录。
- **问题**：解释卷挂载的更新机制，并回答：为什么应用 watch `app.conf` 文件收不到变更？为什么 `subPath` 不更新？如何把证书、Pod 元数据和 SA token 放进同一个目录？
- **参考答案**：
  1. **挂载过程**：kubelet 从 apiserver（经 watch 或带 TTL 的缓存，取决于 kubelet `configMapAndSecretChangeDetectionStrategy`）拿到对象 → 在 `/var/lib/kubelet/pods/<uid>/volumes/kubernetes.io~configmap/<name>/` 生成文件（Secret 为 tmpfs）→ bind mount 进容器。可在节点上 `ls -la` 该目录看到 `..data` 结构。
  2. **为什么 watch 文件收不到**：更新时被替换的是 `..data` 符号链接，原文件 inode 不变或被删除——用 inotify 监听单个文件常常收不到事件或只收到一次。应**监听目录**（关注 `..data` 的创建/移动事件），或用定时比对内容哈希。
  3. **为什么 subPath 不更新**：subPath 在容器启动时把**解析后的具体文件** bind mount 进去，之后 `..data` 怎么切换都与这个挂载点无关（更新延迟与 `envFrom` 不更新等细节见 kubernetes-questions.md Q48）。
  4. **常用字段**：
     - `items`：只投影指定键并改名；`defaultMode` / 每项 `mode`：文件权限（Secret 私钥常设 `0400`，YAML 里写八进制 `0400` 或十进制 `256`）。
     - `optional: true`：引用对象不存在时 Pod 仍可启动（默认 false，Pod 会卡在 `ContainerCreating`，事件 `configmap "x" not found`）。
     - `immutable: true`：kubelet 不再 watch，降低 apiserver 压力，适合「内容哈希命名 + 滚动发布」的模式。
  5. **projected 卷示例**（同一目录放 CA、Pod 标签和受众限定的短期 token）：
     ```yaml
     volumes:
       - name: identity
         projected:
           defaultMode: 0440
           sources:
             - configMap:
                 name: ca-bundle
                 items: [{key: ca.crt, path: ca.crt}]
             - downwardAPI:
                 items: [{path: labels, fieldRef: {fieldPath: metadata.labels}}]
             - serviceAccountToken:
                 audience: vault
                 expirationSeconds: 3600
                 path: token
     ```
  6. **容量与安全边界**：单个 ConfigMap/Secret 上限 1 MiB（受 etcd 请求大小约束），大配置/模型文件不要塞进来；Secret 卷虽在 tmpfs，但节点 root 和能 `exec` 进 Pod 的人都能读到。
- **易错点 / 面试官关注**：
  - 应用热加载监听文件而不是目录。
  - 以为 Secret 卷会写到节点磁盘（实际是 tmpfs，但仍在节点内存里可读）。
  - 漏写 `optional`，依赖的 ConfigMap 由另一个流水线创建，导致发布顺序问题。
- **延伸**：kubernetes-questions.md Q28、Q48（热更新延迟与 Secret 风险）、Q49（投影 SA token）；本指南安全域

**排障套路**（Pod 卡在 `Pending` / `ContainerCreating`，怀疑是存储）：
1. **看事件定阶段**：`kubectl describe pod <pod>` 的 Events——`FailedScheduling ... unbound immediate PersistentVolumeClaims` / `volume node affinity conflict` 是**绑定/拓扑**问题；`FailedAttachVolume` / `Multi-Attach error` 是**挂接**问题；`FailedMount` / `MountVolume.SetUp failed` 是**节点挂载**问题。
2. **绑定阶段**：`kubectl get pvc <pvc> -o wide`、`kubectl describe pvc <pvc>`（`WaitForFirstConsumer` 下 PVC Pending 属正常，要看 Pod 是否已被调度）；`kubectl get sc <sc> -o yaml` 核对 `provisioner`、`volumeBindingMode`、`allowedTopologies`；看 provisioner 日志：`kubectl -n <csi-ns> logs deploy/<csi-controller> -c csi-provisioner --tail=100`。
3. **拓扑**：`kubectl get pv <pv> -o jsonpath='{.spec.nodeAffinity}'` 对比 `kubectl get nodes -L topology.kubernetes.io/zone`；容量：`kubectl get csistoragecapacities -A`；挂载数上限：`kubectl get csinode <node> -o jsonpath='{.spec.drivers[*].allocatable}'`。
4. **挂接阶段**：`kubectl get volumeattachment | grep <pv>`（`ATTACHED` 是否为 true、挂在哪个节点）；`kubectl -n <csi-ns> logs deploy/<csi-controller> -c csi-attacher`；旧节点已宕机时按「StatefulSet 存储故障」题的步骤处理（先确认节点关机，再 out-of-service 污点）。
5. **节点挂载阶段**：在目标节点 `journalctl -u kubelet --since "15 min ago" | grep -iE 'mount|csi|volume'`；`kubectl -n <csi-ns> logs <csi-node-pod-on-that-node> -c <driver>`；`lsblk`、`findmnt | grep <pvc-uid>`、`dmesg | tail` 看设备与文件系统错误（只读重挂载、fsck 需要）。
6. **配置类卷**：`configmap/secret "x" not found` → 检查对象名、命名空间与 `optional`；`kubectl get events -n <ns> --field-selector involvedObject.name=<pod>`。

---

---

## 10. 安全：认证、授权、准入、Secret

**概念地图**：一次 API 请求依次过 **认证（authn：谁）→ 授权（authz：能不能，主力是 RBAC）→ 准入（admission：改写/拦截）**。工作负载身份用 **ServiceAccount**；敏感数据用 **Secret**（默认仅 base64，非加密！）。

- **两类身份**：普通用户（K8s 不存储用户对象，靠 x509 证书 / OIDC / Webhook 等外部系统证明）与 ServiceAccount（K8s 管理、命名空间级、用 JWT 证明）。多个认证器并存时**第一个成功者即决定身份**。
- **授权链**：`--authorization-mode=Node,RBAC`——`Node` 授权器专管 kubelet（`system:node:<name>`），RBAC 管其余；所有授权器都没表态则拒绝。
- **准入**：内置（PodSecurity、NodeRestriction、ResourceQuota、LimitRanger、ServiceAccount）+ 扩展（Webhook、CEL 的 ValidatingAdmissionPolicy）；详见第「扩展 Kubernetes」节。
- **纵深防御分层**：主机/组件（etcd、kubelet、端口）→ 身份与授权 → 准入（PSA）→ 运行时（seccomp/AppArmor/SELinux）→ 网络（NetworkPolicy/mTLS）→ 数据（静态加密、外部密钥管理）→ 审计。

### Q52. 描述 K8s 的认证-授权-准入三段式；RBAC 的四个对象是什么？
- **难度**：🔴 高级
- **关键词**：authentication, RBAC, admission, ServiceAccount, PodSecurity
- **概念速记**：
  - **authn**：证书 / token / ServiceAccount / OIDC 确认身份。
  - **authz（RBAC）**：`Role`/`ClusterRole` 定义权限，`RoleBinding`/`ClusterRoleBinding` 把权限绑给主体（user/group/SA）。
  - **admission**：mutating（改写，如注入 sidecar）→ validating（校验/拒绝，如 PodSecurity、OPA/Gatekeeper、Kyverno）。
- **问题**：一个 Pod 里的进程要调用 API server，它的身份从哪来？如何最小权限授权？RBAC 里 Role 与 ClusterRole 何时用哪个？
- **参考答案**：
  1. Pod 挂载 ServiceAccount 的 token（`/var/run/secrets/.../token`），以该 SA 身份访问 apiserver。
  2. 最小权限：为该 SA 建一个只含所需 verbs/resources 的 `Role`，用 `RoleBinding` 绑到该 SA；**避免绑 cluster-admin**。
  3. `Role`（命名空间内权限）配 `RoleBinding`；`ClusterRole`（集群级或跨命名空间、含非命名空间资源如 nodes）配 `ClusterRoleBinding`（全集群）或被 `RoleBinding` 引用（限定到某命名空间）。
  4. 常见越权链：一个可 `create pods` 或 `pods/exec` 的 SA 能借他人 Pod 窃取其 SA token 横向移动——**权限设计要防这种链式升级**（参见 IDOR/越权原理）。
- **易错点 / 面试官关注**：
  - 以为 Secret 是加密的（默认只是 base64；需开 etcd `EncryptionConfiguration` 静态加密）。
  - 滥发 `cluster-admin`；`ClusterRoleBinding` 授权范围远超预期。
  - 忘了 admission webhook 失败策略（`failurePolicy: Fail` 可能把整个集群写操作卡死）。
- **延伸**：cloud-security 模块；[security-overview / RBAC / secrets 文档](#附录-a资料来源)
### Q53. 给人用的集群访问：kubeconfig 里塞 x509 客户端证书，和接 OIDC 相比各有什么问题？怎么选？
- **难度**：🔴 高级
- **关键词**：x509 client cert, kubeconfig, OIDC, exec credential plugin, system:masters, CSR API
- **概念速记**：
  - **x509 客户端证书认证**：apiserver 用 `--client-ca-file` 验证证书，证书 Subject 的 `CN` 当用户名、`O` 当用户组。K8s **不存用户对象**，证书本身就是身份。
  - **OIDC 认证**：用户在外部 IdP（Keycloak/Dex/Okta/Azure AD 等）登录拿到 `id_token`（JWT），作为 bearer token 发给 apiserver；apiserver 只校验 JWT 签名、issuer、audience、过期时间，从 claim 里取用户名与组。
  - **exec credential plugin**：kubeconfig 里 `users[].user.exec` 指定一个外部命令（如 `kubelogin`/`kubectl oidc-login`、`aws eks get-token`、`gke-gcloud-auth-plugin`），由它按需取 / 刷新短期凭据。
- **问题**：团队 50 人要用 kubectl 访问生产集群，现在每人发了一份带证书的 kubeconfig。有人离职，你怎么"吊销"他的访问？如果改成 OIDC 要怎么做，代价是什么？
- **参考答案**：
  1. **证书的硬伤是无法吊销**：kube-apiserver 不支持 CRL/OCSP，证书在有效期内一直有效。离职只能：①删掉绑定到该 CN/O 的 RoleBinding（前提是授权绑在**用户名**而不是**组**上）；②证书若带 `O=system:masters`，它**直接绕过 RBAC 授权**，删任何绑定都没用，只能**轮换整个集群 CA**——这就是为什么 `system:masters` 证书只能作为破窗（break-glass）凭据。kubeadm 1.29+ 起把 `admin.conf` 改为绑定 `kubeadm:cluster-admins` 组（走 RBAC、可撤销），另生成仅供应急的 `super-admin.conf`（`system:masters`）。
  2. **证书若必须用**：用 CSR API 签发**短期**证书，不要手工 openssl 签 10 年：
     ```bash
     # 用户自己生成私钥与 CSR，管理员提交审批
     openssl req -new -newkey rsa:2048 -nodes -keyout jane.key -subj "/CN=jane/O=dev-team" -out jane.csr
     # CSR 对象：signerName: kubernetes.io/kube-apiserver-client，spec.expirationSeconds: 86400
     kubectl certificate approve jane-csr
     kubectl get csr jane-csr -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
     ```
  3. **OIDC 方案**：apiserver 配 `--oidc-issuer-url / --oidc-client-id / --oidc-username-claim / --oidc-groups-claim`（或结构化认证配置 `--authentication-config`：1.30 beta、1.34 GA，可配多个 issuer、CEL 做 claim 映射与校验，改配置无需重启）；kubectl 侧用 exec 插件。离职 = 在 IdP 禁用账户，id_token 过期（通常 ≤1h）后即失效；**授权绑组**（`--oidc-groups-claim` 映射的 IdP 组），人员变动只改 IdP 组成员。
  4. **代价/边界**：apiserver 依赖 IdP 的 JWKS 可用性；已签发的 id_token 在过期前仍有效（不能即时吊销，靠短 TTL）；IdP 挂了要有 break-glass 证书（锁在保险柜、带审计）。托管集群（EKS/GKE/AKS）通常直接接云 IAM，本质也是 webhook / exec 插件。
  5. **过时用法提醒**：`kubectl config set-credentials --auth-provider=oidc` 已在 kubectl 1.26 移除，应改用 exec 插件；静态密码文件 `--basic-auth-file` 已在 1.19 移除；静态 token 文件 `--token-auth-file` 仍在但 token 永久有效、改动需重启 apiserver，不应用于生产。
  6. 验证与排查：`kubectl auth whoami`（SelfSubjectReview，1.28 GA）看 apiserver 认出的用户名/组；`kubectl auth can-i --list -n prod` 看实际权限。
- **易错点 / 面试官关注**：
  - 说"删掉 kubeconfig 文件就吊销了"——证书副本在用户手里，删本地文件毫无意义。
  - 给日常账号发 `O=system:masters` 证书：无法通过 RBAC 收回。
  - RBAC 绑在个人用户名上，人员流动导致绑定泛滥；应绑组。
  - 用户名 claim 选了可变字段（如 email）且未加前缀（`--oidc-username-prefix`），可能与 SA / 系统用户名冲突。
- **延伸**：本节「认证-授权-准入三段式」题；kubernetes-questions.md Q21（集群证书过期）、Q25（RBAC）；cloud-security 模块（IAM / SSO）

### Q54. 工作负载身份的三档：SA 令牌、受众绑定令牌、SPIFFE/SPIRE——Pod 被攻破后如何把爆炸半径压到最小？
- **难度**：⚫ 资深
- **关键词**：ServiceAccount, bound token, audience, OIDC discovery, SPIFFE ID, SVID, attestation
- **概念速记**：
  - **旧版 SA token**：存在 `kubernetes.io/service-account-token` 类型 Secret 里、永不过期、无受众限制的 JWT；1.24 起不再自动生成。
  - **bound（投影）token**：kubelet 通过 TokenRequest API 申请，绑定 Pod、有 `exp` 和 `aud`，挂在投影卷里自动轮换（细节见 kubernetes-questions.md Q49）。
  - **SPIFFE / SPIRE**：SPIFFE 是工作负载身份标准（身份写成 `spiffe://<trust-domain>/ns/<ns>/sa/<sa>`，凭据叫 SVID，可为 X.509 或 JWT）；SPIRE 是其实现：SPIRE Server 作 CA，每节点 SPIRE Agent 先做**节点证明**（node attestation，如 K8s PSAT、云实例身份文档、TPM），再对调用 Workload API 的进程做**工作负载证明**（workload attestation：经内核拿 PID → 问 kubelet 得到 ns/SA/镜像等 selector），匹配注册条目才发 SVID。
- **问题**：某业务 Pod 存在 RCE 漏洞，攻击者拿到了容器 shell。他能用这个 Pod 的身份做什么？请从「K8s API 访问」「访问云/外部服务」「服务间调用」三方面说明你的收敛设计。
- **参考答案**：
  1. **先不给**：不调 K8s API 的 Pod 设 `automountServiceAccountToken: false`（Pod 级优先于 SA 级）；每个应用独立 SA，**绝不复用 `default` SA**，也不让多个应用共享一个"万能"SA。
  2. **给了也只够用**：Role 只列具体 `resources`/`verbs`/`resourceNames`；重点盯会导致升级的权限——`create pods`（可挂任意 SA 启新 Pod）、`pods/exec`、`secrets` 的 `get/list`、`create serviceaccounts/token`、`escalate`/`bind`/`impersonate`、`nodes/proxy`。用 `kubectl auth can-i --list --as=system:serviceaccount:<ns>:<sa>` 审计。
  3. **令牌本身短命且有受众**：bound token 默认约 1 小时有效、Pod 删除即失效；但注意 apiserver 默认开着 `--service-account-extend-token-expiration`（为兼容老 SDK 把 kubelet 申请的 token 实际有效期延长到 1 年，并在审计日志里打 `authentication.k8s.io/stale-token` 注解）——确认业务 SDK 都会重读 token 后，可关闭该开关真正获得短 TTL。
  4. **清理遗留长期 token**：1.28 起 apiserver 会给仍在使用的旧 token Secret 打 `kubernetes.io/legacy-token-last-used` 标签，1.30 起 GA 的 LegacyServiceAccountTokenCleanUp 会把长期未用的旧 token 标记失效并最终删除。先 `kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token` 盘点。
  5. **访问云/外部服务——用联邦而不是存 AK/SK**：apiserver 的 `--service-account-issuer` 暴露 OIDC 发现端点（`/.well-known/openid-configuration`、`/openid/v1/jwks`），云 STS（IRSA、GKE/AKS Workload Identity）或 Vault 用它验证一个 **audience 专门设为该外部服务** 的投影 token，换取临时凭据。这样攻击者拿到的是短期、只能用于该受众的 token，而不是可离线长期使用的密钥。
  6. **服务间调用——SPIFFE/SPIRE 或网格 mTLS**：SA token 是给 apiserver 用的 bearer token，**不适合作为服务间认证**（可被重放、没有双向认证）。SPIRE 给工作负载发**短期 X.509 SVID**（典型 1h 自动轮换），服务间做 mTLS，并按 SPIFFE ID 授权；Istio 的工作负载证书本身也是 SPIFFE 格式。相比 SA token：身份经过节点 + 工作负载两级证明、私钥不出节点、可跨集群 / 跨平台（VM、裸机）联邦信任域。代价是多一套 Server（需 HA、数据存储、上游 CA）和每节点 Agent。SPIRE 的 K8s 注册器有 webhook / reconcile / CRD 三种模式，生产推荐 reconcile 或 CRD（controller-manager），webhook 模式可靠性最差。
  7. **检测与止血**：审计日志里监控 SA 从非预期来源 IP / user-agent 访问、对 `secrets` 的 list；确认失陷后删 Pod（bound token 随之失效）、轮换该 SA 能访问的外部凭据、必要时 `kubectl scale --replicas=0` 隔离（OWASP 建议）。
- **易错点 / 面试官关注**：
  - 只谈"开 RBAC"，忽略 `create pods` 本身就是变相拿到命名空间内所有 SA 的权限。
  - 把 SA token 当服务间认证凭据转发给下游，下游再拿去访问 apiserver（token 重放）。
  - 外部系统校验投影 token 时不校验 `aud`。
  - 以为 1.24 后"再也没有长期 token"——手动创建的旧 Secret 和升级前遗留的仍然有效。
- **延伸**：kubernetes-questions.md Q49（投影令牌机制）、Q25；service-mesh 模块（mTLS / SPIFFE 身份）；cloud-security 模块（IRSA / Workload Identity）

### Q55. kubelet 的 10250 端口为什么是高价值攻击面？kubelet 的认证、授权和 Node 授权器 / NodeRestriction 各管什么？
- **难度**：🔴 高级
- **关键词**：kubelet API, anonymous-auth, Webhook authz, SubjectAccessReview, Node authorizer, NodeRestriction, nodes/proxy
- **概念速记**：
  - **kubelet API（10250/HTTPS）**：能列 Pod、读日志、`exec`/`attach`/`portforward` 进任意容器——拿到它≈拿到该节点上所有容器。只读端口 10255 无认证，应关闭。
  - **kubelet 自身的 authn/authz**：authn 支持 x509（`--client-ca-file`）和 bearer token（`authentication.webhook`，回调 apiserver 的 TokenReview）；authz 默认 `AlwaysAllow`，生产必须设 `Webhook`（回调 apiserver 的 SubjectAccessReview，按 `nodes/proxy|stats|log|spec|metrics` 子资源做 RBAC）。
  - **Node authorizer + NodeRestriction**：方向相反——限制的是 **kubelet 调 apiserver** 的权限。Node 授权器只允许 `system:node:<name>` 读取与自己节点上 Pod 相关的 Secret/ConfigMap/PVC；NodeRestriction 准入只允许 kubelet 修改自己的 Node 对象和绑定到自己的 Pod，且不能给自己打 `node-restriction.kubernetes.io/` 前缀的标签。
- **问题**：安全扫描报告"节点 10250 端口可匿名访问"。请说明风险、修复配置，以及 apiserver ↔ kubelet 双向的认证应该怎样配齐。
- **参考答案**：
  1. **风险**：匿名 + `AlwaysAllow` 时，任何能访问节点网络的人可以 `curl -k https://<node>:10250/pods` 拿到所有 Pod 规格（含环境变量里的密钥），并通过 `/run`、`/exec` 在容器内执行命令——这是历史上大量挖矿入侵的入口。
  2. **修复（KubeletConfiguration）**：
     ```yaml
     authentication:
       anonymous: { enabled: false }
       webhook:   { enabled: true }      # 支持 bearer token，经 TokenReview 验证
       x509:      { clientCAFile: /etc/kubernetes/pki/ca.crt }
     authorization:
       mode: Webhook                      # 经 SubjectAccessReview 交给 apiserver 的 RBAC
     readOnlyPort: 0                      # 关闭 10255
     ```
     kubeadm 默认已是这套配置，问题多出在手工部署或老集群。旧文档里的 `--require-kubeconfig` 早已移除，不要照抄。
  3. **apiserver → kubelet**：apiserver 用 `--kubelet-client-certificate/--kubelet-client-key` 向 kubelet 证明身份（该身份需要 `nodes/proxy` 等权限，kubeadm 绑定了 `system:kubelet-api-admin`）；同时应配 `--kubelet-certificate-authority` 校验 kubelet 的**服务端证书**，否则 apiserver 不验证 kubelet 身份，存在中间人风险。kubelet 服务端证书用 `serverTLSBootstrap: true` 走 CSR（signer `kubernetes.io/kubelet-serving`），**没有内置自动审批**，需要人工 `kubectl certificate approve` 或部署审批控制器（TLS bootstrap 流程见 kubernetes-questions.md Q44）。
  4. **kubelet → apiserver**：`--authorization-mode=Node,RBAC` + `--enable-admission-plugins=...,NodeRestriction`。这样即使一个节点被攻破，攻击者拿到的 kubelet 凭据也只能读本节点 Pod 用到的 Secret，不能改别的节点、不能给自己打标签把敏感负载吸引过来。
  5. **`nodes/proxy` 是高危权限**：它代理到整个 kubelet API；WebSocket 升级请求以 HTTP GET 开始，因此仅有 `get nodes/proxy` 在实践中也可能被用于 exec。监控类组件只需要 `nodes/metrics`、`nodes/stats`；KubeletFineGrainedAuthz（1.32 alpha、1.33 beta、1.36 GA）新增 `nodes/pods`、`nodes/healthz`、`nodes/configz` 等更细子资源，可避免为监控授予 `nodes/proxy`。
  6. **验证**：
     ```bash
     curl -sk https://<node>:10250/pods                    # 期望 401 Unauthorized
     kubectl get --raw /api/v1/nodes/<node>/proxy/configz | jq '.kubeletconfig.authentication,.kubeletconfig.authorization'
     kubectl auth can-i get nodes/proxy --as=system:serviceaccount:monitoring:prometheus
     ```
- **易错点 / 面试官关注**：
  - 只关匿名、不改 `AlwaysAllow`：任何能通过认证的人（包括任意 SA token）都能 exec。
  - 把 Node 授权器和 kubelet 的 Webhook 授权混为一谈（一个管 kubelet 出站调用 apiserver，一个管别人入站调用 kubelet）。
  - 给 Prometheus 等监控 SA 授 `nodes/proxy`。
- **延伸**：kubernetes-questions.md Q44（TLS Bootstrapping）、Q21；本节"集群安全基线"题；linux 模块（端口与防火墙）

### Q56. Secret 静态加密怎么配、怎么轮换密钥、怎么证明它真的加密了？什么时候该上外部密钥管理？
- **难度**：🔴 高级
- **关键词**：EncryptionConfiguration, aescbc, aesgcm, secretbox, KMS v2, External Secrets Operator, Secrets Store CSI
- **概念速记**：
  - **EncryptionConfiguration**：apiserver 用 `--encryption-provider-config` 加载的配置，按资源类型列出 provider 列表；**列表第一个 provider 用于加密写入，所有 provider 按顺序尝试解密读取**。
  - **provider**：`identity`（不加密）、`aescbc` / `aesgcm` / `secretbox`（本地密钥写在配置文件里）、`kms`（信封加密：DEK 加密数据、外部 KMS 的 KEK 加密 DEK；KMS v2 自 1.29 GA，v1 已弃用）。
  - **外部密钥管理**：Vault / 云 Secret Manager 等作为事实源，通过 External Secrets Operator（同步成 K8s Secret）、Secrets Store CSI Driver（以卷挂载文件）或 Vault Agent 注入（sidecar）交给 Pod。
- **问题**：合规要求"etcd 及其备份中不得出现明文凭据"。请给出落地方案、密钥轮换步骤和验收方法，并比较几种外部密钥方案。
- **参考答案**：
  1. **配置**（所有 control-plane 节点一致）：
     ```yaml
     apiVersion: apiserver.config.k8s.io/v1
     kind: EncryptionConfiguration
     resources:
       - resources: ["secrets"]
         providers:
           - kms:
               apiVersion: v2
               name: cloud-kms
               endpoint: unix:///var/run/kmsplugin/socket.sock
           - identity: {}        # 兜底：能读出开启加密前写入的明文旧数据
     ```
     本地密钥方案中 `secretbox` / `aesgcm` 优于 `aescbc`（官方已不推荐 aescbc），但本地方案的密钥就放在 control-plane 节点磁盘上——**拿到节点磁盘和 etcd 备份的人同样能解密**，所以合规场景优先 KMS。aesgcm 还要求频繁轮换密钥。
  2. **存量数据要重写**：开启加密只影响之后的写入，已有 Secret 仍是明文：
     ```bash
     kubectl get secrets -A -o json | kubectl replace -f -
     ```
  3. **验收**（直接看 etcd，而不是看 kubectl——kubectl 返回的永远是解密后的结果）：
     ```bash
     ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
       --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
       get /registry/secrets/default/my-secret | hexdump -C | head
     # 期望看到前缀 k8s:enc:kms:v2:<name>: 或 k8s:enc:aescbc:v1:<key>:，而不是可读的明文
     ```
  4. **本地密钥轮换**（多 apiserver 时必须分步，否则会出现某台 apiserver 读不了新数据）：①把新 key 加到 provider 的**第二位**，滚动重启所有 apiserver（此时所有实例都能解新 key）；②把新 key 挪到**第一位**，再滚动重启；③`kubectl get secrets -A -o json | kubectl replace -f -` 用新 key 重写；④删除旧 key 并重启。KMS v2 的 KEK 轮换在 KMS 侧完成，apiserver 通过 key ID 变化感知，代价小得多。
  5. **静态加密不解决的问题**：有 `get secrets` 权限的人照样读明文；Pod 内以环境变量注入的 Secret 会出现在 `/proc/<pid>/environ` 和崩溃转储里（OWASP 建议用只读卷挂载）；镜像里打包的密钥要靠 Trivy / Gitleaks 扫描发现。
  6. **外部方案比较**：

     | 方案 | 密钥是否进 etcd | 轮换 | 适用 |
     | --- | --- | --- | --- |
     | External Secrets Operator | 是（同步成 K8s Secret） | 按 `refreshInterval` 拉取 | 应用不改造、要兼容 `envFrom`/`secretKeyRef`；GitOps 友好（Git 里只有 ExternalSecret 引用） |
     | Secrets Store CSI Driver | 默认否（只挂文件；开 sync 才生成 Secret） | 轮询更新挂载文件 | 不想让密钥落 etcd；依赖 CSI 卷，Pod 启动依赖外部系统可用 |
     | Vault Agent Injector | 否（sidecar 写共享卷） | 支持动态密钥（如数据库临时账号） | 已在用 Vault、需要动态 / 租约型凭据 |
     | Sealed Secrets | 是（集群内解密成 Secret） | 手工重新加密 | 只解决"密文可进 Git"，不是密钥管理 |

     共同代价：外部系统成为 Pod 启动的依赖（要 HA、要缓存策略）；身份认证通常靠 SA 投影 token 联邦（见本节"工作负载身份"题）。
- **易错点 / 面试官关注**：
  - 开启加密后不重写存量 Secret，就宣称"已加密"。
  - 用 `kubectl get secret -o yaml` 验证加密（看到 base64 就以为没加密，或以为看到的是密文）。
  - 多 control-plane 节点配置不一致，或轮换顺序错误导致部分 apiserver 报解密失败。
  - provider 列表第一位放 `identity`：等于没开加密。
- **延伸**：kubernetes-questions.md Q28、Q48（Secret 风险与热更新）、Q40（etcd）；cloud-security 模块（KMS / 密钥管理）

### Q57. PSP 移除后怎么做 Pod 安全基线？Pod Security Admission 的三级三模式怎么灰度上线？seccomp / AppArmor / SELinux 又补了什么？
- **难度**：🔴 高级
- **关键词**：Pod Security Admission, privileged/baseline/restricted, enforce/audit/warn, seccomp RuntimeDefault, Security Profiles Operator
- **概念速记**：
  - **Pod Security Standards（PSS）**：三档策略——`privileged`（不限制）、`baseline`（禁止已知提权：特权容器、hostNetwork/PID/IPC、hostPath、hostPort、额外 capabilities 等）、`restricted`（再要求非 root、`allowPrivilegeEscalation: false`、`capabilities.drop: [ALL]`、seccomp 为 `RuntimeDefault` 或 `Localhost`、受限卷类型）。
  - **Pod Security Admission（PSA）**：内置准入控制器，按命名空间标签 `pod-security.kubernetes.io/<mode>: <level>` 执行，mode 有 `enforce`（拒绝）、`audit`（写审计日志）、`warn`（返回客户端警告）。PodSecurityPolicy 在 1.21 弃用、**1.25 移除**。
  - **seccomp / AppArmor / SELinux**：都是 Linux 内核 LSM/过滤机制。seccomp 限制可用系统调用；AppArmor 按路径限制文件/能力访问；SELinux 按标签强制访问控制。**Security Profiles Operator（SPO）**把这些 profile 做成 CRD（`SeccompProfile`、`AppArmorProfile`、`SelinuxProfile`），自动分发到各节点，并能通过 `ProfileRecording` 录制、`ProfileBinding` 按镜像绑定。
- **问题**：一个有 200 个命名空间的老集群要从"无约束"升级到 restricted 基线，怎么做才不把业务打挂？restricted 之外还要做什么？
- **参考答案**：
  1. **先摸底，不拦截**：用 server 端 dry-run 评估每个命名空间升级到某级别会有哪些 Pod 违规：
     ```bash
     kubectl label --dry-run=server --overwrite ns --all pod-security.kubernetes.io/enforce=baseline
     ```
  2. **三模式分层灰度**：全部命名空间先打 `enforce=baseline` + `warn=restricted` + `audit=restricted`；**warn/audit 对 Deployment 等工作负载模板也会提示**，而 enforce 只检查 Pod——所以单靠 enforce，违规 Deployment 能创建成功但 ReplicaSet 建不出 Pod（报错在 `kubectl describe rs` 的事件里）。整改后逐个命名空间切 `enforce=restricted`。
  3. **版本钉住**：加 `pod-security.kubernetes.io/enforce-version: v1.xx`，避免升级 K8s 时标准收紧导致突发拒绝；系统组件（CNI、CSI、日志 agent）的命名空间保留 `privileged`，或在 AdmissionConfiguration 的 `exemptions`（usernames / runtimeClasses / namespaces）中豁免。
  4. **PSA 的边界**：只有三档、不能按字段定制（如"只允许某个 hostPath"）、不能改写。需要定制规则用 ValidatingAdmissionPolicy（CEL）或 Kyverno / Gatekeeper；需要自动补默认值（如自动加 `runAsNonRoot`）用 mutating 策略。
  5. **restricted 之外——运行时最小化**：
     - **seccomp**：kubelet 配 `seccompDefault: true`（1.27 GA）让所有容器默认 `RuntimeDefault`，而不是 Unconfined；高价值服务用 `Localhost` 自定义 profile。
     - **AppArmor**：1.30 起用 `securityContext.appArmorProfile` 字段（GA），旧的 `container.apparmor.security.beta.kubernetes.io/*` 注解已弃用。
     - **SELinux**：`securityContext.seLinuxOptions`，在 RHEL/OpenShift 系更常见。
     - **用 SPO 落地**：给命名空间打 `spo.x-k8s.io/enable-recording` 标签，创建 `ProfileRecording`（eBPF 或审计日志方式）在测试环境录制真实系统调用 → 生成 `SeccompProfile` → SPO 写到各节点 `/var/lib/kubelet/seccomp/operator/<name>.json` → Pod 用 `seccompProfile: {type: Localhost, localhostProfile: operator/<name>.json}` 引用，或用 `ProfileBinding`（命名空间需 `spo.x-k8s.io/enable-binding` 标签）按镜像自动绑定，适合不能改第三方 chart 的场景。profile 被 Pod 使用时受 finalizer 保护不能删除。
     - 录制的 profile 先以 `SCMP_ACT_LOG` 观察，再切成拒绝，避免冷门代码路径（如异常处理）在生产触发被拒的系统调用。
  6. **主机层补充**（OWASP）：在节点上用 `/etc/modprobe.d/` 黑名单禁止自动加载不需要的内核模块（如 `dccp`、`sctp`），因为非特权进程创建特定 socket 就可能触发模块加载、扩大内核攻击面；不可信负载考虑 gVisor / Kata 等沙箱 RuntimeClass。
- **易错点 / 面试官关注**：
  - 只开 `enforce`，不知道 Deployment 能创建成功但 Pod 起不来，排查时只看 Deployment。
  - 认为 PSA 能替代 Kyverno/Gatekeeper（它不能定制、不能改写）。
  - `hostNetwork: true` 的 Pod 同时会绕过 NetworkPolicy——baseline 禁止它也是这个原因。
  - 直接在生产强制录制出的 seccomp profile，没有 LOG 观察期。
- **延伸**：kubernetes-questions.md Q27（securityContext 基础）、Q26（准入/OPA）；「扩展 Kubernetes」节的 ValidatingAdmissionPolicy 题；linux 模块（namespace/cgroup/capabilities）

### Q58. 设计一套 NetworkPolicy 默认拒绝（default-deny）方案：要放行哪些"隐形依赖"？有哪些 YAML 语义陷阱？
- **难度**：🔴 高级
- **关键词**：default-deny, policyTypes, DNS egress, namespaceSelector, ipBlock, AdminNetworkPolicy
- **概念速记**：
  - **隔离语义**：Pod 默认不隔离；**只要被某个策略的 `podSelector` 选中，该方向（Ingress/Egress）就变成"只允许被列出的流量"**。多个策略取并集（只有 allow，没有 deny，与顺序无关）。
  - **policyTypes**：不写时默认只有 `Ingress`（若策略含 `egress` 规则则自动带 `Egress`）。default-deny egress 必须显式写 `Egress`。
  - **执行者是 CNI**：Flannel 等不支持的 CNI 上，NetworkPolicy 对象能创建但**完全不生效**。
- **问题**：要求每个业务命名空间默认拒绝所有进出流量，再按需放行。请给出基础策略、必须放行的隐形依赖，以及上线不中断业务的步骤。
- **参考答案**：
  1. **基础策略**（每个命名空间一份）：
     ```yaml
     apiVersion: networking.k8s.io/v1
     kind: NetworkPolicy
     metadata: { name: default-deny-all }
     spec:
       podSelector: {}
       policyTypes: ["Ingress", "Egress"]
     ```
  2. **隐形依赖必须显式放行**：
     - **DNS**：egress 到 `kube-system` 中 `k8s-app: kube-dns` 的 **UDP 和 TCP** 53（大响应会回落 TCP）；用了 NodeLocal DNSCache 时还要放行其本地链路地址（通常 `169.254.20.10`，用 `ipBlock`）。
     - **Ingress Controller / 网关 → 后端**：放行来自 ingress 命名空间的流量；**kubelet 探针**一般不受 NetworkPolicy 影响（来自节点本机），但不同 CNI 实现有差异，需验证。
     - **访问 kube-apiserver**（Operator、使用 client-go 的应用）：多数 CNI 在 Service DNAT 之后评估策略，需要按 apiserver **实际端点 IP**（`kubectl get endpointslices -n default -l kubernetes.io/service-name=kubernetes`）写 `ipBlock`，只写 ClusterIP 不生效。
     - **监控抓取**：Prometheus 所在命名空间到各 Pod 的 metrics 端口；**跨命名空间调用**、外部数据库 / 云服务（`ipBlock` 或 CNI 的 FQDN 策略）。
  3. **选择器陷阱（高频）**：
     ```yaml
     ingress:
     - from:
       - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: frontend } }
         podSelector: { matchLabels: { app: web } }     # 同一元素：AND（frontend 命名空间里的 web）
     - from:
       - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: frontend } }
       - podSelector: { matchLabels: { app: web } }     # 两个元素：OR（frontend 全部 + 本命名空间的 web）
     ```
     一个 `-` 之差权限天壤之别。按命名空间名选择用自动标签 `kubernetes.io/metadata.name`（1.22 起），不要依赖手打标签。
  4. **其他边界**：`hostNetwork: true` 的 Pod 不受 NetworkPolicy 约束；`ipBlock` 不应用来匹配 Pod IP（Pod IP 是易变的，且源地址可能已被 SNAT）；NetworkPolicy 只到 L3/L4，没有日志、没有显式 deny、没有集群级优先级——集群管理员级的"任何租户都不能放开"规则需要 CNI 扩展（Calico `GlobalNetworkPolicy`、`CiliumClusterwideNetworkPolicy`）或 sig-network 的 AdminNetworkPolicy（policy-api 项目，仍为 alpha 阶段）。L7 / 身份级授权交给服务网格。
  5. **不中断上线**：①先用 CNI 的流量可观测（Cilium Hubble、Calico flow logs）采集真实通信矩阵；②按矩阵写 allow 策略并先部署；③利用 CNI 的审计/预演能力（如 Calico staged policy、Cilium policy audit mode）确认 default-deny 下没有将被丢弃的流量；④最后一个命名空间一个命名空间地加 default-deny；⑤把策略纳入 GitOps，配合 Kyverno 之类的策略在新建命名空间时自动生成 default-deny。
  6. **验证**：
     ```bash
     kubectl -n app run t --rm -it --image=nicolaka/netshoot --restart=Never -- \
       sh -c 'nslookup kubernetes.default; nc -zv -w2 backend 8080'
     kubectl describe networkpolicy -n app
     ```
- **易错点 / 面试官关注**：
  - 只写 Ingress 的 default-deny，以为出站也被拒绝了。
  - 开了 egress default-deny 忘了放行 DNS，症状是"所有调用超时"而不是"连接拒绝"。
  - namespaceSelector 与 podSelector 的 AND/OR 写错。
  - 在不支持 NetworkPolicy 的 CNI 上"配了策略"就当已隔离。
- **延伸**：kubernetes-questions.md Q15（NetworkPolicy 基础）、Q14（CNI 选型）、Q34（Cilium/eBPF）、Q35（多租户）；network 模块；service-mesh 模块（L7 授权）

### Q59. 接手一个陌生集群做安全基线评审，你会按什么顺序检查哪些项？（参考 OWASP Kubernetes Security Cheat Sheet）
- **难度**：⚫ 资深
- **关键词**：OWASP, etcd, 端口暴露, 审计日志, 供应链, 纵深防御
- **概念速记**：
  - **OWASP Kubernetes Security Cheat Sheet**：OWASP 维护的 K8s 加固清单，按"主机 → 组件 → 构建 → 部署 → 运行时 → 日志审计 → 供应链"分层组织。
  - **审计日志（audit log）**：apiserver 按 `--audit-policy-file` 中的规则记录"谁在何时对什么资源做了什么"，级别有 `None`/`Metadata`/`Request`/`RequestResponse`。
- **问题**：给你一天时间评审一个生产集群的安全状况，请给出优先级排序的检查清单，每项说明"怎么查"。
- **参考答案**：
  1. **最高优先级——能直接拿下整个集群的入口**：
     - **etcd**：写 etcd ≈ 集群 root，读 etcd 也能轻易提权（直接写 etcd 还能绕过所有准入）。查：etcd 是否强制 mTLS 客户端证书、2379/2380 是否只对 apiserver 开放、备份是否加密。
     - **端口暴露**：6443（apiserver）是否对公网开放；10250（kubelet）、10255（只读 kubelet，应关闭）、10257/10259（controller-manager/scheduler）、2379-2380（etcd）是否只在内网可达；NodePort 30000-32767 是否有意暴露。
     - **kubelet**：匿名访问和 `AlwaysAllow`（见本节 kubelet 题）。
     - **Dashboard 等管理 UI**：是否公网暴露、是否绑了 cluster-admin 的 SA。
  2. **身份与授权**：
     ```bash
     kubectl get clusterrolebindings -o json | jq -r '.items[] | select(.roleRef.name=="cluster-admin") | .metadata.name, (.subjects[]? | "  \(.kind) \(.namespace // "-")/\(.name)")'
     kubectl auth can-i --list --as=system:anonymous
     kubectl auth can-i --list --as=system:serviceaccount:default:default
     ```
     查谁拥有 cluster-admin、`system:anonymous` / `system:unauthenticated` 有没有被绑权限、通配符 `*` 的 Role、能读 secrets / create pods / exec 的 SA；人员认证是否走 OIDC 而非长期证书。
  3. **准入与工作负载**：命名空间的 PSA 标签分布（`kubectl get ns -L pod-security.kubernetes.io/enforce`）；特权容器、hostPath、hostNetwork、root 运行的 Pod 清单；是否限制镜像来源（只允许受信仓库、签名校验，OWASP 提到 ImagePolicyWebhook，现在更常用 Kyverno / Gatekeeper + cosign）；ResourceQuota / LimitRange 是否存在（防资源耗尽型 DoS）。
  4. **网络**：每个业务命名空间是否有 default-deny；CNI 是否真的支持 NetworkPolicy；是否有到云元数据地址（169.254.169.254）的出站限制。
  5. **数据**：Secret 静态加密是否开启且存量已重写；是否有密钥以环境变量注入或打包进镜像（Trivy / Gitleaks 扫描镜像文件系统）。
  6. **审计与检测**：apiserver 审计日志是否开启、是否外送（节点被攻破时本地日志不可信）；审计策略对 secrets 只记 `Metadata`（避免把密钥本身写进日志），对 `pods/exec`、RBAC 变更记 `RequestResponse`；有没有运行时检测（Falco / Tetragon）。
  7. **主机与版本**：K8s 版本是否仍在社区支持期内（大约一年，每年约三个小版本）；节点 OS 补丁、容器运行时版本；kube-bench 跑一遍 CIS Benchmark 作为客观基线：
     ```bash
     kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml && kubectl logs job/kube-bench
     ```
  8. **输出**：按"可被利用性 × 影响面"排序给出修复清单（例如：公网可达的匿名 kubelet > 遗留 cluster-admin 绑定 > 缺 default-deny > 未开审计），每项附验证命令与回归检查，而不是一份 200 项的平铺清单。
- **易错点 / 面试官关注**：
  - 一上来就扫镜像 CVE，忽略 etcd / kubelet / 匿名访问这种"一步到 root"的配置问题。
  - 审计策略对 secrets 记 `RequestResponse`，把密钥写进审计日志。
  - 只依赖 kube-bench 的通过率，不做攻击路径分析（KubeHound 类工具可以把 RBAC + 节点 + 容器关系画成图）。
  - 托管集群（EKS/GKE/AKS）把控制面责任当成自己的——要分清共享责任边界，重点在 RBAC、工作负载与云 IAM 集成。
- **延伸**：本节各题；kubernetes-questions.md Q24（Harbor 签名与扫描）、Q26、Q35；cloud-security 模块；collections/k8s-local-library.md（CKS 场景、NCC Group 1.24 审计）

**排障套路**（请求被拒：401 / 403 / 准入拒绝）：
1. **看错误属于哪一段**：`401 Unauthorized` → 认证失败（证书 CA 不对、token 过期/受众不对）；`Error from server (Forbidden): ... User "X" cannot <verb> resource "<r>"` → RBAC；`admission webhook "..." denied the request` / `violates PodSecurity "restricted:latest"` → 准入。
2. **确认 apiserver 认出的身份**：`kubectl auth whoami`；SA 场景解码 token 看 `sub`、`aud`、`exp`：`cut -d. -f2 <token-file> | base64 -d 2>/dev/null | jq`。
3. **模拟授权**：`kubectl auth can-i create deployments -n prod --as=system:serviceaccount:prod:app`；`kubectl auth can-i --list -n prod --as=...`；找绑定：`kubectl get rolebindings,clusterrolebindings -A -o wide | grep <subject>`。
4. **Pod 没创建出来但 Deployment 成功**：看 `kubectl describe rs <rs>` 的事件（PSA/webhook 拒绝 Pod 时报错在这里），再看 `kubectl get ns <ns> --show-labels` 的 PSA 标签。
5. **准入链排查**：`kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations,validatingadmissionpolicies,validatingadmissionpolicybindings`；webhook 超时看其 Service/Endpoints 与 Pod 日志。
6. **kubelet 侧**（`kubectl logs/exec` 报 401/403 或 x509）：检查 kubelet 服务端证书是否过期、`kubectl get csr` 有无 Pending 的 `kubelet-serving` CSR；apiserver 的 kubelet 客户端身份是否有 `nodes/proxy`。
7. **最终证据**：apiserver 审计日志按 `user.username` 和 `responseStatus.code` 过滤，确认请求实际被哪一段拒绝。

---

---

## 11. 可观测性与运行时诊断

**概念地图**：三支柱——**Metrics**（Prometheus，趋势/告警）、**Logs**（采集如 Loggie/Fluent Bit，还原现场）、**Traces**（OpenTelemetry，跨服务链路）。运行时层可用 eBPF/OTel 观测系统调用与容器行为。

- **数据从哪来**：容器 stdout/stderr → 容器运行时写到节点 `/var/log/pods/` → 节点级 agent 采集；资源指标 → kubelet/cAdvisor → metrics-server（`kubectl top`）或 Prometheus；对象状态 → kube-state-metrics；节点健康 → node-problem-detector 写 Node Condition / Event；控制面 → 各组件 `/metrics`；链路 → OTel SDK / 网格 sidecar → OTel Collector。
- **分层**：基础设施（节点、内核）→ K8s 组件（apiserver、etcd、kubelet、运行时）→ 工作负载（RED/USE）→ 业务指标；网格（Istio + Kiali）在服务间这一层提供"零埋点"的拓扑和黄金指标。
- **原则**：告警打在症状（SLO、用户可感知）上，诊断用原因指标；三类信号用 `trace_id`、Pod/Node 标签等 Resource 属性关联。

### Q60. Metrics / Logs / Traces 各解决什么问题？为什么三者要关联？
- **难度**：🟡 中级
- **关键词**：Prometheus, OpenTelemetry, logs, traces, 关联
- **概念速记**：Metrics 告诉你「有没有问题、何时」，Logs 告诉你「发生了什么」，Traces 告诉你「在链路的哪一跳」。
- **问题**：线上 P99 延迟突增，你会如何用三支柱逐步定位？OpenTelemetry 在其中的角色？
- **参考答案**：
  1. Metrics（告警入口）：看 RED（Rate/Errors/Duration）与资源饱和度，定位「哪个服务、什么时间」。
  2. Traces：对该服务的慢请求下钻 span，找到耗时最长的下游/DB 调用（哪一跳）。
  3. Logs：到那一跳的实例按 trace_id 拉日志看具体错误/堆栈（为什么）。
  4. **OpenTelemetry** 统一采集三类信号并用 `trace_id`/`exemplar` 打通，避免各系统割裂；运行时可观测（eBPF/OTel）还能看系统调用级异常。
- **易错点**：只堆监控不做关联（有海量指标却无法从告警一路下钻到根因）。
- **延伸**：observability 模块；[opentelemetry / runtime-observability 文档](#附录-a资料来源)
### Q61. K8s 日志架构怎么选：节点级 agent、sidecar 还是应用直推？kubelet 的日志轮转会带来什么坑？
- **难度**：🟡 中级
- **关键词**：node-level agent, sidecar, containerLogMaxSize, /var/log/pods, native sidecar, Fluent Bit
- **概念速记**：
  - **容器日志落盘路径**：应用写 stdout/stderr → 容器运行时（containerd/CRI-O）按 CRI 日志格式写到 `/var/log/pods/<ns>_<pod>_<uid>/<container>/<n>.log`，`/var/log/containers/*.log` 是指向它的软链接。`kubectl logs` 就是 kubelet 读这个文件。
  - **日志轮转**：由 **kubelet** 负责（不是 logrotate），KubeletConfiguration 的 `containerLogMaxSize`（默认 10Mi）和 `containerLogMaxFiles`（默认 5）。
  - **原生 sidecar**：`initContainers` 中 `restartPolicy: Always` 的容器——先于业务容器启动、伴随整个 Pod 生命周期、在业务容器之后退出（1.29 beta 默认开启，1.33 GA）。
- **问题**：比较三种日志采集模式；业务反馈"`kubectl logs` 只能看到最近几分钟的日志"和"Pod 重建后日志丢了"，原因是什么？
- **参考答案**：
  1. **节点级 agent（DaemonSet，首选）**：Fluent Bit / Vector / Grafana Alloy 等 tail `/var/log/pods`，用 K8s 元数据过滤器补充 namespace/pod/label。优点：应用零改造、每节点一份开销；缺点：只能收 stdout/stderr，多行堆栈需在 agent 侧做多行合并，agent 自身要配缓冲和背压（否则后端慢时节点内存/磁盘被打满）。
  2. **sidecar**：①"流式 sidecar"把应用写在文件里的日志 `tail` 到自己的 stdout，再由节点 agent 收——日志在磁盘上存两份；②"agent sidecar"每个 Pod 一个采集器直推后端——资源开销按 Pod 数放大，且日志不进 `kubectl logs`。只在应用只能写文件、或租户需要独立管道时用。老的 sidecar 有启停顺序问题（Job 主容器退出后 sidecar 不退导致 Job 不完成；启动时 sidecar 未就绪丢日志）——过去要靠 Kubexit 之类的工具协调启动/退出顺序，现在用**原生 sidecar** 解决。
  3. **应用直推**（SDK 直接发 OTLP/Kafka）：延迟最低、结构化最好，但应用和日志后端强耦合，后端故障会反压应用；通常只用于审计/业务事件这类必须不丢的数据。
  4. **"只能看到最近几分钟"**：kubelet 轮转后 `kubectl logs` **只读当前文件**，高日志量服务 10Mi 可能几分钟就轮转；按需调大 `containerLogMaxSize`，但根本解是集中采集。`kubectl logs --previous` 只能看上一次重启的容器，Pod 被删除或驱逐后节点上的日志目录随之清理——**集中化日志是唯一的事后取证手段**。
  5. **轮转与采集的竞态**：日志写入速度过快时，agent 还没读完旧文件就被轮转删除导致丢日志；agent 要用 inode 跟踪、刷盘位置（DB/offset 文件）放 hostPath，节点重启后续读。
  6. **工具演进**：Promtail 已进入 EOL，Grafana 官方迁移到 Alloy；EFK 中 Fluentd 多被更轻的 Fluent Bit 替代；后端在 Elasticsearch（全文索引、贵）与 Loki（只索引标签、便宜，但高基数标签会拖垮它）之间按查询模式选。
  7. **排查命令**：
     ```bash
     kubectl logs <pod> -c <ctr> --previous --timestamps
     ls -l /var/log/pods/<ns>_<pod>_<uid>/<ctr>/       # 节点上看轮转文件
     crictl logs --tail 100 <container-id>
     journalctl -u kubelet | grep -i 'log rotat'
     ```
- **易错点 / 面试官关注**：
  - 以为日志轮转由节点 logrotate 负责；或以为 `kubectl logs` 能翻到被轮转的历史文件。
  - 在 Loki 中把 `pod`、`trace_id` 之类的高基数字段做成标签。
  - 日志里打印 Secret / token（结合审计和合规要求做脱敏）。
- **延伸**：本节「三支柱」题；kubernetes-questions.md Q39（Event）、Q23（kubectl 调试）；observability 模块（日志体系）

### Q62. OpenTelemetry 在 K8s 里怎么部署？能不能把 kube-apiserver、kubelet、containerd 也纳入同一条 trace？
- **难度**：🔴 高级
- **关键词**：OTel Collector, agent + gateway, k8sattributes, tail sampling, APIServerTracing, KubeletTracing, CRI tracing
- **概念速记**：
  - **OTel Collector**：独立进程，流水线为 receiver（OTLP、Prometheus、filelog 等）→ processor（batch、memory_limiter、k8sattributes、采样）→ exporter（发往 Tempo/Jaeger/Prometheus/Loki/厂商后端）。
  - **部署模式**：sidecar（每 Pod 一个）、agent（DaemonSet，每节点一个，就近接收并补节点/Pod 元数据）、gateway（Deployment，集中做采样、脱敏、出口）。生产常用 **agent + gateway**。
  - **组件级 tracing**：kube-apiserver（`APIServerTracing`）与 kubelet（`KubeletTracing`）都在 1.22/1.25 引入 alpha、1.27 升 beta 默认开启，通过 OTLP gRPC 导出 span；containerd（1.6+ tracing 插件）、CRI-O（1.23+）也支持，通过 CRI gRPC 调用传播 W3C trace context。
- **问题**：请设计集群内的 OTel 采集拓扑，说明尾部采样怎么做；再说明如何用组件级 tracing 排查"Pod 创建慢"。
- **参考答案**：
  1. **拓扑**：应用 SDK（或 OTel Operator 的自动注入：Pod 注解 `instrumentation.opentelemetry.io/inject-java: "true"` 等）→ 本节点 agent（DaemonSet，通过 `status.hostIP` 下发 OTLP 地址，避免跨节点）→ gateway → 后端。agent 用 `k8sattributes` processor 按来源 IP 补 `k8s.pod.name`、`k8s.namespace.name`、`k8s.deployment.name` 等（需要对 pods/namespaces/replicasets 的 get/list/watch RBAC）；所有 Collector 都要开 `memory_limiter`（放在 processor 链最前）和 `batch`。
  2. **尾部采样（tail sampling）**：要等整条 trace 的 span 到齐才能决定"保留错误/慢请求"，所以**同一 trace 的 span 必须落到同一个 gateway 实例**：在 agent 或第一层 gateway 用 `loadbalancing` exporter 按 traceID 做一致性哈希，第二层 gateway 运行 `tail_sampling` processor。代价是 gateway 要缓存决策窗口内的全部 span（内存随 QPS×等待时间增长）。头部采样（SDK 侧按比例）便宜但会丢掉罕见错误。
  3. **组件级 tracing 配置**：
     ```yaml
     # kube-apiserver: --tracing-config-file=/etc/kubernetes/tracing.yaml
     apiVersion: apiserver.config.k8s.io/v1beta1
     kind: TracingConfiguration
     endpoint: localhost:4317          # 本机 Collector 的 OTLP gRPC
     samplingRatePerMillion: 100       # 万分之一
     ---
     # kubelet: KubeletConfiguration 片段（1.27+ 无需再开 feature gate）
     tracing:
       endpoint: localhost:4317
       samplingRatePerMillion: 100
     ```
     CRI-O 用 `[crio.tracing]` 的 `enable_tracing`、`tracing_sampling_rate_per_million`；containerd 1.x 在 `config.toml` 配 tracing 插件（`io.containerd.tracing.processor.v1.otlp`），2.x 改用 `OTEL_*` 环境变量。
  4. **排查 Pod 创建慢**：一条 trace 可以从 kubelet 的 `SyncPod` 一路连到 CRI 的 `RunPodSandbox`（含 CNI 调用）、`PullImage`、`CreateContainer`、`StartContainer`，直接看出时间耗在拉镜像、CNI 分配 IP 还是 runtime 创建；apiserver trace 则能看出请求耗在准入 webhook 还是 etcd。runc/crun 等 OCI 运行时本身没有 OTel 支持，最底层仍要靠日志/eBPF。
  5. **成本与边界**：组件 tracing 会给控制面带来额外 CPU 与网络开销，并且需要维护 Collector + 后端；采样率在生产保持很低，排障时临时调高。它不替代指标告警——是"已知问题点"后的放大镜。
- **易错点 / 面试官关注**：
  - 在 gateway 前用普通轮询负载均衡还做尾部采样，导致同一 trace 被拆散、采样决策错误。
  - 不配 `memory_limiter`，后端变慢时 Collector OOM 连带丢数据。
  - 以为开了组件 tracing 就能看到容器内应用的 span（需要应用自己埋点并传播上下文）。
  - 引用旧文档仍去开 `KubeletTracing` feature gate 或用 alpha 版配置 API。
- **延伸**：本节「三支柱」题；kubernetes-questions.md Q34（eBPF/Hubble）；observability 模块（链路追踪、采样）

### Q63. node-problem-detector（NPD）解决什么问题？它和 kubelet 自己上报的节点状态有什么区别？发现问题后谁来修？
- **难度**：🟡 中级
- **关键词**：node-problem-detector, NodeCondition, Event, kernel monitor, custom plugin, 自动修复
- **概念速记**：
  - **NPD**：以 DaemonSet（或宿主机守护进程）运行，读取内核日志、journald、自定义脚本结果，把**永久性问题**写成 Node 的 **Condition**（如 `KernelDeadlock`、`ReadonlyFilesystem`、`FrequentKubeletRestart`），把**临时性问题**写成 **Event**（如 `OOMKilling`、`TaskHung`）。
  - **kubelet 自身的节点状态**：只有 `Ready`、`MemoryPressure`、`DiskPressure`、`PIDPressure` 等少数 Condition，看不到内核死锁、文件系统只读、NTP 漂移、GPU 掉卡这类"kubelet 仍在心跳但节点已不可用"的问题。
- **问题**：生产中出现"节点 Ready，但调度上去的 Pod 全部启动失败/卡住"的情况，如何用 NPD 提前发现并自动处理？
- **参考答案**：
  1. **部署**：DaemonSet，挂载宿主机 `/var/log`（或 journald 目录）只读、`/dev/kmsg`；用 ConfigMap 覆盖内置配置，按发行版确认日志路径（官方文档特别提示这一点）。很多云厂商已作为插件默认安装。
  2. **监控器类型**：
     - `kernel-monitor`：匹配内核日志正则（如 `task .* blocked for more than`、`Remounting filesystem read-only`）。
     - `systemd`/`journald` 监控：kubelet、容器运行时频繁重启。
     - `custom-plugin-monitor`：执行自定义脚本，退出码 `0`=正常、`1`=异常、`2`=未知——用来检查 NTP、DNS、GPU（`nvidia-smi`）、磁盘 IO 错误等。
     - `system-stats-monitor`：导出主机指标给 Prometheus。
  3. **消费 Condition 才有价值**：NPD **只报告不修复**。下游可以是：①告警（kube-state-metrics 的 `kube_node_status_condition{condition="KernelDeadlock",status="true"}`）；②自动修复控制器——cordon + drain 后重启/替换节点（Draino 类工具、Node Healthcheck Operator、云厂商的节点自动修复、Cluster API 的 MachineHealthCheck 都可以按自定义 Condition 判定）；③调度规避：配合给节点打污点，避免新 Pod 被调度上去。
  4. **设计取舍**：自动修复要有**速率限制**（如同时最多修复 N 台或集群的 X%），否则一次误报规则或全局性问题（如共享存储故障）会把整个集群的节点同时 drain 掉；先只告警观察误报率，再逐条规则开启自动修复。
  5. **验证**：
     ```bash
     kubectl get node <node> -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
     kubectl get events --field-selector involvedObject.kind=Node,involvedObject.name=<node>
     kubectl -n kube-system logs ds/node-problem-detector
     ```
- **易错点 / 面试官关注**：
  - 以为 NPD 会自动重启/修复节点。
  - 只用 Event 不用 Condition：Event 默认只保留约 1 小时且不可被调度/修复控制器稳定消费。
  - 无速率限制的自动 drain 放大故障。
- **延伸**：kubernetes-questions.md Q7（节点 NotReady）、Q20（驱逐）；第「排障方法论」节节点 NotReady 题；gpu-ai 模块（GPU 掉卡检测）

### Q64. Kiali 的服务拓扑图是怎么画出来的？网格可观测和应用自己埋点相比，盲区在哪？
- **难度**：🟡 中级
- **关键词**：Kiali, Istio telemetry, istio_requests_total, 配置校验, ambient, waypoint
- **概念速记**：
  - **Kiali**：Istio 的可观测与配置控制台，展示服务拓扑、流量/延迟/错误率、Istio 配置校验，并链接到 Jaeger/Tempo 的链路和 Grafana 面板。
  - **数据来源**：Kiali **自己不存数据**，拓扑和黄金指标来自 Prometheus 里 Envoy 上报的标准指标（如 `istio_requests_total`、`istio_request_duration_milliseconds`），配置来自 K8s API。
- **问题**：团队上了 Istio + Kiali，发现有些服务在拓扑图里没有，或者边上全是 "unknown"。请解释原因，并说明网格可观测的边界。
- **参考答案**：
  1. **拓扑是"由流量画出来的"**：图上的边来自时间窗口内的请求指标，没有流量（或超出 Prometheus 保留期）的服务就不出现；不是从 Service/VirtualService 配置推导的。
  2. **"unknown" / 缺失的常见原因**：调用方没有注入 sidecar（或 ambient 未纳管），源身份无法识别；Pod 缺少 `app` / `version` 标签（Kiali 按这些标签聚合成 app / versioned app 图）；绕过网格的直连（hostNetwork、访问外部 IP 未配置 ServiceEntry 时显示为 PassthroughCluster）；Prometheus 抓取 Envoy 指标失败。
  3. **配置校验是 Kiali 的另一核心价值**：例如 VirtualService 引用了不存在的 DestinationRule subset、DestinationRule 的 TLS 模式与 PeerAuthentication 冲突导致 503，这类错误在 Kiali 中直接标红，比翻 YAML 快。
  4. **网格可观测的盲区**：只看得到**进出 Pod 的网络调用**——进程内耗时（锁、GC、慢 SQL 拼装）、异步消息链路需要应用埋点；Envoy 能生成 span，但**trace 上下文必须由应用透传 header**（`traceparent` 或 B3），否则每一跳都是孤立的 trace。默认采样率很低（常见 1%），排障时需临时调高。
  5. **ambient 模式差异**：ztunnel 只提供 L4（TCP 连接、字节数）指标；HTTP 级的请求数、状态码、延迟需要为命名空间/服务部署 waypoint 代理。
  6. **成本**：Istio 标准指标带有大量标签（源/目的 workload、版本、响应码等），服务多时 Prometheus 时间序列数暴涨；可用 Telemetry API 删除不需要的维度，或对历史数据做降采样。
  7. **过时用法提醒**：`istioctl install --set addonComponents.kiali.enabled=true` 是很早期 Istio 的写法，现已移除；现在用 Kiali 的 Helm chart / Operator，或 Istio 发行包 `samples/addons` 中的示例清单（仅用于演示）。访问：`kubectl -n istio-system port-forward svc/kiali 20001:20001`。
- **易错点 / 面试官关注**：
  - 以为 Kiali 是独立的监控系统（它依赖 Prometheus 的保留期和抓取质量）。
  - 以为上了网格就有完整分布式追踪（不透传 header 就串不起来）。
  - 生产暴露 Kiali 时使用匿名认证（应接 OIDC/token 并做 RBAC）。
- **延伸**：service-mesh 模块（Istio 架构、ambient、可观测）；kubernetes-questions.md Q12

### Q65. 控制面该告警什么？请分别给出 apiserver、etcd、scheduler、controller-manager、kubelet 的关键信号与阈值思路。
- **难度**：🔴 高级
- **关键词**：apiserver SLO, APF, etcd fsync, db size, scheduler_pending_pods, workqueue, 证书过期
- **概念速记**：
  - **症状告警 vs 原因指标**：告警（尤其 page 级）打在用户可感知的症状上，如 API 可用性与延迟 SLO 的错误预算燃烧率；原因指标（etcd fsync、队列深度）用于看板与低优先级告警。
  - **APF（API Priority and Fairness）**：apiserver 按 FlowSchema / PriorityLevel 给请求排队与限流，替代旧的 max-inflight；被拒请求返回 429。
- **问题**：你负责一个自建集群的控制面监控，请列出最少但足够的告警集合，并说明每条为什么、阈值怎么定。托管集群又有什么不同？
- **参考答案**：
  1. **apiserver（入口，最高优先级）**：
     - 可用性：`apiserver_request_total{code=~"5.."}` 占比，按 SLO 做多窗口燃烧率告警（如 99.9% 可用）。
     - 延迟：`apiserver_request_duration_seconds` 的 P99，**按 verb 和 scope 区分，排除 `WATCH`/`CONNECT`**（长连接会污染延迟）；参考社区 SLO：单对象读写 P99 < 1s，list 按规模放宽到 30s 量级。
     - 限流：`apiserver_flowcontrol_rejected_requests_total` 持续增长，说明某个 PriorityLevel 打满（常见是某个 controller / 客户端暴力 list）。
     - 证书：apiserver/kubelet 客户端证书剩余有效期（kubeadm 证书默认一年）——用 `kubeadm certs check-expiration` 或 blackbox 探测 TLS 到期时间做告警。
  2. **etcd（集群的单点真相）**：
     - `etcd_server_has_leader == 0`（立即 page）；`increase(etcd_server_leader_changes_seen_total[1h])` 频繁切主（磁盘或网络抖动）。
     - `etcd_disk_wal_fsync_duration_seconds` P99 > 10ms、`etcd_disk_backend_commit_duration_seconds` P99 > 25ms（官方推荐的磁盘基线）——etcd 慢会表现为全集群 API 慢。
     - 存储配额：`etcd_mvcc_db_total_size_in_bytes / etcd_server_quota_backend_bytes` > 80%（默认配额 2GiB，超了进入只读告警状态 `NOSPACE`，集群写入全部失败）；需要定期 compaction + defrag。
  3. **kube-scheduler**：`scheduler_pending_pods{queue="unschedulable"}` 持续不为零且增长（资源不足/亲和性冲突）；`scheduler_schedule_attempts_total{result="error"}`；调度延迟直方图。
  4. **kube-controller-manager / 各类 controller**：`workqueue_depth` 与 `workqueue_queue_duration_seconds` 持续增长说明 reconcile 跟不上；leader election 频繁切换。自研 Operator 同样暴露 `controller_runtime_reconcile_errors_total`、`controller_runtime_reconcile_time_seconds`。
  5. **节点 / kubelet**：`kube_node_status_condition{condition="Ready",status!="true"}` 持续数分钟；`kubelet_pleg_relist_duration_seconds` P99 过高（PLEG 不健康会导致节点 NotReady，常因容器数过多或运行时卡死）；kubelet 证书轮转失败。
  6. **"监控本身"的告警**：对每个抓取目标设 `up == 0` 和 `absent(...)` 告警——控制面指标消失时，上面所有告警都会"静默通过"。
  7. **托管集群差异**：EKS/GKE/AKS 通常不开放 etcd、scheduler、controller-manager 的指标端点（或只暴露部分 apiserver 指标），控制面 SLA 由云厂商负责；你的重点转为 apiserver 客户端侧指标（请求延迟、429）、配额与节点/工作负载层。告警规则可以从 kube-prometheus 的 kubernetes-mixin 起步，再按集群规模调阈值。
- **易错点 / 面试官关注**：
  - apiserver 延迟告警不排除 WATCH，导致永远在告警。
  - 只监控 etcd 存活，不看 fsync 延迟和 db 大小——直到触发 `NOSPACE` 才发现。
  - 把每一条原因指标都配成 page 级告警，造成告警疲劳。
  - 没有 `absent()` 类告警，指标丢失时误以为一切正常。
- **延伸**：本节「三支柱」题；第「集群架构与控制面」节 Q1、Q2；kubernetes-questions.md Q38（千节点运维）、Q40（etcd）、Q21（证书）；sre-reliability 模块（SLO、燃烧率）

**排障套路**（日志"采不到 / 丢了 / 看不全"）：
1. **先确认源头有没有日志**：`kubectl logs <pod> -c <ctr> --timestamps | tail`；容器重启过加 `--previous`；进入节点 `crictl ps -a | grep <pod>` → `crictl logs <id>`。
2. **看节点上的文件**：`ls -l /var/log/pods/<ns>_<pod>_<uid>/<ctr>/`，确认轮转文件数量与大小是否符合 `containerLogMaxSize`/`containerLogMaxFiles`；`df -h /var/log`、`df -i` 排除磁盘/inode 满。
3. **kubelet 与运行时**：`journalctl -u kubelet --since "30 min ago" | grep -iE 'log|rotate'`、`journalctl -u containerd`；确认日志驱动/路径没有被自定义改掉。
4. **采集 agent**：`kubectl -n logging get ds` 看是否每个节点都有副本（新节点污点导致 DaemonSet 没调度上去很常见，需要 tolerations）；看 agent 日志中的背压、重试、`buffer full`、权限错误；检查它是否挂载了正确的宿主路径和 offset 存储。
5. **元数据与路由**：确认 K8s 元数据过滤器能访问 apiserver（RBAC），否则日志进了后端但没有 namespace/pod 标签，查询时"看起来丢了"。
6. **后端**：Loki 查看 `rate limit` / `stream limit` 拒绝；Elasticsearch 看 bulk 拒绝、索引只读（磁盘水位）；确认查询的时间范围与时区。
7. **事后改进**：为高日志量服务单独调大轮转阈值或降低日志级别；给 agent 设资源 requests/limits 与 PriorityClass，避免被驱逐。

---

---

## 12. 扩展 Kubernetes：CRD、控制器与 Operator

**概念地图**：K8s 的理念是"**可扩展而不修改（extensible without forking）**"。四条扩展路径：**API 扩展**（CRD；或 APIService 聚合层，如 metrics-server）、**控制器扩展**（自定义 controller / Operator）、**准入扩展**（Admission Webhook、CEL 的 ValidatingAdmissionPolicy）、**调度扩展**（Scheduler Framework，见调度一节）。

- **CRD + Controller = Operator**：CRD 只让 apiserver 能存取一种新对象（有 schema 校验，但没有行为）；controller 通过 informer watch 这些对象，在 reconcile 中把实际状态拉向 `spec`，并把观察到的结果写回 `status`。
- **controller 运行时链路**：Reflector List & Watch → DeltaFIFO → Indexer 缓存 + 事件回调 → **workqueue**（去重、限速）→ worker 调 `Reconcile(key)`（细节见 kubernetes-questions.md Q41、Q50）。
- **工具层次**：client-go（底层：informer、workqueue、leader election）→ controller-runtime（Manager、Reconciler、缓存 client、webhook server）→ Kubebuilder（脚手架 + 代码/清单生成）→ Operator SDK（在 Kubebuilder 之上加 OLM 打包、scorecard、Helm/Ansible 类型 Operator）。
- **对象生命周期配套**：`ownerReferences` 驱动垃圾回收、`finalizers` 保证删除前清理、`status.conditions` + `observedGeneration` 对外报告进度。

### Q66. 设计一个生产级 CRD：版本、校验、默认值、status 子资源、版本转换分别要注意什么？
- **难度**：🔴 高级
- **关键词**：CRD, structural schema, x-kubernetes-validations (CEL), storage version, conversion webhook, status subresource
- **概念速记**：
  - **structural schema**：CRD 的 `openAPIV3Schema` 必须完整声明每个字段的类型（`apiextensions.k8s.io/v1` 强制要求），apiserver 据此做校验、**剪除未知字段（pruning）**和默认值填充。
  - **served / storage 版本**：一个 CRD 可同时提供多个版本（`served: true`），但**只有一个**是 `storage: true`——etcd 中按该版本存储；读其他版本时由 apiserver 转换。
  - **conversion**：`strategy: None`（只改 apiVersion 字段，要求各版本 schema 完全兼容）或 `Webhook`（调用你的转换服务做字段映射）。
  - **CEL 校验规则**：`x-kubernetes-validations` 用 CEL 表达式写跨字段校验和"变更规则"（transition rule，用 `oldSelf` 比较新旧值），1.29 GA，无需 webhook。
- **问题**：你要为内部数据库平台设计 `Database` CRD，并在半年后从 `v1alpha1` 演进到 `v1`（字段 `size` 拆成 `cpu` + `memory`）。请说明 schema 设计要点和版本演进步骤。
- **参考答案**：
  1. **spec / status 分离**：用户只写 `spec`；controller 只写 `status`。开启 `subresources.status`（Kubebuilder 标记 `+kubebuilder:subresource:status`）后，主资源更新会忽略 status 改动、`/status` 子资源更新会忽略 spec 改动，且 status 变化不增加 `metadata.generation`——这是 `observedGeneration` 模式的基础。status 用标准 `[]metav1.Condition`（`type/status/reason/message/observedGeneration/lastTransitionTime`），不要发明私有的 `phase` 字符串机。
  2. **校验放在 schema 里，而不是 webhook 里**：类型、`enum`、`minimum`、`pattern`、`maxLength`/`maxItems`（同时用来控制 CEL 计算成本）、`required`；跨字段规则用 CEL，例如 `self.replicas <= 5 || self.tier == 'premium'`；不可变字段用 transition rule `self == oldSelf`。校验 ratcheting（1.30 beta 默认开启、1.33 GA）允许"老对象中已存在的不合规值在未改动时继续通过"，便于收紧规则。
  3. **默认值用 schema `default`**，在反序列化时由 apiserver 写入（可被用户看到、可审计），优于在 controller 里"偷偷"补默认值。
  4. **谨慎使用 `x-kubernetes-preserve-unknown-fields: true`**：它关闭剪除与校验，让字段拼写错误静默通过；只用于确实需要透传任意结构的子树。
  5. **为 Server-Side Apply 设计列表语义**：对象列表标 `x-kubernetes-list-type: map` + `x-kubernetes-list-map-keys: [name]`，否则多个管理者（GitOps 工具 + controller）SSA 时会整表覆盖对方的元素。
  6. **可用性细节**：`additionalPrinterColumns`（`kubectl get` 显示 Ready、Age）、`shortNames`、`categories`；需要 HPA 时开 `scale` 子资源；名称避免与内置资源冲突，group 用自己的域名。
  7. **版本演进 v1alpha1 → v1**：
     - ①新增 `v1`（`served: true, storage: false`），实现**转换 webhook**，在两版本间做无损往返（`size` ↔ `cpu`/`memory`；v1alpha1 无法表达的信息放 annotation 中保存，保证 round-trip 不丢数据）；
     - ②切换 `v1` 为 storage 版本；
     - ③**迁移存量对象**：对象只有在被重写时才会以新版本存储，需要对所有对象做一次无变化更新（如 `kubectl get databases -A -o json | kubectl replace -f -`，或 kube-storage-version-migrator / StorageVersionMigration），然后从 CRD 的 `status.storedVersions` 中移除 `v1alpha1`；
     - ④给旧版本加 `deprecated: true` + `deprecationWarning`，观察客户端使用后 `served: false`，最后删除。
     - 跳过③就删除旧版本，会导致 etcd 中仍是旧版本的对象无法读取。
  8. **转换 webhook 的运维代价**：它在**每次读写非存储版本**时都会被调用；webhook 挂了，该 CRD 的相关读写全部失败（包括 GC 和 namespace 删除）——需要多副本、PDB，并做好证书轮换（cert-manager CA 注入）。
- **易错点 / 面试官关注**：
  - 把校验都写进 validating webhook，增加可用性风险，而 schema + CEL 就能表达。
  - 删除旧版本前没有迁移存储版本、没清理 `storedVersions`。
  - controller 用 `Update()` 写整个对象，把用户 spec 和 status 互相覆盖。
  - 滥用 `preserve-unknown-fields`。
- **延伸**：kubernetes-questions.md Q11（Operator 基础）、Q50（生产级 controller）；本节 webhook 题

### Q67. 为什么说 controller 是"水平触发（level-triggered）"的？informer + workqueue 到底保证了什么、不保证什么？
- **难度**：⚫ 资深
- **关键词**：level-triggered, edge-triggered, workqueue, resourceVersion, 410 Gone, stale cache, expectations
- **概念速记**：
  - **边缘触发（edge-triggered）**：根据"发生了什么事件"做动作（收到 Add 就创建）；漏一个事件状态就永远错了。
  - **水平触发（level-triggered）**：不关心事件本身，只把事件当作"这个 key 可能需要看一看"的提示；每次 reconcile 都读取**当前完整状态**并收敛到期望状态。漏事件、重复事件、合并事件都不影响正确性。
  - **workqueue 的三个保证**：同一个 key 在队列中只有一份（去重 / 合并）；**同一个 key 不会同时被两个 worker 处理**（processing 期间再次加入会在处理完后重新入队）；失败 key 按限速器退避重试。
- **问题**：controller-runtime 的 FAQ 明确说"不要为 create/update/delete 写不同逻辑"。请解释原因，并说明 informer 缓存可能过期时，controller 怎样避免重复创建子资源。
- **参考答案**：
  1. **为什么不能区分事件类型**：①事件会被合并——对象在一个 reconcile 周期内被改了 5 次，你只看到一次；②controller 重启或 leader 切换后，informer 的初始 List 会把所有存量对象都当成 Add 送来；③watch 断开后若 resourceVersion 已被 etcd compaction 清掉，apiserver 返回 **410 Gone**，Reflector 必须**重新 List**，期间的 Delete 事件可能以"缓存中有、List 结果中没有"的形式补发（`DeletedFinalStateUnknown`）；④resync 会定期重放存量对象。因此 Reconcile 只拿到 `namespace/name`，必须自己读全部状态再决定做什么——包括"对象已不存在"时做清理（更可靠的做法是用 finalizer，见下一题）。
  2. **一个 controller 只调谐一种"根对象"**：子资源（Deployment、Service）的变化通过 `Owns()` / `EnqueueRequestForOwner` 或 `EnqueueRequestsFromMapFunc` 映射回根对象的 key，在根对象的 Reconcile 中一次性收敛所有状态。
  3. **缓存是"最终正确、可能稍旧"的**：刚创建的子资源可能还没进缓存，下一次 reconcile 看不到它就会再建一个。对策：
     - **确定性命名 + 乐观并发**：子资源名由父对象名派生（StatefulSet 用序号、Deployment 用 pod-template-hash），重复创建会得到 `AlreadyExists`，天然幂等；
     - 无法确定命名（`generateName`）时用 **expectations** 模式：记住"我已发出 N 个创建请求"，在缓存观察到它们之前不再创建（ReplicaSet controller 的做法），超时后再重试；
     - 更新时依赖 `resourceVersion` 乐观锁，冲突就重新排队而不是强写。
  4. **informer 层面的代价与优化**：每个 controller 进程对每种资源维持一份全量缓存——资源多时内存大、启动 List 慢。手段：缓存只 watch 需要的命名空间 / label selector（controller-runtime 的 cache options）；只需元数据时用 metadata-only informer；watch bookmark 减少重连后的 relist；大集群启用 apiserver 的流式 list 降低启动尖峰。
  5. **启动与故障切换**：重启后会对所有对象 reconcile 一遍，新变更会被积压在后面。controller-runtime 新增的**优先级队列**会把"初始 List / resync 且未变化"的对象降为低优先级；**warm replicas** 让备用副本在当选 leader 前就预热缓存，把故障切换从几分钟降到秒级（代价是备副本也要做全量 List/Watch，并且预热期间 `workqueue_depth` 指标会虚高）。
  6. **不保证的事**：不保证事件顺序、不保证每次变化都能观察到、不保证缓存与 etcd 一致、不保证跨 key 的处理顺序——这些都必须由"幂等 + 全量收敛"的 reconcile 来兜底。
- **易错点 / 面试官关注**：
  - 在 DeleteFunc 里做外部资源清理（事件可能丢失，或 controller 停机期间被删）。
  - 以为 resync 是从 apiserver 重新 List（它只是重放本地缓存，见 kubernetes-questions.md Q41）。
  - 为了"读到最新"在 Reconcile 里绕过缓存直接 Get apiserver，放大 apiserver 压力；只有确需强一致的少数读才这么做。
- **延伸**：kubernetes-questions.md Q41（Informer 组件）、Q50（幂等、限速、Finalizer、status 冲突）、Q11；第「集群架构与控制面」节 Q1

### Q68. client-go 手写、controller-runtime、Kubebuilder、Operator SDK（Go/Helm/Ansible）怎么选？
- **难度**：🟡 中级
- **关键词**：client-go, controller-runtime, Kubebuilder, Operator SDK, OLM, scorecard
- **概念速记**：
  - **controller-runtime**：kubernetes-sigs 的库，提供 Manager（共享缓存/client/scheme、leader election、metrics、健康检查、webhook server）和 `Reconciler` 接口；每个小版本对应一个 client-go 小版本，小版本间允许不兼容变更。
  - **Kubebuilder**：基于 controller-runtime 的脚手架：`kubebuilder init` / `create api` / `create webhook`，用 `+kubebuilder:` 标记（marker）经 controller-gen 生成 CRD、RBAC、webhook 清单与 DeepCopy 代码。
  - **Operator SDK**：Red Hat 主导，Go 类型 Operator 直接使用 Kubebuilder 插件，额外提供 **OLM** 打包（bundle、ClusterServiceVersion）、`scorecard` 检查，以及基于 Helm chart / Ansible 的 Operator 类型。
- **问题**：团队要把三类东西"Operator 化"：①一个已有 Helm chart 的无状态服务；②一个需要备份恢复、主从切换的数据库；③一个只需监听 Pod 打标签的小工具。分别怎么选？
- **参考答案**：
  1. **①已有 Helm chart 的无状态服务**：多数情况下**不需要 Operator**——Helm + GitOps 就够了。只有需要"安装之后持续调谐"（如漂移修复）时，才考虑 Operator SDK 的 Helm Operator（CR 的 spec 即 values）。
  2. **②有状态数据库（Day-2 运维：备份、升级、故障切换）**：Go + Kubebuilder（或 Operator SDK 的 Go 插件——两者生成的代码结构基本相同）。要向 OpenShift / OperatorHub 分发、需要 OLM 管理升级通道和依赖时选 Operator SDK；只在自家集群用 Kubebuilder + Helm/Kustomize 发布即可。
  3. **③小工具**：controller-runtime 直接写一个 Reconciler（几十行），不必上完整脚手架；只读监听类工具甚至可以只用 client-go 的 informer。手写 client-go 的 workqueue + informer 只在需要极致控制（自定义队列、特殊缓存）时才值得。
  4. **其他选项**：不写 Go 时有 kopf（Python）、Java Operator SDK、Metacontroller（用 webhook 写 sync 逻辑）；纯"把多个资源组合成一个 API"的需求可以看 KRO 等组合式工具，省掉自写 controller。
  5. **无论选哪个都要具备**：leader election（`--leader-elect`，基于 `coordination.k8s.io` 的 Lease）、最小 RBAC（由 `+kubebuilder:rbac` 标记生成，评审时检查是否误给了 `*`）、指标（`controller_runtime_reconcile_total/errors_total/time_seconds`、`workqueue_depth`）、`/healthz` `/readyz`、合理的 `MaxConcurrentReconciles`、优雅关闭。
  6. **版本管理**：controller-runtime 与 client-go 必须按其兼容表配对升级（如 CR v0.21 ↔ client-go v0.33），并随所支持的 K8s 版本推进；不要长期锁在老版本，否则 CRD/API 弃用时被动。
- **易错点 / 面试官关注**：
  - "所有东西都写 Operator"——Operator 是要长期维护的软件，没有 Day-2 逻辑的场景是负资产。
  - 以为 Kubebuilder 和 Operator SDK 是两套不同的运行时（底层都是 controller-runtime）。
  - 直接部署脚手架生成的 RBAC，不做收敛。
- **延伸**：kubernetes-questions.md Q11、Q31（Helm 与 Kustomize）、Q13（GitOps）；本节 controller 测试题

### Q69. 自己写一个准入 webhook 要处理哪些细节？什么时候改用 ValidatingAdmissionPolicy（CEL）？
- **难度**：🔴 高级
- **关键词**：AdmissionReview, JSONPatch, sideEffects, dryRun, matchConditions, ValidatingAdmissionPolicy, MutatingAdmissionPolicy
- **概念速记**：
  - **AdmissionReview**：apiserver 以 HTTPS POST 发给 webhook 的请求/响应对象（`admission.k8s.io/v1`），请求中有 `uid`、`operation`、`object`、`oldObject`、`userInfo`、`dryRun`；响应必须回带同一个 `uid`，给出 `allowed`，mutating 还可返回 base64 编码的 **JSONPatch**。
  - **ValidatingAdmissionPolicy（VAP）**：1.30 GA，校验逻辑用 CEL 写在 `ValidatingAdmissionPolicy` 对象里、通过 `ValidatingAdmissionPolicyBinding` 绑定作用范围，**在 apiserver 进程内执行**，没有额外服务和网络调用。**MutatingAdmissionPolicy** 是对应的 CEL 改写版本（1.30 alpha、1.34 beta、1.36 GA；以集群实际版本为准）。
- **问题**：平台要实现两条规则：①所有 Pod 镜像必须来自 `registry.internal/`；②给缺少 `team` 标签的 Deployment 自动补上命名空间的 team。请分别给出实现方式，并列出自写 webhook 必须处理的细节。
- **参考答案**：
  1. **规则①（纯校验）首选 VAP**：
     ```yaml
     apiVersion: admissionregistration.k8s.io/v1
     kind: ValidatingAdmissionPolicy
     metadata: { name: internal-registry-only }
     spec:
       failurePolicy: Fail
       matchConstraints:
         resourceRules:
         - apiGroups: [""]
           apiVersions: ["v1"]
           operations: ["CREATE", "UPDATE"]
           resources: ["pods"]
       validations:
       - expression: "object.spec.containers.all(c, c.image.startsWith('registry.internal/'))"
         message: "images must come from registry.internal/"
     ---
     apiVersion: admissionregistration.k8s.io/v1
     kind: ValidatingAdmissionPolicyBinding
     metadata: { name: internal-registry-only }
     spec:
       policyName: internal-registry-only
       validationActions: ["Warn", "Audit"]   # 先观察，再改为 ["Deny"]
       matchResources:
         namespaceSelector:
           matchExpressions:
           - { key: kubernetes.io/metadata.name, operator: NotIn, values: ["kube-system"] }
     ```
     （完整规则还应覆盖 `initContainers`、`ephemeralContainers`。）VAP 的优势：无服务可用性风险、无证书管理、`validationActions` 自带 Warn/Audit 灰度、可用 `paramKind` 引用参数对象（如允许的仓库列表 ConfigMap / CR）实现一套策略多处复用。
  2. **规则②（改写）**：集群版本支持时用 MutatingAdmissionPolicy；否则写 mutating webhook（或用 Kyverno 的 mutate 规则）。自写 webhook 的要点：
     - **响应格式**：回带请求 `uid`；patch 用 `patchType: JSONPatch`，路径中的 `/` 要转义为 `~1`（如 `/metadata/labels/app.kubernetes.io~1team`），并处理 `labels` 字段不存在时要先 `add` 整个 map。
     - **幂等**：已有 `team` 标签就不改；配置 `reinvocationPolicy: IfNeeded` 时可能被再次调用。
     - **`sideEffects: None`**（或 `NoneOnDryRun`）：声明无外部副作用，否则 `kubectl apply --dry-run=server` 等 dry-run 请求会被拒绝；若确有副作用，必须在 `request.dryRun == true` 时跳过。
     - **`matchConditions`**（1.30 GA）：在 apiserver 侧先用 CEL 预过滤（如 `!has(object.metadata.labels) || !('team' in object.metadata.labels)`），只有需要处理的请求才发往 webhook，大幅降低调用量与故障面。
     - **作用范围**：`namespaceSelector`/`objectSelector` 排除 `kube-system` 与 webhook 自身所在命名空间，避免"webhook 自己的 Pod 也要过 webhook"的启动死锁。
     - **超时与失败策略**：`timeoutSeconds` 1–5s；改写类非安全关键逻辑可用 `failurePolicy: Ignore`，安全类用 `Fail` 并保证多副本 + PDB（风险分析见 kubernetes-questions.md Q43）。
     - **TLS**：apiserver 只通过 HTTPS 调 webhook，校验 `clientConfig.caBundle`；用 cert-manager 签发服务证书，并用 `cert-manager.io/inject-ca-from` 注解自动注入/轮换 `caBundle`，避免证书过期导致全集群写失败。
     - **作用对象层级**：校验 Pod 的规则也要考虑工作负载模板——只拦 Pod 时用户看到的是 ReplicaSet 事件里的报错；更友好的做法是同时校验 Deployment 等模板。
  3. **选型总结**：纯校验、规则可用 CEL 表达 → VAP；需要外部数据（查 CMDB、镜像签名验证）或复杂改写 → webhook 或成熟策略引擎（Kyverno、Gatekeeper，它们本身也是 webhook，但提供策略即代码、审计报告和存量资源扫描）。
- **易错点 / 面试官关注**：
  - `sideEffects` 声明不当导致 server-side dry-run 失败（GitOps 工具 diff 时经常用 dry-run）。
  - JSONPatch 不转义 `/`、对不存在的 map 直接 add 子键。
  - CEL 规则不处理可选字段（应先 `has()`），对缺字段对象直接报错拒绝。
  - 以为 VAP 能改写对象（不能，改写要用 MutatingAdmissionPolicy 或 webhook）。
- **延伸**：kubernetes-questions.md Q43（webhook 风险）、Q26（准入/OPA）；安全一节 PSA 题；cloud-security 模块（策略即代码）

### Q70. ownerReferences、finalizers 和垃圾回收是怎么配合的？为什么 namespace 会一直卡在 Terminating？
- **难度**：🔴 高级
- **关键词**：ownerReferences, garbage collector, propagationPolicy, foreground, orphan, finalizers, Terminating
- **概念速记**：
  - **ownerReferences**：子对象 `metadata.ownerReferences` 指向父对象（`uid` 必须匹配）；其中最多一个 `controller: true`（"谁在管理我"）；`blockOwnerDeletion: true` 用于前台删除时阻塞父对象。限制：命名空间级子对象的 owner 必须同命名空间或是集群级对象；集群级子对象只能有集群级 owner。
  - **垃圾回收器（GC）**：kube-controller-manager 中的控制器，维护对象依赖图，父对象删除后按传播策略删除子对象。
  - **传播策略（propagationPolicy）**：`Background`（默认：父对象立即删除，GC 在后台删子对象）、`Foreground`（父对象先进入"删除中"、带 `foregroundDeletion` finalizer，等所有 `blockOwnerDeletion` 的子对象删完才删除自身）、`Orphan`（只删父对象，子对象去掉 ownerReference 保留）。
  - **finalizers**：`metadata.finalizers` 中的字符串列表；只要不为空，删除请求只会设置 `deletionTimestamp`，对象一直存在，直到负责的 controller 完成清理并移除自己的 finalizer。
- **问题**：①`kubectl delete deployment web --cascade=orphan` 之后发生什么？②某个 namespace 删除后卡在 Terminating 一小时，如何定位和处理？
- **参考答案**：
  1. **级联删除**：`kubectl delete --cascade=background|foreground|orphan`（老的 `--cascade=false` 等同 orphan，已弃用）。`orphan` 删除 Deployment 后，ReplicaSet 和 Pod 继续运行，只是失去 owner；如果之后再创建一个 selector 匹配的新 Deployment，它会**收养**这些 ReplicaSet——这是"不重建 Pod 修改 Deployment 不可变字段"的常用技巧。
  2. **Operator 的正确用法**：
     - 集群内子资源（Deployment、Service、ConfigMap）设置 controller ownerReference（`controllerutil.SetControllerReference`）→ 删除 CR 时由 GC 自动回收，不需要自己写删除逻辑；
     - **集群外资源**（云 LB、DNS、数据库账号、对象存储桶）GC 管不到 → 用 finalizer：创建外部资源前先加 finalizer；看到 `deletionTimestamp` 时执行清理（幂等、容忍资源已不存在）；成功后移除 finalizer。
  3. **namespace 卡 Terminating 的定位**：
     ```bash
     kubectl get ns <ns> -o jsonpath='{.status.conditions}' | jq
     # 关注 NamespaceDeletionDiscoveryFailure / NamespaceDeletionContentFailure / NamespaceContentRemaining / NamespaceFinalizersRemaining
     kubectl api-resources --verbs=list --namespaced -o name \
       | xargs -n1 kubectl get --show-kind --ignore-not-found -n <ns>
     kubectl get apiservices | grep -v True        # 不可用的聚合 API
     ```
     常见根因：①**某个聚合 APIService 不可用**（如 metrics-server 挂了），namespace controller 无法枚举该 API 下的资源，删除被阻塞；②**某些 CR 带着 finalizer，但对应的 Operator 已被先卸载**，没人来移除 finalizer；③**CRD 的转换 webhook 挂了**，相关对象无法读取/删除。
  4. **处理顺序**：先修复根因（恢复 APIService 或删掉已废弃的 APIService、把 Operator 装回来让它完成清理）；确认外部资源已经人工清理后，才对**具体卡住的对象**移除 finalizer：
     ```bash
     kubectl patch <kind>/<name> -n <ns> --type=merge -p '{"metadata":{"finalizers":null}}'
     ```
     不建议直接改 namespace 的 `spec.finalizers`（通过 `/finalize` 子资源强删）——那只是让 namespace 消失，里面的对象仍残留在 etcd 中，且外部资源泄漏。
  5. **预防**：卸载顺序为"先删 CR → 等 Operator 清理 → 再卸 Operator → 最后删 CRD"；Helm chart 中对 CR 的删除加 hook 顺序；finalizer 名称使用带域名的限定名（如 `db.example.com/cleanup`）以便追踪归属。
- **易错点 / 面试官关注**：
  - 给跨命名空间的对象设置 ownerReference（GC 会把子对象当作孤儿/无效引用处理，可能误删）。
  - 用 finalizer 管理集群内子资源（该用 ownerReference）。
  - 遇到卡住就"一把梭"去掉 finalizer，造成云资源泄漏。
  - 不知道 apiservice 不可用会阻塞 namespace 删除。
- **延伸**：kubernetes-questions.md Q50（Finalizer 的 controller 侧写法）、Q29（工作负载控制器）；本节 CRD 题

### Q71. Operator / controller 应该怎么测试？envtest、fake client、kind e2e 各自测什么、有什么坑？
- **难度**：🔴 高级
- **关键词**：envtest, fake client, kind, Eventually, chainsaw, 升级测试
- **概念速记**：
  - **envtest**：controller-runtime 提供的测试环境，在本机启动**真实的 kube-apiserver 和 etcd 二进制**（由 `setup-envtest` 下载对应版本），安装 CRD 和 webhook 后让 controller 连上它运行。**没有 kube-controller-manager、scheduler、kubelet**。
  - **fake client**：内存中模拟 client 的实现，不做 schema 校验、不模拟 apiserver 的大部分语义。
  - **e2e**：在 kind / 真实集群中部署 Operator 镜像，用断言工具（Ginkgo + Gomega、Kyverno Chainsaw、KUTTL）验证端到端行为。
- **问题**：请为一个管理 `Database` CR 的 Operator 设计测试金字塔，并说明 envtest 的边界。
- **参考答案**：
  1. **单元测试（最多、最快）**：把"根据 spec 计算期望子资源"的逻辑写成纯函数（输入 CR，输出期望的 StatefulSet/Service），用表驱动测试覆盖各种 spec 组合与升级路径；条件计算、版本比较等也独立测试。
  2. **集成测试用 envtest（主力）**：controller-runtime 官方建议优先用 envtest 而不是 fake client——fake client 测试会逐渐演变成"对 apiserver 的拙劣模仿"，难以维护。envtest 能验证真实的 schema 校验、默认值、CEL 规则、status 子资源、resourceVersion 冲突、转换 webhook 和准入 webhook。
     ```go
     Eventually(func(g Gomega) {
         var sts appsv1.StatefulSet
         g.Expect(k8sClient.Get(ctx, key, &sts)).To(Succeed())
         g.Expect(*sts.Spec.Replicas).To(Equal(int32(3)))
     }, 10*time.Second, 250*time.Millisecond).Should(Succeed())
     ```
     **断言"世界的最终状态"，而不是"调用了哪些 API"**，并且总是用 `Eventually` 包裹（写入与 reconcile 之间有延迟）。
  3. **envtest 的边界（高频坑）**：没有 controller-manager → **没有垃圾回收**（删了 CR，子资源不会被级联删除，要断言 ownerReference 而不是断言子资源消失）、**namespace 删除后会一直 Terminating**（每个用例用独立 namespace 而不是删除复用）；没有 scheduler/kubelet → StatefulSet 不会真的产生 Running 的 Pod，`status.readyReplicas` 需要测试中手动写入来模拟。
  4. **e2e（少量、关键路径）**：kind 集群中部署真实镜像（含 RBAC、webhook 证书、leader election）验证：创建 → Ready、扩缩容、版本升级、删除时 finalizer 清理外部资源（可用本地模拟服务替代云 API）。RBAC 缺权限、webhook 证书、镜像问题只有在这一层才会暴露。
  5. **容易被漏掉的测试**：
     - **幂等性**：同一个对象连续 reconcile 两次，第二次不应产生任何写操作（可以统计 client 写调用）；
     - **故障注入**：在 reconcile 中途杀掉 controller、让外部 API 返回错误，验证重启后能收敛且不重复创建外部资源；
     - **升级测试**：用旧版本 Operator 创建对象 → 升级到新版本 → 验证转换与迁移正确；
     - **规模测试**：上千个 CR 时的 reconcile 延迟、内存占用、`workqueue_depth`。
  6. **CI 落地**：`make test` 跑单元 + envtest（用 `setup-envtest use <k8s版本>` 固定 apiserver 版本，并矩阵测试所支持的多个 K8s 小版本）；e2e 在合并前或夜间跑。
- **易错点 / 面试官关注**：
  - 在 envtest 中期待 Pod Running 或级联删除，导致测试永远超时。
  - 用 `time.Sleep` 代替 `Eventually`，测试既慢又不稳定。
  - 只有 fake client 单元测试，CRD schema / CEL / webhook 从未在真实 apiserver 上验证过。
  - 用例之间共享 namespace，前一个用例的残留对象影响后一个用例。
- **延伸**：kubernetes-questions.md Q50；本节 CRD、finalizer 题；cicd-iac 模块（流水线中的测试分层）

**排障套路**（自定义资源"不调谐 / 状态不更新 / 删不掉"）：
1. **看 CR 本身**：`kubectl get <cr> <name> -o yaml`——对比 `metadata.generation` 与 `status.observedGeneration`（不相等说明 controller 还没处理到最新 spec）；看 `status.conditions` 的 `reason/message`；`deletionTimestamp` + `finalizers` 判断是否卡在删除。
2. **看事件**：`kubectl describe <cr> <name>`、`kubectl get events -n <ns> --field-selector involvedObject.name=<name>`。
3. **controller 是否在运行且是 leader**：`kubectl -n <op-ns> get pods`；`kubectl -n <op-ns> get lease` 看 `holderIdentity` 与 `renewTime` 是否在刷新；多副本时只有 leader 的日志有 reconcile 输出。
4. **controller 日志**：`kubectl -n <op-ns> logs deploy/<operator> --since=15m | grep -iE 'error|forbidden|conflict|reconcil'`——`forbidden` 是 RBAC 缺权限（`kubectl auth can-i list <resource> --as=system:serviceaccount:<op-ns>:<sa>`），`conflict` 是并发写冲突，持续出现说明在用 `Update` 覆盖整个对象。
5. **指标**：`controller_runtime_reconcile_errors_total` 增长、`workqueue_depth` 持续升高（处理不过来或某个 key 反复失败退避）、`workqueue_unfinished_work_seconds` 有长时间卡住的 worker（外部调用无超时）。
6. **CRD 与 webhook 层**：`kubectl get crd <name> -o jsonpath='{.status.storedVersions}'`；转换 / 准入 webhook 的 Service 是否有 endpoints、证书是否过期（`kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations`）；`kubectl get apiservices | grep -v True`。
7. **删除卡住**：按上面 finalizer 题的顺序——先让负责的 controller 恢复完成清理，确认外部资源已处理后，最后才手动移除具体对象的 finalizer。

---

## 13. 集群生命周期与日常运维

**概念地图**：集群的「Day 0 → Day 2」——**搭建**（kubeadm init/join，或学习用的 minikube / kind / the hard way）→ **日常维护**（节点 cordon/drain、PDB 保护、证书续期、etcd 备份）→ **升级**（遵守版本偏差策略，逐个 minor 升级）→ **灾备**（etcd 快照恢复演练）。

- **kubeadm 的产物**：`/etc/kubernetes/pki/`（CA 与各组件证书）、`/etc/kubernetes/*.conf`（admin/kubelet/controller-manager/scheduler/super-admin 的 kubeconfig）、`/etc/kubernetes/manifests/`（控制面 static pod）、`kube-system` 里的 `kubeadm-config` / `kubelet-config` ConfigMap、CoreDNS 与 kube-proxy 插件。
- **节点级工具链**：`systemctl`/`journalctl -u kubelet`（kubelet 是 systemd 服务）→ `crictl`（通过 CRI 看 Pod sandbox/容器/镜像）→ `ctr -n k8s.io` / `nerdctl`（containerd 原生视角）。apiserver 不可用时，节点上只剩这些手段。
- **维护原语**：`cordon`（只标记不可调度）⊂ `drain`（cordon + 通过 Eviction API 驱逐，尊重 PDB）；`uncordon` 恢复。
- **包源变化**：旧的 `apt.kubernetes.io` / `yum.kubernetes.io` 已于 2023 年冻结并下线，现在每个 minor 版本有独立仓库 `https://pkgs.k8s.io/core:/stable:/v1.XX/deb/`（或 `/rpm/`），升级 minor 时要先换源。

### Q72. 用 kubeadm 搭一个高可用集群，`init` 和 `join` 各做了什么？`kubeadm init` 卡在「waiting for the control plane」时怎么查？
- **难度**：🟡 中级
- **关键词**：kubeadm init phases, bootstrap token, discovery-token-ca-cert-hash, upload-certs, cgroup driver
- **概念速记**：
  - **kubeadm init**：按阶段（phase）执行 preflight → certs → kubeconfig → kubelet-start → control-plane（写 static pod 清单）→ etcd → upload-config → upload-certs → mark-control-plane → bootstrap-token → addons（CoreDNS、kube-proxy）。每个阶段可单独 `kubeadm init phase <name>` 重跑。
  - **bootstrap token**：形如 `abcdef.0123456789abcdef` 的短期令牌（默认 24h），新节点凭它完成 TLS Bootstrapping。
  - **discovery-token-ca-cert-hash**：CA 公钥的 SHA-256，新节点用它校验「连上的确实是我要加入的集群」，防中间人。
  - **--upload-certs / --certificate-key**：把控制面证书加密上传到 `kube-system/kubeadm-certs` Secret（2 小时后自动删除），其他控制面节点 join 时用 key 解密下载。
- **问题**：描述 3 控制面节点（堆叠 etcd）+ 外部 LB 的搭建步骤；第一台 `kubeadm init` 卡住 4 分钟后失败，列出你的排查顺序。
- **参考答案**：
  1. **前置条件（所有节点）**：关闭 swap（或显式配置 kubelet `failSwapOn: false` + swap 行为），加载 `overlay`/`br_netfilter` 模块并开启 `net.ipv4.ip_forward=1`、`net.bridge.bridge-nf-call-iptables=1`；装 containerd 并让它和 kubelet 都用 **systemd cgroup 驱动**（`SystemdCgroup = true`；kubeadm 默认给 kubelet 配 systemd）；从 `pkgs.k8s.io` 安装同版本 kubeadm/kubelet/kubectl 并 `apt-mark hold`。
  2. **第一台控制面**：
     ```bash
     sudo kubeadm init --control-plane-endpoint "k8s-api.example.internal:6443" \
       --upload-certs --pod-network-cidr 10.244.0.0/16
     # 生产更推荐 kubeadm init --config kubeadm.yaml（ClusterConfiguration/InitConfiguration）
     ```
     `--control-plane-endpoint` 必须指向 LB 的 DNS 名，**事后再改要重签证书**，所以单节点起步也建议先填一个 DNS 名。
  3. **其他控制面 / 工作节点**：
     ```bash
     kubeadm token create --print-join-command            # token 过期后重新生成
     sudo kubeadm init phase upload-certs --upload-certs  # 2 小时过期后重新生成 certificate-key
     sudo kubeadm join k8s-api.example.internal:6443 --token <t> \
       --discovery-token-ca-cert-hash sha256:<hash> --control-plane --certificate-key <key>
     ```
     随后安装 CNI——**装 CNI 之前 CoreDNS 一直 Pending、节点 NotReady 是预期行为**。
  4. **init 卡住的排查顺序**：
     - `systemctl status kubelet`、`journalctl -u kubelet -f`：最常见是 **cgroup 驱动不一致**（`misconfiguration: kubelet cgroup driver: "systemd" is different from docker cgroup driver`）、swap 未关、运行时 socket 不对。
     - `sudo crictl ps -a`：看 apiserver/etcd 容器是否反复 `Exited`，`crictl logs` 看原因（证书 SAN、端口占用、etcd 数据目录残留）。
     - 网络：`--control-plane-endpoint` 的 LB 是否已把 6443 转发到本机（LB 健康检查在 apiserver 起来前会失败，部分 LB 因此不转发）。
     - 镜像：离线环境先 `kubeadm config images list` / `kubeadm config images pull`（可加 `--image-repository` 指向内网仓库）。
  5. **失败重来**：`sudo kubeadm reset -f` **不会**清理 iptables/IPVS 规则、CNI 配置（`/etc/cni/net.d`）和 `$HOME/.kube/config`，需手动清理，否则下一次 init 会出现奇怪的网络/证书问题。
- **易错点 / 面试官关注**：
  - 按旧教程配置 `apt.kubernetes.io` 源（已下线）或额外安装 `docker.io` 只为了得到 containerd——现在直接装 containerd 即可，dockershim 自 v1.24 起已移除。
  - 用 `--apiserver-extra-args` 之类的 flag 传带逗号的多值参数会解析失败，复杂配置应写进 kubeadm 配置文件（当前 API 版本 `kubeadm.k8s.io/v1beta4`）。
  - 把 join 命令（含 token 与 key）贴进工单/聊天记录——它们在有效期内等同于集群准入凭据。
  - 以为节点 NotReady 是 kubeadm 出错，其实只是还没装 CNI。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q44（kubelet TLS Bootstrapping）、Q14（CNI 选型）；「集群架构与控制面」章 Q2（控制面 HA）；本章证书题

### Q73. Kubernetes 的版本偏差（version skew）策略是什么？为什么升级必须「先控制面、后节点、逐个 minor」？
- **难度**：🔴 高级
- **关键词**：version skew policy, kubeadm upgrade, 废弃 API, 逐 minor 升级, kubelet 偏差
- **概念速记**：
  - **apiserver 是基准**：HA 集群中各 apiserver 实例之间最多相差 1 个 minor。
  - **控制面其他组件**：controller-manager / scheduler / cloud-controller-manager 不能比 apiserver 新，最多旧 1 个 minor（便于滚动升级）。
  - **kubelet / kube-proxy**：不能比 apiserver 新，最多旧 **3** 个 minor（v1.28 起；更早是 2 个）。
  - **kubectl**：与 apiserver 相差 ±1 个 minor 以内。
- **问题**：集群在 v1.31，需要升到 v1.33。给出完整步骤、每一步的回退点，以及升级前必须检查的风险。
- **参考答案**：
  1. **为什么顺序固定**：新版 apiserver 能服务旧版客户端（兼容旧 API 版本与字段），反之不行；kubelet 若比 apiserver 新，可能使用 apiserver 不认识的字段或 API。kubeadm 也**不支持跳 minor**，所以 v1.31→v1.33 必须拆成 v1.31→v1.32→v1.33 两轮。
  2. **升级前检查**：
     - 读两个版本的 changelog「Urgent Upgrade Notes」与废弃 API 移除清单；用 apiserver 指标 `apiserver_requested_deprecated_apis` 或工具（kubent、pluto）找出还在调用将被移除 API 的客户端与清单；Helm release 里的旧 apiVersion 也要改。
     - etcd 快照 + 控制面节点 `/etc/kubernetes` 备份（见本章 etcd 演练题）。
     - 确认 PDB、副本数能扛住节点轮流 drain；检查 CNI/CSI/Ingress 控制器、Operator 的版本兼容矩阵。
  3. **每一轮（以 v1.32 为例）**：
     ```bash
     # 1) 换包源到 v1.32 仓库（pkgs.k8s.io/core:/stable:/v1.32/...），只升级 kubeadm
     sudo apt-mark unhold kubeadm && sudo apt-get update && sudo apt-get install -y kubeadm='1.32.*' && sudo apt-mark hold kubeadm
     # 2) 第一台控制面
     sudo kubeadm upgrade plan
     sudo kubeadm upgrade apply v1.32.x     # 升级 static pod 清单、etcd（堆叠时）、CoreDNS/kube-proxy，并默认续签证书
     # 3) 其余控制面节点
     sudo kubeadm upgrade node
     # 4) 每台控制面节点：drain → 升级 kubelet/kubectl → 重启 kubelet → uncordon
     kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
     sudo apt-get install -y kubelet='1.32.*' kubectl='1.32.*' && sudo systemctl daemon-reload && sudo systemctl restart kubelet
     kubectl uncordon <node>
     # 5) 工作节点分批：升级 kubeadm → kubeadm upgrade node → drain → 升级 kubelet → uncordon
     ```
     利用 kubelet 可落后 3 个 minor 的窗口，工作节点可以在控制面升到 v1.33 之后再统一处理，但不能长期拖延。
  4. **回退点**：`kubeadm upgrade apply` 失败会自动回滚 static pod 清单（备份在 `/etc/kubernetes/tmp/`）；一旦控制面升级成功且有新版本写入，**降级不受官方支持**，真正的回退手段是 etcd 快照恢复 + 旧版本二进制，所以快照必须在 apply 之前做。
  5. **托管集群**（EKS/GKE/AKS）：控制面由云厂商升级，你负责节点组与插件；偏差规则相同，节点组同样需要逐步替换。
- **易错点 / 面试官关注**：
  - 先升级 kubelet 再升级控制面（违反「kubelet 不能新于 apiserver」）。
  - 以为 `kubeadm upgrade apply` 会升级 kubelet——它只管控制面组件，kubelet 要自己装包。
  - 忘了换包源，`apt-get install kubeadm=1.32.*` 找不到包。
  - 只关注核心组件，忽略被移除的 API 导致 CI/CD 或 Helm 发布在升级后才大面积失败。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q32（不停机升级策略）；本章 drain/PDB 题、etcd 演练题；cicd-iac 模块（Helm/GitOps 中的 apiVersion 迁移）

### Q74. kubeadm 集群里有哪些证书？各自多久过期？证书过期导致 apiserver 不可用时的完整恢复步骤是什么？
- **难度**：🔴 高级
- **关键词**：kubeadm certs, check-expiration, renew, static pod 重启, admin.conf
- **概念速记**：
  - **CA（有效期 10 年）**：`ca`（集群）、`etcd/ca`、`front-proxy-ca`；外加 ServiceAccount 签名密钥对 `sa.key/sa.pub`（不是证书，不会过期）。
  - **叶子证书（默认 1 年）**：apiserver、apiserver-kubelet-client、apiserver-etcd-client、front-proxy-client、etcd 的 server/peer/healthcheck-client，以及嵌在 `admin.conf`、`super-admin.conf`、`controller-manager.conf`、`scheduler.conf` 里的客户端证书。
  - **kubelet 证书**：客户端证书通过 CSR 自动轮转（`/var/lib/kubelet/pki/kubelet-client-current.pem`），不归 `kubeadm certs` 管。
- **问题**：集群已运行 13 个月从未升级，今天 `kubectl` 报 `x509: certificate has expired or is not yet valid`，apiserver 日志同样报错。给出恢复步骤，并说明如何避免。
- **参考答案**：
  1. **确认**：在控制面节点 `sudo kubeadm certs check-expiration`（列出每个证书与 CA 的剩余时间）；或 `openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate`。
  2. **续签（每台控制面节点都要做）**：
     ```bash
     sudo cp -a /etc/kubernetes /root/kubernetes-backup-$(date +%F)
     sudo kubeadm certs renew all
     ```
  3. **重启控制面组件**——`renew` 只改文件，**不会**让已运行的进程重新加载。static pod 不能用 kubectl 重启，常用做法是把清单临时移出再移回：
     ```bash
     sudo mkdir -p /etc/kubernetes/manifests-off
     sudo mv /etc/kubernetes/manifests/*.yaml /etc/kubernetes/manifests-off/ && sleep 20
     sudo mv /etc/kubernetes/manifests-off/*.yaml /etc/kubernetes/manifests/
     sudo crictl ps | grep -E 'apiserver|etcd|controller|scheduler'
     ```
  4. **更新管理员凭据**：`sudo cp /etc/kubernetes/admin.conf ~/.kube/config`——旧 kubeconfig 里嵌的还是过期证书。
  5. **节点侧**：若 kubelet 客户端证书也已过期（节点长期离线时会发生），按官方步骤在有 `ca.key` 的控制面上用 `kubeadm kubeconfig user --org system:nodes --client-name system:node:<node>` 生成新的 `kubelet.conf`，拷回节点并重启 kubelet，再把 `kubelet.conf` 改为引用轮转文件 `kubelet-client-current.pem`。
  6. **预防**：
     - 至少每年做一次 minor 升级——`kubeadm upgrade apply/node` 默认会续签全部叶子证书，这是官方推荐的「自然续期」方式。
     - 监控证书剩余天数（如 x509-certificate-exporter，或 apiserver 指标 `apiserver_client_certificate_expiration_seconds`），30 天告警。
     - v1beta4 配置可调整 `certificateValidityPeriod` / `caCertificateValidityPeriod`；外部 CA 模式下 kubeadm 无法自动续签，需要自己的签发流程。
     - CA 本身 10 年后过期，CA 轮换是多步骤的「双 CA 并存」流程，必须提前演练。
- **易错点 / 面试官关注**：
  - 续签后不重启 static pod，以为已经修好。
  - 只在一台控制面上续签，其他控制面节点的证书仍然过期。
  - 用 `kubectl delete pod kube-apiserver-xxx` 想重启 static pod——删的只是 apiserver 里的镜像 Pod（mirror pod），容器不会重启。
  - 把 kubelet 证书问题和控制面证书问题混为一谈。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q21（证书过期速答）、Q44（kubelet 证书轮转）；「集群架构与控制面」章排障套路；cloud-security 模块（PKI 与证书管理）

### Q75. 维护节点时 `cordon`、`drain`、PDB 是怎么配合的？`kubectl drain` 卡住不动怎么办？
- **难度**：🟡 中级
- **关键词**：cordon, drain, Eviction API, PodDisruptionBudget, unhealthyPodEvictionPolicy
- **概念速记**：
  - **cordon**：把节点设为 `spec.unschedulable=true`，新 Pod 不再调度上来，已有 Pod 不动。
  - **drain**：cordon + 逐个对 Pod 发起 **Eviction**（`pods/eviction` 子资源）；apiserver 检查 PDB，违反时返回 429，kubectl 会持续重试。
  - **PodDisruptionBudget（PDB）**：声明一组 Pod 在「自愿中断」（drain、集群缩容、升级）时至少保留多少（`minAvailable`）或最多中断多少（`maxUnavailable`）；对节点宕机、OOM 这类非自愿中断无效。
- **问题**：`kubectl drain node-3 --ignore-daemonsets` 一直打印 `Cannot evict pod as it would violate the pod's disruption budget`。列出可能原因与正确处理方式，并说明 drain 各参数的作用。
- **参考答案**：
  1. **常用参数**：
     ```bash
     kubectl drain node-3 --ignore-daemonsets --delete-emptydir-data --timeout=10m
     ```
     - `--ignore-daemonsets`：DaemonSet Pod 驱逐了也会被立刻重建回来，所以跳过；
     - `--delete-emptydir-data`：确认可以丢弃 emptyDir 数据；
     - `--force`：允许删除不受控制器管理的裸 Pod（删了就没了）；
     - `--grace-period` / `--timeout`：控制单个 Pod 的优雅退出时间与整体超时；
     - `--disable-eviction`：直接 DELETE 绕过 PDB——**仅限紧急情况**。
  2. **卡住的典型原因**：
     - **PDB 不可满足**：单副本 Deployment 配 `minAvailable: 1`，或 `maxUnavailable: 0`——永远无法驱逐。应该至少 2 副本 + `maxUnavailable: 1`。
     - **替换 Pod 起不来**：被驱逐的 Pod 在其他节点 Pending（资源不足、亲和/反亲和过严、PVC 绑定在本节点的本地盘），PDB 预算就一直不释放。
     - **已经不健康的 Pod 占着预算**：应用本身 CrashLoop，`currentHealthy` 本就不够；设置 PDB `unhealthyPodEvictionPolicy: AlwaysAllow`（v1.31 GA）允许驱逐「本来就没 Ready」的 Pod，避免坏 Pod 阻塞维护。
     - **长 terminationGracePeriod 或 finalizer**：Pod 在 Terminating 里停留很久。
  3. **查看**：
     ```bash
     kubectl get pdb -A                                # ALLOWED DISRUPTIONS 为 0 的就是阻塞者
     kubectl get pods -A --field-selector spec.nodeName=node-3 -o wide
     kubectl describe pdb <name> -n <ns>
     ```
  4. **流程建议**：维护前先 `kubectl get pdb -A` 找 `ALLOWED DISRUPTIONS=0` 的对象与业务方确认；一次只 drain 一个节点（或一个故障域内少量节点），等替换 Pod Ready 再进行下一个；维护完 `kubectl uncordon`。注意 drain 不会把 Pod「迁回」，集群可能需要 descheduler 之类的工具重新平衡。
- **易错点 / 面试官关注**：
  - 用 `--disable-eviction` 或直接 `kubectl delete pod` 绕过 PDB，导致服务中断。
  - 以为 PDB 能防止节点宕机造成的中断。
  - 维护后忘了 `uncordon`，节点长期不可调度、容量悄悄减少。
  - 对单副本服务配置 PDB，以为加了保护，实际让节点永远无法维护。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q32（升级）、Q20（kubelet 驱逐，非自愿中断）；本章升级题；「调度：亲和性、污点、拓扑」章（反亲和导致无处可去）

### Q76. 设计一次 etcd 备份与恢复演练：怎么备份、恢复步骤是什么、恢复后集群会处于什么状态？
- **难度**：⚫ 资深
- **关键词**：etcdctl snapshot save, etcdutl snapshot restore, RPO/RTO, static pod, 恢复后一致性
- **概念速记**：
  - **snapshot save**：通过 gRPC 从**一个**健康成员拉取一致性快照（`etcdctl snapshot save`），在线进行、不停服。
  - **snapshot restore**：用快照生成**全新的数据目录和集群身份**（新的 member ID / cluster ID）；etcd v3.5 起推荐 `etcdutl snapshot restore`，`etcdctl snapshot restore` 已废弃（v3.6 移除）。
  - **etcd 里没有的东西**：PV 里的业务数据、容器镜像、节点本地文件——它们需要 Velero/CSI 快照/存储侧备份。
- **问题**：为一个 3 控制面节点（堆叠 etcd、kubeadm 部署）的集群设计备份策略与恢复演练脚本，说明 RPO/RTO 以及恢复后需要验证和处理的问题。
- **参考答案**：
  1. **备份**（每小时 + 变更前手动一次）：
     ```bash
     ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
       --cacert=/etc/kubernetes/pki/etcd/ca.crt \
       --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
       snapshot save /backup/etcd-$(date +%F-%H%M).db
     etcdutl snapshot status /backup/etcd-*.db -w table      # 校验 hash/revision/大小
     ```
     同时备份 `/etc/kubernetes/pki`（尤其 CA 与 `sa.key`）——没有它们，恢复出的集群里所有 ServiceAccount token 和组件证书都会失效。快照含全部 Secret 明文（未开静态加密时），必须**加密存储并异地保存**。RPO = 备份间隔。
  2. **恢复步骤（全部控制面节点）**：
     - 停止 apiserver 与 etcd：把 `kube-apiserver.yaml`、`etcd.yaml` 移出 `/etc/kubernetes/manifests/`（kubelet 会停掉对应 static pod）；最好同时停掉 controller-manager 与 scheduler，防止它们基于不一致的数据做决策。
     - 在**每个成员上用同一份快照**恢复，指定各自成员名与相同的 `--initial-cluster`：
       ```bash
       etcdutl snapshot restore /backup/etcd-2026-10-07-0300.db \
         --name cp-1 --data-dir /var/lib/etcd-restored \
         --initial-cluster cp-1=https://<cp-1>:2380,cp-2=https://<cp-2>:2380,cp-3=https://<cp-3>:2380 \
         --initial-advertise-peer-urls https://<cp-1>:2380 \
         --initial-cluster-token etcd-restore-20261007
       ```
     - 修改 `etcd.yaml` 中的 data 目录 hostPath（或替换 `/var/lib/etcd` 内容），把清单移回，等 etcd 组成集群后再移回 apiserver 等组件。
     - 验证：`etcdctl endpoint status --cluster -w table`、`kubectl get nodes`、`kubectl get --raw='/readyz?verbose'`。
  3. **恢复后的状态与处理**：
     - 集群「回到」快照时刻：之后创建的 Deployment/Secret/CRD 全部消失，之后删除的对象「复活」——控制器会按旧期望态 reconcile，可能删掉快照后新建的 Pod 或重建已下线的服务，需要与 GitOps 仓库对账（Argo CD/Flux 会把声明态重新推上来）。
     - 所有 watch 的 resourceVersion 失效，客户端会遇到 410 并 relist；部分控制器/Operator 有本地缓存，建议**滚动重启** controller-manager、scheduler、kubelet 以及关键 Operator。
     - PV 与外部资源（云 LB、DNS 记录、云盘）的实际状态可能与 etcd 不一致，需要逐项核对。
  4. **RTO 与演练**：在隔离环境每季度演练一次，记录从「决定恢复」到「`/readyz` 全绿 + 关键业务冒烟通过」的耗时作为 RTO；演练清单包括证书路径、成员名、各节点 IP、快照解密方式。
  5. **替代与补充**：托管 K8s 用户无法直接备份 etcd，靠 Velero（API 对象 + 卷快照）与 GitOps 重建；Velero 也是跨集群迁移与单命名空间恢复的更细粒度方案，etcd 快照则是「全量、整集群」的最后防线。
- **易错点 / 面试官关注**：
  - 每个成员用不同时间的快照恢复，或在旧数据目录上直接恢复导致成员身份冲突。
  - 只备份 etcd 不备份 PKI 与 `sa.key`。
  - 恢复时 apiserver 仍在运行并接受写入。
  - 把快照当成 PV 数据的备份。
  - 只做备份从不做恢复演练（无法证明可恢复）。
- **延伸**：「集群架构与控制面」章 etcd 运维题、控制面宕机题；[kubernetes-questions.md](kubernetes-questions.md) Q40（etcd 原理）；sre-reliability 模块（RPO/RTO 与 DR 演练）；cloud-security 模块（静态加密）

### Q77. apiserver 不可用或 kubelet 异常时，怎么用 `crictl` 在节点上排查？它和 `docker` / `ctr` / `nerdctl` 有什么区别？
- **难度**：🟢 初级
- **关键词**：crictl, CRI, containerd, ctr, sandbox
- **概念速记**：
  - **crictl**：kubernetes-sigs/cri-tools 提供的 CLI，**以 kubelet 的视角**通过 CRI gRPC 接口访问运行时（containerd / CRI-O），能看到 Pod sandbox、容器、镜像；版本最好与集群 minor 一致。
  - **ctr**：containerd 自带的底层调试工具，不理解 Pod 概念；K8s 的容器在 `k8s.io` 命名空间里（`ctr -n k8s.io containers ls`）。
  - **nerdctl**：containerd 上的 docker 兼容 CLI，适合 build/run 镜像，不是排查 K8s Pod 的首选。
- **问题**：某节点 NotReady，kubectl 看不到有用信息。说说你会在节点上依次执行哪些 crictl / systemd 命令，以及它们各自回答什么问题。
- **参考答案**：
  1. **先配好端点**（避免 crictl 逐个探测 socket 报警告）：
     ```bash
     cat /etc/crictl.yaml
     # runtime-endpoint: unix:///run/containerd/containerd.sock
     # image-endpoint: unix:///run/containerd/containerd.sock
     ```
  2. **常用命令与用途**：
     | 命令 | 回答的问题 |
     | --- | --- |
     | `crictl info` | 运行时是否健康、CNI 配置是否加载（`NetworkReady`） |
     | `crictl pods` / `crictl pods --name x` | 节点上有哪些 Pod sandbox、状态是否 Ready |
     | `crictl ps -a` | 容器是否在反复退出（看 ATTEMPT 列与 Exited） |
     | `crictl logs [--tail 100] <ctr-id>` | 容器日志（apiserver 挂了时 `kubectl logs` 不可用） |
     | `crictl inspect <ctr-id>` / `crictl inspectp <pod-id>` | 退出码、挂载、cgroup 路径、sandbox 网络命名空间 |
     | `crictl images` / `crictl pull <img>` / `crictl rmi --prune` | 镜像是否存在、能否拉取、清理未使用镜像释放磁盘 |
     | `crictl stats` / `crictl statsp` | 容器/ Pod 级 CPU、内存占用 |
     | `crictl exec -it <ctr-id> sh` | 进入容器（apiserver 不可用时） |
  3. **排查顺序（节点 NotReady）**：`systemctl status containerd kubelet` → `journalctl -u kubelet -n 200`（证书过期、cgroup 驱动、PLEG 不健康、磁盘压力）→ `crictl info`（CNI 未就绪是 NotReady 的常见原因）→ `crictl ps -a`（CNI/kube-proxy 容器是否崩溃）→ `df -h /var/lib/containerd /var/lib/kubelet`（磁盘满触发驱逐与镜像 GC）。
  4. **注意**：用 `crictl runp/create` 手工建的 Pod 不在 apiserver 中，kubelet 会把它当孤儿清理掉——crictl 用来**看和调试**，不用来**管理**工作负载。日志文件本身也在 `/var/log/pods/<ns>_<pod>_<uid>/<container>/` 下，可直接读取。
  5. **历史背景**：dockershim 在 v1.24 移除，生产节点上大多没有 `docker` 命令了；旧文档里的 `docker ps | grep kube-apiserver`、`docker logs` 都应换成 crictl。
- **易错点 / 面试官关注**：
  - 用 `ctr containers ls` 却看不到 K8s 容器（忘了 `-n k8s.io`）。
  - `crictl ps` 默认不显示已退出容器，要加 `-a`。
  - 用 `crictl rm`/`stopp` 处理业务 Pod，和 kubelet 的期望态冲突。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q7（节点 NotReady）、Q16/Q22（CRI 及其组件位置）、Q47（pause 容器）；「集群架构与控制面」章排障套路；linux 模块（systemd/journalctl）

### Q78. 学习和本地测试应该用 minikube、kind、k3s 还是 kubeadm？「Kubernetes The Hard Way」值得做吗，它教会你什么？
- **难度**：🟢 初级
- **关键词**：minikube, kind, k3s, kubeadm, Kubernetes The Hard Way
- **概念速记**：
  - **minikube**：单机本地集群，支持多种驱动（docker、podman、kvm2、hyperkit、VirtualBox…）和大量 addons（ingress、metrics-server、dashboard）；`minikube start --nodes 3` 也可模拟多节点。
  - **kind（Kubernetes IN Docker）**：每个「节点」是一个 Docker 容器，里面用 kubeadm 起 K8s；启动快、易于多节点和多集群，是 Kubernetes 自身 CI 与 Operator 测试的标准选择。
  - **k3s / k3d**：精简的 CNCF 认证发行版（单二进制、默认 SQLite/内嵌 etcd），适合边缘与资源有限的环境；k3d 是把 k3s 跑在 Docker 里。
  - **Kubernetes The Hard Way**：Kelsey Hightower 的教程，不用任何安装工具，手工生成 CA 与各组件证书、kubeconfig，用 systemd 运行 etcd 和控制面、用静态路由打通 Pod 网络。
- **问题**：你要给团队制定一条从入门到能处理生产集群故障的学习路径，会如何安排这几种工具？各自的局限是什么？
- **参考答案**：
  1. **阶段一：理解对象（minikube / kind）**
     ```bash
     minikube start --driver=docker --kubernetes-version=stable
     minikube addons enable ingress && minikube service <svc> --url
     kind create cluster --name dev --config kind-3nodes.yaml   # 1 control-plane + 2 worker
     kind load docker-image myapp:dev --name dev                # 本地镜像免推仓库
     ```
     目标：Pod/Deployment/Service/探针/滚动更新。局限：网络与存储是简化版（LoadBalancer 需 `minikube tunnel` 或 cloud-provider-kind，存储为 hostPath），看不到真实的节点运维。旧教程里的 `minikube start --vm-driver=...` 已改为 `--driver`。
  2. **阶段二：理解运维（kubeadm + 3～4 台虚拟机）**：完整走一遍 init/join、CNI 安装、升级、证书续期、drain、etcd 备份恢复——这是 CKA 考试与大多数自建集群的真实形态。
  3. **阶段三：理解原理（The Hard Way）**：做完你会清楚
     - 每个组件需要哪张证书、证书 SAN 为什么要包含 Service IP 与 LB 名称、`system:masters` 组为何是「超级用户」；
     - kubelet/apiserver 双向 TLS、Secret 静态加密（`EncryptionConfiguration`）；
     - 控制面跑成 systemd 服务（Hard Way）与跑成 static pod（kubeadm/kind）的差异；
     - 没有 overlay 时 Pod 网络如何靠路由打通——这正是 CNI 替你做的事。
     它**刻意不面向生产**：单控制面、无自动化、手工维护证书。
  4. **阶段四：托管集群（EKS/GKE/AKS）**：理解哪些责任交给了云厂商（控制面、etcd 备份），哪些仍在自己手里（节点、插件、升级节奏）。
  5. **过时资料识别**：部分 Vagrant/VirtualBox 一键集群项目停留在 K8s 1.15/1.16、Docker 运行时、Heapster 监控、`extensions/v1beta1` 清单，只适合理解思路，不要照搬命令；Heapster 早已被 metrics-server 替代。
- **易错点 / 面试官关注**：
  - 只在 minikube 上学习，就认为自己会运维生产集群。
  - 把 kind 用作长期运行的环境（节点是容器，重启宿主机后集群状态容易出问题）。
  - 认为 The Hard Way 的做法可以直接用于生产。
- **延伸**：本章 kubeadm 题、证书题；[basics/04-kubernetes-concepts.md](../../basics/04-kubernetes-concepts.md)；cicd-iac 模块（用 kind 做 CI 集成测试）

**排障套路**（维护或升级后节点 `NotReady` / `kubeadm join` 失败）：
1. `kubectl get nodes -o wide`、`kubectl describe node <n>` 看 Conditions（`Ready`/`MemoryPressure`/`DiskPressure`/`PIDPressure`）与最近 Events；确认是否忘了 `kubectl uncordon`（`SchedulingDisabled`）。
2. 节点上 `systemctl status kubelet containerd`；`journalctl -u kubelet -n 300 --no-pager | grep -iE 'error|fail|x509|cgroup|swap'`。
3. 版本偏差：`kubelet --version` 与 `kubectl version` 对比，kubelet 不能新于 apiserver。
4. 证书：`openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -enddate`；`kubectl get csr` 看是否有 Pending 的节点 CSR。
5. 运行时与网络：`crictl info | grep -A3 NetworkReady`、`ls /etc/cni/net.d/`、`crictl ps -a | grep -E 'cni|calico|cilium|flannel|kube-proxy'`。
6. join 失败：token 过期→`kubeadm token create --print-join-command`；CA hash 不匹配→重新计算 `openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex`；control-plane join 报证书找不到→重新 `kubeadm init phase upload-certs --upload-certs`；节点名重复/残留→在控制面 `kubectl delete node <n>` 后在节点 `kubeadm reset -f` 并手动清理 CNI/iptables。
7. 恢复后观察 10 分钟：`kubectl get pods -A --field-selector spec.nodeName=<n>` 确认 DaemonSet（CNI、kube-proxy、日志/监控 agent）全部 Running。

---

## 14. CI/CD 与应用交付上 K8s

**概念地图**：把「代码」变成「集群里稳定运行的版本」是一条流水线，K8s 只负责最后的**收敛**：

- **构建（CI）**：源码 → 测试 → 镜像（多阶段、非 root、SBOM、签名）→ 推送到仓库，产出**不可变的 digest**。
- **描述（配置）**：Helm chart（模板 + values，带 release 版本记录）或 Kustomize（base + overlay）；环境差异只存在于配置，不存在于镜像。
- **交付（CD）**：推模式（CI 直接 `helm upgrade` / `kubectl apply`）或拉模式（GitOps：Argo CD / Flux 持续把集群收敛到 Git）；晋级 = 在 Git 里修改某环境引用的 digest。
- **发布（Release）**：RollingUpdate / 蓝绿 / 金丝雀；渐进式交付控制器（Argo Rollouts、Flagger）按指标自动推进或中止。
- **运行时适配**：应用必须「容器友好」——12 因素、正确处理信号、感知 cgroup 限制（JVM 尤甚）、健康检查语义正确。
- **迁移**：单体 / 传统分布式系统（Hadoop YARN）上 K8s 是架构 + 组织的改造，不是「打个镜像」。

### Q79. `helm upgrade` 失败了：报「another operation is in progress」「field is immutable」「invalid ownership metadata」分别是什么原因？release 状态存在哪里，怎么安全回滚？
- **难度**：🔴 高级
- **关键词**：Helm release, revision, three-way merge, hooks, rollback, pending-upgrade
- **概念速记**：
  - **Release / Revision**：一次 `helm install` 产生一个 release；每次 upgrade / rollback 都生成新 revision。Helm 3 把每个 revision 存成 release 所在命名空间的一个 Secret（类型 `helm.sh/release.v1`，名称 `sh.helm.release.v1.<release>.v<N>`），内含渲染后的 manifest 与 values。
  - **三路合并（three-way merge）**：Helm 3 生成 patch 时同时考虑「上一版 manifest、新 manifest、集群实时状态」，所以集群上的手工修改可能被保留，也可能被覆盖，取决于该字段是否在 chart 中出现。
  - **Hooks**：带 `helm.sh/hook` 注解的资源（如 `pre-upgrade` 的迁移 Job），按 `helm.sh/hook-weight` 排序执行，**不属于 release 的托管资源**（uninstall 不会删除，除非设了 `hook-delete-policy`）。
- **问题**：CI 中 `helm upgrade --install payments ./chart -f values-prod.yaml --wait --timeout 5m` 偶发失败。请解释几类典型报错的根因与处理方法，并说明 `helm rollback` 到底做了什么。
- **参考答案**：
  1. **`another operation (install/upgrade/rollback) is in progress`**：上一次 helm 进程被 CI 超时杀掉，release 停在 `pending-upgrade`/`pending-install`。用 `helm history payments -n prod` 看状态；对最后一个 `deployed` 的 revision 执行 `helm rollback payments <rev> -n prod`；万不得已才删除那个 pending 状态的 release Secret（先备份）。预防：CI 超时大于 helm `--timeout`，不要并发跑同一 release 的流水线。
  2. **`... is invalid: spec.selector: ... field is immutable`**：改了 Deployment 的 `selector`（常见于改 chart 的标签模板）或 StatefulSet 的 `volumeClaimTemplates`、Service 的 `clusterIP`、Job 的 template。Helm 无法 patch 不可变字段 → 需要显式迁移：删除旧对象（StatefulSet 可 `kubectl delete sts <s> --cascade=orphan` 保留 Pod 与 PVC）再升级，或换资源名。chart 设计上：selector 标签一经发布不再改。
  3. **`rendered manifests contain a resource that already exists ... invalid ownership metadata`**：集群里已有同名对象但不属于该 release（手工建过、或别的 release 管着）。若确认要「收养」，给对象补 `app.kubernetes.io/managed-by=Helm` 标签与 `meta.helm.sh/release-name`、`meta.helm.sh/release-namespace` 注解；否则改名，避免两个 release 抢同一对象。
  4. **`--wait` 超时 / `context deadline exceeded`**：资源已提交但未就绪（镜像拉不下来、探针失败、PVC 未绑定）。Helm 只报超时，根因要去 `kubectl describe` 新 Pod。若 hook Job 失败，release 被标为 `failed`。
  5. **`resource mapping not found ... ensure CRDs are installed first` / 旧 API 版本**：上一版 manifest 中含集群已移除的 API（如 `extensions/v1beta1`），Helm 计算差异时失败 → 用 `helm mapkubeapis` 插件改写 release 记录中的 API 版本。
  6. **rollback 的语义**：`helm rollback <rel> <rev>` 取出旧 revision 的 manifest 重新应用，并生成一个**新的** revision（历史只增不减）。它**不回滚** PVC 里的数据、数据库 schema、hook 产生的副作用，也不处理 `crds/` 目录中的 CRD——Helm 对 `crds/` 只在首次安装时创建，**从不升级、从不删除**，CRD 变更需单独管理。
  7. **原子升级**：Helm 3 用 `--atomic`（失败自动回滚并隐含 `--wait`）；Helm 4（2025 年 11 月发布）将其更名为 `--rollback-on-failure`、`--force` 更名为 `--force-replace`，并对新安装默认使用 server-side apply。CI 脚本升级 Helm 大版本前应核对参数。
  8. **排查利器**：`helm get manifest|values|hooks <rel> --revision N` 对比两版差异；`helm diff upgrade`（插件）在 CI 中先展示变更；`helm template ... | kubectl apply --dry-run=server -f -` 提前暴露不可变字段与准入拒绝。
- **易错点 / 面试官关注**：
  - `--reuse-values` 会沿用上次的 values 而忽略 chart 新增默认值，导致新模板引用到空值；Helm 3.14+ 提供 `--reset-then-reuse-values`。显式传完整 values 文件最可控。
  - 认为 `helm rollback` 能回滚一切，忽视有状态部分。
  - 把 Secret 明文写进 values 并提交到 Git（应使用 SOPS、Sealed Secrets 或 External Secrets）。
  - 面试官关注：是否理解 release 记录本身就是状态，以及 CI 中断如何留下「半截」状态。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q31（Helm vs Kustomize）；本域 Argo CD + Helm 题；cicd-iac 模块 Q11（多环境配置）

### Q80. 同一个 Helm chart，用 `helm install` 部署正常，交给 Argo CD 部署后却一直 OutOfSync、密码每次同步都变、`helm list` 看不到。为什么？
- **难度**：🔴 高级
- **关键词**：helm template, lookup, hooks 映射, ignoreDifferences, ServerSideApply, 注解大小限制
- **概念速记**：
  - **Argo CD 只把 Helm 当模板引擎**：repo-server 执行 `helm template` 生成 manifest，再由 Argo CD 自己 apply。**没有 Helm release**，所以 `helm list` / `helm rollback` 都不适用；回滚靠 Git revert 或 Argo CD 的 history。
  - **渲染时不连集群**：`lookup` 函数返回空；`randAlphaNum`、`genCA`、`now` 等每次渲染结果都不同。
  - **Hook 映射**：Helm 的 `pre-install`/`pre-upgrade` → Argo CD `PreSync`，`post-install`/`post-upgrade` → `PostSync`；`helm.sh/hook-weight` 当作 sync wave。不能一一对应的语义（如只在首次安装执行）会丢失。
- **问题**：请逐一解释这三个现象的根因，并给出把一个「为 helm CLI 写的」chart 改造成 GitOps 友好的清单。
- **参考答案**：
  1. **密码每次都变**：chart 用 `lookup` 读取已存在的 Secret 以「保持密码不变」，否则 `randAlphaNum` 生成新值。在 `helm template` 中 lookup 永远拿不到 → 每次刷新都生成新密码 → Secret 永远 OutOfSync，自动同步还会**轮换掉正在使用的密码**。改造：密码由外部提供（External Secrets Operator / SOPS 加密的 values / 预建 Secret 通过 `existingSecret` 引用），chart 不在模板里生成随机值。
  2. **一直 OutOfSync**：
     - 其它控制器或 webhook 改写字段（网格注入 sidecar、准入默认值、HPA 改 replicas、云控制器回填注解）→ 用 `ignoreDifferences`（`jsonPointers` / `jqPathExpressions` / `managedFieldsManagers`）并加同步选项 `RespectIgnoreDifferences=true`，否则同步时仍会覆盖；HPA 场景直接从模板中去掉 `replicas`。
     - 模板渲染不稳定（时间戳注解、`checksum/config` 基于随机内容）→ 让渲染结果确定。
     - 对比基于客户端字段推断不准 → 开启 `ServerSideApply=true`（以及新版本的 server-side diff），让 apiserver 计算默认值后再比较。
  3. **`helm list` 看不到**：符合预期。运维需要知道「版本记录在 Argo CD 的 Application history 与 Git log 中」，事故中不要对 Argo 管理的应用执行 `helm upgrade`，否则会与自动同步互相覆盖。
  4. **大 CRD 同步失败** `metadata.annotations: Too long: must have at most 262144 bytes`：客户端 apply 把整个对象写进 `last-applied-configuration` 注解 → 对该资源用 `ServerSideApply=true`（或 `Replace=true`）。
  5. **GitOps 友好 chart 清单**：无随机值 / 无 lookup 依赖；hook 必须幂等且设删除策略；CRD 独立成一个先于应用的 Application（或较小的 sync wave）；values 按环境分文件，Application 用多源（`sources` + `$values` 引用）把「第三方 chart」与「自己仓库的 values」分开；镜像引用参数化为 digest；`.Capabilities` 相关判断确认 Argo CD 传入了目标集群的 `kubeVersion` / `apiVersions`。
- **易错点 / 面试官关注**：
  - 以为 Argo CD「执行 helm install」；不了解渲染与应用分离带来的语义差异。
  - 对 OutOfSync 一律 `ignoreDifferences` 了事，掩盖真实漂移。
  - 面试官关注：能否解释「随机值 + 自愈」叠加后会造成生产密码被轮换这类二阶事故。
- **延伸**：cicd-iac 模块 Q19（一次 sync 发生了什么）、Q21（selfHeal / prune 风险）、Q22（sync wave 与 hook）、Q20（App-of-Apps vs ApplicationSet）；[kubernetes-questions.md](kubernetes-questions.md) Q13（GitOps）

### Q81. 设计一条「构建一次、多环境晋级」的镜像流水线：从 commit 到生产，镜像和配置分别怎么流动？
- **难度**：🔴 高级
- **关键词**：build once, digest, promotion, 签名, GitOps write-back, Kargo
- **概念速记**：
  - **构建一次（build once, deploy many）**：同一份镜像（同一 digest）从 dev 一路晋级到 prod，环境差异只在配置；每个环境重新构建就无法保证「测过的就是上线的」。
  - **digest vs tag**：tag 可变（`latest`、甚至 `v1.2` 都可能被覆盖），digest（`@sha256:...`）是内容寻址，不可变。
  - **晋级（promotion）**：把某环境 Git 配置中引用的镜像 digest 改成上一环境验证通过的那个——本质是一次 Git 提交 / PR。
- **问题**：团队现在每个环境各跑一次 `docker build` 再 `kubectl apply`，出过「测试通过、生产行为不同」和「不知道生产跑的是哪个 commit」的事故。请设计新的流水线，并说明权限与安全控制放在哪里。
- **参考答案**：
  1. **CI（每次合入主干）**：单元测试 → 构建镜像（多阶段、非 root、固定基础镜像 digest）→ 推送并记录 **digest** → 漏洞扫描（Trivy / Grype，按严重级别设门禁）→ 生成 SBOM 与构建出处（provenance）→ 用 cosign 签名（无密钥签名 + OIDC 身份）。tag 用 Git SHA 便于追溯，仓库开启 tag 不可变。
  2. **CD（GitOps 拉模式）**：配置仓库按环境组织（Kustomize overlay 或每环境 values 文件）。dev 环境自动写回新 digest（Argo CD Image Updater、Flux image automation 或 CI 直接提交 PR）；staging / prod 通过 **PR 晋级**同一个 digest，PR 即审批记录。Kargo 这类工具把「阶段、晋级、验证」显式建模。
  3. **集群侧强制**：准入策略（Kyverno `verifyImages` / sigstore policy-controller）要求镜像来自受信仓库、带有效签名、使用 digest；PSA restricted 拦截特权配置。这样即使有人绕过流水线直接 apply，也过不了准入。
  4. **凭据**：CI 访问云与仓库用 OIDC 联合身份，避免长期 Access Key；集群拉镜像优先用节点 / 工作负载身份（托管 K8s 中如 AKS 的 `az aks update --attach-acr`、EKS 节点角色、GKE 服务账号），减少到处分发 `imagePullSecrets`。
  5. **回滚**：GitOps 下回滚 = revert 晋级 PR（或 Argo CD history 回到上一个同步），镜像仍在仓库中，无需重建；数据库变更需单独的兼容策略（expand/contract）。
  6. **集群内构建**：dockershim 已在 1.24 移除，挂载宿主 `docker.sock` 或 Docker-in-Docker 既不可用也不安全；用 BuildKit（可 rootless）或 Buildah；kaniko 项目已于 2025 年归档，新流水线不再推荐。Jenkins 可用 Kubernetes 插件按需拉起 Pod 作为 agent；K8s 原生方案有 Tekton。
  7. **可追溯**：镜像 label / 注解写入 Git SHA 与流水线 ID；运行时 `kubectl get pods -o jsonpath='{..imageID}'` 能反查实际 digest。
- **易错点 / 面试官关注**：
  - 用 `latest` 或可变 tag + `imagePullPolicy: IfNotPresent`：不同节点缓存不同内容，同一 Deployment 跑着不同代码。
  - 把环境配置烤进镜像（违反 12 因素「配置与代码分离」）。
  - CI 直接拿 cluster-admin kubeconfig 推送——推模式最大的安全面；GitOps 把集群写权限收敛到集群内的控制器。
  - 面试官关注：能否把「供应链安全」落到准入层强制，而不只是 CI 里「扫一下」。
- **延伸**：cicd-iac 模块 Q1（流水线阶段）、Q6（制品仓库）、Q7（供应链安全）、Q24（构建提速）；[kubernetes-questions.md](kubernetes-questions.md) Q24（Harbor 签名与扫描）；cloud-security 模块

### Q82. Java 应用上 K8s：`limits.memory: 2Gi`、`-Xmx2g`，为什么频繁 OOMKilled？JVM 在容器里怎么配内存和 CPU？
- **难度**：🟡 中级
- **关键词**：UseContainerSupport, MaxRAMPercentage, 非堆内存, cgroup v2, ActiveProcessorCount, CFS throttling
- **概念速记**：
  - **容器感知 JVM**：JDK 10+（及 8u191+ 回移植）默认开启 `-XX:+UseContainerSupport`，按 cgroup 限制而非宿主机内存计算默认堆；默认 `MaxRAMPercentage=25`，即堆只有 limit 的 1/4。
  - **JVM 进程内存 ≠ 堆**：还包括 Metaspace、Code Cache、每线程栈（默认约 1MB）、Direct Buffer（Netty 等）、GC 自身结构、JNI / glibc malloc arena。cgroup 统计的是**整个进程**。
  - **cgroup v2 支持**：JDK 15+、11.0.16+、8u372+ 才能正确读取 cgroup v2 限制；更老的 JDK 在 cgroup v2 节点上会退回读取宿主机内存。
- **问题**：请解释 `-Xmx2g` + `limits.memory: 2Gi` 为何会被杀，给出合理的内存 / CPU 配置方法，以及如何定位非堆内存占用。
- **参考答案**：
  1. **原因**：堆上限已等于整个容器限额，非堆部分（常见数百 MB）一叠加就超出 cgroup 限制 → 内核 OOM killer 杀进程，reason=OOMKilled，exit 137。JVM 自己并不会先抛 `OutOfMemoryError`。
  2. **内存配置**：不写死 `-Xmx`，用 `-XX:MaxRAMPercentage=70~75`（随 limit 自动缩放），为非堆留 25%–30%；线程多 / Netty 直接内存多的服务留更多。`requests.memory = limits.memory`（内存不可压缩，避免超卖被节点压力驱逐）。
  3. **非堆定位**：启动加 `-XX:NativeMemoryTracking=summary`，运行中 `kubectl exec <p> -- jcmd 1 VM.native_memory summary`；对比 `kubectl top pod --containers` 与堆使用；glibc 场景可设 `MALLOC_ARENA_MAX=2` 抑制 arena 膨胀。
  4. **OOM 现场**：`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`（挂 PVC 或 emptyDir 并及时取走）；`-XX:+ExitOnOutOfMemoryError` 让进程在堆 OOM 时直接退出由 K8s 重启，而不是半死不活。
  5. **CPU**：JVM 按 CPU limit 推算 `availableProcessors`，决定 GC 线程数与 ForkJoin 并行度。不设 CPU limit 时较新的 JDK 会看到宿主机全部核数，线程池被放大；可用 `-XX:ActiveProcessorCount=<n>` 显式指定。CPU limit 过小时 CFS 配额（默认 100ms 周期）会被多线程瞬间耗尽 → 节流，表现为 P99 延迟尖峰；按实际核数设线程池，或对延迟敏感服务只设 requests 不设 CPU limit（需配合节点容量规划）。
  6. **启动与探针**：JIT 预热阶段 CPU 冲高、启动慢 → startupProbe 兜住启动期；Spring Boot 2.3+ 提供 `/actuator/health/liveness` 与 `/readiness` 分组，liveness 不应包含数据库检查；开启 `server.shutdown=graceful` 配合 preStop。
  7. **进一步**：AppCDS / CRaC 缩短启动；GraalVM native image（Quarkus / Spring Native）以构建复杂度换启动速度与内存占用，适合 scale-to-zero 场景。
- **易错点 / 面试官关注**：
  - 老资料中的 `-XX:+UseCGroupMemoryLimitForHeap`（JDK 8u131–9 的实验参数）已在 JDK 11 移除，被 `UseContainerSupport` 取代；Docker 的 `--kernel-memory` 在 cgroup v2 下不再支持。
  - 只看堆监控（JMX heap used）判断「内存够用」。
  - 节点 OS 升级到 cgroup v2 后老 JDK 应用集体 OOM——升级节点镜像前要盘点 JDK 版本。
- **延伸**：常见错误速查手册「退出码 137」题；[kubernetes-questions.md](kubernetes-questions.md) Q18（QoS）、Q6（HPA / VPA）；linux 模块（cgroup）

### Q83. 用 Argo Rollouts / Flagger 做金丝雀，自动分析该看哪些指标？哪些变更是「流量回滚」救不回来的？
- **难度**：🔴 高级
- **关键词**：AnalysisTemplate, 渐进式交付, 样本量, baseline vs canary, expand/contract, feature flag
- **概念速记**：
  - **渐进式交付**：按步骤放量（如 5% → 25% → 50% → 100%），每步由**指标分析**决定继续、暂停还是中止回滚；Argo Rollouts 用 `Rollout` 替代 Deployment，`AnalysisTemplate` 定义查询与判定条件。
  - **流量路由**：有 Istio / Gateway API / ALB / NGINX 等路由插件时可精确按百分比分流；没有时只能按 Pod 副本比例近似。
  - **流量回滚的边界**：回滚只能把**请求**切回旧版本，无法撤销已经写入的数据、已发出的消息和外部副作用。
- **问题**：给一个日请求量不大的支付服务设计金丝雀策略：分析指标怎么选、判定条件怎么写才不误判；以及数据库 schema 变更怎样与金丝雀配合。
- **参考答案**：
  1. **只看金丝雀自己的指标**：按 Pod 模板 hash（Argo Rollouts 给 Pod 打 `rollouts-pod-template-hash` 标签）过滤错误率与延迟，避免被稳定版本的大流量「稀释」；条件示例：成功率 `>= 0.99`、P99 延迟不劣于基线一定比例。
  2. **对比基线而不是绝对阈值**：同时起一组 baseline Pod（旧版本、同样流量份额）与 canary 对比，排除时段性波动；或参考上一周期同时段。
  3. **样本量**：低流量服务每步至少等到足够请求数再判定（`count`/`interval` + 最小请求数条件），否则 0 错误可能只是 0 请求；可用合成流量 / 回放流量补足（Flagger 的 webhook 可在分析期间触发压测）。
  4. **失败语义**：`failureLimit`、`inconclusiveLimit` 区分「明确变差」与「数据不足」；数据不足时暂停等人工而不是自动放量。中止后 Rollout 回到稳定版本，Argo CD 中应用显示 Degraded，需要在 Git 中修正（否则下次同步会再次尝试）。
  5. **业务指标**：支付成功率、下单转化等比 HTTP 5xx 更早暴露逻辑错误；但要注意业务指标的统计延迟。
  6. **不可回滚的变更 → expand/contract**：schema 先「扩」（加列 / 加表，新旧代码都兼容）→ 金丝雀发布新代码 → 全量稳定后再「收」（删旧列）；消息格式同理先兼容读再切写。高风险功能用 **feature flag** 把「部署」与「发布」解耦，回滚变成关开关。
  7. **操作命令**：`kubectl argo rollouts get rollout <r> --watch`、`kubectl argo rollouts promote <r>`、`kubectl argo rollouts abort <r>`、`kubectl argo rollouts undo <r>`。
- **易错点 / 面试官关注**：
  - 金丝雀「只看部署成功」不看指标；或用全服务聚合指标做判定。
  - 金丝雀 Pod 与稳定版本共用会话 / 缓存键，数据格式不兼容导致稳定版本也报错。
  - 面试官关注：能否把发布安全扩展到数据层（expand/contract），以及低流量下的统计可靠性。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q30（发布策略）；cicd-iac 模块 Q3（蓝绿 vs 金丝雀）、Q4（Feature Flag）、Q9（schema 迁移）；service-mesh 模块（流量切分）；observability 模块（SLO）

### Q84. 把一个十年历史的单体应用迁移到 K8s 和云原生架构，你会怎么分阶段推进？技术、组织和平台三方面各要做什么？
- **难度**：⚫ 资深
- **关键词**：12 因素, 绞杀者模式, 防腐层, 有界上下文, 康威定律, 平台团队
- **概念速记**：
  - **12 因素应用**：配置放环境、无状态进程、后端服务视为附加资源、端口绑定、快速启动与优雅终止（disposability）、日志写标准输出、开发/生产一致、管理任务一次性运行等——它是「能否顺利上 K8s」的检查表。
  - **绞杀者（Strangler）模式**：在单体外围逐步用新服务接管功能，入口层按路由把流量切到新服务，直到单体被「绞杀」；配套**防腐层（anti-corruption layer）**隔离新旧领域模型。
  - **逆康威定律**：先确定想要的架构，再按业务能力组建团队；平台团队以 API / 自助服务方式支撑业务团队，而不是工单。
- **问题**：公司要把核心单体（Java，共享一个大数据库，内部定时任务，会话存本地内存）迁到 K8s。CTO 希望「一年内全面微服务化」。请给出你的分阶段方案、每阶段的退出标准，以及你会反对哪些做法。
- **参考答案**：
  1. **阶段 0：先让单体「容器友好」（Replatform）**：按 12 因素改造——配置外置（ConfigMap / Secret，不再打进包里）、会话移到 Redis、日志写 stdout、去掉对固定主机名 / 本地磁盘的依赖、内部定时任务改为 CronJob 或加分布式锁避免多副本重复执行、实现健康检查与优雅停机。退出标准：多副本无状态运行、可滚动发布、能随时杀掉任一 Pod。
  2. **阶段 1：建平台与交付链路**：镜像流水线、GitOps、可观测性（指标 / 日志 / 链路）、默认安全基线；选托管 K8s 时接受其边界——控制面不可登录（日志需通过云的诊断设置导出）、节点池按 max surge 滚动升级、身份用工作负载身份联合（如 AKS 上的 Microsoft Entra Workload ID；早期的 AAD pod-managed identity 已弃用）。退出标准：业务团队可自助发布与回滚。
  3. **阶段 2：绞杀式拆分**：新功能优先以独立服务实现；按**有界上下文**识别边界（变更频率高、扩展需求不同、团队边界清晰的先拆）；入口用 Ingress / Gateway API 按路径路由新旧实现；新服务与单体之间加防腐层。每拆一个上下文，同时拆它的数据——**每服务独占数据库**，迁移期用 CDC / 双写 + 对账。
  4. **阶段 3：收尾与治理**：剩余单体可能长期作为「足够好的模块化单体」存在——这是合法终态，不必为拆而拆。
  5. **分布式系统能力的映射**：早期云原生迁移依赖 Netflix OSS——Config Server（配置）、Eureka（注册发现）、Ribbon（客户端负载均衡）、Hystrix（熔断）、Zuul（网关）。在 K8s 上大多下沉为平台能力：ConfigMap / ESO、Service + DNS、kube-proxy 或服务网格（gRPC 长连接需要 L7 负载均衡）、应用内 Resilience4j 或网格的超时 / 重试 / 异常检测、Ingress / Gateway API。**Hystrix 自 2018 年进入维护模式，Spring Cloud 2020.0 起已移除 Hystrix / Ribbon / Zuul 集成**，老教程中的这些组件不应出现在新设计中。
  6. **组织**：按业务能力组建跨职能团队（含运维与测试），平台团队提供「铺好的路」（模板、流水线、默认配置）；度量用 DORA 指标（部署频率、变更前置时间、变更失败率、恢复时间）而不是「拆了多少个服务」。
  7. **我会反对**：一次性大爆炸重写；先拆服务后拆数据（得到「分布式单体」——多个服务共享一个库，耦合没减反而多了网络故障）；没有可观测性和自动化发布就开始拆；用微服务数量作为 KPI。
- **易错点 / 面试官关注**：
  - 把「容器化」等同于「云原生」；lift-and-shift 后保留粘性会话、本地文件、进程内定时任务，多副本立刻出问题。
  - 忽视组织：架构会复制组织沟通结构，团队不调整，服务边界会被拉回原样。
  - 面试官关注（资深）：分阶段的退出标准、什么情况下**停止**拆分、迁移期的数据一致性策略、如何向管理层解释收益与成本。
- **延伸**：本域 YARN 迁移题；system-design 模块（服务拆分）；behavior 模块（推动大型变更）；[basics/04-kubernetes-concepts.md](../../basics/04-kubernetes-concepts.md)

### Q85. 把 Hadoop YARN / Spark 这类传统分布式系统搬上 K8s，「把 ResourceManager / NodeManager 做成 StatefulSet」这条路有什么问题？现在更推荐怎么做？
- **难度**：🔴 高级
- **关键词**：StatefulSet + headless, 双层调度, Spark on K8s, gang scheduling, Volcano / YuniKorn / Kueue, shuffle
- **概念速记**：
  - **原样搬迁（lift-and-shift）**：把 RM / NM 打成镜像，NodeManager 需要稳定主机名注册到 RM → 用 StatefulSet + headless Service；配置用 ConfigMap，启动脚本按主机名改写配置。
  - **双层调度**：K8s 调度 NM Pod，YARN 再在 NM 内调度 container——两个调度器各自做资源账，互不感知。
  - **原生方式**：Spark 自 2.3 起支持 K8s 作为资源管理器（3.1 起 GA），driver 直接创建 executor Pod；批调度器负责队列、配额与 gang scheduling（一组 Pod 要么全部调度、要么都不调度）。
- **问题**：团队计划沿用《Kubernetes Handbook》中 Spark on YARN 的迁移示例上生产（该文作者已标注内容过时）。请指出这种做法的风险，并给出现代方案及迁移时必须解决的几个问题。
- **参考答案**：
  1. **示例中值得保留的经验**：先做**服务化拆解**（哪些组件需要稳定身份 → StatefulSet + headless；哪些可无状态）；把不变部分打进镜像、可变部分放 ConfigMap；用 Downward API 把容器的资源 limit 传给进程（示例中的 `MY_MEM_LIMIT`，应通过 `resourceFieldRef` 注入而不是手写）。
  2. **示例中的反模式**：启动脚本用 `yarn-daemon.sh start` 后台启动，再用 `tail -F` + `while sleep` 保持容器存活——守护进程死了容器仍是 Running，K8s 无从感知（必须改为前台运行或加 liveness）；镜像用 `latest` tag；配置在启动时 `sed` 改写，不可审计。
  3. **双层调度的问题**：NM 声明的可用资源与 Pod limit 必须严格一致，否则 YARN 超卖导致 OOMKilled；扩缩容要协调两层；YARN 队列与 K8s 配额各管一套，资源利用率与隔离都打折扣。
  4. **现代方案**：Spark 原生 on K8s（`spark-submit --master k8s://https://<apiserver>`，或用 Kubeflow Spark Operator 以 `SparkApplication` CRD 声明作业）+ 批调度层：Volcano 或 Apache YuniKorn（gang scheduling、层级队列、公平共享，接近 YARN capacity scheduler 的语义）或 Kueue（K8s 原生的作业排队与配额）。
  5. **迁移必须解决**：
     - **Shuffle**：没有 YARN 的 external shuffle service，executor 被回收会丢 shuffle 数据 → 动态分配开启 `spark.dynamicAllocation.shuffleTracking.enabled`，或部署远程 shuffle 服务（如 Apache Celeborn）。
     - **数据本地性**：计算与 HDFS 不再同机，通常转向对象存储 + 适配的 committer，网络带宽成为容量规划重点。
     - **日志与历史**：事件日志写对象存储，Spark History Server 独立部署；executor 日志走集群日志采集。
     - **资源与成本**：driver 与 executor 的 requests/limits、节点池隔离（批处理与在线服务分池）、Spot / 抢占式实例 + 容错重试。
     - **多租户**：命名空间 + ResourceQuota + 队列映射原 YARN 队列，保证迁移后各团队的资源保障不缩水。
  6. **迁移顺序**：先迁无状态、可重跑的批作业做验证，HDFS 等存储层最后动；新旧并行跑同一作业对比结果与成本。
- **易错点 / 面试官关注**：
  - 认为「能跑起来」就是迁移完成，忽视调度语义（gang、队列、抢占）的差异。
  - 忽略 shuffle 与数据本地性，导致作业时长成倍增加。
  - 面试官关注：能否识别容器化反模式（PID 1、后台守护进程、可变 tag），并说出 K8s 原生批处理生态的选型依据。
- **延伸**：本域单体迁移题；本指南调度域、AI 原生域（批调度与 gang scheduling）；[kubernetes-questions.md](kubernetes-questions.md) Q29（工作负载类型）、Q42（自定义调度）；gpu-ai 模块

**排障套路**（发布失败：`helm upgrade` 报错或 Argo CD 应用 Degraded / OutOfSync）：
1. 确认是哪一层失败：渲染（模板错误）、提交（apiserver / 准入拒绝）、收敛（Pod 不就绪）。
2. 渲染：`helm template <rel> ./chart -f values-<env>.yaml --debug`；`helm lint ./chart`；Argo CD：`argocd app manifests <app>` 查看渲染结果。
3. 提交前预演：`helm template ... | kubectl apply --dry-run=server -f -`（暴露不可变字段、准入 / PSA 拒绝、已移除 API）；`kubectl diff -f <rendered.yaml>`。
4. release 状态：`helm status <rel> -n <ns>`、`helm history <rel> -n <ns>`；卡 pending 时回滚到最后一个 deployed revision：`helm rollback <rel> <rev> -n <ns>`。
5. Argo CD：`argocd app get <app>`（逐资源 sync / health）、`argocd app diff <app>`（具体漂移字段）、`argocd app history <app>`；必要时暂停自动同步再处理。
6. 收敛：`kubectl rollout status deploy/<d> -n <ns>` → `kubectl get rs -n <ns> -l app=<a>` → `kubectl describe pod <新 pod>`；Rollout 用 `kubectl argo rollouts get rollout <r>`。
7. 止血：Git revert 晋级提交（GitOps）或 `helm rollback`（推模式）或 `kubectl argo rollouts abort <r>`；之后补根因与流水线门禁（dry-run=server、策略检查前移到 CI）。

---

---

## 15. 排障方法论

> 面试高频「场景题」。核心：**先分层定界（是调度/网络/存储/应用哪层），再看 Events + Logs + 描述对象，最后动手验证**。

**概念地图**：排障 = **定界 → 取证 → 假设 → 验证** 的循环（O'Reilly recipes 称之为 OODA：Observe → Orient → Decide → Act）。

- **分层**：集群（apiserver / etcd / 控制器能否工作）→ 节点（kubelet / 运行时 / CNI / 磁盘）→ Pod（调度、沙箱、卷）→ 容器（镜像、启动命令、探针、退出码）→ 应用（日志、依赖、配置）。故障越靠上影响面越大，越靠下越常见。
- **流量链路**（应用不可达时自下而上查）：Pod Running+Ready → Service selector/targetPort → EndpointSlice → DNS → Ingress/Gateway → 外部 LB。
- **取证三件套**：`kubectl describe`（Events + Conditions）、`kubectl logs [--previous]`、对象 YAML 的 `status` 字段；节点侧补 `journalctl -u kubelet`、`crictl`。
- **动手工具**：`kubectl debug`（临时容器 / Pod 副本 / 节点调试 Pod）、`port-forward`、一次性 netshoot/busybox Pod。
- **删除卡死**多半源于 **finalizer** 未被摘除或 **kubelet 失联**无法确认容器已停：对象先被打上 `deletionTimestamp`，等所有 finalizer 被各自的控制器摘掉后才真正消失。

### Q86. Pod 一直 Pending / CrashLoopBackOff / ImagePullBackOff / OOMKilled，各自怎么排？
- **难度**：🟡 中级
- **关键词**：Pending, CrashLoopBackOff, ImagePullBackOff, OOMKilled, Events
- **概念速记**：状态名就是线索——Pending=没调度上；CrashLoop=起来又挂；ImagePull=拉不到镜像；OOMKilled=超内存被杀（exit 137）。
- **问题**：给你一个 CrashLoopBackOff 的 Pod，说出你的排查命令序列。
- **参考答案**：
  1. `kubectl describe pod` 看 **Events**（最重要）：调度失败原因、拉镜像失败、挂载失败、探针失败。
  2. `kubectl logs <pod> --previous`：看**上一次**崩溃的日志（CrashLoop 关键，当前容器可能刚重启无日志）。
  3. 按状态分流：
     - **Pending**：资源不足 / 污点未容忍 / PVC 未绑 / GPU 不足 → `describe node`、查 requests 与 quota。
     - **ImagePullBackOff**：镜像名/tag 错、私有仓库缺 `imagePullSecret`、网络不通 → `crictl pull` 验证。
     - **OOMKilled**：`describe` 见 OOMKilled、exit 137 → 调大 `limits.memory` 或查内存泄漏；区分「cgroup OOM（单容器超限）」与「节点级 OOM」。
     - **CrashLoop**：应用启动即崩（配置错/依赖不通/健康检查过严）→ 看 `--previous` 日志、临时去掉 liveness 观察。
  4. 网络类：进 Pod `nslookup`/`curl` 验证 DNS 与 Service 连通；查 EndpointSlice 是否有后端。
- **易错点 / 面试官关注**：
  - 不看 Events 直接猜；CrashLoop 不加 `--previous` 看不到真正错误。
  - 把 readiness 当 liveness（探针配置引发的 CrashLoop/摘流量）。
  - OOM 混淆节点级与 cgroup 级。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q5；linux 排障；[feisky troubleshooting / oreilly recipes 文档](#附录-a资料来源)
### Q87. 节点 NotReady 的系统化排查路径？
- **难度**：🟡 中级
- **关键词**：Node NotReady, kubelet, CNI, DiskPressure, 证书
- **概念速记**：节点 Ready 由 kubelet 心跳与 Conditions 决定；NotReady 即心跳丢失或某 Condition 异常。
- **问题**：监控报某节点 NotReady，上面的 Pod 开始被驱逐，你怎么定位？
- **参考答案**：
  1. `kubectl describe node` 看 Conditions：`MemoryPressure`/`DiskPressure`/`PIDPressure`/`NetworkUnavailable`。
  2. 登节点 `journalctl -u kubelet -f`：看 kubelet 是否在跑、报什么错（证书过期、CNI 未就绪、运行时挂了）。
  3. 常见根因：**磁盘打满**（DiskPressure→kubelet 无法写镜像/日志）、**CNI DaemonSet 异常**（NetworkUnavailable）、**kubelet 证书过期**（默认一年）、**容器运行时崩溃**（`crictl ps` 无响应）、**时钟漂移**。
  4. 处置：先止血（cordon + drain 迁移负载），再修根因；`NoExecute` 污点会在容忍期后驱逐 Pod。
- **易错点**：忽略 DiskPressure；忘了 kubelet/证书维度；直接重启节点丢现场。
- **延伸**：[monitor-node-health / kubeadm troubleshooting 文档](#附录-a资料来源)
### Q88. 「业务说服务挂了」，你怎么自上而下分层定界，而不是一上来就重启？
- **难度**：🟡 中级
- **关键词**：分层定界, cluster→node→pod→container→app, OODA, 影响面, 止血
- **概念速记**：
  - **分层定界**：先回答「坏的是哪一层、影响多大」，再进入该层取证；每层都有一条「最便宜的判定命令」。
  - **自上而下 vs 自下而上**：查**集群健康**时自上而下（控制面坏了下面全是假象）；查**单个应用不可达**时沿流量自下而上（Pod → Service → Ingress，learnk8s 可视化指南的顺序）。
  - **OODA 循环**：观察 → 形成多个假设 → 选一个 → 验证；验证失败回到观察，不要「一猜就改」。
- **问题**：凌晨收到告警「订单服务 5xx 飙升」。请给出你前 10 分钟的分层排查顺序，以及每一层用哪条命令下结论。
- **参考答案**：
  1. **先判影响面（30 秒）**：是一个服务、一个命名空间、一个节点还是全集群？`kubectl get pods -A -o wide | grep -v Running` 看异常是否集中在某节点/某命名空间；同时看监控是否多服务同时异常。
  2. **集群层**：`kubectl get --raw='/readyz?verbose'`、`kubectl get nodes`；kubectl 本身变慢或超时 → 优先怀疑 apiserver/etcd（见本域 API server 变慢一题），此时下面所有「Pending / 不更新」都可能是假象。
  3. **节点层**：异常 Pod 是否集中在同一节点 → `kubectl describe node <n>` 看 Conditions 与 Allocated resources；必要时 `kubectl debug node/<n>` 进节点看 `journalctl -u kubelet`、`df -h`。
  4. **Pod 层**：`kubectl get pod -o wide`、`kubectl describe pod` 的 Events（调度、拉镜像、挂卷、沙箱创建失败都在这里）；`kubectl get events -n <ns> --sort-by=.lastTimestamp`。
  5. **容器层**：`RESTARTS` 是否在涨、`lastState.terminated.exitCode/reason`（137/143/1）、`kubectl logs --previous`；探针失败会出现在 Events 中。
  6. **应用层**：Pod 全部 Running+Ready 仍 5xx → 看应用日志与依赖（DB、下游、配置变更），`kubectl rollout history` 确认是否刚发过版。
  7. **止血优先于根因**：确认刚发版 → `kubectl rollout undo`；单节点故障 → `cordon` + `drain`；然后保留现场（`kubectl cluster-info dump --output-directory=...`、节点日志）再复盘。
- **易错点 / 面试官关注**：
  - 一上来 `delete pod` / 重启节点，丢失 `--previous` 日志与节点现场。
  - 只看一个 Pod，不看分布——「都在同一个节点」本身就是答案的一半。
  - 忽略「最近变更」：发版、ConfigMap 修改、节点池升级、证书轮转是最常见的触发器。
  - 面试官关注：能否说出每层的「判定命令」和「何时跳层」，以及止血与根因分析的先后。
- **延伸**：本域 Q（Pending/CrashLoop）、Q（节点 NotReady）；本指南「常见错误速查手册」；[kubernetes-questions.md](kubernetes-questions.md) Q39（Event 机制）；sre-reliability 模块（事故响应）

### Q89. 容器是 distroless / 没有 shell，节点又不让 SSH，你怎么调试？讲讲 kubectl debug 的三种模式。
- **难度**：🟡 中级
- **关键词**：kubectl debug, ephemeral container, --target, --copy-to, node debugging, --profile
- **概念速记**：
  - **Ephemeral container（临时容器）**：往**正在运行**的 Pod 里追加一个调试容器，不重启 Pod；1.25 GA。不能有端口、探针、资源配额，加上后**无法删除**（随 Pod 消亡）。
  - **`--target`**：让调试容器加入目标容器的**进程命名空间**，从而能 `ps` 看到并 `/proc/<pid>/root` 访问其文件系统（需运行时支持）。
  - **`--copy-to`**：复制一个 Pod 副本来调试，可改镜像（`--set-image`）、改启动命令、开 `--share-processes`；原 Pod 不受影响。
  - **节点调试**：`kubectl debug node/<n>` 在该节点建一个 hostPID/hostNetwork 的 Pod，节点根目录挂在 `/host`。
- **问题**：一个 distroless Java 镜像的 Pod 偶发卡死，节点没有 SSH 权限。请说明你如何抓线程栈、看网络、看节点日志，并指出各方法的限制。
- **参考答案**：
  1. **临时容器（看活的 Pod）**：`kubectl debug -it <pod> --image=nicolaka/netshoot --target=<app-container> -- bash`。在里面 `ps`、`ss -tnp`、`tcpdump`、`curl localhost:8080`；同一 Pod 共享网络命名空间，所以看到的就是应用的网络视角。抓 Java 栈：用带 JDK 的镜像做调试容器 + `--target`，再 `jcmd <pid> Thread.print`（jcmd 需要与目标 JVM 同用户、能访问其 `/tmp` attach 文件，distroless 场景常需 `--profile=general` 并对齐 UID，否则退而用 `kill -3 <pid>` 让 JVM 把栈打到 stdout，再 `kubectl logs`）。
  2. **Pod 副本（起不来 / 立即崩溃的 Pod）**：临时容器救不了 CrashLoop（主容器一直在重启）。用 `kubectl debug <pod> -it --copy-to=<pod>-dbg --container=<app> -- sh` 改掉启动命令让它「停住」，或 `--set-image=<app>=<带 shell 的同版本镜像>`；`--share-processes` 便于从 sidecar 看主进程。注意副本**不带原 Pod 的 owner**，不会进 Service（标签可能被改/保留，需确认不会接流量）。
  3. **节点调试（替代 SSH）**：`kubectl debug node/<n> -it --image=busybox --profile=sysadmin`，进去后 `chroot /host`，再 `journalctl -u kubelet`、`crictl ps -a`、`df -h`。用完删除生成的 `node-debugger-*` Pod。
  4. **`--profile`**：`general`（默认推荐）、`baseline`、`restricted`（适配 PSA 受限命名空间）、`netadmin`（加 NET_ADMIN 抓包）、`sysadmin`（特权，节点调试用）。旧的 `legacy` 档已弃用，应显式指定。
  5. **限制与治理**：临时容器受 RBAC 子资源 `pods/ephemeralcontainers` 控制，生产应只授予值班角色；受 PSA 约束（restricted 命名空间里 `sysadmin` 档会被拒）；会留在 Pod spec 中，审计可查。
- **易错点 / 面试官关注**：
  - 以为临时容器能调试 CrashLoop 的 Pod——主容器不在运行时，`--target` 没有进程可附着。
  - 直接 `kubectl edit` 生产 Pod 换镜像（大多数字段不可变，且 Deployment 会把它改回去）。
  - 节点调试 Pod 是特权的，用完不删就是一个常驻后门。
  - 追问：为什么 `kubectl exec` 在 distroless 里失败？（没有 `/bin/sh`，exec 需要镜像里存在目标二进制。）
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q23（kubectl 调试概览）、Q47（pause 容器与共享命名空间）；本指南附录 B「调试」命令；[basics/03-docker-basics.md](../../basics/03-docker-basics.md)

### Q90. Pod 都 Running 了，但访问 Service 不通或域名解析失败，怎么一步步定位？
- **难度**：🟡 中级
- **关键词**：EndpointSlice, selector, targetPort, CoreDNS, ndots, NetworkPolicy
- **概念速记**：
  - **Service → EndpointSlice**：EndpointController 按 Service 的 `selector` 找到**Ready** 的 Pod，把 `IP:targetPort` 写进 EndpointSlice；kube-proxy / eBPF 数据面只认 EndpointSlice。
  - **Endpoints vs EndpointSlice**：旧的 `Endpoints` API 自 1.33 起已弃用（仍可读），排障应看 `kubectl get endpointslices -l kubernetes.io/service-name=<svc>`。
  - **集群 DNS**：Pod 的 `/etc/resolv.conf` 指向 kube-dns Service IP，`search` 带 `<ns>.svc.cluster.local svc.cluster.local cluster.local`，`ndots:5`。
- **问题**：前端 Pod 调 `http://order-svc:8080` 报错。请区分「无 endpoints」「有 endpoints 但连不上」「域名解析失败」三种情况，给出判定命令与根因清单。
- **参考答案**：
  1. **先判是不是 DNS**：在同命名空间起一次性 Pod：`kubectl run dns-test --rm -it --restart=Never --image=registry.k8s.io/e2e-test-images/agnhost:2.39 -- nslookup order-svc`（或 netshoot 的 `dig`）。能解析出 ClusterIP → 不是 DNS 问题；跳到第 2 步。
  2. **看 endpoints**：`kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=order-svc`。
     - **为空**：① `selector` 与 Pod 标签不匹配（`kubectl get svc order-svc -o jsonpath='{.spec.selector}'` 对比 `kubectl get pods --show-labels`）；② Pod 不 Ready（readiness 失败，Pod 不会进 endpoints，`publishNotReadyAddresses` 除外）；③ 看错命名空间；④ Service 本来就没有 selector（需手动维护 EndpointSlice）。
     - **有但连不上**：① `targetPort` 不等于容器实际监听端口；② 应用只监听 `127.0.0.1`；③ NetworkPolicy 拦截（`kubectl get netpol -n <ns>`）；④ kube-proxy / CNI 数据面异常（`kubectl -n kube-system logs ds/kube-proxy`，节点上 `iptables-save | grep order-svc` 或 `ipvsadm -Ln`）。分别用 `kubectl port-forward svc/order-svc 8080:8080`（绕过数据面，直达 Pod）和从 Pod 内 `curl <podIP>:<port>` 二分定位。
  3. **DNS 失败的根因**：① CoreDNS Pod 异常：`kubectl -n kube-system get pods -l k8s-app=kube-dns`、`kubectl -n kube-system logs -l k8s-app=kube-dns`；② NetworkPolicy 默认拒绝了 egress，却没放行到 kube-system 的 UDP/TCP 53；③ CoreDNS `loop` 插件检测到环路而 CrashLoop（节点 `/etc/resolv.conf` 指向 `127.0.0.53` 的 systemd-resolved，kubelet 应配 `resolvConf: /run/systemd/resolve/resolv.conf`）；④ 跨命名空间用了短名（应 `order-svc.<ns>`）；⑤ 上游 DNS 不通导致外部域名失败而集群内域名正常。
  4. **性能类 DNS 问题**：`ndots:5` 使外部域名先尝试 4 个 search 后缀，放大查询量；conntrack 竞争导致偶发 5 秒超时 → 用 FQDN 结尾加点、调低 `dnsConfig.options.ndots`、部署 NodeLocal DNSCache（详见「常见错误速查手册」中的 DNS 5 秒超时题）。
- **易错点 / 面试官关注**：
  - 用新版 busybox 做 `nslookup`——其 nslookup 实现有已知问题会误报失败，社区排障文档长期固定用 `busybox:1.28` 或改用 dnsutils/agnhost。
  - 只查 Service 不查 Pod readiness：Pod Running ≠ Ready，Ready 才进 endpoints。
  - 把 `port`、`targetPort`、`containerPort`、`nodePort` 混为一谈：Service 的 `port` 可任意且不同 Service 可重复，`targetPort` 必须等于容器监听端口。
- **延伸**：本指南网络域 Q（ClusterIP 如何生效）；[kubernetes-questions.md](kubernetes-questions.md) Q8、Q15；network 模块（DNS）；本指南附录 B

### Q91. Pod 或 Namespace 卡在 Terminating 删不掉，该怎么处理？什么时候可以强删 / 清 finalizer？
- **难度**：🔴 高级
- **关键词**：finalizer, deletionTimestamp, force delete, namespace finalize, APIService, out-of-service taint
- **概念速记**：
  - **Finalizer**：`metadata.finalizers` 中的字符串列表；对象被删除时只会被设置 `deletionTimestamp`，直到列表清空才真正从 etcd 移除。它是「删除前必须完成某件清理」的锁。
  - **Pod 的优雅终止**：apiserver 标记删除 → kubelet 发 SIGTERM → 等 `terminationGracePeriodSeconds` → SIGKILL → kubelet 回报后 Pod 对象才删除。**kubelet 失联时这一步永远完成不了**。
  - **Namespace 删除**：namespace 控制器要先把所有命名空间内资源删光（包括 CRD 实例），才摘掉 `kubernetes` finalizer。
- **问题**：① 一个节点宕机后，其上 StatefulSet 的 Pod 一直 Terminating，新 Pod 起不来；② 一个命名空间删了半小时还是 Terminating。分别怎么排、怎么处理，强删有什么代价？
- **参考答案**：
  1. **Pod 卡 Terminating，先分因**：`kubectl get pod <p> -o jsonpath='{.metadata.deletionTimestamp} {.metadata.finalizers} {.spec.nodeName}'`。
     - 有自定义 finalizer（如某 Operator 的）→ 去查负责它的控制器是否在跑、日志报什么；修好控制器让它自己摘。
     - 无 finalizer、节点 NotReady → kubelet 无法确认容器已停。这是**故意的安全设计**：对 StatefulSet 来说，强删可能导致同名 Pod 在两个节点同时运行（at-most-one 语义被破坏），RWO 卷被双写。
     - 节点在、容器进程卡在 D 状态（NFS 挂载 hang）→ 到节点上查 `crictl ps -a`、`dmesg`，处理挂载。
  2. **节点确认已死时的正确姿势**：确认机器已关机/隔离后，给节点打 `kubectl taint node <n> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`（非优雅节点关机，1.28 GA）——它会让 Pod 被强删**并强制解除卷挂载**，替代节点上 Pod 才能挂上卷。节点恢复后要移除该污点。
  3. **最后手段**：`kubectl delete pod <p> --grace-period=0 --force` 只是删 API 对象，**不保证**容器真的停了；`kubectl patch pod <p> --type=merge -p '{"metadata":{"finalizers":null}}'` 会跳过清理逻辑。执行前必须确认节点已隔离或清理已由人工完成。
  4. **Namespace 卡 Terminating**：`kubectl get ns <ns> -o jsonpath='{.status.conditions}'`，看 `NamespaceDeletionDiscoveryFailure` / `NamespaceContentRemaining` / `NamespaceFinalizersRemaining`。
     - **Discovery 失败**：某个聚合 API 不可用（常见 metrics-server 挂了）→ `kubectl get apiservice | grep False`，修复或删除失效的 APIService。
     - **内容残留**：列出剩余资源：`kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n <ns> --ignore-not-found --show-kind`；通常是带 finalizer 的 CR，而其 Operator 已先被卸载了（典型：先删 Operator 再删 CR）。重新装回 Operator 让其清理，或逐个移除这些 CR 的 finalizer。
     - **最后手段**：`kubectl get ns <ns> -o json | jq '.spec.finalizers=[]' | kubectl replace --raw "/api/v1/namespaces/<ns>/finalize" -f -`。代价：残留的云资源（LB、磁盘、DNS 记录）不会被清理，变成孤儿资源与账单。
  5. **相关 finalizer 速认**：`kubernetes.io/pvc-protection`（PVC 仍被 Pod 使用）、`kubernetes.io/pv-protection`、`foregroundDeletion`（级联删除等待子对象）、`resources-finalizer.argocd.argoproj.io`（Argo CD 级联删除应用资源）、`service.kubernetes.io/load-balancer-cleanup`（云 LB 回收）。
- **易错点 / 面试官关注**：
  - 把「清 finalizer / force delete」当成标准操作；面试官想听到「为什么它卡住」以及「强删破坏了什么保证」。
  - 网传 `kubectl get pods --field-selector=status.phase=Terminating`——Terminating **不是** phase（Pod 仍是 Running/Pending，只是有 deletionTimestamp），该命令查不到任何东西；应按 `deletionTimestamp` 过滤（如 `kubectl get pods -A -o json | jq -r '.items[]|select(.metadata.deletionTimestamp)|.metadata.namespace+"/"+.metadata.name'`）。
  - 卸载顺序：先删 CR、等其 finalizer 完成，再删 Operator / CRD。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q50（Finalizer 编写）、Q29（StatefulSet 语义）；本指南存储域；常见错误速查手册（节点宕机 Multi-Attach 题）

### Q92. kubectl 变慢、控制器频繁重启、偶发 `etcdserver: request timed out`——怎么判断是 apiserver 还是 etcd 出了问题？
- **难度**：🔴 高级
- **关键词**：apiserver latency, etcd fsync, leader election, APF, database space exceeded, defrag
- **概念速记**：
  - **apiserver 是 etcd 的唯一客户端**：etcd 慢 → apiserver 写请求慢 → 所有控制器 / kubelet 状态更新慢，表现为「全集群迟钝」。
  - **etcd 对磁盘延迟极敏感**：每次写都要 WAL fsync；`etcd_disk_wal_fsync_duration_seconds` p99 应 < 10ms，`etcd_disk_backend_commit_duration_seconds` p99 应 < 25ms（etcd 官方硬件建议）。
  - **APF（API Priority and Fairness）**：apiserver 按 FlowSchema / PriorityLevel 排队限流，过载时返回 429 而不是全部变慢。
  - **租约型 leader election**：controller-manager / scheduler 每隔几秒续租，apiserver 慢到续租超时就会**丢 leader 并自重启**。
- **问题**：用户反馈 kubectl 经常 5–10 秒才返回，kube-controller-manager 一天重启十几次，日志有 `leaderelection lost`。请给出定位路径并区分 apiserver 自身过载与 etcd 慢两类根因。
- **参考答案**：
  1. **确认症状面**：`kubectl get --raw='/readyz?verbose'`、`/livez?verbose` 看哪个检查失败（如 `etcd`）；`kubectl -n kube-system get pods -l tier=control-plane` 看重启次数；controller-manager / scheduler 日志中的 `failed to renew lease` / `leaderelection lost` 是「apiserver 慢」的间接证据，不是它们自身的 bug。
  2. **看 apiserver 指标**：`apiserver_request_duration_seconds`（按 verb/resource 拆分，LIST 大对象最常见）、`apiserver_flowcontrol_rejected_requests_total`（APF 拒绝 → 有客户端在刷请求）、`apiserver_current_inflight_requests`；用审计日志或 `apiserver_request_total{client}` 找「谁在刷」——典型凶手是不用 informer、循环全量 LIST 的自研控制器或监控脚本。
  3. **看 etcd**：`etcdctl endpoint status --write-out=table`（DB 大小、leader、raft index）、`etcdctl endpoint health`；指标 `etcd_disk_wal_fsync_duration_seconds`、`etcd_server_leader_changes_seen_total`（频繁换主 = 磁盘/网络抖动）、`etcd_mvcc_db_total_size_in_bytes`。etcd 日志中的 `apply request took too long`、`slow fdatasync` 直接指向磁盘。
  4. **etcd 常见根因与处理**：
     - 磁盘慢 / 与其它 IO 混部 → etcd 独占 SSD/NVMe，`etcdctl check perf` 验证。
     - DB 超配额（默认 2 GiB）触发 `mvcc: database space exceeded`，集群变只读 → 先找出膨胀来源（大量 Event、巨大 CR / ConfigMap、频繁变更的对象），然后 `etcdctl compact <rev>` → 逐成员 `etcdctl defrag` → `etcdctl alarm disarm`；配额可调大但官方建议上限 8 GiB。
     - 成员间网络延迟高 / 跨可用区过远 → 心跳与选举超时参数需匹配 RTT。
  5. **apiserver 侧处理**：给失控客户端配专属 FlowSchema 限流；修代码改用 informer + 带 `resourceVersion` 的 LIST；Event 量大可调 `--event-ttl`；控制面扩容（多副本 apiserver 前置 LB）。
- **易错点 / 面试官关注**：
  - 看到 controller-manager 频繁重启就去调它的参数，而不是追 apiserver / etcd 延迟。
  - 在线上直接对 leader 执行 defrag：defrag 会阻塞该成员的读写，应逐个成员、先 follower 后 leader。
  - 引用过时命令：`etcdctl cluster-health`、`curl :2379/v2/keys` 是 etcd v2 API，K8s 早已只用 v3（`ETCDCTL_API=3` 自 etcd 3.4 起为默认），应使用 `etcdctl endpoint health/status`；`kubectl get componentstatuses` 自 1.19 起弃用，用 `/readyz?verbose` 代替。
- **延伸**：本指南控制面域 Q（控制面高可用）；[kubernetes-questions.md](kubernetes-questions.md) Q40（etcd 调优）、Q41（Informer）、Q51（万节点控制面）；observability 模块

**排障套路**（应用不可达 / 异常时的通用命令序列）：
1. 影响面：`kubectl get pods -A -o wide | grep -vE 'Running|Completed'`；`kubectl get nodes`；`kubectl get --raw='/readyz?verbose'`。
2. 最近变更：`kubectl rollout history deploy/<d> -n <ns>`；`kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -30`。
3. Pod 层：`kubectl describe pod <p> -n <ns>`（Events/Conditions）→ `kubectl logs <p> -n <ns> --previous --tail=200`。
4. 容器退出原因：`kubectl get pod <p> -o jsonpath='{range .status.containerStatuses[*]}{.name}{" "}{.lastState.terminated.reason}{" "}{.lastState.terminated.exitCode}{"\n"}{end}'`。
5. 流量链路：`kubectl get endpointslices -l kubernetes.io/service-name=<svc> -n <ns>` → `kubectl port-forward svc/<svc> 8080:<port>` → 一次性 Pod 里 `nslookup <svc>` / `curl`。
6. 进容器看：`kubectl debug -it <p> --image=nicolaka/netshoot --target=<c>`。
7. 节点层：`kubectl describe node <n>` → `kubectl debug node/<n> -it --image=busybox --profile=sysadmin` → `chroot /host; journalctl -u kubelet -e; crictl ps -a; df -h`。
8. 控制面：`kubectl -n kube-system logs -l component=kube-apiserver --tail=100`；etcd `endpoint status/health`。
9. 止血：`kubectl rollout undo` / `kubectl cordon` + `kubectl drain --ignore-daemonsets --delete-emptydir-data`；保留现场：`kubectl cluster-info dump --output-directory=<dir>`。

---

---

## 16. 常见错误速查手册

**概念地图**：报错信息几乎都能在三处找到——`kubectl get` 的 **STATUS 列**（Pod 状态原因）、`kubectl describe` 的 **Events**（调度器 / kubelet / 控制器写的事件）、容器的 **lastState.terminated**（退出码与原因）。按「Pod 生命周期阶段」读状态最快：

- **准备阶段**（未运行）：Pending（调度）、ContainerCreating（沙箱 / CNI / 卷）、ErrImagePull / ImagePullBackOff（镜像）、CreateContainerConfigError（配置引用）。
- **初始化阶段**：`Init:N/M`、`Init:Error`、`Init:CrashLoopBackOff`（init 容器失败，主容器不会启动）。
- **运行阶段**：CrashLoopBackOff（反复退出）、OOMKilled、Running 但 `0/1` 未 Ready（readiness 失败）、Evicted（节点压力）、Terminating 卡死（finalizer / kubelet 失联）。
- **控制器层**的错误**不在 Pod 上**：配额超限、准入拒绝、PSA 拒绝时 Pod 根本不会被创建，要去看 ReplicaSet / Job 的 Events。

下表按层组织；「第一条命令」默认带 `-n <ns>`。

| 现象 / 报错 | 常见原因 | 第一条命令 | 修复方向 |
|---|---|---|---|
| **— Pod / 镜像 —** | | | |
| `ErrImagePull` → `ImagePullBackOff` | 镜像名或 tag 拼错、tag 不存在；私有仓库缺凭据；节点到仓库网络不通；匿名拉取被限流（`toomanyrequests` / 429） | `kubectl describe pod <p>`（Events 中的 pull 错误原文） | 修正镜像引用（生产用 digest）；创建 `docker-registry` Secret 并挂到 `imagePullSecrets` 或 ServiceAccount；节点上 `crictl pull` 验证网络；限流用认证拉取或镜像缓存 |
| `no match for platform in manifest` / `exec format error` | 镜像架构与节点不符（amd64 镜像跑在 arm64 节点） | `kubectl get node <n> -L kubernetes.io/arch` | 构建多架构镜像（buildx `--platform`）或用 nodeSelector 约束架构 |
| `CrashLoopBackOff` | 应用启动即退出：配置/环境变量缺失、依赖不可达、主进程是前台以外的脚本、liveness 过严 | `kubectl logs <p> --previous` | 按日志修应用；进程需前台常驻；慢启动用 startupProbe |
| `OOMKilled`（exit 137） | 超出 `limits.memory` 被 cgroup OOM killer 杀死；JVM/运行时不感知容器限制 | `kubectl describe pod <p> \| grep -A3 'Last State'` | 依据实测峰值调 limit；修内存泄漏；JVM 用 `MaxRAMPercentage`（见 CI/CD 域 JVM 题） |
| `CreateContainerConfigError` | 引用的 ConfigMap / Secret 或其中某个 key 不存在 | `kubectl describe pod <p>` | 创建缺失对象或修正 `configMapKeyRef/secretKeyRef`；可选引用设 `optional: true` |
| `CreateContainerError` / `RunContainerError` | 启动命令不存在（`executable file not found in $PATH`）、挂载冲突、只读卷被以读写方式挂 | `kubectl describe pod <p>` | 修 `command/args`；检查 `volumeMounts` 的 `readOnly` 与 subPath |
| `Init:CrashLoopBackOff` / `Init:0/1` 不动 | init 容器脚本失败；等待的依赖（DB、其它 Service）不可达 | `kubectl logs <p> -c <init-container>` | 修脚本 / 依赖；给等待逻辑加超时；sidecar 类需求改用原生 sidecar（`restartPolicy: Always` 的 init 容器，1.33 GA） |
| Running 但 `READY 0/1` | readiness 探针失败，Pod 不进 Service endpoints | `kubectl describe pod <p>`（`Readiness probe failed`） | 修探针路径/端口/超时；区分「依赖不可用」与「自身不可用」 |
| `RESTARTS` 持续增长、Events 有 `Liveness probe failed` / `Killing` | liveness 超时过短、GC 停顿、启动慢被误杀 | `kubectl describe pod <p>` | 加 startupProbe；liveness 只检查进程自身，不检查下游依赖 |
| `Evicted`（Failed 状态） | 节点内存 / 磁盘 / PID 压力触发 kubelet 驱逐；超出 `ephemeral-storage` 限制 | `kubectl get pods -A --field-selector=status.phase=Failed` | 设 requests/limits 与 `ephemeral-storage`；清理日志 / 镜像；清理残留：`kubectl delete pods --field-selector=status.phase=Failed -A` |
| **— 调度 —** | | | |
| `Pending`：`0/N nodes are available: Insufficient cpu/memory` | requests 总和超过节点可分配量（看 requests，不看实际使用率） | `kubectl describe pod <p>` → `kubectl describe nodes \| grep -A8 'Allocated resources'` | 下调过大的 requests；扩节点 / Cluster Autoscaler；检查 LimitRange 注入的默认值 |
| `Pending`：`untolerated taint` / `didn't match Pod's node affinity/selector` | 节点有污点未容忍；nodeSelector 标签不存在 | `kubectl get nodes --show-labels`；`kubectl get nodes -o custom-columns=N:.metadata.name,T:.spec.taints` | 补 toleration 或修正标签；注意控制面节点默认 `NoSchedule` |
| `Pending`：`pod has unbound immediate PersistentVolumeClaims` / `volume node affinity conflict` | PVC 未绑定；PV 所在可用区与可调度节点不在同一区 | `kubectl describe pvc <c>` | 修 StorageClass；使用 `volumeBindingMode: WaitForFirstConsumer`；拓扑约束对齐 |
| `Pending`：`Too many pods` / 节点分不到 Pod IP | 达到 kubelet `maxPods`（默认 110）；云 CNI 的子网 / ENI IP 耗尽 | `kubectl describe node <n>`（`Capacity.pods`）；CNI 日志 | 调 maxPods 或前缀委派；扩子网；Pod 密度规划 |
| Pod 根本没有创建，Deployment `READY 0/3` | ResourceQuota 超限、准入 webhook / PSA 拒绝——错误在 ReplicaSet 上 | `kubectl describe rs <新 rs>`（`FailedCreate`）；`kubectl describe quota` | 调配额或 requests；按拒绝信息修 securityContext |
| 发布卡住：`ProgressDeadlineExceeded` | 新 Pod 起不来或不 Ready，超过 `progressDeadlineSeconds`（默认 600s） | `kubectl rollout status deploy/<d>`；`kubectl get rs -l app=<a>` | 修新版本问题后再推进；止血 `kubectl rollout undo deploy/<d>` |
| **— 网络 / DNS —** | | | |
| Service `ENDPOINTS <none>` | selector 与 Pod 标签不匹配；Pod 未 Ready；看错命名空间 | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | 对齐 `spec.selector` 与 Pod 模板标签；先修 readiness |
| 有 endpoints 但 `connection refused` / 502 | `targetPort` 与容器监听端口不符；应用只监听 `127.0.0.1` | `kubectl get svc <svc> -o jsonpath='{.spec.ports}'` 对比 containerPort | 修 targetPort（可用命名端口）；应用监听 `0.0.0.0` |
| `dial udp <dns-ip>:53: i/o timeout` / `SERVFAIL` | CoreDNS 异常；NetworkPolicy 默认拒绝了到 kube-system 的 53 端口 | `kubectl -n kube-system get pods -l k8s-app=kube-dns`；Pod 内 `cat /etc/resolv.conf` | 修 CoreDNS；egress 放行 UDP/TCP 53 |
| CoreDNS `CrashLoopBackOff`，日志 `Loop ... detected` | 节点 resolv.conf 指向本地回环（systemd-resolved 的 127.0.0.53），CoreDNS 转发给了自己 | `kubectl -n kube-system logs -l k8s-app=kube-dns` | kubelet `resolvConf: /run/systemd/resolve/resolv.conf` 或改 CoreDNS `forward` 上游 |
| 偶发 5 秒 DNS 延迟 | conntrack 对 UDP 并发 A/AAAA 查询的插入竞争；`ndots:5` 放大查询数 | Pod 内 `time getent hosts <name>` 多次采样；节点 `conntrack -S`（`insert_failed`） | NodeLocal DNSCache；外部域名用 FQDN 加尾点或调低 ndots |
| Ingress 404 / 默认后端 | 未设置 `ingressClassName`（或仍用旧注解 `kubernetes.io/ingress.class`）、Host/Path 不匹配、`pathType` 理解错 | `kubectl describe ingress <i>` | 设 `spec.ingressClassName`；对齐 Host 头与 path |
| Ingress 502 / 503 | 后端 Service 无 endpoints、targetPort 错、上游超时 | `kubectl describe ingress <i>`（Backends 列）；控制器日志 | 先修 Service/Pod，再看控制器超时配置 |
| `EXTERNAL-IP <pending>`（LoadBalancer） | 无 cloud-controller-manager（裸金属 / 本地集群）、云配额或子网标签缺失 | `kubectl describe svc <svc>` | 裸金属用 MetalLB 等实现；修云侧权限与配额 |
| NetworkPolicy 写了不生效 | CNI 不实现 NetworkPolicy（如纯 Flannel）；selector / `policyTypes` 写错 | `kubectl describe netpol <np>` | 换支持策略的 CNI（Calico / Cilium）；默认拒绝 + 白名单 |
| `ContainerCreating` + `FailedCreatePodSandBox` | CNI 插件未就绪 / 配置缺失（`/etc/cni/net.d` 为空）、IP 地址池耗尽 | `kubectl describe pod <p>`；`kubectl -n kube-system get pods -o wide \| grep <cni>` | 修 CNI DaemonSet；扩 IP 池；节点上看 CNI 日志 |
| **— 存储 —** | | | |
| PVC `Pending` | 无默认 StorageClass；CSI provisioner 未安装；容量 / accessMode 无法满足 | `kubectl describe pvc <c>`；`kubectl get sc` | 设默认 SC 或显式 `storageClassName`；部署 CSI 驱动。`WaitForFirstConsumer` 下 Pod 调度前 Pending 是**正常的** |
| `Multi-Attach error for volume` | RWO 卷仍挂在旧节点（节点宕机 / 旧 Pod 未卸载）而新 Pod 已调度到别处 | `kubectl describe pod <p>`；`kubectl get volumeattachments` | 确认旧节点已关机后打 `node.kubernetes.io/out-of-service` 污点；不要直接删 VolumeAttachment |
| `FailedMount` / `MountVolume.SetUp failed ... timed out` | 节点到存储网络不通；NFS 服务端问题；CSI node 插件异常 | `kubectl describe pod <p>`；`kubectl -n kube-system logs <csi-node-pod> -c <driver>` | 修网络 / 存储后端；检查 CSI node DaemonSet |
| 挂载后 `permission denied` | 卷属主与容器 UID 不符；SELinux 标签 | `kubectl exec <p> -- ls -ln <mountPath>` | 设 `securityContext.fsGroup`（大卷配 `fsGroupChangePolicy: OnRootMismatch`）；SELinux 上下文 |
| **— 节点 —** | | | |
| 节点 `NotReady` | kubelet 停止 / 证书过期；运行时崩溃；CNI 未就绪；DiskPressure | `kubectl describe node <n>`（Conditions） | 见排障方法论域「节点 NotReady」题 |
| `DiskPressure` / 频繁镜像 GC | `/var/lib/containerd`、容器日志、emptyDir 写满 | 节点 `df -h /var/lib/kubelet /var/lib/containerd`；`crictl rmi --prune` | 日志轮转、镜像清理阈值、`ephemeral-storage` 限制 |
| kubelet 日志 `PLEG is not healthy` | 运行时响应过慢（容器过多、运行时卡死、IO 饱和） | 节点 `journalctl -u kubelet \| grep PLEG`；`crictl ps` 是否卡住 | 减少节点 Pod 密度、排查运行时 / 磁盘；重启运行时前先 drain |
| `kubectl drain` 卡住 `Cannot evict pod as it would violate the pod's disruption budget` | PDB 的 `minAvailable` 已无余量（副本数 = minAvailable） | `kubectl get pdb -A` | 先扩副本再 drain；修正不合理 PDB；`--disable-eviction` 会绕过 PDB，慎用 |
| **— 控制面 —** | | | |
| `The connection to the server <host>:6443 was refused` / `Unable to connect to the server` | apiserver 未运行；kubeconfig 上下文/地址错；LB 不通 | `kubectl config view --minify`；控制面节点 `crictl ps \| grep kube-apiserver` | 修 kubeconfig；看 apiserver 静态 Pod 日志（常见：证书过期、etcd 不可达） |
| `x509: certificate has expired or is not yet valid` | kubeadm 证书默认一年过期；节点时钟漂移 | `kubeadm certs check-expiration` | `kubeadm certs renew all` 后重启控制面静态 Pod；更新 admin.conf；NTP |
| `etcdserver: request timed out` / `mvcc: database space exceeded` | etcd 磁盘慢；DB 超配额进入只读告警 | `etcdctl endpoint status --write-out=table`；`etcdctl alarm list` | 见排障方法论域 API server / etcd 题（compact → defrag → alarm disarm） |
| `failed calling webhook ...: context deadline exceeded` | 准入 webhook 服务不可用且 `failurePolicy: Fail`，阻塞所有匹配对象的创建 | `kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations` | 恢复 webhook 后端；用 `namespaceSelector` 排除 kube-system；设短 `timeoutSeconds` |
| Namespace 卡 `Terminating` | 带 finalizer 的 CR 无人清理；聚合 APIService 不可用 | `kubectl get ns <ns> -o jsonpath='{.status.conditions}'` | 见排障方法论域 Terminating 题 |
| `no matches for kind "Deployment" in version "extensions/v1beta1"` | 清单使用已移除的 API 版本（1.16 / 1.22 / 1.25 等版本移除） | `kubectl api-resources \| grep -i deploy` | 改为 `apps/v1` 等当前版本；升级前用 pluto / kubent 扫描；`kubectl convert` 插件辅助转换 |
| **— 权限 —** | | | |
| `Forbidden: User "system:serviceaccount:<ns>:<sa>" cannot list resource "pods"` | RBAC 未授权该 SA；Role 绑定在错误命名空间 | `kubectl auth can-i list pods -n <ns> --as=system:serviceaccount:<ns>:<sa>` | 最小权限 Role + RoleBinding；`kubectl auth can-i --list` 核对 |
| `error: You must be logged in to the server (Unauthorized)` | kubeconfig 凭据过期（OIDC token、云厂商 exec 插件）；客户端证书过期 | `kubectl auth whoami`（1.28+）；`kubectl config view --minify` | 重新获取凭据；检查 exec 认证插件版本 |
| `violates PodSecurity "restricted:latest"` | 命名空间启用了 Pod Security Admission，Pod 不满足标准 | `kubectl get ns <ns> --show-labels`（`pod-security.kubernetes.io/*`） | 补 `runAsNonRoot`、`allowPrivilegeEscalation: false`、`capabilities.drop: [ALL]`、`seccompProfile: RuntimeDefault` |

**过时建议更正**（来源资料成文较早，以下说法今天不再适用）：
- 「检查 PodSecurityPolicy (PSP)」「`kubectl get psp`」：PSP 已在 **1.25 移除**，现用 Pod Security Admission（命名空间标签）或 Kyverno / Gatekeeper。
- `etcdctl cluster-health`、`curl 127.0.0.1:2379/v2/keys/...`：etcd **v2 API**，K8s 只使用 v3；用 `etcdctl endpoint health/status`、`etcdctl get /registry --prefix --keys-only`。
- `kubectl get pods --field-selector=status.phase=Terminating`：Terminating 不是 phase，此命令永远为空。
- `kubectl run nginx --image nginx --replicas 4`、`--generator=run-pod/v1`：`kubectl run` 只创建单个 Pod，`--replicas` / `--generator` 已删除；建 Deployment 用 `kubectl create deployment nginx --image=nginx --replicas=4`。
- `kubectl get ... --export`：已删除；`--dry-run` 无值形式已弃用，用 `--dry-run=client|server`。
- `apiVersion: extensions/v1beta1`（Deployment / Ingress）：已移除，分别用 `apps/v1`、`networking.k8s.io/v1`。
- `kubectl proxy` 后访问 `/api/v1/proxy/namespaces/<ns>/services/<svc>/`：旧路径，现为 `/api/v1/namespaces/<ns>/services/<svc>/proxy/`。
- `kubectl get componentstatuses`：1.19 起弃用，用 `kubectl get --raw='/readyz?verbose'`。
- 「检查 kube-dns 的 kubedns 容器日志」：kube-dns 已被 CoreDNS 取代（Service 名仍叫 `kube-dns`，标签 `k8s-app=kube-dns`）。
- `kubectl get endpoints`：Endpoints API 自 1.33 起弃用，优先看 EndpointSlice。
- 注解 `kubernetes.io/ingress.class`：已弃用，用 `spec.ingressClassName`。ingress-nginx 项目已于 **2026 年 3 月退役**（不再发布修复），文中 `kubectl ingress-nginx` 插件类排障只适用于存量集群；新建入口优先 Gateway API 实现。
- 「Heapster 查看资源」：已废弃，用 metrics-server（`kubectl top`）。
- `kubectl drain --delete-local-data`：已更名为 `--delete-emptydir-data`。
- 某些速查表中的写法有误：`kubectl drain node <name>`、`kubectl logs pod <name>`（多出的 `node` / `pod` 会被当作资源名）、`kubectl exec -it <pod> /bin/bash`（缺少 `--`）、`--from-literal=key:value`（应为 `key=value`）。

### Q93. 线上服务偶发 5 秒左右的延迟，抓下来全耗在 DNS 解析上。根因可能是什么？怎么证明和修复？
- **难度**：🔴 高级
- **关键词**：conntrack race, ndots, NodeLocal DNSCache, A/AAAA 并发, search 域
- **概念速记**：
  - **5 秒 = glibc resolver 默认超时**：第一次查询包丢了，客户端等满 `timeout:5` 才重试，所以延迟呈现「几乎正好 5 秒」的尖峰。
  - **conntrack 插入竞争**：glibc 用**同一个 socket 并发**发 A 和 AAAA 两个 UDP 查询；两个包几乎同时经过 DNAT（ClusterIP → CoreDNS Pod IP）时，内核 conntrack 表插入冲突，其中一个包被丢弃（计数在 `insert_failed`）。
  - **ndots:5**：名字中点少于 5 个时先依次拼 search 后缀查询；`api.example.com` 会先查 `api.example.com.<ns>.svc.cluster.local` 等 3–4 个必然 NXDOMAIN 的名字，查询量 ×4~×5，放大竞争概率。
- **问题**：P99 延迟有规律的 5s 尖峰，应用日志显示卡在连接下游域名。请说明你怎么证明是 DNS、具体是哪种 DNS 问题，以及从应用、Pod 配置、集群三个层面的修复手段。
- **参考答案**：
  1. **证明是 DNS**：应用侧打点「解析耗时」与「连接耗时」分开统计；在同节点的一次性 Pod 里循环 `time getent hosts api.example.com`，观察是否偶发 5.0x 秒；CoreDNS 指标 `coredns_dns_request_duration_seconds` 正常而客户端慢 → 包在去 CoreDNS 的路上丢了，而不是 CoreDNS 慢。
  2. **证明是 conntrack 竞争**：节点上 `conntrack -S` 观察 `insert_failed` 随尖峰增长；抓包（`kubectl debug node/<n>` + `tcpdump -i any port 53`）可见 A/AAAA 两个查询只有一个收到回复。
  3. **应用层**：外部域名写成 FQDN 带尾点（`api.example.com.`）跳过 search 列表；连接池 / 长连接减少解析次数；必要时应用内 DNS 缓存（注意 TTL）。
  4. **Pod 配置层**：`dnsConfig.options` 设 `ndots: "2"` 之类降低 search 放大；`single-request-reopen`（A/AAAA 用不同 socket，规避同五元组竞争；仅对 glibc 有效，musl/Alpine 不认此选项）。
  5. **集群层（根治）**：部署 **NodeLocal DNSCache**——每节点一个缓存代理监听链路本地地址，Pod 到它的查询不经过 DNAT/conntrack，且到上游走 TCP；同时 CoreDNS 开 `autopath` / 合理副本数与反亲和。内核较新的版本已修复部分竞争，但不要依赖内核版本作为唯一手段。
  6. **验证**：修复后对比 5s 尖峰次数、CoreDNS QPS（应因 ndots 降低而下降）与 `insert_failed` 增长率。
- **易错点 / 面试官关注**：
  - 直接扩 CoreDNS 副本——CoreDNS 不慢，扩容无效。
  - 不知道 Alpine（musl）与 glibc 的 resolver 行为不同：musl 并行查询所有 nameserver 且不支持部分 options，问题表现和修法不一样。
  - 面试官关注：能否把「5 秒」这个数字和 resolver 超时联系起来，并给出可测量的证据链。
- **延伸**：本指南网络域 Q（Service 生效原理）；排障方法论域「Service 不通 / DNS 失败」题；network 模块 DNS 题；linux 模块（conntrack）

### Q94. 每次滚动发布都有一小波 502/连接重置，Pod 都是 Ready 的。为什么？怎么做到真正的零中断发布？
- **难度**：🔴 高级
- **关键词**：graceful shutdown, preStop, endpoints 摘除延迟, SIGTERM, terminationGracePeriodSeconds, readiness
- **概念速记**：
  - **删除 Pod 时有两条并行链路**：① kubelet 执行 preStop → 发 SIGTERM → 等待 → SIGKILL；② EndpointSlice 控制器把 Pod 从 endpoints 移除 → 各节点 kube-proxy / Ingress 控制器 / 网格 sidecar **异步**更新转发规则。两者**没有先后保证**。
  - **竞态**：进程收到 SIGTERM 立刻退出，但某些节点的转发规则还没更新，新请求仍被转发到已关闭的端口 → 502 / connection refused。
  - **启动侧**：没有 readiness 或 readiness 过于宽松，新 Pod 尚未预热就接流量。
- **问题**：Deployment 已设 `maxUnavailable: 0`、有 readiness 探针，但每次发布网关都会报几十个 502。请解释原因并给出完整的修复清单。
- **参考答案**：
  1. **停止侧——给摘流量留时间**：容器加 `lifecycle.preStop`（如 `sleep 10`，或 1.30 起默认启用的原生 `sleep` 动作：`preStop: {sleep: {seconds: 10}}`，无需镜像里有 shell 与 sleep 二进制），让转发规则先收敛，再进入 SIGTERM。
  2. **应用正确处理 SIGTERM**：停止接收新连接、处理完在途请求再退出；确保应用是 PID 1 或由能转发信号的 init（tini / dumb-init）启动——`sh -c "java ..."` 形式常导致信号到不了 JVM，最后被 SIGKILL（退出码 137）。
  3. **时间预算**：`terminationGracePeriodSeconds` ≥ preStop 时长 + 应用最长请求排空时间，否则 SIGKILL 提前到来；preStop 时间计入宽限期。
  4. **启动侧**：readiness 要反映「真的能处理请求」（预热完成、连接池建立）；慢启动用 startupProbe；设 `minReadySeconds` 防止刚 Ready 就被当作可用继续滚动。
  5. **入口与长连接**：Ingress / 网关需要感知后端变更（基于 EndpointSlice 的直连 Pod 模式）；HTTP keep-alive / gRPC 长连接要在服务端优雅关闭时发送 `Connection: close` / GOAWAY，客户端才会重连到新 Pod。
  6. **保护**：PDB 防止节点维护时同时驱逐过多副本；发布节奏 `maxSurge` > 0、`maxUnavailable: 0`。
  7. **验证**：发布期间压测（持续请求）统计非 2xx；观察退出码分布（大量 137 说明 SIGTERM 处理有问题）。
- **易错点 / 面试官关注**：
  - 以为 `maxUnavailable: 0` 就等于零中断——它只保证容量，不解决摘流量时序。
  - preStop sleep 的镜像里没有 `sleep` 二进制（distroless），钩子失败；新版本可用原生 sleep action。
  - 面试官关注：能否说清「两条并行链路」这一根因，而不是只背 preStop 配置。
- **延伸**：[kubernetes-questions.md](kubernetes-questions.md) Q4（探针）、Q30（发布策略）；本指南工作负载域 Q（滚动更新参数）；service-mesh 模块（sidecar 启停顺序）

### Q95. 节点突然宕机后，StatefulSet 的 Pod 卡在 Terminating，新 Pod 报 `Multi-Attach error`。你怎么恢复？为什么 K8s 不自动处理？
- **难度**：🔴 高级
- **关键词**：Multi-Attach, RWO, VolumeAttachment, non-graceful node shutdown, out-of-service taint, at-most-one
- **概念速记**：
  - **RWO（ReadWriteOnce）**：块存储卷同一时刻只能挂到一个节点；新节点挂载前必须先从旧节点 detach。
  - **attach/detach controller**：只有确认旧 Pod 已终止（或节点已确认关机）才会发起 detach；节点失联时无法确认，默认会一直等待人工介入。
  - **非优雅节点关机（non-graceful node shutdown）**：管理员确认节点已关机后打 `node.kubernetes.io/out-of-service` 污点，K8s 随即强删该节点上的 Pod 并强制 detach 卷（1.28 GA）。
- **问题**：一台物理机掉电，其上 MySQL StatefulSet 的 `mysql-0` 卡 Terminating，替代 Pod 调度到新节点后报 `Multi-Attach error for volume ... Volume is already exclusively attached to one node`。请给出恢复步骤，并解释直接 `--force` 删除的风险。
- **参考答案**：
  1. **为什么不自动处理**：控制面无法区分「节点掉电」与「节点网络分区但仍在运行并写盘」。若自动强删并在新节点挂卷，分区节点上的旧 MySQL 可能仍在写同一块盘 → 数据损坏；StatefulSet 的「同名 Pod 至多一个」保证也会被破坏。所以默认选择**安全优先、可用性让步**。
  2. **恢复步骤**：
     1. 确认节点**确实已关机或已被隔离**（带外管理 / 云控制台 / 关掉其网络与存储路径）。
     2. `kubectl taint node <n> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`。
     3. 观察旧 Pod 被删除、`kubectl get volumeattachments | grep <pv>` 中旧挂载消失、新 Pod 挂载成功启动。
     4. 节点修复回归后先 `kubectl taint node <n> node.kubernetes.io/out-of-service-` 移除污点，再 uncordon。
  3. **`kubectl delete pod --force --grace-period=0` 的风险**：只删除 API 对象，卷是否及时 detach 取决于控制器与 CSI 驱动的行为，并不可靠；更重要的是绕过了「确认旧实例已停止」这一步——若节点其实活着，就出现双实例。
  4. **长期设计**：数据库类有状态服务用应用层复制（主从 / Raft）+ 每副本独立卷，而不是依赖「单卷漂移」实现高可用；配合 PDB、反亲和、跨可用区拓扑；存储层面了解 CSI 驱动是否支持更快的 fencing。
- **易错点 / 面试官关注**：
  - 手动删 VolumeAttachment 对象或清 PV finalizer 来「强行解锁」——可能让云盘在两个节点上状态不一致。
  - 节点回归后忘记移除 out-of-service 污点，导致该节点再也不能运行 Pod。
  - 面试官关注：能否说出「安全 vs 可用」的设计取舍，以及「先 fencing 再恢复」的顺序。
- **延伸**：排障方法论域 Terminating 题；本指南存储域 Q（PV/PVC/StorageClass）；[kubernetes-questions.md](kubernetes-questions.md) Q52（云原生块存储）、Q29

### Q96. 退出码 137 一定是 OOM 吗？如何从退出码和 Events 快速判断容器是怎么死的？
- **难度**：🟡 中级
- **关键词**：exit code, 137, 143, OOMKilled, SIGKILL, cgroup v2 memory.events
- **概念速记**：
  - **128 + N 规则**：进程被信号 N 杀死时 shell / 运行时报告退出码 128+N。137 = SIGKILL(9)，143 = SIGTERM(15)，139 = SIGSEGV(11)。
  - **reason 字段比退出码更可信**：`lastState.terminated.reason` 为 `OOMKilled` 才是 cgroup OOM；同为 137，reason 为 `Error` 时多半是被 kubelet 主动 SIGKILL（liveness 失败或宽限期耗尽）。
  - **节点级 OOM vs cgroup OOM**：前者是节点内存耗尽时内核挑进程杀（或 kubelet 驱逐 Pod，状态为 Evicted），后者是容器超出自身 limit。
- **问题**：一个 Pod 不断重启，`RESTARTS` 每小时加几次，`lastState` 显示 `exitCode: 137`。开发说「肯定是内存不够」，你怎么验证或推翻？
- **参考答案**：
  1. **读 reason**：`kubectl get pod <p> -o jsonpath='{range .status.containerStatuses[*]}{.name}{" "}{.lastState.terminated.reason}{" "}{.lastState.terminated.exitCode}{"\n"}{end}'`。
     - `OOMKilled` → cgroup OOM，确是内存。
     - `Error` + 137 → 看 Events：有 `Liveness probe failed` + `Killing` → 是探针杀的；有 `Stopping container` 且发生在发布/驱逐期间 → 宽限期内未退出被 SIGKILL。
  2. **其它常见码**：`143`（收到 SIGTERM 正常退出，通常发生在删除 / 发布时）、`1`/`2`（应用自身错误，看日志）、`126`（命令无执行权限）、`127`（命令不存在）、`139`（段错误，常见于原生库 / 架构不匹配）、`0` + 重启（主进程正常结束，但工作负载期望常驻）。
  3. **确认内存问题的证据**：`kubectl top pod <p> --containers` 观察是否贴近 limit；节点上该容器 cgroup 的 `memory.events`（cgroup v2，`oom_kill` 计数）；`kubectl describe node` 中是否有 `SystemOOM` 事件（节点级 OOM 杀进程时 kubelet 会记录）。
  4. **区分泄漏与配额不当**：内存随时间单调上涨 → 泄漏；启动或某类请求后瞬间冲高 → limit 过小或批处理峰值。运行时不感知 cgroup（老版本 JVM、未设 `GOMEMLIMIT` 的 Go）会把 limit 当成「可以用满主机内存」。
  5. **修复**：按 P99 峰值 + 余量设 limit（requests = limits 的内存配置可获得 Guaranteed QoS，减少被节点压力驱逐的概率）；运行时设置容器感知参数；探针误杀则修探针。
- **易错点 / 面试官关注**：
  - 看到 137 就加内存——可能掩盖了 liveness 设计或优雅退出问题。
  - 不区分 OOMKilled（容器重启，Pod 留在原节点）与 Evicted（Pod 被驱逐，控制器在别处重建）。
  - 面试官关注：能否熟练使用 `lastState` 而不是只看当前状态。
- **延伸**：排障方法论域 Q（Pending/CrashLoop/OOMKilled）；[kubernetes-questions.md](kubernetes-questions.md) Q18（QoS）、Q20（驱逐）；CI/CD 域 JVM 内存题；linux 模块（信号、OOM killer）

**排障套路**（拿到一个陌生报错时）：
1. 定位报错落在哪个对象上：`kubectl get pod <p>` 的 STATUS → 若 Pod 不存在，`kubectl describe rs <rs>` / `kubectl describe job <j>` 看 `FailedCreate`。
2. 取原文：`kubectl describe <kind> <name>` 的 Events；`kubectl events --for pod/<p> -n <ns>`（按对象过滤事件）。
3. 取退出信息：`kubectl get pod <p> -o jsonpath='{.status.containerStatuses[*].lastState}'`；`kubectl logs <p> -c <c> --previous`。
4. 在上表中按「层 + 报错关键字」查原因，执行「第一条命令」确认。
5. 跨层验证：网络问题用一次性 Pod（`kubectl run tmp --rm -it --restart=Never --image=nicolaka/netshoot -- bash`）；节点问题用 `kubectl debug node/<n>`。
6. 修复后验证：`kubectl rollout status`、`kubectl get endpointslices`、业务探活；把报错原文、根因和命令记进 runbook。

---

---

## 17. AI 原生 / 大模型推理上 K8s

**概念地图**：K8s 正从「云原生」走向「AI 原生」——把训练/推理当一等公民。关注点：GPU 利用率（共享/MIG/HAMi）、拓扑感知调度、推理服务弹性（KEDA 按队列/QPS 扩缩）、模型分发与冷启动、Gateway API 的推理扩展（inference routing）。

- **推理服务栈（自下而上）**：GPU 与设备层（见 GPU 域）→ 推理引擎（vLLM、SGLang、TensorRT-LLM）→ 编排形态（Deployment / KServe `InferenceService` / 多机 `LeaderWorkerSet`）→ 流量层（Gateway API Inference Extension 的 `InferencePool` + Endpoint Picker，按 KV cache 与队列选后端）→ 弹性（KEDA / HPA 按队列与延迟）→ 观测（TTFT、ITL、tokens/s、KV cache 使用率）。
- **训练 vs 推理**：训练是长时间批作业，要 gang 调度与队列（Kueue、Volcano）；推理是长期在线服务，要低延迟、弹性与灰度。
- **社区方向**：WG AI Conformance（AI 工作负载一致性认证）、WG AI Gateway（推理流量治理）、WG AI Integration（ModelPack 等基于 OCI 的模型打包规范与集成模式）。

### Q97. 在 K8s 上跑大模型推理服务，和普通无状态 Web 服务相比要额外考虑什么？
- **难度**：🔴 高级
- **关键词**：GPU 利用率, 冷启动, KEDA, 拓扑感知, 模型分发
- **概念速记**：推理 Pod 又「重」（大镜像 + 大模型权重）又「贵」（GPU），弹性与放置策略比普通 Web 复杂得多。
- **问题**：一个 LLM 推理服务白天高峰、夜间低谷，如何在保证 GPU 利用率的同时控制成本与延迟？
- **参考答案**：
  1. **弹性**：普通 HPA 基于 CPU 不适用，改用 **KEDA** 按队列长度/QPS/GPU 利用率扩缩，甚至可缩到 0（配合冷启动策略）。
  2. **冷启动**：大镜像 + 数十 GB 权重导致启动慢——用镜像预热/懒加载（如 vLLM 的权重加载优化）、模型缓存卷（PVC/本地 NVMe）、预留最小副本避免冷启。
  3. **放置**：拓扑感知（Topology Manager + NUMA 对齐）避免 GPU-CPU-网卡跨 NUMA 掉带宽；多机推理还需高速网络（RDMA/NCCL）亲和。
  4. **共享与隔离**：低 QPS 服务用 MIG/HAMi 切卡提利用率；高 QPS 独占整卡。
  5. **路由**：Gateway API 的推理扩展可按模型/优先级路由请求到不同后端池。
- **易错点 / 面试官关注**：
  - 用 CPU HPA 扩 GPU 服务（指标不相关）。
  - 忽视冷启动，缩到 0 后首个请求超时。
  - 只看「分到 GPU」不看拓扑，训练/推理性能不达标。
- **延伸**：第 5、9 章；[ai-native / KEDA / topology-aware scheduling 文档](#附录-a资料来源)
### Q98. 模型怎么上 K8s？单 Deployment、KServe、LeaderWorkerSet、P/D 分离各适合什么？权重怎么分发？
- **难度**：🔴 高级
- **关键词**：KServe InferenceService, LeaderWorkerSet, tensor parallel, pipeline parallel, prefill/decode 分离, llm-d, 模型缓存, ImageVolume, ModelPack
- **概念速记**：
  - **单 Deployment + 推理引擎**：一个 Pod 一个模型副本，模型能放进一台机器的 GPU 时最简单。
  - **KServe**：`InferenceService` CRD 封装推理服务（预测器、版本、灰度、可选 Knative 的缩到零），模型存储由 storage initializer 拉取。
  - **LeaderWorkerSet（LWS）**：kubernetes-sigs 项目，把「1 个 leader + N 个 worker」作为一个可复制的单元，整组创建、整组重启，用于单个模型副本需要跨多台机器（多机张量/流水线并行）的情况。
  - **P/D 分离（prefill/decode disaggregation）**：prefill 计算密集、decode 访存密集，拆成两组 Pod 分别扩缩，KV cache 在两组之间传输（llm-d 等项目）。
- **问题**：要上线三个模型：8B（单卡够）、70B（单机 8 卡）、400B 级（需两台 8 卡机）。分别怎么部署？权重从哪里来？怎么灰度换模型版本？
- **参考答案**：
  1. **8B**：Deployment + vLLM，`nvidia.com/gpu: 1`，多副本水平扩展；或交给 KServe 获得统一的版本与灰度管理。
  2. **70B**：单 Pod 8 卡，`--tensor-parallel-size 8`；张量并行通信量大，**必须在一台机器内**（NVLink）。Pod 需要较大的 `/dev/shm`（`emptyDir: {medium: Memory}` 挂到 `/dev/shm`），否则 NCCL 报错。
  3. **400B 级**：LWS，每组 2 个 Pod（leader + 1 worker），机内张量并行、机间流水线并行（vLLM 多机通常经 Ray 组网）；组内 Pod 用拓扑约束放在同一机架 / 同一 IB 交换机下；任一 Pod 失败整组重启（LWS 的 `RecreateGroupOnPodRestart`）。
  4. **权重分发**（启动时间的大头）：
     | 方式 | 优点 | 缺点 |
     |---|---|---|
     | 打进镜像 | 简单、版本天然绑定 | 镜像几十上百 GB，拉取慢、仓库压力大 |
     | 启动时从对象存储 / Hugging Face 下载 | 镜像小 | 每次冷启动都下载；依赖外网与 token |
     | 共享 PVC（RWX，NFS/CephFS/Lustre）预先放好 | 多副本共享 | 读带宽成为瓶颈，存储单点 |
     | 节点本地 NVMe 缓存 + 预热 DaemonSet | 最快 | 要管理缓存一致性与磁盘空间 |
     | OCI 制品（ModelPack）+ `image` 卷（ImageVolume，1.33 起 beta） | 复用镜像仓库的分发、签名、缓存体系 | 依赖运行时支持与较新版本 |
  5. **灰度换模型**：新旧模型是不同的后端池；用 Gateway API `HTTPRoute` 的 `backendRefs[].weight` 按比例切流，或 KServe 的 `canaryTrafficPercent`；用 Gateway API Inference Extension 时把请求的模型名映射到不同 `InferencePool`。按 TTFT/ITL、错误率和**输出质量评测**决定是否推进，而不是只看 5xx。
- **易错点 / 面试官关注**：
  - 以为一个 vLLM 进程可以写多个 `--model` 同时服务多个基础模型。一个 vLLM server 服务一个基础模型；多模型要么多部署，要么同一基础模型挂多个 LoRA 适配器（`--enable-lora --lora-modules ...`）。
  - 用普通 Deployment 做多机推理：Pod 各自重启，组内状态不一致导致整组不可用。
  - 用 `RollingUpdate` 的 `maxSurge` 换大模型，却没算新旧版本同时在线需要的额外 GPU。
  - 镜像用 `:latest` 标签，模型和引擎版本不可追溯。
- **延伸**：Q?（vLLM 落地细节）、GPU 域拓扑题、存储域（RWX / 本地盘）、kubernetes-questions.md Q30（灰度发布）

### Q99. vLLM 跑在 K8s 上，探针、共享内存、优雅停机、指标和扩缩容各有什么坑？
- **难度**：🟡 中级
- **关键词**：startupProbe, /health, /dev/shm, gpu-memory-utilization, max-model-len, num_requests_waiting, kv_cache_usage, terminationGracePeriodSeconds
- **概念速记**：
  - **vLLM**：开源推理引擎，核心是 PagedAttention（按块管理 KV cache）和连续批处理（continuous batching），提供 OpenAI 兼容 API（`/v1/chat/completions`、`/v1/models`），`/health` 做健康检查，`/metrics` 暴露 Prometheus 指标。
  - **`--gpu-memory-utilization`**（默认 0.9）：vLLM 预先占用的显存比例，扣掉权重后剩下的都给 KV cache。
- **问题**：一个 vLLM Deployment 上线后出现：Pod 反复被 liveness 杀掉、偶发 NCCL 报错、扩容时新 Pod 接流量后大量超时、缩容时请求被截断。逐一给出原因和修正后的配置要点。
- **参考答案**：
  1. **反复被杀**：加载几十 GB 权重要几分钟，`livenessProbe.initialDelaySeconds: 60` 太短。改用 `startupProbe`（`httpGet /health`，`failureThreshold × periodSeconds` 覆盖最坏加载时间，如 `60 × 10s`），liveness 只在启动后生效。
  2. **不要用 `postStart` 发预热请求**：postStart 与容器主进程同时启动，此时服务还没监听，钩子失败会导致容器被杀。预热放进启动脚本（服务起来后自发请求）或在 readiness 通过前由 sidecar 完成。
  3. **NCCL 报错**：容器默认 `/dev/shm` 只有 64MB，张量并行时不够。挂 `emptyDir: {medium: Memory, sizeLimit: 16Gi}` 到 `/dev/shm`（这部分内存计入容器内存 limit）。
  4. **新 Pod 接流量就超时**：readiness 只看 `/health` 通过，但 CUDA graph 捕获、首次编译还没完成；同时 Service 的轮询负载均衡不考虑每个副本的队列和 KV cache 状态。可在 readiness 中加入一次真实的小推理，并在流量层使用感知队列 / KV cache 的路由（Gateway API Inference Extension）。
  5. **缩容截断请求**：长生成请求可能持续几十秒到几分钟。设 `terminationGracePeriodSeconds`（如 300）+ `preStop` 先 sleep 几秒等 Endpoint 摘除，让进行中的请求跑完。
  6. **显存配置**：OOM 或启动报 KV cache 不足时，调小 `--max-model-len`、`--max-num-seqs`，或使用量化模型；不要把 `--gpu-memory-utilization` 设成 1.0，CUDA 运行时与通信库还需要余量。
  7. **指标与扩缩容**：用 PodMonitor 逐 Pod 抓 `/metrics`（不要只抓 Service，会随机落到某个 Pod）。关键指标：`vllm:num_requests_waiting`（排队）、`vllm:num_requests_running`、`vllm:kv_cache_usage_perc`（旧版本叫 `vllm:gpu_cache_usage_perc`）、`vllm:time_to_first_token_seconds`、`vllm:inter_token_latency_seconds`、`vllm:e2e_request_latency_seconds`、`vllm:generation_tokens_total`。扩缩容按 `num_requests_waiting` 或 TTFT P95 驱动（KEDA Prometheus scaler），而不是 CPU。
  8. **其他**：Hugging Face token 用 Secret 注入（`HF_TOKEN`）；模型缓存目录 `HF_HOME` 指向 PVC；vLLM 自带 `--api-key` 只有单一共享密钥，生产上的认证、按租户限流放在网关层。
- **易错点 / 面试官关注**：
  - 网上教程里的 `vllm:queue_size`、`vllm:gpu_utilization`、`--max-concurrent-requests`、`python -m vllm.profiler` 都不是 vLLM 实际提供的指标或参数；面试时报出不存在的指标名很减分，应以 `/metrics` 实际输出为准。
  - `--quantization awq` / `gptq` 是 4-bit 权重量化，不是 8-bit。
  - 新版 vLLM（V1 引擎）默认开启 chunked prefill 与 prefix caching，老教程里的开关写法（如 `--enable-chunked-prefill true`）已过时，布尔参数不需要跟 `true`。
- **延伸**：Q?（模型部署形态）、Q?（推理优化参数）、自动伸缩域 Q?（KEDA）、kubernetes-questions.md Q4（探针）

### Q100. 推理性能怎么调？显存怎么估算？量化、批处理、并行、KV cache 这些参数如何取舍？
- **难度**：🔴 高级
- **关键词**：TTFT, ITL, KV cache, PagedAttention, continuous batching, chunked prefill, prefix caching, 量化, speculative decoding, TP/PP
- **概念速记**：
  - **TTFT（time to first token）**：首 token 延迟，主要由排队 + prefill 决定；**ITL / TPOT**：后续每个 token 的间隔，主要由 decode 决定。
  - **KV cache 大小** ≈ `2 × 层数 × KV 头数 × 每头维度 × 每元素字节 × token 数`。例：Llama-3-8B（32 层、8 个 KV 头、头维度 128、FP16）每个 token 约 128KB，8K 上下文的一条请求约 1GB。
  - **权重显存** ≈ 参数量 × 每参数字节：8B 模型 FP16 约 16GB、FP8/INT8 约 8GB、4-bit 约 4–5GB。
- **问题**：一个 70B 模型服务 TTFT P95 超标、GPU 却没打满；另一个 8B 服务吞吐上不去。你会按什么顺序排查和调整？
- **参考答案**：
  1. **先算账**：70B FP16 权重约 140GB，2 张 80GB 卡放下权重后几乎没剩 KV cache，并发一高就排队 → TTFT 飙升而 GPU 利用率不高。解决：上到 4–8 卡张量并行，或用 FP8 / AWQ 量化腾出 KV cache。
  2. **区分瓶颈**：TTFT 高 + `num_requests_waiting` 高 → 容量不足（扩副本 / 加 KV cache）；TTFT 高但不排队 → 长 prompt 的 prefill 慢（chunked prefill 让长 prefill 不阻塞 decode；前缀缓存复用相同 system prompt）；ITL 高 → decode 受显存带宽限制或批太大。
  3. **批处理**：连续批处理已默认；`--max-num-seqs`、`--max-num-batched-tokens` 越大吞吐越高、单请求延迟越高。在线服务按 SLO 设上限，离线批处理尽量放大。
  4. **量化**：FP8（H100 等原生支持，精度损失小）> INT8 > 4-bit（AWQ/GPTQ，显存省得多但对部分任务精度有影响）。KV cache 也可单独量化（`--kv-cache-dtype fp8`）。量化后必须跑评测集，不能只看速度。
  5. **并行方式**：张量并行（TP）降低单请求延迟但通信重，限机内；流水线并行（PP）跨机、通信少但有气泡；有余量时**优先多副本数据并行**，扩展性最好。
  6. **进阶**：投机解码（speculative decoding，小模型起草、大模型验证）降低 ITL；P/D 分离把 prefill 和 decode 分开扩缩；KV cache 感知路由把同前缀请求送回同一副本提高命中率。
  7. **验证**：用固定的输入/输出长度分布压测（如 vLLM 自带的 benchmark 脚本），记录 TTFT/ITL P50/P95/P99 与 tokens/s，每次只改一个参数。
- **易错点 / 面试官关注**：
  - 只看平均延迟；共享 GPU 与批处理的干扰首先体现在 P99。
  - 用 GPU 利用率判断是否需要扩容（见 GPU 域 DCGM 题）。
  - 忽视输入长度分布：同样 QPS，长上下文请求对 KV cache 的占用可以差几十倍。
  - 把 CPU offload（`--cpu-offload-gb`）当成提速手段，它是用速度换「能放下」。
- **延伸**：Q?（vLLM 落地）、GPU 域（共享方式、DCGM）、自动伸缩域（按队列扩缩）

### Q101. AI 推理平台在 K8s 上的安全要额外防什么？给出一份落地清单。
- **难度**：🔴 高级
- **关键词**：模型供应链, safetensors, 签名, egress 控制, GPU 共享残留, prompt injection, token 限流, 审计日志与隐私
- **概念速记**：
  - **模型供应链**：模型权重就是代码。pickle 格式（`.bin`/`.pt`）反序列化时可执行任意代码；`safetensors` 只存张量，更安全。
  - **共享 GPU 的残留风险**：GPU 显存与上下文不受内核隔离，time-slicing / 软件切分场景下租户之间没有硬边界（见 GPU 域共享题）。
- **问题**：多个业务团队共享一个推理平台，部分模型来自 Hugging Face 社区。请从供应链、运行时、网络、数据与审计四个方面给出安全基线。
- **参考答案**：
  1. **供应链**：只允许 `safetensors` 格式或经过扫描的模型；模型入库前做来源审核和恶意代码扫描，存入内部模型仓库（OCI 制品 / ModelPack），用 cosign 签名，准入策略（Kyverno / ValidatingAdmissionPolicy）只放行签名通过的镜像和模型引用；禁止生产 Pod 运行时直连 Hugging Face 下载；推理引擎镜像固定版本并做漏洞扫描。
  2. **运行时**：推理 Pod 以非 root 运行、只读根文件系统、`allowPrivilegeEscalation: false`、`seccompProfile: RuntimeDefault`，满足 Pod Security `restricted`；GPU 驱动 / 工具链组件需要特权，限定在 `gpu-operator` 命名空间并单独审计；跨租户用独立节点池或 MIG，不用 time-slicing 混跑不同信任级别的租户；`trust_remote_code` 类选项默认关闭。
  3. **网络**：命名空间默认拒绝的 NetworkPolicy；推理服务只接受来自网关的流量；egress 只放行模型仓库与必要依赖；网关层做认证（OIDC / API key 按租户发放）、**按 token 计量的限流与配额**（按请求数限流挡不住超长输出）、请求大小与 `max_tokens` 上限。
  4. **应用层**：对外暴露的 LLM 应用要防 prompt injection（不信任检索内容与工具输出、工具调用最小权限）、做输出过滤；参考 OWASP Top 10 for LLM Applications。
  5. **数据与审计**：K8s 审计策略对推理相关 CRD 记录 `Metadata` 级别即可，**不要对含 prompt 的请求开 `RequestResponse`**，否则审计日志里堆满用户隐私；应用日志对 prompt/response 脱敏或采样；HF token、API key 放 Secret 并开启 etcd 静态加密或外部 KMS；对训练与评测数据集做访问控制和留存策略。
  6. **RBAC**：`InferenceService`、`InferencePool` 等 CRD 的创建权限按团队命名空间划分，平台组掌握 GPU 节点池与网关配置。
- **易错点 / 面试官关注**：
  - 只谈「零信任、加密、审计」口号，没有具体到模型格式、egress、token 限流这些 AI 特有点。
  - 以为放进容器就和其他租户隔离了——GPU 没有 cgroup 级隔离。
  - 审计日志记录完整请求体导致合规问题。
- **延伸**：GPU 域（共享方式与隔离强度）、kubernetes-questions.md Q25（RBAC）、Q27（securityContext）、Q35（多租户）、cloud-security 模块

**排障套路**（推理服务延迟突然升高）：
1. 先分层：`kubectl get pods -l app=<svc> -o wide`，看是否有 Pod 重启、Pending 或刚扩容（冷启动）。
2. 看引擎指标：`vllm:num_requests_waiting` 上升 → 容量不足；`vllm:kv_cache_usage_perc` 接近 1 → KV cache 不够、请求被抢占重算；TTFT 升但 ITL 不变 → prefill / 长 prompt 问题。
3. 看 GPU：DCGM 的 `DCGM_FI_DEV_FB_USED`、`DCGM_FI_PROF_SM_ACTIVE`、`DCGM_FI_DEV_XID_ERRORS`；`kubectl exec <pod> -- nvidia-smi`。
4. 看日志：`kubectl logs <pod> --since=15m | grep -i -E 'preempt|out of memory|nccl|timeout'`。
5. 看扩缩容：`kubectl get hpa,scaledobject -n <ns>`、`kubectl describe hpa keda-hpa-<name>`，确认指标是否取到、是否卡在 `maxReplicas` 或 GPU 节点不足（Pending）。
6. 看流量分布：各副本请求数是否失衡（普通 Service 轮询不感知队列），必要时启用推理感知路由。
7. 看最近变更：模型版本、引擎版本、参数（`--max-num-seqs`、`--max-model-len`）、输入长度分布是否变化。

---

---

## 18. 多集群：Karmada、k0rdent 与故障切换

**概念地图**：多集群要解决的问题按层拆开，每层有不同的工具，**不要指望一个项目全包**：

- **集群生命周期层**：创建、升级、销毁集群——Cluster API（CAPI）及其上层封装（k0rdent 的 KCM、各云的舰队管理）。
- **配置与插件层**：给每个集群装同一套基础组件和策略——Argo CD ApplicationSet、Sveltos、k0rdent 的服务模板。
- **工作负载分发与调度层**：一份模板按策略分到多个集群、按权重拆副本、故障时迁移——Karmada（以及 OCM 等）。
- **流量与服务发现层**：跨集群访问与入口切换——Multi-Cluster Services API（`ServiceExport` / `ServiceImport`，`clusterset.local` 域名）、Istio 多集群、Cilium ClusterMesh、全局负载均衡 / DNS。
- **数据层**：有状态数据的复制与一致性——数据库自身的复制机制，K8s 多集群工具基本不管。
- Karmada 的数据流：资源模板 + `PropagationPolicy` → `ResourceBinding`（调度结果）→ 每个目标集群一个 `Work`（放在 `karmada-es-<cluster>` 命名空间）→ Push 模式由控制面的执行控制器下发、Pull 模式由成员集群里的 `karmada-agent` 拉取 → 状态回聚到 `ResourceBinding.status.aggregatedStatus`。

### Q102. 什么时候该拆成多集群而不是一个大集群？多集群的运维成本有哪些？
- **难度**：🔴 高级
- **关键词**：爆炸半径, 集群规模上限, 数据驻留, 升级风险, 多租户, 控制面成本, 版本偏差
- **概念速记**：
  - **单集群的硬边界**：官方测试的规模上限是 5000 节点、15 万 Pod、单节点 110 Pod；控制面（apiserver / etcd）、CNI、准入 webhook 都是共享故障域。
  - **多集群的本质代价**：把「一个控制面的复杂度」换成「N 个控制面 + 一个跨集群协调层」的复杂度。
- **问题**：公司现在一个 3000 节点的大集群跑所有业务，最近一次 CNI 升级事故全站不可用。CTO 问要不要拆成多集群、怎么拆。请给出判断依据和代价清单。
- **参考答案**：
  1. **拆分的正当理由**：
     - **爆炸半径**：控制面、CNI、准入 webhook、集群级 CRD 升级的故障影响全部业务——这次事故就是证据。
     - **地域与延迟**：用户分布在多个地域，需要就近服务和地域级容灾。
     - **合规与数据驻留**：某些数据不能出境 / 不能与其他租户共享控制面。
     - **规模**：接近官方规模上限，或 etcd 对象数、watch 压力已经影响稳定性。
     - **升级节奏不同**：AI 平台要追新版本（DRA 等），核心交易系统要求稳定。
     - **强隔离的租户**：命名空间级多租户不足以满足安全要求。
  2. **不该拆的理由**：只是为了「看起来更先进」；团队没有自动化建集群和统一配置的能力；业务之间有大量同步调用、拆开后跨集群延迟与故障面反而变大。
  3. **代价清单**：
     - 每个集群的控制面成本（托管费或自建机器）和固定开销（监控、日志、Ingress、DNS 等基础组件 × N）。
     - 配置漂移：N 个集群的插件版本、策略、RBAC 必须靠 GitOps 统一，否则很快不一致。
     - 身份与证书：统一 OIDC 登录、每个集群的 kubeconfig / 凭据轮转、多集群控制面本身持有所有成员集群的高权限凭据（它本身成为高价值攻击目标）。
     - 可观测性：指标 / 日志需要全局查询（Thanos / Mimir 等），告警要带集群标签。
     - 版本偏差：多个集群的 K8s 版本与 API 弃用节奏不一致，分发同一份清单可能在旧集群失败。
     - 网络：跨集群 Pod / Service 互通（ClusterMesh、MCS、东西向网关）与 IP 规划（Pod CIDR 不能重叠）。
     - 人：on-call 范围、排障路径都变长。
  4. **推荐路径**：先按「环境（生产 / 非生产）+ 地域 + 关键业务域」拆成少量集群，用 CAPI / 托管服务把建集群做成流水线，用 GitOps 统一基础组件；需要跨集群调度副本和故障迁移时再引入 Karmada 这类分发层。
- **易错点 / 面试官关注**：
  - 只谈好处不谈成本，或把多集群当成解决一切的方案。
  - 忽视 Pod CIDR / Service CIDR 规划，事后无法打通网络。
  - 忽略多集群控制面自身的高可用与安全。
- **延伸**：kubernetes-questions.md Q33（多集群方案）、Q35（多租户）、Q38（大规模集群）、Q?（Karmada 传播与覆盖）

### Q103. Karmada 的 PropagationPolicy 和 OverridePolicy 怎么用？副本如何按权重或按容量拆分到多个集群？
- **难度**：🔴 高级
- **关键词**：PropagationPolicy, ClusterPropagationPolicy, OverridePolicy, ResourceBinding, Work, replicaScheduling, Duplicated/Divided, Weighted/Aggregated, scheduler-estimator, propagateDeps
- **概念速记**：
  - **资源模板**：普通的 K8s 清单（Deployment、Service、ConfigMap……），提交到 karmada-apiserver，**本身不运行**。
  - **PropagationPolicy / ClusterPropagationPolicy**：选中哪些资源、发到哪些集群（`placement.clusterAffinity`、`clusterTolerations`、`spreadConstraints`）、副本怎么分（`replicaScheduling`）。
  - **OverridePolicy / ClusterOverridePolicy**：按目标集群改写字段（镜像仓库、参数、标签、任意 JSON patch），模板保持一份。
  - **karmada-scheduler-estimator**：部署在每个成员集群旁，估算该集群还能放下多少副本，供按容量拆分使用。
- **问题**：一个 Deployment 要部署到 `cn-north`（自建 IDC）和 `cn-east`（公有云）两个集群，按 2:1 拆副本；两边镜像仓库地址不同；IDC 集群资源紧张时自动多放到云上。怎么写策略？
- **参考答案**：
  1. **传播策略**：
     ```yaml
     apiVersion: policy.karmada.io/v1alpha1
     kind: PropagationPolicy
     metadata: {name: web, namespace: shop}
     spec:
       resourceSelectors:
       - {apiVersion: apps/v1, kind: Deployment, name: web}
       propagateDeps: true            # 自动带上它引用的 ConfigMap/Secret 等
       placement:
         clusterAffinity:
           clusterNames: [cn-north, cn-east]
         replicaScheduling:
           replicaSchedulingType: Divided
           replicaDivisionPreference: Weighted
           weightPreference:
             staticWeightList:
             - {targetCluster: {clusterNames: [cn-north]}, weight: 2}
             - {targetCluster: {clusterNames: [cn-east]}, weight: 1}
     ```
     需要「按剩余容量拆」时改用 `weightPreference.dynamicWeight: AvailableReplicas`（依赖 scheduler-estimator 给出准确的可用副本数）；`replicaDivisionPreference: Aggregated` 表示尽量少用集群、填满一个再用下一个；`Duplicated` 表示每个集群都跑完整副本数（适合 DaemonSet 类或每地域一套完整服务）。
  2. **覆盖策略**：
     ```yaml
     apiVersion: policy.karmada.io/v1alpha1
     kind: OverridePolicy
     metadata: {name: web-registry, namespace: shop}
     spec:
       resourceSelectors:
       - {apiVersion: apps/v1, kind: Deployment, name: web}
       overrideRules:
       - targetCluster: {clusterNames: [cn-north]}
         overriders:
           imageOverrider:
           - {component: Registry, operator: replace, value: harbor.idc.internal}
     ```
     其他 overrider：`argsOverrider`、`commandOverrider`、`labelsOverrider`、`annotationsOverrider`、`plaintext`（JSON patch）。
  3. **按地域分散**：多于两个集群时用 `spreadConstraints`（`spreadByField: region`，`minGroups` / `maxGroups`）保证至少跨两个地域。
  4. **查看结果**：`kubectl --context karmada-apiserver get resourcebinding -n shop web-deployment -o yaml` 看 `spec.clusters`（每个集群分到几个副本）与 `status.aggregatedStatus`；`kubectl --context karmada-apiserver get work -A` 看下发任务；`karmadactl get deploy -n shop` 跨集群查看。
  5. **HPA 的位置**：在多集群下有两种做法——每个成员集群各自 HPA（简单，但总副本数不受控）；或用 Karmada 的 FederatedHPA 在控制面统一算总副本再按策略拆分。
- **易错点 / 面试官关注**：
  - 把资源直接 `kubectl apply` 到成员集群，又在 Karmada 里管理同一资源，造成冲突。
  - 忘记 `propagateDeps`，Deployment 下发了而 ConfigMap/Secret 没有。
  - 认为 Work 由成员集群里的 agent 执行是唯一方式——那只是 Pull 模式；Push 模式由控制面直接调用成员集群 API。
  - 多个 PropagationPolicy 匹配同一资源时的优先级（显式 `priority` 字段、精确匹配优先于标签匹配）没想清楚。
- **延伸**：Q?（多集群取舍）、Q?（故障切换）、kubernetes-questions.md Q33

### Q104. 多集群故障切换怎么做？Karmada 的集群级 / 应用级 failover 能解决什么、不能解决什么？
- **难度**：⚫ 资深
- **关键词**：cluster failover, application failover, NoExecute 集群污点, tolerationSeconds, purgeMode, GSLB, MCS, 有状态数据, 脑裂
- **概念速记**：
  - **集群级 failover**：成员集群不健康时，Karmada 给 `Cluster` 对象打 `NoExecute` 类污点（如 `cluster.karmada.io/not-ready`、`cluster.karmada.io/unreachable`），不容忍该污点的工作负载被重新调度到其他集群（需开启 failover 相关特性）。
  - **应用级 failover**：在 PropagationPolicy 的 `failover.application` 中声明，某集群内应用持续不健康（`decisionConditions.tolerationSeconds`）就迁到别的集群，并用 `purgeMode` 决定旧集群里的副本是立即清理、等新副本健康后清理，还是保留。
- **问题**：双地域双集群，要求一个地域整体故障后 5 分钟内恢复服务。请设计切换方案，并指出 Karmada 不能替你完成的部分。
- **参考答案**：
  1. **容量先行**：故障切换的前提是幸存集群放得下全部负载。要么平时每边都按 100% 预留（贵但快），要么依赖节点自动扩容（便宜但要几分钟，且可能受配额与库存限制）。用 `Duplicated` 每边一套完整服务 + 降级开关，是最可靠的「5 分钟」方案。
  2. **工作负载层（Karmada 负责）**：
     - 开启集群级 failover，设置合适的 `clusterTolerations` 的 `tolerationSeconds`，避免网络抖动就触发迁移。
     - `Divided` 模式下，故障集群的副本会被重新分配到健康集群；配合 scheduler-estimator 避免分配超过实际可用容量。
     - 应用级 failover 处理「集群活着但应用坏了」的情况，`purgeMode` 选择「新副本健康后再清理旧副本」可以减少空窗。
  3. **流量层（Karmada 不负责）**：用户流量靠全局 DNS / GSLB 的健康检查切走故障地域（注意 DNS TTL 与客户端缓存）；集群间调用靠 MCS 或服务网格的多集群故障转移；入口证书、WAF、限流配置在两边都要提前就绪。
  4. **数据层（Karmada 不负责）**：数据库跨地域复制（同步或异步）、谁是主、RPO/RTO；异步复制下切主会丢数据，要有业务对账。**有状态服务的切换必须由数据库自身的机制或人工决策完成**，不能让通用的工作负载迁移去「迁移」一个数据库。
  5. **控制面自身**：Karmada 控制面放在第三个位置或做高可用；若控制面和故障地域一起挂掉，成员集群里已运行的工作负载继续运行，但无法自动迁移——要有不依赖控制面的手工切换预案（GitOps 直接对幸存集群扩容）。
  6. **防脑裂**：网络分区时两边都认为对方挂了；对单写服务要靠数据库的仲裁，而不是靠两个集群各自判断。
  7. **演练**：定期断开一个集群（或给 Cluster 对象打污点）做演练，量出真实的切换时间；监控 `ResourceBinding` 的调度结果变化和各集群就绪副本数。
- **易错点 / 面试官关注**：
  - 只做工作负载迁移，没有流量切换和数据切换——Q33 里提到的典型错误。
  - `tolerationSeconds` 设得太短，网络抖动导致副本在集群之间反复搬迁。
  - 没算幸存集群的容量。
  - 把控制面放在其中一个业务地域，与业务一起失效。
- **延伸**：Q?（Karmada 策略）、kubernetes-questions.md Q33、sre-reliability 模块（多活、RTO/RPO）、存储域（有状态应用）

### Q105. k0rdent / Cluster API 这类「集群生命周期管理」和 Karmada 这类「工作负载分发」有什么区别？平台团队应该怎么组合？
- **难度**：🔴 高级
- **关键词**：Cluster API, 管理集群, k0rdent, KCM, KSM, KOF, ClusterTemplate, ClusterDeployment, Sveltos, ApplicationSet, 平台工程
- **概念速记**：
  - **Cluster API（CAPI）**：用 K8s 的声明式 API 管理 K8s 集群本身：在**管理集群**里创建 `Cluster`、`MachineDeployment` 等对象，由各基础设施 provider（AWS、Azure、vSphere、裸金属等）创建机器并引导出工作集群。
  - **k0rdent**（Mirantis 开源）：基于 CAPI 的「超级控制平面」，三个模块——**KCM**（集群管理，用模板化的 `ClusterTemplate` + `ClusterDeployment` 创建 / 升级 / 销毁集群）、**KSM**（状态管理，把一组服务模板（beach-head 服务：Ingress、证书、策略等）下发到匹配的集群，底层用 Sveltos）、**KOF**（跨集群可观测性与 FinOps）。
  - **Karmada**：不建集群，假设集群已经存在，负责把**业务工作负载**分发、调度到多个集群。
- **问题**：平台团队要为 20 个业务线提供「自助申请集群 + 统一基础组件 + 跨集群部署业务」的能力。你会怎样分层选型？各层的边界和风险是什么？
- **参考答案**：
  1. **分层组合**：
     | 层 | 职责 | 可选工具 |
     |---|---|---|
     | 集群生命周期 | 申请即得集群、统一版本升级、回收 | k0rdent KCM / 原生 CAPI / 云托管舰队管理 |
     | 基础组件与策略 | 每个集群自动装 CNI、Ingress、监控、策略引擎 | k0rdent KSM（Sveltos）/ Argo CD ApplicationSet（cluster generator） |
     | 业务工作负载 | 跨集群部署、副本拆分、故障迁移 | Karmada；或只用 GitOps 每集群各一份 |
     | 观测与成本 | 全局指标 / 日志 / 账单 | k0rdent KOF / Thanos + 成本工具 |
  2. **自助的形态**：平台组维护少量经过验证的 `ClusterTemplate`（黄金路径：哪个版本、哪个 CNI、哪种节点规格），业务线通过 Git 提交 `ClusterDeployment` 或在内部开发者平台点按钮；模板升级即一批集群按计划滚动升级。
  3. **边界**：
     - 管理集群是所有集群的「上帝」：它持有云凭据和所有工作集群的 kubeconfig，必须独立、高可用、最小访问、备份（CAPI 对象丢失意味着失去对集群的声明式控制）。
     - CAPI 管理的是「机器和集群」，不是业务；业务部署交给 GitOps 或 Karmada，避免一个控制器既建集群又管业务。
     - 升级模板会触发机器滚动替换，要配合 PDB 与 MachineHealthCheck，按批次（先非生产）推进。
  4. **选型提示**：业务只需要「每个集群一份相同部署」时，ApplicationSet 已足够，不必引入 Karmada；需要跨集群拆副本、按容量调度、自动故障迁移时才值得引入 Karmada，并接受它额外的控制面和 API 学习成本。
  5. **风险**：k0rdent / Karmada 的部分 API 仍在 `v1alpha1` / `v1beta1` 阶段，升级时可能有字段变化；多层控制器叠加后，排障要先确认「是哪一层改的这个对象」（看 `metadata.managedFields` 与各控制器的标签 / 注解）。
- **易错点 / 面试官关注**：
  - 把 k0rdent（建集群）与 Karmada（分发负载）当作同类竞品。
  - 管理集群与业务混跑。
  - 只有建集群自动化，没有统一的基础组件分发，几个月后集群间严重漂移。
- **延伸**：Q?（多集群取舍）、kubernetes-questions.md Q13（GitOps）、Q32（集群升级）、Q33

**排障套路**（Karmada 下发后成员集群里没有资源或状态不对）：
1. 集群是否健康：`kubectl --context karmada-apiserver get clusters`（`READY`、`MODE` Push/Pull）；`kubectl --context karmada-apiserver describe cluster <c>` 看 conditions 与污点。
2. 策略是否匹配：`kubectl --context karmada-apiserver get propagationpolicy,clusterpropagationpolicy -A`；资源模板上是否有 `propagationpolicy.karmada.io/name` 之类的标签 / 注解标明被哪个策略认领。
3. 调度结果：`kubectl --context karmada-apiserver get resourcebinding -n <ns> <name>-<kind> -o yaml`，看 `spec.clusters` 是否为空、`status.conditions` 中 `Scheduled` 的原因（如没有集群满足亲和 / 污点）。
4. 下发任务：`kubectl --context karmada-apiserver get work -n karmada-es-<cluster>`，看 `Applied` 条件与错误信息（常见是成员集群缺 CRD、命名空间不存在、API 版本不支持）。
5. Pull 模式：在成员集群查 `kubectl -n karmada-system logs deploy/karmada-agent`；Push 模式查控制面的 `karmada-controller-manager` 日志。
6. 覆盖是否生效：对比 Work 中的清单和成员集群里的实际对象（`kubectl --context <member> get deploy <d> -o yaml`），确认 OverridePolicy 的 `targetCluster` 写对。
7. 状态回聚：`ResourceBinding.status.aggregatedStatus` 中各集群的就绪副本数；成员集群里资源被人手工修改会被控制面改回，排查是否有人绕过 Karmada 直接改成员集群。

---

---

## 附录 A：资料来源

本指南综合以下来源整理（均为公开文档 / 书籍 / 用户笔记的本地存档）。如需精确原文与更深细节，请回到对应来源。

### 2026-10-07 扩充所用来源

- kubernetes.io Concepts — Architecture（kubernetes-docs-concepts-architecture.md）— 控制面/节点组件、hub-and-spoke 通信与 Konnectivity、Node 心跳与 node controller 驱逐限速参数、Lease（节点心跳、leader 选举、apiserver 身份 Lease）
- kubernetes.io StatefulSet 文档（kubernetes-docs-concepts-workloads-controllers-statefulset.md）— StatefulSet 稳定标识与有序语义
- Jimmy Song《Kubernetes Handbook》架构概述 / 设计理念 / etcd 解析（网页版与 v20251108 PDF 1.3 节）— 分层架构、etcd 职责、MVCC/WAL/bbolt 存储结构、`/registry` 键布局、snapshot save/restore、compaction/defrag 维护、健康检查命令
- Jimmy Song《Kubernetes Handbook》控制器章节（overview / Deployment / ReplicaSet / StatefulSet / DaemonSet / Job / CronJob）— Job 字段与执行模式、CronJob 并发策略与 history limit、调度「大约一次」需幂等（并更正「删除 CronJob 不删除 Job」的说法）
- Jimmy Song《Kubernetes Handbook》Pod 章节（pod-lifecycle / init-containers / pause-container / liveness-readiness-probes）— Pod phase 与 conditions、探针类型与参数、readinessGates、init 容器场景（并更正「init 失败重启整个 Pod」的说法）
- Jimmy Song《Kubernetes Handbook》ConfigMap 热更新 — 卷挂载 vs 环境变量、subPath 不更新、滚动更新触发方式
- Jimmy Song《Kubernetes Handbook》运维概览 / 集群生命周期管理（kubeadm）/ 集群概览 / Namespace — kubeadm init/join、证书文件与 `kubeadm certs` 续期、控制面与工作节点升级步骤、HA 拓扑（标注了 apt 源已迁移到 pkgs.k8s.io）
- Kubernetes 中文文档「kubeadm 故障排查」— init 卡在等待控制面（cgroup 驱动）、kubeadm reset 阻塞、TLS 证书错误、kubelet 客户端证书轮换失败的恢复步骤、extra-args 多值解析问题、metrics-server 与 kubelet 服务证书
- kubernetes-sigs/cri-tools README — crictl/critest 定位、版本兼容矩阵、crictl 创建的 Pod 会被 kubelet 清理
- minikube 官方 Quick Start — 安装、驱动、addons、服务访问
- Kubernetes The Hard Way（ljluestc fork of kelseyhightower）— 13 个实验的组件/证书/systemd/静态路由学习路径，与 kubeadm static pod 模式对比
- rootsongjc/kubernetes-vagrant-centos-cluster — 作为「过时一键集群」示例（K8s 1.15/1.16、Docker、Heapster）
- 用户笔记：Kubernetes Operational Runbook & Production Cheat Sheet、Kubernetes Advanced Deep Dive（本地 markdown）— Pod 三阶段排障（Init:CrashLoopBackOff、CreateContainerConfigError、OOMKilled 137）、PDB 与优雅停机、kubectl debug 命令
- 用户笔记 PDF：End to End K8s notes、K8s basic notes、Introduction to Kubernetes — kubeadm 单/多控制面安装步骤（containerd SystemdCgroup、--control-plane-endpoint --upload-certs）、minikube 入门、init 容器概念（并标注旧 apt 源与 docker.io 安装方式已过时）
- The Kubernetes Book（Nigel Poulton，商业书）— 仅按目录主题参考（控制面与工作节点、获取 Kubernetes 的方式、Pod/Deployment 原理），未引用原文
- etcd / Kubernetes 官方行为（版本偏差策略、etcdutl 替代 etcdctl restore、原生 sidecar GA 1.33、podFailurePolicy GA 1.31、CronJob timeZone GA 1.27、PDB unhealthyPodEvictionPolicy GA 1.31、ConsistentListFromCache 1.31 默认开启）— 依据 kubernetes.io 与 etcd.io 文档的通用知识补充
- kubernetes.io Blog 2017-03: Advanced Scheduling in Kubernetes — 亲和/污点/多调度器起源；标注已废弃的 failure-domain.beta 拓扑标签
- Jimmy Song《Kubernetes Handbook》cluster/scheduling、cluster/taint-and-toleration — 调度流程、内置污点、toleration 字段
- Jimmy Song《Kubernetes Handbook》operation/scheduling-and-resource-management — 默认插件与扩展点表、MostAllocated 装箱、优先级抢占、驱逐信号、HPA behavior 示例、规模上限
- Jimmy Song《Kubernetes Handbook》extend/scheduler-framework、extend/scheduler-extension — Framework 扩展点、profile 配置、AI 调度场景（更正：out-of-tree 插件需编译进调度器，非动态加载）
- Jimmy Song《Kubernetes Handbook》extend/custom-autoscaler — 自定义指标管道、APIService、自定义伸缩器组成
- Jimmy Song《Kubernetes Handbook》multi-cluster/karmada — Karmada 组件、Push/Pull、PropagationPolicy/OverridePolicy、ResourceBinding、Work 对象
- Jimmy Song《Kubernetes Handbook》multi-cluster/k0rdent — KCM/KSM/KOF 分层、与 Karmada/Volcano 的定位对比
- Jimmy Song《Kubernetes Handbook》ai-native/hami — HAMi 架构（webhook + scheduler extender + device plugin + HAMi-core）、资源名、binpack/spread、配额扩展
- Jimmy Song《Kubernetes Handbook》ai-native/vllm、model-deployment、inference-optimization — 部署形态与参数（已更正：单进程多 --model、不存在的指标名与参数、postStart 预热、AWQ 位宽）
- Jimmy Song《Kubernetes Handbook》ai-native/security-best-practices、observability、from-cloud-native-to-ai-native、working-groups — AI 安全清单主题、可观测性分层、AI Conformance / AI Gateway / AI Integration 工作组
- Jimmy Song 博客：Kubernetes 正在成为 AI 时代的 GPU Control Plane（HAMi v2.9）— HAMi-core 软件切分、HAMi-DRA 兼容层、DRA 1.34 GA、CDI 分层
- Jimmy Song 博客：为什么 AI 推理天然属于 Kubernetes — 训练 vs 推理对比、推理平台演进阶段
- kubernetes.io Tasks: Scheduling GPUs — GPU 只能写 limits、节点标签与 NFD
- kubernetes.io Tasks: Topology Manager — 策略选项 GA 版本、8 NUMA 限制、「调度器不感知拓扑」的已知限制
- kubernetes.io Concepts: Dynamic Resource Allocation — 结构化参数、各子特性成熟度（1.37 文档）、DRA 不支持抢占的限制
- Manan Paliwal（Medium）：Why Kubernetes is slowing down your GPUs — NUMA/PCIe/GPUDirect RDMA 对齐、Network Operator + Multus 思路（更正：节点内选卡由 device plugin/DRA 完成，非 Kueue）
- cloudnative.jimmysong.io：Battle of the Pods（KEDA vs vanilla HPA）— 事件驱动伸缩场景、prometheus-adapter 的复杂度
- InfoQ：Proactive Autoscaling at the Edge with Kubernetes — CPU 余量、延迟 SLO、启动时间补偿、CPA 框架（更正：HPA behavior 已支持限速与渐进缩容）
- cloudnative.jimmysong.io：Does Kubernetes really perform better on bare metal vs VMs — 裸机 vs 虚拟机性能对比（注明 vCPU 与物理核不对等的测试局限）
- 《GPU-Enabled Platforms on Kubernetes》V2（商业书籍，仅主题级参考）— GPU 多租户难点、time-slicing/MPS/MIG/vGPU 的隔离对比维度、DCGM 分配 vs 利用率差距等主题
- kubernetes.io — Cluster Administration: Networking（kubernetes-docs-concepts-cluster-administration-networking.md）— 四类网络问题、Pod/Service/Node 三段地址、单栈与双栈
- Jimmy Song《Kubernetes Handbook》网络概述 / Calico / Cilium / Flannel / CNI 接口章节 — Pod-to-Pod 转发、Calico 组件（Felix/BIRD/Typha）与 BGP RR、Cilium 数据面与 Hubble、Flannel 后端与路由表、CNI 操作与插件类型；Flannel 章节中 docker0 / etcd v2 示例已标注为过时
- Jimmy Song《Kubernetes Handbook》安全 — IP 伪装代理（ip-masq-agent）— nonMasqueradeCIDRs / masqLinkLocal / resyncInterval、IP-MASQ-AGENT 链；旧安装路径已标注
- Jimmy Song《Kubernetes Handbook》服务发现概述 / Service / Ingress / Ingress Controller 章节 — Service 类型、EndpointSlice、DNS 记录与 dnsPolicy、internalTrafficPolicy、Ingress pathType
- Jimmy Song《Kubernetes Handbook》Gateway API 与「从 Ingress 迁移到 Gateway API」章节 — 资源模型、角色、ReferenceGrant、字段映射与迁移步骤；其中 ingress2gateway 旧命令行用法已按项目 README 更正
- Jimmy Song《Kubernetes Handbook》存储概述 / 配置与密文管理 / 使用 StatefulSet 部署有状态应用 — 访问模式、volumeBindingMode、快照与克隆、容量跟踪、ConfigMap/Secret 卷语义、StatefulSet 存储最佳实践（PSP 已标注过时）
- gateway-api.sigs.k8s.io 官方文档（gateway-api.sigs.k8s-docs.md）— 发布通道与支持级别、conformance 测试与实现分级、跨命名空间握手、域名劫持与 ValidatingAdmissionPolicy、64 listener 上限与 ListenerSet、status conditions 与「无效 parentRef 无 status」
- kubernetes-sigs/ingress2gateway（README、CHANGELOG、provider 文档）— print 命令与参数、providers/emitters 架构、字段映射与冲突规则、已支持的 ingress-nginx 注解、「不复制注解」原则
- Jimmy Song 云原生社区博客：使用 Cilium 和 BGP 暴露负载均衡服务 — BGP 通告 LoadBalancer IP、ECMP 多下一跳、VIP 不响应 ping、Hubble 观察跨节点转发；基于 MetalLB 的旧 BGP 实现已标注被 BGP Control Plane 取代
- John Howard 博客：mTLS on Kubernetes（英文原文与云原生社区中译）— 自建 / sidecar / ambient / CNI 四类方案及其取舍、Cilium Mutual Authentication 不是 TLS
- John Howard 博客：Podless Kubernetes、在 Kubernetes 之外运行 Istio Gateway、Kubernetes 标签页文章摘要 — ztunnel 替代 kube-proxy 与 CoreDNS 的实验、Istiod 文件配置源、ingress-nginx 退役后自助式 TLS 迁移摩擦、ambient 终止行为
- Jimmy Song 云原生社区博客：Kubernetes 中的服务网格（2018 译文）— 网格基本概念；Linkerd 1.x 与注入方式等过时内容已标注
- Jimmy Song 博客：如何调试 Kubernetes 中的微服务（proxy / sidecar / service mesh）— Telepresence、Nocalhost、istioctl analyze / proxy-config 调试思路
- SUSE 白皮书《Diving Deep into Kubernetes Networking》（2022，未声明自由许可，按商业资料处理，仅参考主题结构）— Docker 网络、netfilter 表、Flannel/Calico/Multus/Cilium/kube-vip/MetalLB/Canal 的选题范围
- Jimmy Song《Kubernetes Handbook》security-overview / authentication / authn-and-authz — 认证策略、多认证器短路、用户模拟、授权模式与常用准入控制器
- Jimmy Song《Kubernetes Handbook》security-kubectl-user-authentication-authorization / auth-with-kubeconfig-or-token — 基于证书的 kubeconfig、ServiceAccount token 获取方式（含 1.24+ `kubectl create token`）
- Jimmy Song《Kubernetes Handbook》security-kubelet-authentication-authorization / security-tls-bootstrapping — kubelet 匿名访问、Webhook 认证授权、请求属性到 nodes 子资源的映射（标注了已移除的 `--require-kubeconfig`）
- Jimmy Song《Kubernetes Handbook》security-network-policy — 隔离语义、选择器类型、默认策略与限制
- Jimmy Song《Kubernetes Handbook》security-kubernetes-security-best-practice / auth-overview / auth-rbac / auth-serviceaccount — RBAC 对象、SA 自动挂载、1.24+ token 变化、imagePullSecrets
- Jimmy Song《Kubernetes Handbook》auth-spire — SPIRE Server/Agent 架构、节点与工作负载证明、K8s 工作负载注册器三种模式
- Jimmy Song《Kubernetes Handbook》access-overview / access-methods / access-kubectl / access-k9s / access-kubernetes-dashboard — 集群访问方式与 kubectl/API 交互背景
- Jimmy Song《Kubernetes Handbook》observability-overview / observability-logging / observability-opentelemetry / observability-kiali — 三支柱分层、EFK/PLG 与 Fluent Bit、OTel Collector 部署模式与 K8s 集成、Kiali 架构与功能（标注了过时的 addonComponents 安装方式）
- Jimmy Song《Kubernetes Handbook》extend-overview / extend-kubebuilder / extend-operator-sdk — 扩展机制总览、Kubebuilder 项目结构与 marker、controller-runtime 默认指标、Operator SDK 命令与 OLM
- Jimmy Song《Kubernetes Handbook》extend-admission-webhook / extend-validating-webhook / controllers-admission-controller — AdmissionReview、failurePolicy、timeoutSeconds、sideEffects、cert-manager 证书、PSP 移除说明
- Jimmy Song《Kubernetes Handbook》develop-client-go-sample / develop-client-go-informer-sourcecode-analyse / develop-sigs-and-working-group — client-go 访问方式与 Informer 组件背景、SIG 归属
- OWASP Kubernetes Security Cheat Sheet — etcd 保护、默认端口表、kubelet 访问、PSS/PSA 示例、Secret 存储建议、内核模块黑名单、审计日志、失陷后缩容（其中"静态加密为 beta"已过时，按 GA 处理）
- Spacelift blog: Kubernetes Secrets — Secret 类型、旧版 SA token Secret 与投影 token 对比、External Secrets Operator + OpenBao 流程
- kubernetes-sigs/security-profiles-operator installation-usage — SeccompProfile/AppArmorProfile/SelinuxProfile/ProfileRecording/ProfileBinding CRD、录制方式、profile 落盘路径与 finalizer 保护
- kubernetes-sigs/controller-runtime（README、FAQ、designs/priorityqueue、designs/warmreplicas）— 单根对象调谐、不区分事件类型、缓存过期对策、优先 envtest、版本兼容表、优先级队列与 warm replicas
- 赵化冰《如何编写一个 Kubernetes Controller》— List/Watch HTTP 机制、resourceVersion、Informer、基于 Lease 的 leader election
- Kubernetes docs: Monitor Node Health — node-problem-detector 部署、配置覆盖与日志格式限制
- Kubernetes blog: Boosting Kubernetes container runtime observability with OpenTelemetry (2022-12) — apiserver/kubelet/CRI-O/containerd tracing 配置与 span 关联（版本状态已按 1.27 beta 更新）
- 云原生社区（Jimmy Song 译）：Pod 内容器排序 / Kubexit — 容器启动顺序问题与原生 sidecar 的替代
- kubernetes.feisky.xyz troubleshooting index (feisky, Kubernetes 指南) — 排错分类与控制面 / kubelet / kube-proxy 日志获取方式；kubectl-node-shell 思路（以 kubectl debug node 取代）
- O'Reilly "Kubernetes recipes: maintenance and troubleshooting"（商业内容，仅主题）— OODA 排障循环、改标签摘除 Pod、cluster-info dump、drain 语义；其中 2017 年的过时命令（kubectl run --replicas、extensions/v1beta1、/api/v1/proxy 路径、etcd v2 API）已标注并给出现代写法
- linuxacademy Kubernetes cheat sheet（含 v1.30 验证过的失效命令表）— 附录 B 查询类命令与过时命令对照
- 用户本地 readme_k8s_search.md — 本地 PDF 库索引与检索方式（定位排障资料）
- 用户本地 KUBERNETES_OPERATIONAL_RUNBOOK_AND_CHEATSHEET.md — 诊断决策矩阵、10 个排障场景命令、Helm 生命周期命令、etcd 健康检查、CFS 节流说明
- 用户本地 Kubernetes curriculum & study guide（Vol. 1 / Vol. 2）— 排障决策树、三阶段（准备 / 初始化 / 运行）诊断模型、发布策略对比
- Jimmy Song《Kubernetes Handbook》devops/helm — Helm 架构、Chart 结构、模板渲染、与 GitOps 结合
- Jimmy Song《Kubernetes Handbook》devops/ci-cd — CI/CD 概念、工具生态、Argo Rollouts 能力
- Jimmy Song《Kubernetes Handbook》devops/argocd — Argo CD 组件、Application / AppProject / ApplicationSet 资源、GitOps 工作流
- Jimmy Song《Kubernetes Handbook》devops/deploy-applications-in-kubernetes — 端到端发布流程（构建、扫描、SBOM、GitOps、Rollouts 分析、策略引擎）
- Jimmy Song《Kubernetes Handbook》devops/migrating-hadoop-yarn-to-kubernetes（作者标注已过时）— Spark on YARN 迁移步骤，作为反模式与经验来源
- seifrajhi/kubernetes-practical-exercises、techiescamp/kubernetes-learning-path、freeCodeCamp The Kubernetes Handbook — 基础 kubectl 用法交叉核对
- InfoQ《Kubernetes 与云原生应用》第一篇 — 声明式设计理念与早期对象（PetSet、Federation）的演进背景
- Jimmy Song 博客：Kubernetes management design patterns 书评 — 管理模式主题背景
- PDF「50 common errors in Kubernetes」— 常见错误速查表的错误清单（PSP 等过时建议已更正）
- PDF「Troubleshooting in Kubernetes: 25 examples」(DevOps Shack) — 报错与第一条命令；其中 `--field-selector=status.phase=Terminating`、`etcdctl cluster-health`、`kubectl get psp` 已标注为错误 / 过时
- PDF「A visual guide on troubleshooting Kubernetes deployments」(learnk8s) — Pod → Service → Ingress 自下而上排障顺序、端口与标签匹配规则、Pod 启动期与运行期错误分类
- PDF「k8s cheetsheet」与「Very useful cheat sheet for k8s」— 附录 B 命令合并来源；其中的错误写法（drain node、logs pod、缺少 `--`、`--from-literal=key:value`、--export、--generator）已在对照表中更正
- PDF「Migrating to Cloud Native Application Architectures」中文版（Matt Stine，O'Reilly 免费报告）— 12 因素、绞杀者与防腐层、有界上下文与数据拆分、逆康威定律、业务能力团队与平台团队、Netflix OSS 组件（已转述，并标注 Hystrix / Ribbon / Zuul 的维护状态）
- 商业书籍（仅主题与目录）：《CI/CD with Kubernetes》(The New Stack) — DevOps 模式、Spinnaker 持续交付、云原生监控；《DevOps with Kubernetes》《Cloud Native DevOps with Kubernetes》— Helm 发布、配置与 Secret 管理（Sops）；《Docker and Kubernetes for Java Developers》— JVM 内存与容器限制主题（书中 Docker `--kernel-memory`、Heapster 已过时）；《Hands-on Kubernetes on Azure》— AKS 常见故障、ACR 集成、pod-managed identity（已弃用，改用 Workload ID）；《DevOps - Puppet, Docker, and Kubernetes》— 配置管理与容器交付背景
- PDF「Awesome Kubernetes Resources」— 排障与网络工具清单（ksniff、kubectl trace、netshoot 类工具）
- Kubernetes 官方文档（Debug Pods / Debug Services / Debug DNS Resolution / Ephemeral Containers / Non-graceful Node Shutdown / Namespace finalizers / API Priority and Fairness）— 命令与行为核对
- etcd 官方文档（Hardware recommendations、Maintenance：compact / defrag / alarm）— 延迟阈值与空间配额处理
- Helm 官方文档（Chart hooks、Helm 4 变更说明）、Argo CD 官方文档（Helm 支持、Sync Options、Diffing customization）、Argo Rollouts 官方文档（Analysis）— CI/CD 域命令与参数核对
- OpenJDK 容器支持相关 JDK issue（JDK-8146115 UseContainerSupport、JDK-8230305 cgroup v2）— JVM 版本边界

### 初版（10 域 14 题）所用来源

**官方文档（kubernetes.io）**
- Concepts — Architecture（控制面/节点组件）
- Concepts — Cluster Administration: Networking（网络模型）
- Concepts — Workloads / Controllers: StatefulSet（有状态控制器）
- Concepts — Resource Management: Dynamic Resource Allocation（DRA）
- Tasks — Manage GPUs: Scheduling GPUs（GPU 调度，v1.26 stable）
- Tasks — Administer Cluster: Topology Manager（拓扑管理）
- Tasks — Debug Cluster: Monitor Node Health（节点健康）
- Blog 2017-03: Advanced Scheduling in Kubernetes（亲和/污点）
- Blog 2016-12: Container Runtime Interface (CRI)（CRI 起源）
- Blog 2022-12: Runtime Observability with OpenTelemetry
- zh-cn Setup — kubeadm Troubleshooting（kubeadm 排障）

**Jimmy Song《Kubernetes Handbook》（jimmysong.io，中文）**
- architecture: overview / etcd / perspective（架构与 etcd）
- controllers: overview / deployment / statefulset / daemonset / job / cronjob / replicaset
- cluster: scheduling / taint-and-toleration / namespace
- interfaces: cri / cni（运行时/网络接口）
- networking: overview / calico / cilium / flannel
- storage: overview / configmap-hot-update / configuration-management
- security: overview / authentication / authn-and-authz / network-policy / RBAC / TLS bootstrapping / kubelet & kubectl 认证授权
- service-discovery: service / ingress / gateway / migrating-from-ingress-to-gateway-api
- observability: overview / logging / opentelemetry / kiali
- ai-native: from-cloud-native-to-ai-native / model-deployment / inference-optimization / HAMi / vLLM / security-best-practices
- extend: operator-sdk / kubebuilder / admission-webhook / scheduler-framework / custom-autoscaler

**社区与第三方**
- kubernetes.feisky.xyz — Troubleshooting Index（排障索引）
- O'Reilly — Kubernetes Recipes: Maintenance and Troubleshooting
- OWASP — Kubernetes Security Cheat Sheet
- spacelift — Kubernetes Secrets
- kubernetes-sigs — cri-tools / ingress2gateway / controller-runtime / security-profiles-operator
- 各类实践博客（bare-metal vs VM、KEDA 自动伸缩、Cilium BGP、拓扑感知调度提升 GPU 利用率等）

> 完整来源文件清单见本次提交所引用的 `k8s/slurps/` 存档（461 篇）。本指南为**综合与提炼**，不逐字照搬；命令与结论以你集群实际版本为准（尤其 GPU/DRA/Gateway API 等快速演进特性）。

---

## 附录 B：kubectl / crictl 高频命令速查

> 非题目格式。命令以当前稳定版本为准（`<...>` 为占位符，`-n <ns>` 按需追加）；已删除 / 已弃用的旧写法见文末对照表。补全：`source <(kubectl completion bash)`；常用别名 `alias k=kubectl` 并 `complete -o default -F __start_kubectl k`。

| 分类 | 命令 | 用途 |
|---|---|---|
| **查询与上下文** | `kubectl config get-contexts` | 列出所有上下文，`*` 为当前 |
| | `kubectl config use-context <ctx>` | 切换集群 / 用户上下文 |
| | `kubectl config set-context --current --namespace=<ns>` | 设置当前上下文的默认命名空间 |
| | `kubectl config view --minify` | 只看当前上下文生效的配置（排查连错集群） |
| | `kubectl cluster-info` | 查看 apiserver 与核心插件地址 |
| | `kubectl api-resources --namespaced=true -o wide` | 列出资源类型、简称、API 组与支持的动词 |
| | `kubectl explain deployment.spec.strategy --recursive` | 查字段文档，不用翻网页 |
| | `kubectl get pods -A -o wide` | 全命名空间 Pod 及所在节点、IP |
| | `kubectl get pods -l app=<a> --show-labels` | 按标签过滤并显示标签（核对 Service selector） |
| | `kubectl get pods -A --field-selector=status.phase!=Running` | 找出非 Running 的 Pod |
| | `kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'` | 按重启次数排序 |
| | `kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'` | 列出每个 Pod 的镜像 |
| | `kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints` | 自定义列查看节点污点 |
| | `kubectl get all,cm,secret,ing -n <ns>` | 一次查看命名空间内主要资源（`all` 不含 ConfigMap / Secret / Ingress） |
| | `kubectl get --raw='/readyz?verbose'` | apiserver 健康检查明细（替代 componentstatuses） |
| **调试** | `kubectl describe pod <p>` | Events、Conditions、上次退出状态 |
| | `kubectl events --for pod/<p> -n <ns>` | 只看某对象的事件 |
| | `kubectl get events -n <ns> --sort-by=.lastTimestamp` | 按时间排序的命名空间事件 |
| | `kubectl logs <p> -c <c> --previous --tail=200` | 上一个（已崩溃）容器实例的日志 |
| | `kubectl logs -l app=<a> --all-containers --prefix -f --max-log-requests=10` | 按标签聚合多 Pod 日志并标注来源 |
| | `kubectl logs deploy/<d> --since=1h --timestamps` | 取 Deployment 中某个 Pod 最近 1 小时日志 |
| | `kubectl exec -it <p> -c <c> -- sh` | 进入容器（镜像需有 shell） |
| | `kubectl debug -it <p> --image=nicolaka/netshoot --target=<c>` | 临时容器，共享目标容器进程命名空间 |
| | `kubectl debug <p> -it --copy-to=<p>-dbg --container=<c> -- sh` | 复制 Pod 并替换启动命令调试 CrashLoop |
| | `kubectl debug node/<n> -it --image=busybox --profile=sysadmin` | 节点调试 Pod（节点根目录在 `/host`，`chroot /host`） |
| | `kubectl port-forward svc/<svc> 8080:80` | 绕过 Ingress / 数据面，直连 Service 后端测试 |
| | `kubectl run tmp --rm -it --restart=Never --image=nicolaka/netshoot -- bash` | 一次性网络排障 Pod（dig / curl / tcpdump） |
| | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | 查看 Service 实际后端 |
| | `kubectl cp <ns>/<p>:/path/file ./file -c <c>` | 从容器拷出文件（镜像需有 `tar`） |
| | `kubectl cluster-info dump --output-directory=<dir> -A` | 导出集群状态快照供离线分析 |
| **发布与回滚** | `kubectl apply -f <dir>/ --server-side` | 声明式应用，服务端合并并记录字段归属 |
| | `kubectl diff -f <file>` | 应用前查看与集群现状的差异 |
| | `kubectl apply -f <file> --dry-run=server` | 走完准入与校验但不落库 |
| | `kubectl create deployment <d> --image=<img> --replicas=3 --dry-run=client -o yaml` | 生成清单骨架 |
| | `kubectl set image deploy/<d> <c>=<img>@sha256:<digest>` | 更新镜像（触发滚动） |
| | `kubectl rollout status deploy/<d> --timeout=5m` | 等待发布完成，失败返回非零（适合 CI） |
| | `kubectl rollout history deploy/<d> --revision=<n>` | 查看某次修订的模板 |
| | `kubectl rollout undo deploy/<d> --to-revision=<n>` | 回滚到指定修订 |
| | `kubectl rollout restart deploy/<d>` | 不改镜像滚动重启（如刷新挂载的配置） |
| | `kubectl rollout pause deploy/<d>` / `resume` | 暂停 / 恢复发布，期间可批量修改 |
| | `kubectl annotate deploy/<d> kubernetes.io/change-cause="<msg>"` | 记录变更原因（替代已弃用的 `--record`） |
| | `kubectl wait --for=condition=Available deploy/<d> --timeout=120s` | 脚本中等待条件满足 |
| | `kubectl scale deploy/<d> --replicas=<n>` | 手动扩缩（有 HPA 时会被覆盖） |
| **节点维护** | `kubectl cordon <n>` / `kubectl uncordon <n>` | 标记节点不可调度 / 恢复 |
| | `kubectl drain <n> --ignore-daemonsets --delete-emptydir-data --timeout=10m` | 按 PDB 逐个驱逐 Pod 以便维护 |
| | `kubectl taint node <n> dedicated=gpu:NoSchedule` | 加污点（末尾加 `-` 删除：`dedicated=gpu:NoSchedule-`） |
| | `kubectl label node <n> disktype=ssd --overwrite` | 打 / 改节点标签 |
| | `kubectl taint node <n> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute` | 确认节点已关机后强制迁移 Pod 与卷 |
| | `kubectl get pdb -A` | 检查 drain 是否会被 PDB 阻塞 |
| | `kubectl get csr` / `kubectl certificate approve <csr>` | 审批 kubelet 证书签名请求 |
| | `kubeadm certs check-expiration` / `kubeadm certs renew all` | 检查 / 续期 kubeadm 集群证书 |
| **权限检查** | `kubectl auth whoami` | 当前凭据对应的用户与组（1.28+） |
| | `kubectl auth can-i create deployments -n <ns>` | 检查当前身份是否有某权限 |
| | `kubectl auth can-i --list -n <ns> --as=system:serviceaccount:<ns>:<sa>` | 列出某 ServiceAccount 的全部权限 |
| | `kubectl get rolebindings,clusterrolebindings -A -o wide \| grep <subject>` | 找出某主体被绑定了哪些角色 |
| | `kubectl create token <sa> -n <ns> --duration=1h` | 签发短期 ServiceAccount 令牌（替代长期 Secret 令牌） |
| | `kubectl get ns <ns> --show-labels` | 查看 Pod Security Admission 级别标签 |
| **资源与性能** | `kubectl top node --sort-by=cpu` | 节点实时 CPU / 内存（依赖 metrics-server） |
| | `kubectl top pod -A --containers --sort-by=memory` | 容器级内存排行 |
| | `kubectl describe node <n> \| grep -A8 'Allocated resources'` | requests / limits 已分配比例（调度依据） |
| | `kubectl describe quota -n <ns>` / `kubectl describe limitrange -n <ns>` | 配额使用与默认 requests / limits |
| | `kubectl get hpa -A` / `kubectl describe hpa <h>` | 自动扩缩当前指标、目标与事件 |
| | `kubectl get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass` | 查看 Pod 的 QoS 等级 |
| | `kubectl get --raw /api/v1/nodes/<n>/proxy/stats/summary` | kubelet 汇总统计（含 ephemeral-storage 使用） |
| **crictl（节点上）** | `crictl ps -a` | 所有容器（含已退出），即便 apiserver 不可用也能看 |
| | `crictl pods --name <p>` | 查找 Pod 沙箱 |
| | `crictl logs --tail=100 <container-id>` | 读容器日志（kubelet / apiserver 失联时有用） |
| | `crictl inspect <container-id>` | 容器详情：挂载、PID、退出码、cgroup 路径 |
| | `crictl inspectp <pod-id>` | Pod 沙箱详情（网络命名空间、IP） |
| | `crictl exec -it <container-id> sh` | 在节点侧进入容器 |
| | `crictl images` / `crictl pull <img>` | 列镜像 / 验证节点能否拉取（区分凭据与网络问题） |
| | `crictl rmi --prune` | 清理未使用镜像，缓解 DiskPressure |
| | `crictl stats` | 容器资源使用 |
| | `crictl info` | 运行时状态与 CNI 配置是否加载 |
| | `ctr -n k8s.io images ls` | containerd 原生 CLI；K8s 镜像在 `k8s.io` 命名空间 |

> crictl 连接运行时需配置 `/etc/crictl.yaml`（如 `runtime-endpoint: unix:///run/containerd/containerd.sock`）。dockershim 已在 1.24 移除，节点上 `docker ps` 看不到 K8s 容器。

**已过时命令对照**：

| 旧写法 | 状态 | 现在用 |
|---|---|---|
| `kubectl run <n> --image=nginx --replicas=3` / `--generator=...` | 参数已删除 | `kubectl create deployment <n> --image=nginx --replicas=3` |
| `kubectl get <r> -o yaml --export` | 参数已删除 | `kubectl get <r> -o yaml`（必要时用 yq 去掉 status / 元数据） |
| `--dry-run`（无值） | 已弃用 | `--dry-run=client` 或 `--dry-run=server` |
| `kubectl get componentstatuses` | 1.19 起弃用 | `kubectl get --raw='/readyz?verbose'` |
| `kubectl get endpoints` | Endpoints API 1.33 起弃用 | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` |
| `kubectl drain --delete-local-data` | 已更名 | `--delete-emptydir-data` |
| `kubectl apply --record` / `set image --record` | 已弃用 | `kubectl annotate ... kubernetes.io/change-cause=...` |
| `kubectl get psp` | PSP 1.25 移除 | Pod Security Admission 命名空间标签 / Kyverno / Gatekeeper |
| `etcdctl cluster-health`、v2 `curl /v2/keys` | etcd v2 API | `etcdctl endpoint health`、`etcdctl endpoint status -w table` |
| `docker ps` / `docker logs`（节点上看 K8s 容器） | dockershim 1.24 移除 | `crictl ps -a` / `crictl logs` |
| `kubectl top` 依赖 Heapster | Heapster 已废弃 | metrics-server |
