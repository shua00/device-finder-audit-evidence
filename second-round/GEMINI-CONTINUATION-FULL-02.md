# Gemini 4 Hydrogen High 后续完整续写区段

归档说明：以下保留来源日志的对应行段原文，不合并、不改写、不替代此前归档。来源：`https://github.com/shua00/tempfs/blob/main/rz/1229/r3.log`；日志 SHA：`f414cb05cd6d62c0140c3cd1fa2f07734ce5efbd`；来源行：1008–1397。

---

gemini-4-hydrogen-high
以下为 L3-B01 第二轮独立审计报告 的续写部分。本续写严格承接已归档文件 second-round/GEMINI-OWN-PRIOR-OUTPUT.md（保留其 1. 总体结论、2. 证据清单 及 3. 审计发现 F-01 至 F-05，不作任何重写或改动），以 F-05 为最后一个已收到发现，仅依据 MANIFEST.md、TASKBOOK-L3-B01.md、TASKBOOK-L3-B01-A.md、TASKBOOK-L3-B01-B.md 与 01-network-path/ 证据包内容完成其余全部章节。

检索边界说明（忠实披露）：在当前会话对证据包的读取中，除原报告已记录的 TrackingService.network-path-excerpts.txt 第 3419–3443 行、NetworkSnapshotProviderTest.java 第 157–171 行及 LanNetworkEventFilterTest.java 第 146–310 行截断外，原始文本检索工具在遇到 Java 泛型/比较运算符 < 时亦跳过部分紧邻文本（例如 TrackingService.network-path-excerpts.txt 第 2957–2972 行、第 3011–3032 行，以及 LanPathSet.java samePath() 方法体）。本文对上述未完整显现行均标为未见/未知，不作任何推断填充。

零、原报告尚缺章节清单
对照原归档输出（仅包含：1. 总体结论、2. 证据清单、3. 审计发现 F-01 至 F-05）与任务书 TASKBOOK-L3-B01-A.md / TASKBOOK-L3-B01-B.md 及本次续写要求，原报告尚缺以下部分：

