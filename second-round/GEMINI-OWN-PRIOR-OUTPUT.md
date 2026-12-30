# Gemini 第二轮原始输出（独立续写材料）

以下仅为 Gemini 在第二轮已提交的原始内容。新会话只提供本文件及原任务书/证据包，不提供其他模型报告。不得把本文件当作完整报告；当前断点为 F-05 之后。

L3-B01 独立审计报告：Android 局域网 Network / Path 基础
1. 总体结论
基于对 MANIFEST.md 所列证据包当前文件（11 个独立 Java 源文件、1 份 TrackingService.java 摘录及 6 个单元测试文件）的独立审查，关于本子系统的核心判断如下（明确区分已证明、推断与未知）：

不可变快照模型已实现，但跨系统调用捕获不具原子性，且发布边界缺少序号防过期机制（高置信度，已证明）

NetworkSnapshotProvider.Snapshot、LanNetworkPath、LanPathSet、LanPathReconcileSnapshot、LanPathLifecycle.Snapshot 与 LanChatListenerPathPlan 在构造完成后均具备字段与集合层面的不可变性。
然而，LanPathReconcileSnapshot.capture() 对 getAllNetworks()、getNetworkCapabilities()、getLinkProperties()、getActiveNetwork() 与 NetworkInterface.getNetworkInterfaces() 执行多次顺序非原子系统读取；同时 TrackingService 在 lanPathReconcileLock 锁外捕获快照（如 1196、5318），而 reconcileLanPathSnapshot()（3381–3416）没有任何 captureSequence 或单调版本校验（对比 NetworkSnapshotProvider.shouldPublishNetworkSnapshot()），存在后发起或慢执行的旧快照覆盖新拓扑并错误退役当前有效路径的风险。
多接口枚举、分类与并存准入存在明确缺陷，对 Ethernet、IPv6-only Wi-Fi 及多未代表接口处理不安全（高置信度，已证明）

LanPathReconcileSnapshot.capture() 仅将 WIFI && !VPN 视为 LAN 路径、将 CELLULAR || VPN 放入 excludedInterfaces，而将 TRANSPORT_ETHERNET 等其他 Network 类型直接跳过（96–99），导致 Ethernet 既不被视为 ANDROID_NETWORK，也不被排除，从而混入本地接口候选枚举。
任何缺少可用 RFC 1918 IPv4 的 Wi-Fi（如纯 IPv6 Wi-Fi）或缺少 interfaceName 的 Cellular/VPN 网络，都会使 incomplete = true 并整批抛出 IOException（103–131），阻塞健康路径（含热点 AP）的捕获。
在 LanPathSet.select() 中，当存在超过 1 个未被排除且不与已选子网重叠的本地候选接口（例如 ap0 与 rndis0/eth0/p2p0 共存）时：若无已选 Wi-Fi 则整批抛异常，若有已选 Wi-Fi 则直接 eligibleCandidates.clear()（65–69），静默丢弃热点 AP 路径；且全包代码中从未读取 LanHotspotInterfaceRegistry.snapshot() 用于消歧。
Path 生命周期与代次（Generation）模型在本地单线状态机内自洽，但存在墓碑无界增长与 AP 重建代次未更新两类漏洞（高置信度，已证明）

LanPathLifecycle.reconcileCompletePlan() 通过 snapshotFingerprint 实现等快照幂等，仅对移除的 LanPathIdentity 调用 retire()；但 LanPathGenerationRegistry 永不回收已退役 ANDROID_NETWORK 墓碑，到达 MAX_TRACKED_PATHS = 1024 后将永久抛出 IllegalStateException（LanPathGenerationRegistry.java:18, 80–86），导致长生命周期服务在 1024 次网络切换后 LAN 协调永久卡死。
LOCAL_INTERFACE_CANDIDATE 的 LanPathIdentity 不含任何内核句柄或实例标识（network == null），若 AP 接口在防抖窗口（100ms）内重启或因广播丢失而在两次完整快照间重建，旧 LanPathVersion 不会被退役。
Socket 绑定、真实路由、Hotspot 双向连通性、消息投递连续性及真机/近零能耗均未得到证明（高置信度，已证明存在证据缺口）

