# Gemini 4 Hydrogen High 中间续写片段（未完）

归档说明：以下保留来源日志的对应行段原文，不合并、不改写、不替代此前归档。来源：`https://github.com/shua00/tempfs/blob/main/rz/1229/r3.log`；日志 SHA：`f414cb05cd6d62c0140c3cd1fa2f07734ce5efbd`；来源行：361–505。

---

gemini-4-hydrogen-high
3. 审计发现（续：F-06 至 F-13）
发现 F-06（严重程度：高）
证据文件与行号：
01-network-path/source/LanPathGenerationRegistry.java: 19, 35–44, 47–65, 84–89
01-network-path/source/LanPathLifecycle.java: 96–101, 107–117
01-network-path/source/LanPathIdentity.java: 18–20, 43–50
01-network-path/source/TrackingService.network-path-excerpts.txt: 3395–3403
观察到的事实：
已证明：
LanPathGenerationRegistry 定义硬上限 MAX_TRACKED_PATHS = 1024（19 行），且 retire(identity) 直接调用 advance(identity)（63–65 行），在 generations Map 中永久保留所有已退役 LanPathIdentity 作为墓碑（13–16 行注释亦确认设计意图如此），没有任何回收或淘汰机制。
对于 ANDROID_NETWORK，LanPathIdentity 包含运行时 Network 对象（LanPathIdentity.java:19, 47–49），而 Android 每次 Wi-Fi 重连、漫游或开关切换通常会分配新的 Network 实例（不同 netId），从而产生全新的 LanPathIdentity 键。
当 generations.size() + additions > 1024 时，LanPathLifecycle.reconcileCompletePlan() 抛出 IllegalStateException("Path Identity limit reached for this Service Epoch")（100–101 行）。
TrackingService.reconcileLanPathSnapshot() 在第 3395–3403 行通过 try { published = lanDispatchGate.withPathWrites(...); } catch (Exception failure) { return false; } 捕获并吞掉该异常，仅输出一条 FileLogger.logD 日志。
推断：在长生命周期前台/后台保活服务中，累计经历 1024 次 Wi-Fi/网络身份更替后，后续所有合法路径变化（包括连入新 Wi-Fi 或开启热点）都会在 reconcileCompletePlan() 阶段失败并返回 false，导致 lanPathLifecycle.currentSnapshot() 永久冻结在触顶前的旧快照，LAN 路径协调进入静默卡死状态直至进程重启。
未知：LanPathOwner 与 lanDispatchGate.withPathWrites 内部是否存在其他清理路径或服务自动重启阈值（包外缺失）。
影响：长驻服务在高频漫游或长期运行后，新路径无法发布、旧路径无法退役，LAN 发现与传输静默失效。
证明等级：源码存在 + 调用路径可见（长周期触顶卡死行为为机制推演，无长程测试/真机证据）。
置信度：高。
最小必要补证：补充 LanPathGenerationRegistry 达到 1024 墓碑后的单元测试及 TrackingService 在 reconcileCompletePlan 抛 IllegalStateException 后的恢复/降级路径代码。
发现 F-07（严重程度：高）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 2922–2961, 2999–3055, 3381–3434
01-network-path/source/LanPathReconcileSnapshot.java: 70–159
01-network-path/source/LanPathSet.java: 34–89
观察到的事实：
已证明：
证据包中存在两套相互独立的路径捕获与选择管线：
统一协调管线：captureLanPathReconcileSnapshot() -> LanPathReconcileSnapshot.capture() -> LanPathSet.select() -> reconcileLanPathSnapshot() -> 同步驱动 lanPathLifecycle、Chat 投影与 refreshLanTransferResources(snapshot, reason)（3381–3434 行）。
Transfer/直连查询管线：currentLanNetworkPath()（2956–2961 行）-> selectLanTransferPath(cm)（2999–3025 行）-> selectWifiLanNetwork(cm)（2922–2953 行）与 enumerateUnrepresentedLanCandidates(cm)（3033–3055 行）。
两套管线在关键边界语义不一致：
STA+AP 共存：selectLanTransferPath() 一旦找到任意 Wi-Fi Network（selected != null，3001–3019 行），直接返回该 Wi-Fi 的第一个可用私网 IPv4 并终止，完全不检查 enumerateUnrepresentedLanCandidates(cm)；而在 LanPathSet.select() 中，STA 与无重叠的 AP 候选是并发准入的（TrackingService:2987–2988 注释也强调 STA 与 AP 是并发路径）。
多 Wi-Fi 并发（无默认 Wi-Fi）：selectWifiLanNetwork() 直接抛出 IOException("Multiple non-default Wi-Fi networks...")（2947 行）；而 LanPathReconcileSnapshot 将其视为对 Transfer 完整可用（ambiguousWifiSelection = true，144–147 行）。
API 版本门槛：currentLanNetworkPath() 硬性要求 API 23+（2957–2958 行）；LanPathReconcileSnapshot.capture() 允许 API 21+（72 行）。
本地候选消歧：enumerateUnrepresentedLanCandidates()（3033–3055 行）仅排除 CELLULAR/VPN，既未做子网重叠过滤（overlapsSelectedSubnet），也未做多未代表接口数量校验（注释称交给 LanTransferPathSelector.select()）。
未知：LanTransferPathSelector.java 及所有调用 currentLanNetworkPath() 的真实调用点（如发现、配对、发送侧）均不在证据包内，无法确定上层业务究竟消费哪一条管线，也无法确定 LanTransferPathSelector 是否自行做了额外校验。
影响：若“listener, discovery and pairing”（2955 行注释）仍调用 currentLanNetworkPath()，则与 reconcileLanPathSnapshot() 维护的 LanPathLifecycle 视图产生分裂：在 STA+AP 共存时发现/配对可能看不见 AP 路径，在多 Wi-Fi 并发时被拒绝，在 API 21/22 上完全不可用。
证明等级：源码存在 + 调用路径可见（currentLanNetworkPath 到 selectLanTransferPath 可见，具体业务调用方缺失）。
置信度：高（双管线代码差异已证明；业务实际调用占比属未知）。
最小必要补证：提供 LanTransferPathSelector.java 以及 currentLanNetworkPath()、refreshLanTransferResources() 的全部调用点代码。
发现 F-08（严重程度：中高）
证据文件与行号：
01-network-path/source/LanPathReconcileSnapshot.java: 136–158, 181–186
01-network-path/source/LanChatListenerPathPlan.java: 37–79
01-network-path/source/TrackingService.network-path-excerpts.txt: 1196–1199, 3157–3169, 3368–3434, 5318–5320
观察到的事实：
已证明：
当设备存在多个 Wi-Fi 网络且默认网络不是其中之一（例如蜂窝为默认网络 + 双 Wi-Fi，或 API 21/22 双 Wi-Fi）时，LanPathReconcileSnapshot 设 ambiguousWifiSelection = true、preferredWifiNetwork = null、wifiFingerprint = "UNAVAILABLE"（140–155 行）。
进入 reconcileLanPathSnapshot() 后，第 3396 行先将包含所有路径的 paths 提交给 lanPathLifecycle.reconcileCompletePlan() 并设 lanChatPathPlanReady = true（3405 行）；随后第 3410 行调用 projectLanChatListenerPathPlan(snapshot, paths)（3368–3379 行）：若当前 lanChatListenerPathPlan 为 null（例如服务首次启动即处于双 Wi-Fi 态），或原 primary 已不在新 paths 中，该方法直接返回 null（3373–3376 行）。
于是第 3415 行将 lanChatListenerPathPlan 赋值为 null，即便此时 paths.size() >= 2 且存在有效本地路径。随后即便 reconcileLanChatListenerResources 或 refreshLanTransferResources 抛出异常被 catch 吞掉（3422–3432 行），reconcileLanPathSnapshot 仍返回 true（3433 行）。
服务启动路径（1197–1198 行）见到返回 true 后，将 wifiLanFingerprint 赋值为 initial.wifiFingerprint()，即 "UNAVAILABLE"；而发送校验片段（3158–3168 行）若读到 "UNAVAILABLE" 既直接返回 false，若新捕获有效指纹又与 "UNAVAILABLE" 不等从而触发重整。
推断：在双 Wi-Fi 无默认路由场景下启动服务（或旧主 Wi-Fi 掉线后仅剩两张非默认 Wi-Fi），LanPathLifecycle 已认为计划就绪，但 lanChatListenerPathPlan 为 null 会导致 Chat 监听计划丢失；且返回 true 可能掩盖资源协调失败。
未知：reconcileLanChatListenerResources()（3455 行之后）在 paths.size() > 0 && nextPlan == null 时的具体处理分支；wakeAbsentPrimaryListenerAfterPathEvent()（5320 行）的具体逻辑。
影响：生命周期状态（LanPathLifecycle）与 Chat 监听计划（lanChatListenerPathPlan）出现状态撕裂；调用方因收到 true 误判协调成功并污染 wifiLanFingerprint。
证明等级：源码存在 + 调用路径可见（3455 之后消费行为未知）。
置信度：高（代码控制流已证明；3455+ 下游影响部分未知）。
最小必要补证：补充 reconcileLanChatListenerResources() 完整实现（3455 行之后）及 wakeAbsentPrimaryListenerAfterPathEvent() 源码。
发现 F-09（严重程度：中）
证据文件与行号：
01-network-path/source/LanNetworkEventFilter.java: 21–24, 27–92, 94–134
01-network-path/source/TrackingService.network-path-excerpts.txt: 5374–5392, 12809–12882
观察到的事实：
已证明：
WifiLanNetworkCallback（12849–12882 行）将事件先经过 lanNetworkEventFilter 过滤再调用 requestLanPathReconcile()；但 DefaultNetworkCallback（12809–12847 行）完全不经过任何语义过滤器，其 onAvailable、onLost、onCapabilitiesChanged、onLinkPropertiesChanged 四类回调均无条件调用 requestDefaultNetworkPathReconcile() 并重排 networkRefreshRunnable（延迟 800ms / 1200ms / 1500ms）。当 Wi-Fi 是默认网络时，信号强度变化、Captive Portal/Validated 标记变化、纯 IPv6 地址/路由变化或 DNS 更新都会通过 DefaultNetworkCallback.onCapabilitiesChanged / onLinkPropertiesChanged 触发全量 LanPathReconcileSnapshot 请求，直接绕过 LanNetworkEventFilter（21–23 行注释宣称的去噪语义）。
LanNetworkEventFilter.onAvailable(network)（39–48 行）无条件写入 wifiLanMembership.put(network, Boolean.TRUE) 并返回 true。对于携带底层 TRANSPORT_WIFI 的 VPN 网络（注册过滤仅要求 .addTransportType(TRANSPORT_WIFI)，5388–5390 行），在 onCapabilitiesChanged 到达前会先触发一次无效或易产生抖动的协调。
LanNetworkEventFilter.trim()（122–134 行）分别在 wifiLanMembership 和 linkSnapshots 上独立检查 MAX_TRACKED_NETWORKS = 32 并按插入序淘汰旧键，但淘汰 wifiLanMembership 中的某 Network 时并不联动清理 linkSnapshots 中对应条目（反之亦然），且 LinkedHashMap 未开启按访问序（accessOrder），持续活跃的网络也可能因早期插入而在 32 个瞬时网络之后被淘汰，导致后续相同快照误判为“新网络”。
推断：当 Wi-Fi 作为系统默认网络且处于弱信号、双栈 IPv6 或企业网络频繁变更 DNS/Validated 状态时，能耗与无效接口枚举保护会被 DefaultNetworkCallback 削弱。
未知：requestLanPathReconcile / requestDefaultNetworkPathReconcile 在 1801 行之后是否对 defaultNetworkEvent 做了额外去抖合并或差异化处理（摘录截断于 1800 行）。
影响：回调风暴与高频能力/IPv6 变动下仍可能引发冗余协调与 NetworkInterface.getNetworkInterfaces() 枚举；32 上限淘汰策略可能导致活跃长连接缓存失效。
证明等级：源码存在 + 调用路径可见（1801+ 调度去抖体未知）。
置信度：高。
最小必要补证：提供 TrackingService 第 1801 行之后的 requestLanPathReconcile 实现，及真机/日志中的回调触发频次统计。
发现 F-10（严重程度：中高）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 3020–3023, 3173–3177, 3306–3360, 3441–3455
01-network-path/source/LanChatListenerPathPlan.java: 12–13, 37–88
01-network-path/source/LanNetworkPath.java: 18–22
观察到的事实：
已证明：
Primary Listener 同时受制于两套代次机制：lanSocketGeneration（全局重启自增计数，3176, 3327 行）与 LanChatListenerInstance.pathVersion（对应 LanPathLifecycle 的逻辑代次，3443–3444 行）。retireActivePrimaryListenerForRestart()（3316–3335 行）会递增 lanSocketGeneration 并清空 lanChatBoundWifiNetwork 与 rescueSocketBoundPath，却故意不推进 Path Generation（3306–3308 行注释）。
在 requestRescueListenerRestart()（3337–3360 行）中，关闭旧 Socket 与唤醒重启存在非对称分支（3347–3358 行）：仅当 oldSocket == null || oldSocket.isClosed() 时才调用 triggerRescueListener()；若 oldSocket 尚在打开状态，仅调用 oldSocket.close()，隐式依赖阻塞读线程在 SocketException 退出后自行重建。
LanChatListenerPathPlan.from()（56–65 行）在无 Wi-Fi 时将唯一的 LOCAL_INTERFACE_CANDIDATE（如 ap0）选为 primary()；当 Wi-Fi STA 随后接入时，ap0 变为 secondary()、wlan0 变为 primary()。此时 ap0 的 LanPathVersion 在 LanPathLifecycle 中仍然处于 isCurrent == true 状态（并未退役）。而在 reconcileLanChatListenerResources()（3441–3455 行）中，主监听器失效判定先看 activePrimaryPathMissing（检查 isCurrent(activePrimary.pathVersion)）。
LanNetworkPath（20–21 行）、LanChatListenerPathPlan（12–13 行）与 TrackingService（3021–3022 行）均确认：LOCAL_INTERFACE_CANDIDATE 没有 Android Network 对象，无法调用 Network.bindSocket()，只能依赖源 IPv4 地址绑定（source-address bind），OS 是否按该源接口实际路由出站与回包并未在路径层验证。
推断：当从“纯 AP（primary=ap0）”切换到“STA+AP 共存（primary=wlan0, secondary=ap0）”时，若 needsLocalPrimaryListenerRebind（实现未在摘录中）未显式对比 activePrimary 的身份与 nextPlan.primary().identity()，旧 primary 可能继续占用 ap0 而与 secondary listener 冲突或错过切主到 wlan0。
未知：triggerRescueListener()、needsLocalPrimaryListenerRebind()、reconcileLanChatSecondaryListeners()、UDP Socket bindSocket 与接收循环重试的完整代码均在摘录边界之外。
影响：Primary/Secondary 角色迁移时存在监听归属冲突风险；LOCAL_INTERFACE_CANDIDATE 仅凭本地地址绑定无法证明真实内核路由成立。
证明等级：源码存在 + 局部调用路径可见（triggerRescueListener 与真实 Socket 绑定逻辑缺失）。
置信度：中高（两套代次及 LOCAL_INTERFACE_CANDIDATE 无 Network.bindSocket 属已证明；角色切换冲突取决于缺失的 needsLocalPrimaryListenerRebind 实现，属推断/未知）。
最小必要补证：提供 triggerRescueListener()、needsLocalPrimaryListenerRebind()、reconcileLanChatSecondaryListeners()、revokeLanChatListenerResource() 及 Socket 绑定代码。
发现 F-11（严重程度：中）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 3150–3171
01-network-path/source/LanPathReconcileSnapshot.java: 154–156, 181–186
01-network-path/tests/LanPathReconcileSnapshotTest.java: 197–206
观察到的事实：
已证明：
第 3150–3171 行展示的发送侧路径校验逻辑：
API < 23（3150–3155 行）：强制要求默认活动网络 ConnectivityManager.getActiveNetworkInfo() 为已连接的 TYPE_WIFI 且存在非 255.255.255.255 的广播地址，否则返回 false。
API 23+（3156–3170 行）：调用 buildWifiLanFingerprint(cm)，只要返回值是 "NO_WIFI"、"ERROR" 或 "UNAVAILABLE" 即直接返回 false；若与缓存的 wifiLanFingerprint 不一致则调用 requestLanPathReconcile("send-path-validation") 并返回 false。
结合 LanPathReconcileSnapshotTest.java:206 与 LanPathReconcileSnapshot.java:154, 182，在纯热点 AP 模式（无 Wi-Fi STA 连接）下，wifiFingerprint() 为 "NO_WIFI"；在双 Wi-Fi 无默认路由模式下，wifiFingerprint() 为 "UNAVAILABLE"；在蜂窝为默认网络但 Wi-Fi STA 已连接时，API < 23 分支返回 false。
未知：第 3150 行之前的方法签名（被摘录边界截断）及该方法的上层调用方；未知上层发送方在收到 false 后是否会回退查询 LanPathLifecycle 或 currentLanNetworkPath()，还是直接中止发送/广播。
影响：若广播或消息发送前置守卫直接依赖该 3150–3171 校验函数，则在纯热点 AP 模式（无 STA）及多 Wi-Fi 并发场景下，本端发送/广播将被错误阻断。
证明等级：源码存在（调用方与方法头因摘录截断属未知）。
置信度：中（方法体内部对 "NO_WIFI"/"UNAVAILABLE" 返回 false 已证明；实际阻断范围取决于缺失的调用方逻辑）。
最小必要补证：提供 TrackingService.java 第 3120–3155 行完整方法签名及其全部调用方（含发送与广播入口）。
发现 F-12（严重程度：中）
证据文件与行号：
01-network-path/source/TrackingService.network-path-excerpts.txt: 1180–1188, 5300–5352, 5355–5402, 12670–12769, 12885–12951
观察到的事实：
已证明：
启动期严格依赖网络回调原子注册：1180–1185 行在 registerNetworkCallback() 后立即断言 networkCallbacksRegistered && networkCallback != null && wifiLanNetworkCallback != null，否则抛出 IllegalStateException 中止启动。而 registerNetworkCallback()（5363–5370 行）在 NetworkCallbackCleanupOwner.retryPendingNow() 或 cleanupNetworkCallbacks(cm) 返回 false 时会提前 return（不抛异常也不设标志位），此时启动流程会直接因 IllegalStateException 失败。
热点广播接收器注册与销毁跨线程同步不明确：registerLanHotspotStateReceiver() 在启动工作线程注册并写入 lanHotspotStateReceiver = receiver（5337 行），仅靠随后检查 if (serviceDestroyed) 回滚；onDestroy()（12686–12689 行）读取并置空 lanHotspotStateReceiver 时未见共享锁保护（字段是否 volatile 亦不可见）。
onTaskRemoved 双路高唤醒自救：12722–12769 行在任务被划掉时（10 分钟节流内首次），同时调度 AlarmManager.setExactAndAllowWhileIdle(RTC_WAKEUP, ...)（API 23+）与 JobScheduler（KeepAliveJobService ID 10087），注释标明延迟为 2 秒（taskRemovedRescueDelayMs）。
NetworkCallbackCleanupOwner 退避与长驻引用：注销回调失败时，在主线程 Handler 按 {1s, 5s, 30s, 120s, 600s} 重试（12889 行）；若 5 次均失败，静态 PENDING 列表将一直持有 ConnectivityManager 与 NetworkCallback 直至进程退出或下次服务启动调用 retryPendingNow()（12940–12941 行）。
未知：registrationGate 实现（同步还是异步）、lanHotspotStateReceiver/serviceDestroyed 修饰符、onDestroy 第 12670 行之前对线程池、lanPathReconcileFuture 与 Socket 的关闭顺序、KeepAliveJobService 实现及 taskRemovedRescueDelayMs 实际默认值。
影响：残留回调未清理时会导致新服务启动抛出 IllegalStateException；onTaskRemoved 在用户主动划掉任务后仍强制触发精确唤醒闹钟（RTC_WAKEUP），在 Doze 模式下产生额外唤醒开销并可能与 OEM 后台管控冲突。
证明等级：源码存在 + 局部调用路径可见。
置信度：高（对启动失败分支与 onTaskRemoved 唤醒策略属已证明；并发可见性属未知）。
最小必要补证：提供 TrackingService 字段声明区、registrationGate 实现、onDestroy 第 12550–12670 行及 KeepAliveJobService 源码。
发现 F-13（严重程度：高，证据缺口与测试充分性）
证据文件与行号：
01-network-path/tests/NetworkSnapshotProviderTest.java: 1–171
01-network-path/tests/LanPathReconcileSnapshotTest.java: 1–271
01-network-path/tests/LanPathLifecycleTest.java: 1–136
01-network-path/tests/LanNetworkEventFilterTest.java: 1–310
01-network-path/tests/LanHotspotInterfaceRegistryTest.java: 1–43
01-network-path/tests/LanPathCandidateAdmissionTest.java: 1–40
观察到的事实：
已证明：
全部 6 个测试文件均为 JVM/Robolectric 单元测试，依赖 FakeReader、ShadowNetwork.newInstance(...)、ReflectionHelpers 和内存对象构造；没有任何 Android Instrumentation 测试、真机测试、真实 NetworkInterface 枚举测试或真实 DatagramSocket/ServerSocket/Network.bindSocket() 测试。
TrackingService.network-path-excerpts.txt 中的任何方法（reconcileLanPathSnapshot、requestLanPathReconcile、selectLanTransferPath、registerLanHotspotStateReceiver、DefaultNetworkCallback、WifiLanNetworkCallback、NetworkCallbackCleanupOwner）在现有测试包中完全没有测试覆盖。
关键已发现缺陷路径均无负向/边界测试：LanPathGenerationRegistry 达到 1024 上限；LanPathSet.select() 在 eligibleCandidates.size() > 1 时的两种失败/静默丢弃分支；TRANSPORT_ETHERNET 混入；纯 IPv6 Wi-Fi 导致整批拒收；STA+AP 同网段碰撞；LanHotspotInterfaceRegistry 与 LanPathSet 集成；并发乱序捕获提交。
部分测试直接调用包内私有字符串测试桩（如 LanNetworkEventFilterTest 第 40–50、117–122、155–161 行直接传字符串给 shouldRefreshForLinkSnapshot()），未端到端经过 LinkProperties 转换逻辑。
影响：现有测试仅能证明内存数据结构的局部不变式与纯单线程状态机逻辑，无法证明系统真实拓扑采集、并发协调、Socket 绑定路由、Hotspot 双向发现或任何端到端交付稳定性。
证明等级：测试文件全量审阅已证明。
置信度：高。
最小必要补证：补充针对 LanPathSet 多候选边界、LanPathGenerationRegistry 上限、TrackingService 协调竞态的集成测试，以及真实 Android 设备上的多接口 Socket 绑定与通信验收测试。
4. 主要调用链与五级证明等级矩阵
4.1 证据包内可见的主要调用链追踪
服务启动与初始路径计划建立链：
TrackingService 启动工作线程（1175–1205）-> registerNetworkCallback()（1180, 5355–5402）注册 DefaultNetworkCallback 与 WifiLanNetworkCallback（若未注册成功则抛 IllegalStateException）-> registerLanHotspotStateReceiver()（1187, 5299–5353）注册热点广播并从 sticky Intent 更新 lanHotspotInterfaceRegistry -> 锁外调用 captureLanPathReconcileSnapshot(lanCm)（1196）-> 进入 reconcileLanPathSnapshot(initial, "service startup")（1197, 3381–3434）-> 若成功则更新 wifiLanFingerprint = initial.wifiFingerprint()（1198）-> triggerRescueListener()（1205，包外缺失）。
网络/热点事件驱动协调链：
Wi-Fi 回调支路：WifiLanNetworkCallback（12849–12882）->