后续审计发现及证据（F-06 起）：包括 LanPathGenerationRegistry 墓碑上限永久锁定、回调风暴与 wifiLanFingerprint 竞态、状态分裂发布、单接口多 IPv4 冲突、事件监听盲区、以及销毁/保活生命周期与锁边界问题。
调用链和 Listener / Lease / Socket 生命周期：启动、事件回调、发送侧校验、状态提交、资源撤销、重启与 onDestroy 完整链路及未知边界。
测试充分性与五级证明等级：现有 6 个单元测试的真实覆盖度、局限性与五级证明等级矩阵。
Hotspot 双向闭环与跨场景分析：Hotspot 宿主/客户端双向发现与往返、多 Network/多 Interface/漫游/阻塞场景归属、Peer 协同观察信息边界与本机决策边界、以及对 F-01 至 F-05 的交叉补充核对。
能耗与资源评估：实测/代码推断/未知项拆分、WakeLock/WifiLock/MulticastLock 生命周期、onTaskRemoved 双路拉活与 near-zero energy 结论边界。
分级架构建议与最终结论：按 采纳 / 有条件采纳 / 暂缓 / 拒绝 分类的架构建议、最终置信度声明、待补证清单与最终完整性声明。
第一段：后续发现及证据（F-06 至 F-11）
发现 F-06（严重程度：高）
证据文件与行号：
01-network-path/source/LanPathGenerationRegistry.java: 18, 21, 35–62, 78–86
01-network-path/source/LanPathLifecycle.java: 93–103
01-network-path/source/TrackingService.network-path-excerpts.txt: 3395–3403
观察到的事实（已证明）：
LanPathGenerationRegistry 使用 Map<LanPathIdentity, Long> generations 维护服务生命周期内所有曾出现过的路径身份，并设置硬上限 MAX_TRACKED_PATHS = 1024（LanPathGenerationRegistry.java:18, 80–85）。
每次路径从完整计划中移除时，LanPathLifecycle.reconcileCompletePlan() 调用 generations.retire(identity)（LanPathLifecycle.java:112），而 retire() 实际执行 advance(identity)（LanPathGenerationRegistry.java:59–61），即把代次加 1 并永久保留该条目作为墓碑，没有任何清理、LRU 淘汰或回收接口。
每次新增尚未追踪过的 LanPathIdentity（例如每次重连 Wi-Fi 或切换 AP 导致 Android 分配新的 Network 实例 / netId）都会使 trackedPathCount() 永久加 1；一旦达到 1024，LanPathLifecycle.reconcileCompletePlan() 在第 96–97 行抛出 IllegalStateException("Path Identity limit reached for this Service Epoch")。
在 TrackingService.reconcileLanPathSnapshot()（3395–3403）中，该异常被 catch (Exception failure) 吞掉并返回 false，导致此后任何包含新 Network 的完整快照都无法提交。
影响与触发条件：
长驻服务（配合 onTaskRemoved 自动拉活机制）在累计经历 1024 个不同的 Network 实例后，LAN Path 状态机将永久拒绝发布任何新路径，直到整个进程被彻底杀死重建 Service Epoch；同时 lanChatPathPlanReady 若此前已置为 true，还会持续对外呈现过时的状态。
证明等级：机制闭环缺陷已由源码证明（静态上限与无回收逻辑确定存在；实际达到 1024 次的运行天数属推断）。
置信度：高。
已证明 / 推断 / 未知区分：
已证明：MAX_TRACKED_PATHS = 1024、无淘汰逻辑、reconcileCompletePlan 抛 IllegalStateException 且 reconcileLanPathSnapshot 捕获后返回 false。
推断：移动设备长期运行下的 Wi-Fi/VPN 重连累计会导致该上限在单一长生命周期进程中被触达。
未知：产品进程实际平均存活时长及 Service 是否会在外部触发 Service Epoch 轮换（包外未知）。
最小必要补证：提供模拟 1025 次 Network 交替切换的 LanPathLifecycle 压力测试及长驻服务进程存活统计。
发现 F-07（严重程度：高）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 1197–1198, 3156–3171, 3326, 12809–12847
对照：01-network-path/source/TrackingService.network-path-excerpts.txt: 12849–12882；01-network-path/source/LanNetworkEventFilter.java: 19–121
观察到的事实（已证明）：
WifiLanNetworkCallback（12849–12882）所有回调均经过 s.lanNetworkEventFilter 进行成员与 IPv4 语义去重；但 DefaultNetworkCallback（12809–12847）的 onAvailable、onLost、onCapabilitiesChanged、onLinkPropertiesChanged 没有任何过滤器，每次回调都无条件调用 s.requestDefaultNetworkPathReconcile(...) 并重新调度 s.handler.postDelayed(s.networkRefreshRunnable, 800/1200/1500L)。
字段 wifiLanFingerprint 存在多处非同步、不一致读写：
启动路径第 1198 行在 lanPathReconcileLock 与 rescueLock 之外直接赋值 wifiLanFingerprint = initial.wifiFingerprint()；
重启路径第 3326 行在 synchronized (rescueLock) 内赋值；
常规协调路径 reconcileLanPathSnapshot（3381–3416）完全不更新 wifiLanFingerprint；
发送侧校验片段第 3156–3170 行无锁读取 known = wifiLanFingerprint，若为 null 则直接写入 wifiLanFingerprint = current 并返回 true（未经过 reconcileLanPathSnapshot）。
此外，第 3157–3160 行调用 buildWifiLanFingerprint(cm)，只要返回 "NO_WIFI"、"ERROR" 或 "UNAVAILABLE" 即直接返回 false。
影响与触发条件：
回调放大：默认网络为蜂窝或 VPN 期间，只要系统上行链路信号强度、校验状态、IPv6 RA 或 DNS 发生变化触发 onCapabilitiesChanged / onLinkPropertiesChanged，DefaultNetworkCallback 就会反复触发 LAN Reconcile（进而全量枚举网络和本地接口）与 networkRefreshRunnable。
数据竞态与纯 AP 阻断：wifiLanFingerprint 跨线程无统一锁保护；且当设备处于**纯 Hotspot AP 模式（无 Wi-Fi STA）**或双 Wi-Fi 处于 ambiguous 状态时，buildWifiLanFingerprint 按 LanPathReconcileSnapshot 契约返回 "NO_WIFI" 或 "UNAVAILABLE"，导致第 3158–3159 行的发送侧校验直接拒绝发送（即使 LanChatListenerPathPlan 已将 AP 设为 primary()）。
证明等级：源码存在且调用路径可见；wifiLanFingerprint 无锁竞态及 DefaultNetworkCallback 无过滤触发已由源码证明。
置信度：高。
已证明 / 推断 / 未知区分：
已证明：DefaultNetworkCallback 无过滤；wifiLanFingerprint 在 1198、3161–3166、3326 存在跨锁模型读写；3158–3159 拒绝 "NO_WIFI"/"UNAVAILABLE"。
未知：第 3150 行之前的方法签名与全部调用方、buildWifiLanFingerprint() 的内部实现体，以及 requestLanPathReconcile() 第 1801 行之后的防抖合并细节（均在摘录边界外）。
最小必要补证：补充 TrackingService 第 3120–3155 行（发送前校验方法完整体）、buildWifiLanFingerprint() 及 requestLanPathReconcile 第 1801–1950 行源码。
发现 F-08（严重程度：中高）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 3337–3359, 3368–3418, 3444–3455
01-network-path/source/LanChatListenerPathPlan.java: 30–75
观察到的事实（已证明）：
在 reconcileLanPathSnapshot()（3381–3416）中：lanPathLifecycle.reconcileCompletePlan(paths.paths()) 提交成功后（3396），第 3405 行无条件设置 lanChatPathPlanReady = true；随后才在 try/catch 中调用 projectLanChatListenerPathPlan(snapshot, paths)（3409–3414），并把结果（包含异常或 ambiguousWifiSelection && previousPlan == null 时的 null）直接覆盖写入 lanChatListenerPathPlan = nextPlan（3415）。
当 snapshot.hasAmbiguousWifiSelection() 为 true（例如多张 STA Wi-Fi 共存且无系统默认 Wi-Fi，或 API 21–22 多 Wi-Fi）且此前尚无 previousPlan（或原 primary 已离线）时，projectLanChatListenerPathPlan()（3371–3377）返回 null；此时 LanPathLifecycle 已发布非空路径集且 lanChatPathPlanReady == true，但 lanChatListenerPathPlan 却被置为 null。
在锁使用上，requestRescueListenerRestart()（3338–3359）全程持有 lanPathReconcileLock 并直接调用 oldSocket.close()（3349）；reconcileLanPathSnapshot() 也在持有 lanPathReconcileLock 期间调用 cleanupRetiredLanPathResources(...)（3417）。
影响与触发条件：
出现“Transfer 路径已就绪、Chat 计划为 null、但 lanChatPathPlanReady 已对外标为 true”的分裂发布状态；若外部读取 lanChatPathPlanReady 判断计划可用，将面对 null 计划。
在 lanPathReconcileLock 内执行底层资源清理与 Socket 关闭，会把慢速或阻塞的 I/O 关闭操作串行化到路径状态发布的关键临界区中。
证明等级：源码存在且部分调用路径可见（状态分裂发布已证明；对下游消费者的具体影响因第 3419–3443 行截断及下游类缺失而部分未知）。
置信度：中高。
已证明 / 推断 / 未知区分：
已证明：3405 先于 3410 置 lanChatPathPlanReady = true；3411–3415 捕获异常后仍将 lanChatListenerPathPlan 置为 null；3349 与 3417 在 lanPathReconcileLock 内执行关闭/清理调用。
未知：3419–3443 被工具截断行中对 nextPlan == null 的处理分支，cleanupRetiredLanPathResources() 内部是否再派生新线程或持其他锁。
最小必要补证：提供 TrackingService 第 3417–3455 行完整无截断源码及 cleanupRetiredLanPathResources() 实现。
发现 F-09（严重程度：中）
证据文件与行号：
01-network-path/source/LanPathReconcileSnapshot.java: 121–126
01-network-path/source/LanNetworkPath.java: 53–77, 118–120
01-network-path/source/LanPathIdentity.java: 18–33
01-network-path/source/LanPathSet.java: 33–45, 70–75
观察到的事实（已证明）：
LanPathIdentity 仅由 (kind, network, interfaceName) 三元组构成（LanPathIdentity.java:18–33），不包含 IP 地址或前缀长度。
然而，LanPathReconcileSnapshot.capture()（121–126）遍历单个 Wi-Fi Network 的全部 LinkProperties.getLinkAddresses()，为每一个符合 isUsableLanIpv4() 的 IPv4 地址都创建一个 LanNetworkPath 并加入 wifiPaths；同理，LanNetworkPath.enumerateLocalInterfaceCandidates()（53–77）遍历单个物理网卡的全部 InterfaceAddress，为每一个私网 IPv4 地址都生成一个 localInterfaceCandidate。
随后在 LanPathSet.select() 中，对 androidNetworkPaths（33–42）以 path.identity() 为键执行 selected.put(key, path) 并检查 if (previous != null && !samePath(previous, path)) throw new IOException("Conflicting Android LAN snapshots share one path identity")。
影响与触发条件：
当同一接口（例如同一 wlan0 或 ap0）在多宿/别名地址场景下同时配置了两个 RFC 1918 IPv4 地址时，由于两者共享完全相同的 LanPathIdentity，LanPathSet.select() 要么触发 Conflicting ... share one path identity 异常而拒绝整批快照（若 samePath 比较地址/指纹），要么在 selected.put(key, path) 中静默覆盖先前的地址路径。
证明等级：机制冲突已由源码证明（samePath() 内部实现细节未见）。
置信度：中高。
已证明 / 推断 / 未知区分：
已证明：LanPathIdentity 不含 IPv4 地址；capture() 与 enumerateLocalInterfaceCandidates() 均可能为单接口产生多条同 identity 路径；LanPathSet.select() 以 identity 作 Map 键并存在冲突抛错。
未知：LanPathSet.java 中 samePath() 私有辅助方法的精确实现文本（处于工具 < 剥离区），故无法百分之百确认其是抛异常还是静默覆盖（但二者均构成地址模型冲突）。
最小必要补证：核查 LanPathSet.java 第 95–120 行完整未剥离源码及多 IP 别名场景单测。
发现 F-10（严重程度：中）
证据文件与行号：
01-network-path/source/LanNetworkEventFilter.java: 19, 50–55, 124–135
01-network-path/source/TrackingService.network-path-excerpts.txt: 5377–5392, 12849–12882
01-network-path/source/NetworkSnapshotProvider.java: 118–155, 192–213
01-network-path/source/LanPathReconcileSnapshot.java: 96–131
观察到的事实（已证明）：
平台监听范围不对称：WifiLanNetworkCallback 仅请求 TRANSPORT_WIFI（5388–5391），DefaultNetworkCallback 在 API 21–23 仅请求 NET_CAPABILITY_INTERNET（5380–5384）。非 Wi-Fi、非默认且无网或非 Tether 广播类型的链路（如 Ethernet eth0、无网 P2P、或 LocalOnlyHotspot）上下线时，若默认路由未变（如 Wi-Fi STA 仍为默认路由），没有任何回调会触发重新协调；直到下次无关事件才被动枚举到该接口并受 F-02/F-03 影响。
LanNetworkEventFilter 内部 MAX_TRACKED_NETWORKS = 32（LanNetworkEventFilter.java:19, 124–135），超出 32 个 Network 时直接从 LinkedHashMap 首部驱逐旧键；若被驱逐的活跃网络随后触发 onLost(network)，onLost 返回 false 并抑制 requestLanPathReconcile("Wi-Fi lost")（50–55）。
NetworkSnapshotProvider 与 LanPathReconcileSnapshot 语义不统一：前者允许 IPv6-only（complete = true）、显式识别 TRANSPORT_ETHERNET、优先取第一个非回环/非链路本地 IPv4（未限制 RFC 1918）且要求 captureSequence == latestSequence；后者拒收 IPv6-only Wi-Fi、忽略 TRANSPORT_ETHERNET、限制 RFC 1918 且无发布序号。
影响与触发条件：
API 21–23 下无互联网的本地 Wi-Fi 不触发 DefaultNetworkCallback；Ethernet 或隐式本地接口变更无法及时触发拓扑更新；两套快照模块对同一网络状态的“完整/有效”判据不一致。
证明等级：源码存在且机制对比已证明（32 上限淘汰仅在极端高频网络环境触发）。
置信度：高。
已证明 / 推断 / 未知区分：
已证明：回调注册过滤器范围、32 条目驱逐逻辑及两类 Snapshot 规则差异。
推断：真实设备同时存在 >32 个 Wi-Fi Network 实例的概率极低，属于边缘边界。
最小必要补证：提供 TrackingService.networkRefreshRunnable 与 buildNetworkSnapshot() 源码以确认双轨快照消费者如何交汇。
发现 F-11（严重程度：中）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 5283–5291, 12670–12769
观察到的事实（已证明）：
在 onDestroy() 摘录片段中（12670–12719）：
注释明确写明 WifiLock（12690–12691）与 WakeLock（12693–12694）由“report worker”在 finally 块中释放，Service.onDestroy() 故意不释放它们；
调用了 releaseLanMulticastLock()（12692），但该锁的获取条件与引用计数实现不在摘录中；
closeLanChatStoreAfterExecutors()（5283–5291）在有未终止 LanTransferTcpListener 时新建无上限追踪的守护线程 "LanTransfer-Store-Close" 执行异步关闭，无关闭完成等待或失败回退。
在 onTaskRemoved()（12722–12769）中，服务被用户在最近任务划掉时，立即同时调度：
策略 A：AlarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, ...) 精准唤醒拉起前台服务；
策略 B：JobScheduler（ID 10087，KeepAliveJobService）兜底延迟拉活。
影响与触发条件：
若 report worker 阻塞或异常退避延迟，即使 TrackingService 已进入 onDestroy()，WakeLock 与 WifiLock 仍将继续持有，造成不可预期的耗电与网络锁滞留。
onTaskRemoved() 双路精准唤醒拉活违背“被动/低唤醒/用户可控退出”原则，并在 Doze 环境下主动使用 setExactAndAllowWhileIdle(RTC_WAKEUP) 唤醒 CPU。
证明等级：源码存在且调用路径可见；实际唤醒与耗电影响因缺失真机遥测而属未量化。
置信度：高（对源码机制）；对能耗量级的量化评估属未知。
已证明 / 推断 / 未知区分：
已证明：onDestroy 不释放 WakeLock/WifiLock、onTaskRemoved 双路拉活调用。
未知：onDestroy 第 12670 行之前对执行器、lanPathReconcileFuture、Socket 与 LanPathLifecycle 的清理代码；report worker 内 WakeLock/WifiLock 实际超时与持有时长。
最小必要补证：提供 TrackingService 第 12550–12670 行及 report worker、releaseLanMulticastLock / acquireLanMulticastLock、KeepAliveJobService 完整源码。
第二段：调用链和 Listener / Lease / Socket 生命周期
2.1 可见主要调用链追踪
基于 TrackingService.network-path-excerpts.txt 与 11 个独立源文件，当前证据包内可追踪的调用链如下（未见体部分均标为**[包外未知]**）：