现有 6 个单元测试全部在 JVM/Robolectric 下运行，使用内存 FakeReader 或 ShadowNetwork，测试覆盖止步于快照组装、事件过滤和内存状态机，未提供任何真实 Socket 绑定、内核路由验证、Hotspot 宿主/客户端双向发现与返回路径对称性、ACK/Inbox/Outbox 连续性或真机/能耗测量证据。
2. 证据清单
2.1 实际审阅的文件
文件路径	类型	状态与备注
MANIFEST.md	清单说明	完整审阅
01-network-path/source/NetworkSnapshotProvider.java	实现源码	完整审阅（353 行）
01-network-path/source/LanNetworkPath.java	实现源码	完整审阅（148 行）
01-network-path/source/LanPathReconcileSnapshot.java	实现源码	完整审阅（205 行）
01-network-path/source/LanPathSet.java	实现源码	完整审阅（141 行）
01-network-path/source/LanPathValidator.java	实现源码	完整审阅（42 行）
01-network-path/source/LanPathLifecycle.java	实现源码	完整审阅（139 行）
01-network-path/source/LanPathGenerationRegistry.java	实现源码	完整审阅（95 行）
01-network-path/source/LanPathIdentity.java	实现源码	完整审阅（60 行）
01-network-path/source/LanChatListenerPathPlan.java	实现源码	完整审阅（104 行）
01-network-path/source/LanNetworkEventFilter.java	实现源码	完整审阅（140 行）
01-network-path/source/LanHotspotInterfaceRegistry.java	实现源码	完整审阅（31 行）
01-network-path/source/TrackingService.network-path-excerpts.txt	摘录源码	原文件 12,958 行；含 9 段摘录（925 行）。注：读取工具在第 3419–3443 行区间存在一次约 24 行的工具输出截断，其余片段均已完整读取
01-network-path/tests/NetworkSnapshotProviderTest.java	单元测试	读取第 1–156 行（第 157–171 行私有 helper 尾部被读取工具截断）
01-network-path/tests/LanPathReconcileSnapshotTest.java	单元测试	完整审阅（271 行）
01-network-path/tests/LanPathLifecycleTest.java	单元测试	完整审阅（136 行）
01-network-path/tests/LanNetworkEventFilterTest.java	单元测试	读取第 1–145 行（第 146–310 行被读取工具截断）
01-network-path/tests/LanHotspotInterfaceRegistryTest.java	单元测试	完整审阅（43 行）
01-network-path/tests/LanPathCandidateAdmissionTest.java	单元测试	完整审阅（40 行）
2.2 重要缺失材料（证据包边界之外）
被直接引用的缺失类定义：
LanPathVersion（被 LanPathLifecycle、LanPathGenerationRegistry、TrackingService 直接引用）
LanTransferPathSet（被 LanPathReconcileSnapshotTest.java:125 引用）
LanTransferPathSelector（被 TrackingService.network-path-excerpts.txt:3012, 3023 引用）
LanDispatchGate、LanChatListenerRuntime、LanChatListenerInstance、LanTransferTcpListener、LanTransferPairingControlHost、LanTransferDiscovery、LanPathOwner（均被 TrackingService 摘录引用）
KeepAliveJobService、ShadowNetworkFactory
TrackingService.java 未摘录的关键调用路径：
requestLanPathReconcile（1801 行之后）的调度、防抖执行器与快照捕获/重入实现；
buildNetworkSnapshot()、buildWifiLanFingerprint()、triggerRescueListener()、reconcileLanChatSecondaryListeners()、wakeAbsentPrimaryListenerAfterPathEvent()、revokeLanChatListenerLease()、revokeLanChatListenerResource()、revokeRetiredLanPathOwnerTokens()、cleanupRetiredLanPathResources()；
onDestroy() 第 12670 行之前对线程池、Socket 与 lanPathReconcileFuture 的销毁逻辑；
MulticastLock、WakeLock、WifiLock 的获取点及释放逻辑；
Socket 绑定（Network.bindSocket / DatagramSocket / ServerSocket）、UDP 广播/组播发送、消息收发与 ACK/Inbox/Outbox 处理实现。
运行与实测材料缺失：无 Android 真机集成测试结果、OEM 热点测试记录、抓包/路由表验证或功耗/唤醒遥测数据。
3. 审计发现
发现 F-01（严重程度：高）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 1196–1198, 3381–3416, 5318–5320
01-network-path/source/LanPathReconcileSnapshot.java: 78–156
对照：01-network-path/source/NetworkSnapshotProvider.java: 192–195
观察到的事实（已证明）：
在 TrackingService 启动路径（1196）和热点广播回调路径（5318）中，captureLanPathReconcileSnapshot(cm) 均在 synchronized (lanPathReconcileLock) 之外调用；随后进入 reconcileLanPathSnapshot(snapshot, reason)（3382）才获取 lanPathReconcileLock 并调用 lanPathLifecycle.reconcileCompletePlan(paths.paths())（3396）。
LanPathReconcileSnapshot 不包含任何单调捕获序号（captureSequence）或时钟/事件版本；reconcileLanPathSnapshot() 也不做与 NetworkSnapshotProvider.shouldPublishNetworkSnapshot() 等价的过期拒绝校验。
此外，LanPathReconcileSnapshot.capture()（78–150）内部通过多次独立 IPC/系统调用依次读取 allNetworks()、capabilities()、linkProperties()、activeNetwork() 及 localInterfaceCandidates()。
影响：
若后台线程 A（如服务启动或早期热点刷新）捕获了较旧的 snapshot_1，在进入 lanPathReconcileLock 前被线程 B 抢先提交了更新的 snapshot_2，线程 A 仍会将过期的 snapshot_1 提交为当前完整计划：不仅会错误撤销/退役 snapshot_2 新建的有效路径，还会错误重新准入已消失的旧路径（为其分配新代次）。
捕获期并发拓扑变化也可能导致 ConnectivityManager 与 NetworkInterface.getNetworkInterfaces() 看到跨时刻撕裂的接口地址。
置信度：高（调度器体 1801+ 是否持锁捕获属未知，但 1196 与 5318 锁外捕获及 LanPathReconcileSnapshot 无序号属已证明）。
发现 F-02（严重程度：高）
证据文件与行号：
01-network-path/source/LanPathSet.java: 52–75, 89–99
01-network-path/source/LanHotspotInterfaceRegistry.java: 11–31
01-network-path/source/TrackingService.network-path-excerpts.txt: 5309, 5336
观察到的事实（已证明）：
LanPathSet.select() 对通过校验且不被 excludedInterfaces/已选接口/已选子网覆盖的 localCandidates 收集到 eligibleCandidates 后（52–63）：当 eligibleCandidates.size() > 1 时，若 selected 为空则抛 IOException 拒绝全部路径；若 selected 非空则执行 eligibleCandidates.clear()（65–69），静默丢弃全部未代表候选接口。
LanHotspotInterfaceRegistry 仅在 TrackingService 第 5309 与 5336 行被写入，整个证据包中没有任何代码读取 lanHotspotInterfaceRegistry.snapshot()。
反之，当 selected 为空（Wi-Fi STA 未连接）且仅有 1 个非热点本地候选接口（例如模拟器 radio0、未以 Network 排除的以太网 eth0 或 USB tethering rndis0）处于 UP 且带 RFC 1918 IPv4 时，LanPathSet.select() 会直接将其作为唯一路径准入，LanChatListenerPathPlan 进而将其设为 primary()（LanChatListenerPathPlan.java:59）。
影响：
在 STA+AP 共存时，只要设备上同时存在第二个未代表接口（如 USB 共享网络 rndis0、蓝牙 bt-pan、Ethernet eth0、P2P 接口或虚拟网卡），热点 AP 路径会被无声清除，且无任何异常或降级告警。
在纯 AP 模式下存在任意第二个满足条件的本地接口时，热点发现直接失效；而无热点时孤立的 radio0/rndis0 等非 LAN 接口又可能被误当作 AP 准入。
置信度：高（已证明）。
发现 F-03（严重程度：高）
证据文件与行号：
01-network-path/source/LanPathReconcileSnapshot.java: 96–131
01-network-path/source/LanNetworkPath.java: 68–113
观察到的事实（已证明）：
LanPathReconcileSnapshot.capture() 第 96–99 行仅处理 wifi（TRANSPORT_WIFI && !TRANSPORT_VPN）和 excludedTransport（TRANSPORT_CELLULAR || TRANSPORT_VPN），其余传输类型（如 TRANSPORT_ETHERNET、TRANSPORT_BLUETOOTH、TRANSPORT_USB）直接 continue。
第 102–109 行要求所有 CELLULAR / VPN 网络必须具备非空 LinkProperties.getInterfaceName()，否则置 incomplete = true。
第 116–127 行要求每一个 wifi 网络都必须拥有至少一个满足 LanNetworkPath.isUsableLanIpv4()（即 Inet4Address.isSiteLocalAddress()，仅限 RFC 1918 私网段）的 LinkAddress，否则 foundIpv4 == false 导致 incomplete = true。
只要任一网络置 incomplete = true，第 130–131 行便整批抛出 IOException("Incomplete Network topology; refusing partial LAN Path Set")。
影响：
Ethernet 误分类/冲突：TRANSPORT_ETHERNET 未加入 ANDROID_NETWORK（丧失 Network.bindSocket 能力），也未加入 excludedInterfaces，其物理接口会被 enumerateLocalInterfaceCandidates() 当作未代表本地候选（与 AP 候选竞争并触发 F-02）。
单网络缺陷连坐全盘：若设备连接着纯 IPv6 Wi-Fi、使用 169.254.x.x 或公网/CGNAT IPv4 的 Wi-Fi、或者后台 Cellular/VPN 在切换瞬间 interfaceName 暂空，整个快照捕获失败，连带阻断完全正常的热点 AP 或第二张 Wi-Fi 网卡的路径协调。
置信度：高（已证明）。
发现 F-04（严重程度：高）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 3156–3170, 5299–5353
01-network-path/source/LanHotspotInterfaceRegistry.java: 15–26
01-network-path/source/LanPathSet.java: 59–61, 89–99
观察到的事实（已证明）：
TrackingService.registerLanHotspotStateReceiver() 注册了 WIFI_AP_STATE_CHANGED 和 TETHER_STATE_CHANGED 两个广播，并在 onReceive 中立即触发 executeMaintenance("hotspot-path-refresh", ...)，但：LanHotspotInterfaceRegistry.updateFromTetherState() 对 WIFI_AP_STATE_CHANGED 直接返回 false（LanHotspotInterfaceRegistry.java:16）；对 TETHER_STATE_CHANGED 仅记录 activeArray，无法区分 Wi-Fi AP 与 USB/BT tethering，也完全不覆盖 WifiManager.startLocalOnlyHotspot（LocalOnlyHotspotCallback）。
注册广播失败时（5346–5352）仅记录日志，无任何回退观察机制；广播到达后若热点接口尚未完成 DHCP/IPv4 地址配置（ip 尚未就绪），captureLanPathReconcileSnapshot 捕获不到该接口，且没有后续延迟重查或 TetheringManager 回调来补救。发送侧校验（3157–3169）也只检查 buildWifiLanFingerprint(cm)，不检查本地热点接口变化。
若设备同时开启 STA 与热点 AP，且两者子网重叠（例如 STA 连入上游手机热点 192.168.43.x/24，本机热点 AP 也分配了 192.168.43.1/24），LanPathSet.overlapsSelectedSubnet()（89–99）会将 AP 判定为重复接口并静默丢弃。
影响：
广播丢失、OEM 限制或“广播早于 AP IP 分配到达”时，热点路径长期缺失无法自愈；LocalOnlyHotspot 场景下缺乏触发入口；STA+AP 同网段碰撞时 AP 路径被错误屏蔽。
置信度：高（已证明；具体 OEM 时序差异范围属推断/依赖真机验证）。
发现 F-05（程度：中高）
证据文件与行号：
01-network-path/source/LanPathIdentity.java: 18–33
01-network-path/source/LanPathLifecycle.java: 87–90, 106–114
01-network-path/source/TrackingService.network-path-excerpts.txt: 1769
观察到的事实（已证明）：
对于 ANDROID_NETWORK，LanPathIdentity 包含系统分配的 Network 对象（每次重连通常获得新 netId）；而对于 LOCAL_INTERFACE_CANDIDATE，network 恒为 null，其身份仅由 (LOCAL_INTERFACE_CANDIDATE, null, interfaceName) 构成。
若某个 AP 接口（如 ap0）在关闭后迅速重新开启（例如在 100ms 防抖窗口内、或因遗漏广播导致期间未执行一次空过渡的 reconcile），两次快照均包含 "ap0"，LanPathLifecycle 即使发现 IP/子网已变更，也仅视为快照变更（snapshotOnlyChange），保留原 pathGeneration 而不退役旧 LanPathVersion。
影响：
持有旧 AP 实例 LanPathVersion 的监听或传输资源在接口实际上已重建（甚至地址变更）后仍通过 isCurrent() 校验，无法保证物理链路生命周期与逻辑代次严格对齐。
置信度：高（逻辑已证明；实际发生概率取决于防抖与广播时序，属推断）。