服务启动与观察者注册链：

TrackingService 启动序列（1178–1205）
→
→ registerNetworkCallback()（5355–5402：在 registrationGate.runIfOpen 内成对注册 DefaultNetworkCallback 与 WifiLanNetworkCallback，失败则调用 cleanupNetworkCallbacks 回滚）
→
→ registerLanHotspotStateReceiver()（5299–5353：注册 WIFI_AP_STATE_CHANGED 与 TETHER_STATE_CHANGED，若有粘性广播则写入 lanHotspotInterfaceRegistry.updateFromTetherState(sticky)）
→
→ 锁外 captureLanPathReconcileSnapshot(lanCm)（1196，内部调用 LanPathReconcileSnapshot.capture 
→
→ LanNetworkPath.enumerateLocalInterfaceCandidates 
→
→ LanPathSet.select）
→
→ reconcileLanPathSnapshot(initial, "service startup")（1197, 3381）
→
→ 更新 wifiLanFingerprint = initial.wifiFingerprint()（1198）
→
→ triggerRescueListener()（1205，[包外未知]）。
事件触发与防抖调度链：

Wi-Fi 回调路径：WifiLanNetworkCallback（12849–12882）
→
→ lanNetworkEventFilter.onAvailable / onLost / shouldRefreshForCapabilities / shouldRefreshForLinkProperties 
→
→ requestLanPathReconcile(reason)（1785）。
默认网络回调路径：DefaultNetworkCallback（12809–12847）
→
→ 无过滤直接调用 requestDefaultNetworkPathReconcile(reason)（1789）+ handler.postDelayed(networkRefreshRunnable, 800/1200/1500L)（5406 后体 [包外未知]）+ executeMaintenance("network-available-flush", s::flushPendingReports)（onAvailable 时）。
热点广播路径：lanHotspotStateReceiver.onReceive（5306–5327）
→
→ lanHotspotInterfaceRegistry.updateFromTetherState(intent) 
→
→ executeMaintenance("hotspot-path-refresh") 
→
→ 锁外 captureLanPathReconcileSnapshot(cm) 
→
→ reconcileLanPathSnapshot 
→
→ wakeAbsentPrimaryListenerAfterPathEvent(reason)（[包外未知]）。
发送侧被动校验路径：3156–3170 
→
→ buildWifiLanFingerprint(cm)（[包外未知]）
→
→ 若不等于 wifiLanFingerprint 则触发 requestLanPathReconcile("send-path-validation")。
防抖协调器：requestLanPathReconcile（1769–1800）定义了 100ms 防抖和最多 2 次 250ms 拒绝重试与 lanPathReconcileCoordinatorLock，但 1801 行之后的调度体与防抖执行器本身未摘录（[包外未知]）。
状态提交与计划投影链：

reconcileLanPathSnapshot(snapshot, reason)（3381–3455）：
获取 lanPathReconcileLock（3382）；
合并前后快照的 LanPathIdentity 为 affected 集合（3385–3389）；
调用 lanDispatchGate.withPathWrites(affected, () -> { ... })（3395–3398，LanDispatchGate 类定义 [包外未知]）：
执行 lanPathLifecycle.reconcileCompletePlan(paths.paths())（原子比对 snapshotFingerprint、分配新 LanPathVersion、对移除身份调用 generations.retire(identity) 递增保留代次）；
调用 revokeRetiredLanPathOwnerTokens(update[0].retiredVersions)（[包外未知]）；
置 lanChatPathPlanReady = true（3405）；
调用 projectLanChatListenerPathPlan(snapshot, paths)（3368–3379）
→
→ LanChatListenerPathPlan.from(...)，捕获异常后写入 lanChatListenerPathPlan = nextPlan（3415）；
调用 cleanupRetiredLanPathResources(update[0].retiredVersions)（3417，[包外未知]）；
3419–3443 行 [工具截断未知]；
若 paths.size() == 0（3445–3454）：若主监听路径退役或需重绑则调用 requestRescueListenerRestart(...)，并调用 reconcileLanChatSecondaryListeners(null)（[包外未知]）。
Transfer 路径选择链（独立于 Chat 计划的另一侧）：

selectLanTransferPath(cm)（2999–3032）
→
→ selectWifiLanNetwork(cm)（2922–2953，仅选单 Wi-Fi STA Network）+ LanTransferPathSelector（3012, 3023 引用，[包外未知]）。
enumerateUnrepresentedLanCandidates(cm)（3033–3055）：独立存在的另一份排除 Cellular/VPN 并枚举本地接口的代码，未经过 LanPathSet.select() 的重叠过滤与单候选约束。
2.2 Listener / Lease / Socket 生命周期与所有权分析
资源/原语	持有者/边界（已见证据）	创建/更新/撤销机制	证据状态与生命周期漏洞
LanPathLifecycle / LanPathGenerationRegistry	TrackingService 持有，lanPathReconcileLock + lanDispatchGate.withPathWrites 写入	按 snapshotFingerprint 幂等；移除的 LanPathIdentity 通过 retire() 递增并锁死旧 LanPathVersion	机制自洽但存在两项缺陷：1024 墓碑上限永不回收（F-06）；LOCAL_INTERFACE_CANDIDATE 重建不换代次（F-05）
主 Chat Listener (activeLanChatListenerInstance / rescueSocketRef)	rescueLock 保护引用；重启由 lanPathReconcileLock 串行化	retireActivePrimaryListenerForRestart()（3316–3335）使用 CAS 循环在 rescueLock 外调用 revokeLanChatListenerResource(observed) 并递增 lanSocketGeneration；关闭在 3349 执行	半可见：isCurrentLanChatSocket（3173–3177）校验 rescueSocketRef 与 lanSocketGeneration；但监听线程启动（triggerRescueListener）、Lease 撤销（revokeLanChatListenerLease）与 DatagramSocket 绑定/读循环均 [包外未知]
次级 Chat Listener（如 AP 候选监听）	lanChatListenerRuntime（类定义未见）	reconcileLanChatSecondaryListeners()（3346, 3451 调用）及 revokeAllLanPathResourceOwnersForService()（3284–3289）	未知为主：次级 Listener 的实际创建、Socket 绑定、SO_REUSEADDR/端口复用及并发接收分发全在包外
Transfer Listener / PairingHost / Discovery	lanTransferTcpListeners、lanTransferPairingControlHosts、lanTransferDiscoveries	撤销按 retired.contains(host.pathVersion()) 原子 remove 后在锁外调用 .close()（3260–3278）；销毁时撤销 pathOwner().revoke()（3290–3298）	部分可见：清理迭代与锁外 .close() 良好，但各组件自身 bindSocket/accept/超时/重传均 [包外未知]
NetworkCallback 句柄	TrackingService 
→
→ 失败时转交静态 NetworkCallbackCleanupOwner	cleanupNetworkCallbacks()（12795–12806）仅在确认注销成功后清零引用；失败则在主 Looper 按 {1s, 5s, 30s, 120s, 600s} 退避重试（12885–12943）	机制已证明：使用 WeakReference<TrackingService> 防止内存泄漏，但重试耗尽（5 次后）需等到进程退出或下一次 Service 注册触发 retryPendingNow()
第三段：测试充分性与五级证明等级
3.1 现有 6 个单元测试文件审计
测试文件	实际验证的能力	测试替身与局限性	未覆盖的关键风险场景
NetworkSnapshotProviderTest.java（见 1–156 行）	VPN 优先级、API 23+ 不跨接口借 IPv4、缺失 Caps/Links 判不完整、API 21 蜂窝/Wi-Fi 区别、shouldPublishNetworkSnapshot 序号闸门	全部使用 FakeReader 与 Robolectric ReflectionHelpers	多线程乱序调用与 TrackingService.networkRefreshRunnable 实际集成；与 LanPathReconcileSnapshot 的跨轨一致性
LanPathReconcileSnapshotTest.java（271 行）	单次捕获共享给 Chat/Transfer、API 21/22/20 边界、AP-only 返回 "NO_WIFI"、残缺 Wi-Fi 拒绝部分集合	FakeReader 直接注入 localCandidates 列表，未执行真实 NetworkInterface.getNetworkInterfaces()	TRANSPORT_ETHERNET 混入；纯 IPv6 Wi-Fi 阻断 AP；单网卡多 IPv4 冲突；并发系统变化导致的跨 IPC 撕裂
LanPathLifecycleTest.java（136 行）	仅快照变化保留 pathGeneration、路径移除退役与重现升代、非法/空计划处理、独立路径独立代次	全部输入仅使用 localInterfaceCandidate；仅测少数几个路径	ANDROID_NETWORK 累计 1024 次切换触发 IllegalStateException 死锁；多线程交错调用；AP 重建不换代次
LanNetworkEventFilterTest.java（见 1–145 行）	路由/地址变更识别、IPv6-only 变更过滤、onAvailable/onLost 幂等性（146–310 行未见）	仅直接实例化 LanNetworkEventFilter 调用方法	未经滤过的 DefaultNetworkCallback 回调风暴；MAX_TRACKED_NETWORKS = 32 驱逐后 onLost 失效
LanHotspotInterfaceRegistryTest.java（43 行）	TETHER_STATE_CHANGED 解析、activeArray 缺失时 fail-closed 及不可变快照	仅测内存 Registry 写入与读取	真实场景中没有任何生产代码读取该 Registry（F-02）；WIFI_AP_STATE_CHANGED 返回 false；LocalOnlyHotspot 缺失
LanPathCandidateAdmissionTest.java（40 行）	单对同网段 wlan0 + radio0 被重叠子网过滤器排除	仅 1 个正交最小用例	完全未测：2 个以上未代表候选共存导致静默清空 ap0（F-02）；STA+AP 同网段（如 192.168.43.x/24）误杀 AP（F-04）
3.2 五级证明等级矩阵
严格按照 TASKBOOK-L3-B01.md 第 5 节的五级标准（L1 源码存在 → L2 调用路径可见 → L3 机制闭环得到证明 → L4 测试得到证明 → L5 真机证据得到证明）：

关键机制 / 行为能力	最高已证明等级	具体判定依据与缺口说明
不可变快照与默认网络发布序号闸门（NetworkSnapshotProvider）	L4（测试得到证明）	源码完整且单元测试验证了字段与 shouldPublishNetworkSnapshot，但缺真机端到端证明（无 L5）
LanPathReconcileSnapshot 采集与 LanPathSet 准入	L4（测试得到证明，但存在已证实缺陷）	FakeReader 单测达到 L4，但在多未代表接口（F-02）、Ethernet/IPv6-only（F-03）、同网段 STA+AP（F-04）、无序号发布（F-01）上存在已证明的机制缺陷
LanPathLifecycle 与 LanPathGenerationRegistry 单线状态机	L4（测试得到证明，存在上限缺陷）	单线幂等与退役逻辑达到 L4，但 MAX_TRACKED_PATHS = 1024 永久死锁（F-06）与 AP 重建代次未更新（F-05）已被源码证明
LanHotspotInterfaceRegistry 写入与状态更新	L4（仅存储单元测），L2/L3 断裂	Registry 自身单测通过，但全包没有任何消费者读取 snapshot()，机制闭环不成立
TrackingService 调度/防抖与 reconcileLanPathSnapshot 协同	L2（调用路径部分可见）	1801+ 防抖调度体、3419–3443、下游 triggerRescueListener / reconcileLanChatSecondaryListeners 均缺失，无法证明 L3 闭环
Listener 实际 Socket 绑定（Network.bindSocket / 本地地址绑定）与路由可达性	L0–L1（极弱：仅见接口签名与注释，核心绑定代码缺失）	证据包中没有任何 DatagramSocket / ServerSocket 创建或 bindSocket 实现，完全未达到 L3/L4/L5
Hotspot 宿主/客户端双向发现、连接建立、消息往返与 ACK 连续性	L0（完全缺失）	02-discovery-listening、03-messaging-ack 与 04-integration-evidence 在本批次包中不存在
Android Doze / OEM 后台保活与近零能耗（near-zero energy）	L0（完全未证实，且源码存在反例）	无任何功耗/唤醒测量数据；且 onTaskRemoved 双路唤醒拉活与 onDestroy 不释锁构成负面风险线索
第四段：Hotspot 双向闭环和跨场景分析
4.1 Hotspot 双向发现与通信闭环审查
依据 TASKBOOK-L3-B01-B.md 第 3A 节逐项核验：

Hotspot/Tethering 宿主端能否发现客户端？（未证实，且存在前置阻塞缺陷）

已证明的阻塞点：即使仅检查路径基础层，宿主端开启热点时：
若设备同时有第二个未代表本地接口（如 rndis0、eth0、p2p0），LanPathSet.select() 会直接静默清除 ap0（有 STA 时）或整批抛异常（无 STA 时）（F-02）；
若设备开启 STA 且上游路由器与本机热点同属 192.168.43.0/24，overlapsSelectedSubnet() 会误杀 AP 路径（F-04）；
若广播早于 AP IPv4 分配到达、或注册广播被 OEM 限制，没有延迟补查机制（F-04）；
纯 AP 模式下发送侧校验第 3158–3160 行会因 "NO_WIFI" 返回 false（F-07）。
缺失证据：02-discovery-listening/ 不存在，无法证明热点宿主端是否发出了针对 AP 广播地址的探测包、是否绑定到正确源地址与网卡、能否接收客户端回包。
客户端能否发现宿主端？（未证实）

客户端连入他人热点时，系统将其表现为 TRANSPORT_WIFI（通常无 NET_CAPABILITY_INTERNET 或 VALIDATED）。WifiLanNetworkCallback 请求 TRANSPORT_WIFI 理论上可感知（但在 API 21–23 下 DefaultNetworkCallback 因要求 NET_CAPABILITY_INTERNET 不会触发）；若客户端同时开着蜂窝或 VPN，LanPathReconcileSnapshot.capture() 在蜂窝/VPN interfaceName 瞬时为空时会整批抛 IOException（F-03）。其余发现报文收发机制均不在包内。
双向连接、消息投递与返回/ACK 路径对称性（未证实）

03-messaging-ack/ 不存在。证据包仅能看到 LanNetworkPath 注释声明 "A candidate is diagnostic/discovery input only; it is NOT proof that sockets can be safely bound to that interface or that peers are reachable"（LanNetworkPath.java:16–18），而未见任何 Socket 路由绑定、入站连接来源网卡归属记录、或 ACK 返回路径选择代码。
特别注意（双向路径不对称隐患）：LanChatListenerPathPlan 为接收侧同时规划 primary 与 secondary（如同时含 wlan0 和 ap0），但 TrackingService 中的发送/传输选择器 selectWifiLanNetwork()（2922–2953）与 selectLanTransferPath()（2999–3001）只查找 TRANSPORT_WIFI 网络而完全不包含 LOCAL_INTERFACE_CANDIDATE！如果宿主端只通过 AP 接收入站请求、而发送/ACK 侧走 selectWifiLanNetwork() 或 buildWifiLanFingerprint()（3157），将导致接收路径在 AP、响应/发送路径找不到 Wi-Fi 或走错网卡（该跨模块错位风险由已见代码推断，完整发送调用链需补证 02/03 包）。
Tethering 与 LocalOnlyHotspot 的语义与限制（仅见部分被动处理，机制缺失）

registerLanHotspotStateReceiver()（5304–5305）仅监听系统热点与共享广播 WIFI_AP_STATE_CHANGED 和 TETHER_STATE_CHANGED。Android 8.0+ 的 WifiManager.startLocalOnlyHotspot() 通过 LocalOnlyHotspotCallback.onStarted(LocalOnlyHotspotReservation) 暴露，不保证发出 TETHER_STATE_CHANGED 或共享传统 AP 广播；当前代码中未见任何 LocalOnlyHotspotCallback 入口或触发路径。
4.2 跨场景 Network 归属与路径选择矩阵
场景	证据包代码实际表现（已证明/推断）	风险与结论
普通 Wi-Fi（有网 / 无网 captive）	isWifiLanNetwork 允许无互联网 Wi-Fi；API 24+ DefaultNetworkCallback 正常但 API 21–23 要求 NET_CAPABILITY_INTERNET；WifiLanNetworkCallback 可覆盖	仅单 Wi-Fi + RFC 1918 IPv4 时快照建模成立；路由与传输未证实
纯 IPv6 Wi-Fi	LanPathReconcileSnapshot.capture() 第 116–127 行因无 RFC 1918 IPv4 置 incomplete = true，整批抛 IOException（F-03）	已证明故障：不仅自身不可用，还连带阻断同机的热点 AP 路径
Mobile-only（无 Wi-Fi/AP）	Cellular 加入 excludedInterfaces，pathSet 为空（paths.size() == 0），3445–3454 重启并清空次级监听	正确排除蜂窝不进入 LAN 路径；但蜂窝属性变化仍触发 DefaultNetworkCallback 冗余调度（F-07）
VPN 开启（Wi-Fi 下行）	isWifiLanNetwork 排除了 TRANSPORT_VPN（即使底层含 TRANSPORT_WIFI），NetworkSnapshotProvider 识别 "VPN"；tun0 被排除	VPN 接口正确被排除在 LAN 之外；但若 VPN 的 interfaceName 瞬空会阻断全盘（F-03），且 VPN 下底层真实 Wi-Fi Network 仍独立在 getAllNetworks() 中作为 LAN 路径存在
Ethernet 有线接入	LanPathReconcileSnapshot.capture() 第 96–99 行跳过 TRANSPORT_ETHERNET（F-03）	已证明缺陷：丧失 Network 归属并混入本地接口候选枚举，触发 F-02 竞争
AP-only（无 STA）	若只有 1 个 ap0 则 LanChatListenerPathPlan.primary() 选为 ap0；但若有第 2 个非排除接口则整批抛异常（F-02），且发送侧 3158 遇 "NO_WIFI" 返回 false（F-07）	闭环断裂：本地发现候选准入脆弱且发送侧校验不兼容
STA + AP 共存（异网段 vs 同网段）	异网段且无其他未代表接口时可共存；同网段（如均为 192.168.43.x/24）被 overlapsSelectedSubnet 静默剔除（F-04）；有任意第 3 个本地接口（如 rndis0/eth0）时 eligibleCandidates.clear() 静默清空 ap0（F-02）	高风险失效：真机多接口共存极易静默丢失 AP 路径
AP 漫游 / 100ms 内快速重启	LOCAL_INTERFACE_CANDIDATE 身份无内核句柄，快速重启或漏广播期间不换 pathGeneration（F-05）；Wi-Fi STA 切换新 Network 累积满 1024 次永久卡死（F-06）	生命周期缺陷
Network == null / Network blocked	对 LOCAL_INTERFACE_CANDIDATE 允许 network == null，依赖“精准 IP 绑定”（见注释），无策略/防火墙检测；Network blocked 无对应处理证据	完全未证实：仅绑定本地 IP 不能绕过 Android 按 UID/Network 策略或系统路由表隔离
4.3 Peer 协同观察信息交换与本机决策边界（第 3C 节）
依据 TASKBOOK-L3-B01-B.md 第 3C 节，在当前仅持有 01-network-path/ 的证据边界下评估如下：

复用现有 Peer 通道 vs 独立系统：
现状边界：02-discovery-listening 与 03-messaging-ack 缺失，因此证据包不能证明当前 Peer 通信报文格式是否已预留扩展字段或可携带观察载荷。
架构边界：后续若需交换“对端观测到的可达地址/接口提示”，应当且仅应当复用现有 Peer 发现/控制通道，以轻量、版本化、只读的协同观察数据模型承载，严禁新建第二套传输系统或完整 Relay Runtime。
本机独立决策与安全降级边界（核心原则）：
远端报告属性：任何远端 Peer 发来的网络/地址观察信息，只能作为候选线索（advisory hint / 外部观察输入），绝对不得作为本机事实、认证凭据、授权令牌（对照 LanNetworkPath 与 LanPathIdentity Javadoc 原则），也不得直接驱动 LanPathLifecycle 状态变更或覆盖 ConnectivityManager 的 Network 归属。
统一汇总与防御边界：引入远端协同前必须预留统一汇总层：来源追踪（Peer ID + 接收链路 LanPathVersion）、去重与限流、TTL 时效过期（防止跨漫游陈旧地址误导）、冲突消歧、以及面对伪造/不可验证地址时的独立本机可达性验证与降权/拒绝边界（不得允许远端诱导本机向公网/VPN/蜂窝或非授权网段发起连接）。
当前阶段判定：鉴于基础快照原子性（F-01）、多接口消歧（F-02）、02/03 传输闭环与真机验证均尚未补齐，完整协同协议现阶段应当暂缓实现，仅保留清晰边界。
4.4 对原报告 F-01 至 F-05 的交叉复核
经对照 01-network-path/ 源码与全部单测，原归档发现 F-01 至 F-05 事实准确、证据充分、无冲突推翻项，予以全部保留且不作任何篡改。
补充跨场景关联说明（XREF-01）：原 F-02（多未代表接口清空候选）、F-03（单网络异常连坐整批）、F-04（广播缺失/同网段冲突）与新增 F-07（发送侧拒绝 NO_WIFI）在 Hotspot 跨场景下会产生叠加放大效应——在真机常见“Wi-Fi + 蜂窝 + USB/虚拟接口 + 热点 AP”四元共存态中，只要任一叠加条件触发，热点通路即从快照准入层或发送校验层被静默切断。
第五段：能耗与资源评估
严格按照 TASKBOOK-L3-B01.md 规则 8 与 TASKBOOK-L3-B01-A/B 能耗要求，将证据拆分为三类：

5.1 实测数据（Measurement / Proxy）
无任何实测数据：证据包中不存在电量测试、Battery Historian 报告、Wakeup 计数、CPU 占用时间、网络流量统计或真机热/功耗日志。
5.2 代码直接观察与推断（Code-Level Evidence & Inference）
正面节能设计（事件驱动倾向）：
核心协调未使用定时周期轮询（TrackingService.java:1767–1768, 5294, 5347–5349 显式禁止添加轮询回退）；
WifiLanNetworkCallback 结合 LanNetworkEventFilter 过滤了重复 onAvailable/onLost、IPv6-only LinkProperties 变更及无关 capabilities 波动，并设置 100ms 防抖窗口（1769），能有效抑制单纯 Wi-Fi 侧的无效全量枚举；
NetworkCallbackCleanupOwner 对注销失败的回调采用指数型有界退避重试（1s → 5s → 30s → 120s → 600s），上限 5 次不无限空转。
负面能耗与资源风险（已由代码观察到）：
DefaultNetworkCallback 绕过过滤器（F-07）：蜂窝/VPN 期间每次 RSSI、能力或 IPv6 属性变化都调度 requestDefaultNetworkPathReconcile 与 networkRefreshRunnable，可能引发不必要的线程唤醒与全网接口枚举（getAllNetworks() + NetworkInterface.getNetworkInterfaces()）；
onTaskRemoved 激进双路唤醒拉活（F-11）：使用 AlarmManager.setExactAndAllowWhileIdle(RTC_WAKEUP, ...) 与 JobScheduler 在用户划掉任务 2 秒内强行唤醒 CPU 并拉起前台服务；
WakeLock / WifiLock 不在 onDestroy 释放（F-11）：若 report worker 异常滞留，系统无线/CPU 唤醒锁将持续消耗电量；
LanPathGenerationRegistry 内存单调增长至 1024 墓碑（F-06）。
5.3 未知项（Unknown）
acquireLanMulticastLock() 的获取时机、持续时间与释放对称性（仅见 onDestroy 第 12692 行释放调用）；
LanNetworkPath / UDP 广播发送与 Discovery 监听的扫描/广播频率、重传间隔与空闲心跳策略；
requestLanPathReconcile（1801+）防抖合并及 networkRefreshRunnable 实际执行耗时；
Android Doze 模式下监听 Socket 保活与真实唤醒次数。
能耗最终合规声明：由于缺少任何电量、Wakeup 或网络流量实测与代理指标，near-zero energy 声明在本批次中完全未证实（UNVERIFIED）；且 onTaskRemoved 精准唤醒拉活与 DefaultNetworkCallback 无过滤调度对低功耗目标构成可见风险。

第六段：架构建议（分类）与最终结论
6.1 分级架构建议（严格按四级分类）
一、【采纳】（现有证据足以直接支持，边界清晰）
建议 ARCH-01：为 LanPathReconcileSnapshot 增加单调 captureSequence 并在 reconcileLanPathSnapshot 发布边界做防过期校验

依据：F-01（TrackingService:1196, 3381–3416, 5318；对照 NetworkSnapshotProvider.shouldPublishNetworkSnapshot()）。
受影响边界：LanPathReconcileSnapshot、TrackingService 快照捕获与 reconcileLanPathSnapshot() 出版临界区。
预期收益：彻底消除并发线程中慢捕获的旧拓扑覆盖新路径、错误退役当前有效 LanPathVersion 的竞态。
复杂度/成本：极低（原子递增长整型序号 + 1 次锁内版本比对）。
失败风险：需确保启动路径、热点回调与防抖任务共用同一递增序列源。
验收条件：多线程并发注入“先捕获后提交”与“后捕获先提交”序列的单测下，旧序列快照被确定性丢弃且 LanPathLifecycle.revision() 仅随最新序列推进。
建议 ARCH-02：重构 LanPathReconcileSnapshot 与 LanPathSet.select() 的多传输分类与多候选消歧逻辑

依据：F-02、F-03、F-04、F-09（LanPathReconcileSnapshot.java:96–131；LanPathSet.java:52–75；LanHotspotInterfaceRegistry.java）。
受影响边界：拓扑采集与路径准入层。
预期收益：(a) 显式处理 TRANSPORT_ETHERNET 等非 Wi-Fi 传输而非误混入本地候选；(b) 单网络缺乏 IPv4（如纯 IPv6 Wi-Fi）或某排除接口信息瞬空时降级跳过该单网而非全盘抛 IOException 阻断健康 AP/Wi-Fi；(c) 在 LanPathSet.select() 中显式消费 LanHotspotInterfaceRegistry.snapshot()（并校验独立子网）对多未代表候选消歧，不再因 rndis0/eth0 共存而静默清空 ap0；(d) 避免无热点时将孤立的 radio0/rndis0 误选为 primary()。
复杂度/成本：中等（纯状态计算层改造，无新增线程或锁）。
失败风险：过度放宽不完整网络检查可能导致残缺观察误发布——必须区分“可确定排除的无效网卡”与“未知归属（capabilities == null）网卡”（后者仍应保守处理）。
验收条件：新增覆盖“Wi-Fi + 热点 AP + rndis0/eth0”、“纯 IPv6 Wi-Fi + 热点 AP”、“无热点孤立 rndis0”的单元测试并全部通过。
建议 ARCH-03：修复 LanPathGenerationRegistry 墓碑上限永久锁死与 LOCAL_INTERFACE_CANDIDATE 重建识别

依据：F-05、F-06（LanPathGenerationRegistry.java:18, 59–86；LanPathIdentity.java）。
受影响边界：LanPathGenerationRegistry、LanPathLifecycle、TrackingService 错误恢复边界。
预期收益：消除 1024 次网络切换后的永久不可恢复协调失效。具体可为已确认无任何活跃 LanPathOwner 持有的已退役 ANDROID_NETWORK 墓碑建立基于全局/Epoch 单调最小代次水位或有界 LRU 回收（前提：确认包外 LanPathOwner/LanPathVersion 不会跨回收窗口重用旧句柄）；对于 LOCAL_INTERFACE_CANDIDATE，在接口地址变更或结合热点状态变化时触发显式 retire 升代。
复杂度/成本：低至中等。
失败风险：若仅简单删除 Map 键而不递增全局起始代次基线，同一 Network 对象意外复现时可能绕过防重用保护；因此建议回收时保留或提升最小全局 minNextGeneration 基线或确认 Android Network 对象不会复用同一旧 netId。
验收条件：连续模拟 2000+ 次独立 Network 交替上下线，生命周期协调保持可用且历史已退役 LanPathVersion.isCurrent() 恒返回 false。
建议 ARCH-04：统一 DefaultNetworkCallback 语义过滤、wifiLanFingerprint 同步边界与 lanChatPathPlanReady 发布一致性

依据：F-07、F-08（TrackingService:1198, 3156–3170, 3368–3417, 12809–12847）。
受影响边界：TrackingService 网络回调、发送侧路径校验、Chat 计划投影。
预期收益：抑制蜂窝/VPN 抖动引起的冗余唤醒与枚举；消除 wifiLanFingerprint 数据竞态，并将发送侧校验对纯 AP 模式（NO_WIFI）的兼容与 LanChatListenerPathPlan 对齐；仅当 projectLanChatListenerPathPlan 成功或明确处理 null 语义后再更新就绪标志；将阻塞性的 Socket.close() 移出 lanPathReconcileLock。
复杂度/成本：低至中等。
失败风险：发送侧若涉及 LanTransferPathSelector 与多路径策略，需连带核查其与 selectWifiLanNetwork() 的一致性。
验收条件：验证蜂窝 RSSI/IPv6 波动不触发 reconcile；纯 AP 模式下发送侧校验不再因 "NO_WIFI" 误拒。
二、【有条件采纳】（方向合理，但需前置补证或严格约束）
建议 ARCH-05：为热点激活与 IP 就绪竞争补充“有界事件驱动延迟复核”及 LocalOnlyHotspot 观察入口

依据：F-04（TrackingService:5299–5353）。
前置条件：必须先获取真机 OEM 热点从广播发出到内核分配 ap0 IPv4 地址的时间分布；且复核机制必须严格限制为单次/有限退避的防抖延时任务（如 1–2 次短延迟取消旧任务），严禁演变为持续定时轮询；同时评估 TetheringManager.TetheringEventCallback（API 30+）的适用性。
预期收益：解决“热点广播早于 DHCP/IP 就绪”及 LocalOnlyHotspot 漏观察问题。
验收条件：真机开启热点与 LocalOnlyHotspot 后在规定事件窗口内无需人工重启服务即可自动进入 LanPathSet。
建议 ARCH-06：在现有 Peer 通道上预留只读协同观察模型与统一汇总/降权接口（暂只定义边界不提前耦合路由）

依据：TASKBOOK-L3-B01-B 第 3C 节。
前置条件：必须先获取并完成 02-discovery-listening 与 03-messaging-ack 的完整审计，确认实际报文扩展能力与路径归属逻辑已修复。
受影响边界：Peer 控制消息载荷、本地观察汇总缓存（位于 LanPathLifecycle 之前，不得直接修改 LanPathLifecycle）。
约束与验收：远端观察信息必须带有来源标识、TTL、去重键，仅作候选提示，任何情况下不得覆盖本机 ConnectivityManager 验证与 LanDispatchGate 权限边界。
建议 ARCH-07：梳理 onDestroy() 对 WakeLock/WifiLock 的兜底超时边界及 onTaskRemoved() 拉活策略可控性

依据：F-11（TrackingService:12690–12694, 12722–12769）。
前置条件：先补齐 report worker 与 KeepAliveJobService 源码审计，明确产品对“用户划掉后台后是否必须 2 秒内自启动”的需求边界。
预期收益：避免异常挂起导致电池锁永久泄漏及非预期唤醒能耗。
三、【暂缓】（当前证据不足或实现过早）
建议 ARCH-08：暂缓实施基于协同信息的跨设备多路径自动调度与主动探测循环

依据：当前 02-discovery-listening、03-messaging-ack、04-integration-evidence 完全缺失，且本机单端多接口路径基座尚存 F-01~F-09 未解决。在基础 Socket 绑定与单跳双向闭环未被证明之前，构建复杂协同探测不仅缺乏验证基准，还必然增加唤醒与广播功耗。
建议 ARCH-09：暂缓重构 LanPathIdentity 以支持单物理接口多 RFC 1918 IPv4 并发绑定

依据：F-09 指出当前模型在单接口多 IPv4 时存在冲突，但真实 Android 设备 Wi-Fi/AP 接口普遍为单私网 IPv4，当前更紧迫的是先处理冲突时的安全降级（如确定性择一或明确日志告警而非崩溃整批快照），暂缓推翻整个 LanPathIdentity 键控架构。
四、【拒绝】（与证据、职责边界、安全性或低能耗原则冲突）
建议 ARCH-10：拒绝新增第二套独立传输系统或完整 Relay Runtime

依据：违反 TASKBOOK-L3-B01 与 TASKBOOK-L3-B01-B 明确约束；证据包尚不支持现有单套机制的跨场景闭环，另起炉灶会加倍引入状态分裂、锁复杂性与后台功耗。
建议 ARCH-11：拒绝使用周期性定时器轮询（Polling）接口替代事件驱动与 OEM 广播缺失回退

依据：违背低能耗原则，将直接产生持续空闲 CPU 唤醒；缺失热点事件只能通过有限事件触发/平台回调与显式退避复核解决。
建议 ARCH-12：拒绝以“单元测试通过”或“本地地址绑定成功”作为真机路由对称、Hotspot 双向闭环或 near-zero energy 的验收替代品

依据：LanNetworkPath.java 自身注释及 MANIFEST.md 均明确禁止此等推论；所有端到端交付必须有真机双向测试与功耗遥测支撑。
6.2 最终结论与最终置信度声明
总体架构评价：L3-B01 证据包展现了一套设计意图清晰、不可变快照与代次防重用理念较为先进的 LAN Network/Path 抽象层（尤其体现在 LanPathLifecycle、LanDispatchGate 思路、静态弱引用 NetworkCallbackCleanupOwner 与 LanNetworkEventFilter 上）。然而，由于系统调用非原子与锁外无序号发布（F-01）、多接口消歧误杀热点（F-02）、单网络异常连坐整批与忽略 Ethernet/IPv6（F-03）、热点时序与同网段冲突（F-04）、墓碑上限 1024 永久卡死（F-06）以及双轨回调/校验分裂（F-07、F-08），该基础层在复杂真机拓扑（STA+AP+多网卡、长驻运行、纯 AP）下存在高置信度的机制缺陷。
跨部分闭环判定：在当前证据边界下，Hotspot 宿主/客户端双向发现与通信闭环、真实 Socket 绑定与路由对称性、ACK/消息连续性、以及 near-zero energy 全部处于未证实（Unverified）状态，且已可确定存在多个阻碍闭环成立的前置路径层缺陷。
最终置信度声明：
对 01-network-path/ 源码内所定位的快照、分类、选择、生命周期及并发问题（F-01 至 F-11）：高置信度（直接基于包内可核验代码行与单元测试证据）；
对实际 Socket 路由、Discovery、Messaging/ACK 与真机能耗表现：证据不足 / 无法判定闭环成立（严格受限于 MANIFEST.md 包边界）。
第七段：最终完整性声明与待补证事项
7.1 报告完整性声明
已保留的前序内容（未重写/未修改）：原归档 GEMINI-OWN-PRIOR-OUTPUT.md 中的 1. 总体结论、2. 证据清单 与 3. 审计发现 F-01 至 F-05。
本次续写已完成章节：
原报告尚缺章节清单；
后续发现及证据（F-06 至 F-11）；
调用链和 Listener / Lease / Socket 生命周期；
测试充分性与五级证明等级；
Hotspot 双向闭环、跨场景分析、Peer 协同边界与交叉复核（XREF-01）；
能耗与资源评估（含 near-zero energy 未证实声明）；
分级架构建议（ARCH-01 至 ARCH-12）与最终结论及置信度声明。
尚未完成 / 受限于证据包边界而无法闭合的事项（待补证清单）：
补齐缺失子系统源码与测试：02-discovery-listening/、03-messaging-ack/、04-integration-evidence/（本批次 MANIFEST.md 未包含），以及直接引用的类定义 LanPathVersion、LanDispatchGate、LanChatListenerRuntime、LanChatListenerInstance、LanTransferPathSet、LanTransferPathSelector、LanTransferTcpListener、LanTransferPairingControlHost、LanTransferDiscovery、LanPathOwner、KeepAliveJobService。
补齐 TrackingService.java 未摘录与工具截断段：requestLanPathReconcile（1801+）、buildNetworkSnapshot、buildWifiLanFingerprint、3120–3155、3419–3443 截断行、triggerRescueListener、reconcileLanChatSecondaryListeners、wakeAbsentPrimaryListenerAfterPathEvent、revokeLanChatListenerLease/Resource、cleanupRetiredLanPathResources、onDestroy 12670 之前部分、MulticastLock/WakeLock/WifiLock 获取释放逻辑、以及工具 < 剥离区（如 LanPathSet.samePath 等）。
真机与实测证据：Android 多 OEM 真机下的 STA+AP（含同网段与异网段）、LocalOnlyHotspot、Ethernet、纯 IPv6 Wi-Fi、VPN、Doze 后台双向连通抓包/路由表验证与 Battery Historian / Wakeup 能耗测量。
交付状态：L3-B01-A 基础机制部分已完成（受限于 TrackingService 摘录边界）；L3-B01-B 跨场景与架构审计部分已完成当前证据包边界内全部输出，整体跨层端到端闭环因包外材料缺失标记为“待补证”。
