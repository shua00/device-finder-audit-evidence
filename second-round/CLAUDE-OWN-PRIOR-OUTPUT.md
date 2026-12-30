# Claude 第二轮原始输出（完整日志可见部分）

来源：`shua00/tempfs/rz/1229/r3.log` 当前读取版本。以下保留 Claude 标记之后的全部原始内容，不做删节或改写。注意：原日志本身在 B-003 之后结束，因此这只是当前日志中可见的完整部分，不代表 Claude 的第二轮报告已经完成。

claude-sonnet-5.6
L3-B01 独立审计报告：Android 局域网 Network / Path 基础
审计方式：只做静态审查。我没有运行测试、编译或真机验证，没有修改代码，没有访问 Git 历史或其他仓库，也没有做网络搜索。证据文件仅原样下载到沙箱临时目录 /tmp 用于编号和检索。任务书禁止改代码，所以本次没有生成网站，也没有运行 npm run build。

引用约定

简写的 .java 文件名指 01-network-path/source/ 或 tests/ 下的同名文件。
TS:n 指 source/TrackingService.network-path-excerpts.txt 中标注的原文件行号。
【已证明】表示可由给出的代码直接推出；【推断】表示依赖 Android 平台知识或未提供的代码；【未知】表示证据不足。
平台知识来自我的背景知识，本次未核实，不属于包内证据。
1. 总体结论
Path 模型和生命周期的基本结构可见。 路径对象不可变，LanPathLifecycle 用单一同步方法提交，退役的代次不会复用。置信度：高。
“完整快照、失败即保留旧计划”的策略有严重副作用。 一些合法拓扑会让整次采集持续抛异常，例如某个 Wi-Fi 没有私网 IPv4，或同一接口有两个私网 IPv4。此时已消失的路径也不会退役。置信度：函数级行为高，真实设备出现频率未知。
候选接口处理有缺陷。 Ethernet 会被当作“未表示接口”。出现第二个候选时，已准入的热点路径会被静默退役。置信度：高。
提交边界没有过期快照防护。 置信度：机制缺失高，实际能否交错触发中等。
热点双向发现、连接、返回路径对称性、实际 Socket 路由和近零能耗，均未得到证明。 置信度：高。
2. 证据清单
已审阅（18 个证据文件加 MANIFEST.md、任务书）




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


claude-sonnet-5.6
L3-B01 第二轮审计报告（续篇）
续篇说明

从“2. 证据清单”标题之后续写，前文未改动。
本次从您链接所在的证据仓库下载了任务书（总说明、A、B）、MANIFEST 和 18 个证据文件。
我在根目录列表里看到了报告台账文件名和 second-round/ 目录。除您指定的那一个文件外，没有打开其中任何内容。
没有做网络搜索，没有访问外部源码仓库或 Git 历史，没有运行测试或编译。
任务书禁止改代码，所以没有生成网站，也没有运行 npm run build。
2. 证据清单（续）
源码（01-network-path/source/，11 个 Java 文件）

简称	文件
NSP	NetworkSnapshotProvider.java
RS	LanPathReconcileSnapshot.java
PathSet	LanPathSet.java
Validator	LanPathValidator.java
LNP	LanNetworkPath.java
Identity	LanPathIdentity.java
PL	LanPathLifecycle.java
Registry	LanPathGenerationRegistry.java
Plan	LanChatListenerPathPlan.java
Filter	LanNetworkEventFilter.java
HotspotReg	LanHotspotInterfaceRegistry.java
另有

摘录 1 个：TrackingService.network-path-excerpts.txt（记作 TS）。
测试 6 个，共 35 个 @Test：Provider 6、ReconcileSnapshot 8、Lifecycle 7、EventFilter 11、HotspotRegistry 2、CandidateAdmission 1。
缺失材料

B 任务书列出的 02-discovery-listening/、03-messaging-ack/、04-integration-evidence/ 不在 MANIFEST，也不在仓库根目录。
LanDispatchGate、LanTransferPathSet、LanTransferPathSelector、各 Listener/Lease/Discovery 类没有提供。
buildWifiLanFingerprint、cleanupRetiredLanPathResources 开头、refreshLanTransferResources 没有提供。
reconcile 协调器在 TS:1800 之后的部分没有提供。
reconcileLanChatListenerResources 在 TS:3455 之后的部分没有提供。
证据处理备注：TS 文件头含一个上游 blob 标识，而 MANIFEST 声明已省略此类信息。我没有使用它，建议清理证据包。

证明等级：L1 源码存在；L2 调用路径可见；L3 机制闭环得到证明；L4 测试得到证明；L5 真机得到证明。本包没有任何 L5 证据。测试我只阅读过，所以下文的 L4 指“有对应断言”，不代表我确认它能通过。

3. Network/Path 概念边界
概念	实现	评价
观察快照	NSP.Snapshot（默认网络）；RS（LAN 路径全集）	两条独立管线，字段不可变。多次 IPC 读取，不是系统级原子快照
Path	LNP，分 ANDROID_NETWORK 和本地接口候选两类	类型边界清楚
身份	kind + Network + 接口名（LNP:119-121）	不含地址，见 A-009
代次	Service Epoch + 身份 + Generation	只在身份退役时推进，与 Socket 重启计数分开（TS:3305-3310）
校验	Validator	只校验字段形状，不证明可达
Endpoint / Peer	本包未见	未知
LNP:16-22 写明候选只是诊断和发现输入，不证明可以安全绑定。但 Plan:64 在没有 Network 路径时会把候选选为 primary。Plan:10-13 的补偿条件是精确地址 bind 必须成功。bind 成功仍不等于路由成立。

4. 快照、reconcile 与 Generation 发现
A-001｜高｜单个 Network 不完整会阻止全部收敛
证据：RS:85-92、101-132；LNP:108-112；TS:3399-3403、5321-5324。
事实：任一 Network 为 null 或缺 capabilities，任一 Wi-Fi 缺 LinkProperties 或私网 IPv4，任一蜂窝/VPN 缺接口名，整次 capture 都会抛异常。
影响与触发：例如附加 Wi-Fi 只有公网 IPv4 或 IPv6。状态持续时，新路径无法加入，已消失的路径无法退役。
证明：L2；“不完整即抛出”另有 L4（两个测试，ReconcileSnapshotTest:212-228、251-269）。
置信度：行为高；现场频率未知。
已证明：抛出且不提交。推断：旧资源继续保留。未知：协调器是否重试。
补证：协调器后半段；IPv6-only 与公网 IPv4 Wi-Fi 的用例。
A-002｜高｜同一接口多个私网 IPv4 导致整体失败
证据：RS:118-127；PathSet:46-49、114-123。
事实：每个地址生成一条路径，但身份相同、地址不同，因此 select 抛出 Conflicting。
影响：后果同 A-001。候选侧同一接口有两个地址时，会被计为两个候选（PathSet:69-73）。
证明：L2。置信度：高。
已证明：函数行为。未知：真实设备出现频率。
补证：双地址用例。
A-003｜高｜第二个候选使已准入的热点路径静默退役
证据：PathSet:55-73；TS:3396-3397。
事实：合格候选超过 1 个时，若已有 Network 路径就清空全部候选；若没有则抛异常。
影响与触发：STA+AP 时再出现 USB 共享等第二个接口，AP 路径被退役，且没有错误信号。仅热点时出现两个候选，则整次失败。
证明：L2，无测试。置信度：高。
已证明：函数行为与退役链路。未知：各设备实际暴露几个接口。
补证：多候选用例；热点宿主的接口枚举记录。
A-004｜中｜Ethernet 等传输被当作“未表示接口”
证据：RS:94-97；PathSet:55-81；TS:3042-3054。
事实：既非 Wi-Fi、也非蜂窝或 VPN 的 Network 直接 continue，接口既不算已表示，也不进排除集。
影响：可能以无 Network 归属的候选身份被准入，或与热点接口一起触发 A-003。
证明：L2。置信度：高。
已证明：分类结果。推断：Ethernet 接口会出现在 NetworkInterface 枚举中。
补证：Ethernet 单独存在、与热点共存两个用例。
A-005｜中｜子网重叠规则取较短前缀，可能吞掉真实热点
证据：PathSet:91-107。
事实：按双方较短的前缀比较。Wi-Fi 为 10.0.0.0/8 时，任何 10.x 的 AP 候选都会被丢弃。STA 与 AP 恰好同网段时也一样。
影响：热点侧没有监听路径。
证明：L2；同 /24 去重有 L4（CandidateAdmissionTest:23-39）。
置信度：行为高；触发频率低到中（推断）。
未知：同网段时系统实际路由。
补证：前缀不对称用例。
A-006｜低｜候选缺少匹配的广播地址即被静默丢弃
证据：LNP:86-90；Validator:18-24；PathSet:58。
事实：getBroadcast() 为 null、与计算值不符或前缀大于 30 时，候选直接跳过，无日志。
影响：部分 AP 接口可能消失。
证明：L2。置信度：行为高；频率未知。
补证：真机接口属性记录。
A-007｜高（严重度）｜提交边界没有过期快照防护
证据：PL:72-123；TS:1196-1197、5318-5319、3382。
事实：采集在锁外进行，提交时不比较序号或采集时间。热点广播和启动路径直接调用提交，不经协调器。
影响与触发：较旧快照后提交时，可能退役仍有效的路径，或让已消失的路径以新代次重新出现。旧令牌本身不会复活。
对照：NSP:234-237 有 captureSequence 守卫，但属于另一条默认网络管线。
证明：L2（缺失可见）。置信度：机制缺失高；交错能否发生中等。
已证明：提交时无序号参数。推断：维护任务可能并发。未知：executeMaintenance 的线程模型、协调器采集位置。
补证：执行器实现；乱序提交测试。
A-008｜中｜提交后的失败没有可靠补偿
证据：TS:3395-3404、3417-3433；PL:92-94。
事实：reconcileCompletePlan 之后的撤销若抛异常，方法返回 false，但生命周期已经更新。下游清理各自吞掉异常。下一次相同指纹的提交返回空的 retiredVersions。
影响：退役资源的清理清单丢失，可能泄漏监听器或线程。聊天监听器每次仍会重新 reconcile，可能部分自愈。
证明：L2。置信度：结构高；实际抛出概率未知。
已证明：清单不持久。未知：闸门内部实现、下游是否自行按代次扫描。
补证：LanDispatchGate 与清理函数全文；故障注入测试。
A-009｜中｜地址变化不推进代次，也不在提交边界撤销
证据：LNP:114-121；PL:93-106；TS:3397、3417；LifecycleTest:18-36。
事实：同接口换地址时代次不变，retiredVersions 为空。测试固定了这一行为。
影响：绑定旧地址的资源仍持有“当前”令牌，只能依靠下游按快照指纹重建。
证明：身份保持有 L4；资源重建只到 L1/L2。置信度：事实高；缺陷判断低到中。
已证明：提交边界不撤销。未知：下游是否重绑。
补证：资源 reconcile 全文；DHCP 换址的 Socket 级测试。
A-010｜低｜1024 身份上限耗尽后，退役也会被阻塞
证据：Registry:19、47-60、84；PL:96-101。
事实：墓碑不回收。新身份超限时整次提交抛异常，其中本应执行的退役也不发生。
影响：长期频繁重连（每次是新的 Network 对象）的服务，需要重启才能恢复。
证明：L2。置信度：机制高；实际达到上限的可能性低（推断）。
补证：上限场景测试。
5. Listener/Lease/Socket 生命周期与调用链
主要调用链
text

触发
 ├ 启动                TS:1192-1198（直接提交）
 ├ 热点/共享广播       TS:5306-5326（维护任务，直接提交）
 ├ 默认网络回调        TS:12812-12846 → requestDefaultNetworkPathReconcile
 └ Wi-Fi 回调 + Filter TS:12852-12881 → requestLanPathReconcile
                        TS:1785-1800 →〔协调器后半段缺失〕

capture TS:2990-2993 → RS:49-165 → PathSet.select RS:153
  → reconcileLanPathSnapshot TS:3381-3435
     ├ 写闸门：PL 提交 + 撤销退役 owner  TS:3395-3398
     ├ Chat 投影                         TS:3408-3415
     ├ 退役资源清理                      TS:3417
     ├ Chat 监听器                       TS:3422（3455 后缺失）
     └ Transfer 刷新                     TS:3428（实现缺失）
代码中可见的正面机制
均为 L2；闭环依赖缺失类，未达 L3。

计划提交只有一个 synchronized 入口（PL:72）。
提交和撤销放在路径写闸门内（TS:3395-3398）。
资源先从 Map 中按“键 + 值”移除，再关闭（TS:3260-3277）。
primary 重启使用比较重试循环，Socket 关闭不在 rescueLock 内（TS:3316-3359）。
网络回调弱引用 Service；注销失败交给有限退避的进程级持有者（TS:12809-12811、12885-12943）。
热点接收器处理了注册与销毁的窄竞态（TS:5338-5343）。
可见的锁顺序为 lanPathReconcileLock → 写闸门 → 生命周期监视器或 rescueLock。缺少闸门和监听器实现，无法证明没有死锁。

A-011｜中｜两套路径选择规则不一致
证据：TS:2922-2953、2999-3025、3033-3055；对照 RS:84-153。
事实：
selectLanTransferPath 取第一个私网 IPv4，RS 对多地址则整体失败。
只要已找到某个 Wi-Fi，它会忽略其他缺 capabilities 的 Network，RS 则抛出。
它要求 API 23，RS 要求 API 21。
它的候选过滤不含 PathSet 的地址和子网去重，后续是否去重取决于缺失的 Selector。
影响：可能选出不在生命周期计划内的路径。
证明：分歧到 L1/L2。置信度：分歧高；影响未知。
未知：currentLanNetworkPath 的调用者。
补证：调用点与 LanTransferPathSelector。
A-012｜低｜多个非默认 Wi-Fi 且无旧 primary 时，Chat 没有计划
证据：RS:139-149；TS:3370-3377。
事实：投影返回 null，而 Transfer 仍消费全部路径。这看起来是刻意的 fail-closed。
影响：Chat 可能没有监听。
证明：快照歧义有 L4；投影到监听器只有 L2。置信度：中。
未知：null 计划在 TS:3455 之后如何处理。
A-013｜低｜Wi-Fi 指纹语义可能不一致
证据：RS:181-198；Filter:94-119；TS:1197-1198、3157-3169。
事实：RS 指纹包含全部地址和路由（含 IPv6），Filter 只看 IPv4。发送校验拿 RS 指纹与 buildWifiLanFingerprint 的结果比较，而后者未提供。
影响：若两者格式不同，发送校验会持续返回 false 并反复请求 reconcile。
证明：L1。置信度：低。这是待核项，不能认定为缺陷。
补证：buildWifiLanFingerprint 全文。
6. 测试充分性与证明等级
行为	最高等级	测试实际证明	主要缺口
默认网络快照	L4（部分）	假 Reader 下的 VPN、缺失字段、API 21/22	发布守卫只测了纯谓词，没测并发
LAN 快照采集	L4（部分）	单次枚举、蜂窝排除、不完整即抛	多地址、Ethernet、VPN、多候选
候选选择	L4（很窄）	同网段去重、单 AP	歧义清空、前缀不对称
生命周期与代次	L4	退役、重现、重复身份拒绝	乱序快照、1024 上限、并发
事件过滤	L4	去重与乱序丢失	大量走字符串接缝；默认网络回调不经过它
热点注册表	L4（自洽）	解析自己约定的键	未验证平台键名，见 B-002
提交闸门、撤销、清理	L2	无	失败回滚、重入、销毁竞态
Listener/Socket 路由	L1–L2	无	全部
热点双向、ACK	无	无	全部
两点说明：

ReconcileSnapshotTest:135-145 断言 Chat 与 Transfer 共享同一批对象。这是实现细节，不证明任一方能收发。
6 个测试文件都没有建立 Socket 或发送数据。
7. 能耗与资源
A-014｜中｜默认网络回调绕过语义过滤
证据：TS:12831-12845、12866-12881、1769。
事实：默认网络的每次 capabilities 或链路变化都请求 reconcile，并排一个网络刷新任务。只有 Wi-Fi 回调经过 Filter。
影响：蜂窝信号等变化可能引起重复的 Network 和接口枚举。100ms 去抖能合并突发，但压不住低频持续事件。
证明：L2。置信度：路径高；唤醒成本低到中。
推断：capabilities 回调会随信号强度触发。未知：协调器是否做指纹短路（采集发生在比较之前的可能性较高）。
补证：一段时间内的回调、采集次数和耗电记录。
分类结论
类别	内容
实测	无
代码事实	摘录中未见周期轮询路径状态。重试有上限（TS:1770-1771、12889）。Filter 缓存上限 32（Filter:27）
代码事实	热点广播不去抖，每次完整采集（TS:5307-5325）
代码事实	销毁时释放 Multicast Lock（TS:12692）
相邻事项	划掉任务后设置 RTC_WAKEUP 精确闹钟和 Job，有 10 分钟节流（TS:12727-12768）
未知	Multicast Lock 的获取点和持有时长、接收循环、扫描与广播频率、空闲 CPU
near-zero energy：未证实。

8. A 部分发现索引
编号	严重度	摘要
A-001	高	单点不完整阻止全部收敛
A-002	高	同接口多 IPv4 导致失败
A-003	高	多候选使热点路径静默退役
A-004	中	Ethernet 误归为未表示接口
A-005	中	短前缀重叠吞掉热点
A-006	低	广播地址不符静默丢弃
A-007	高	无过期快照防护
A-008	中	提交后失败无可靠补偿
A-009	中	换址不撤销
A-010	低	身份上限阻塞提交
A-011	中	两套选择规则分歧
A-012	低	Wi-Fi 歧义时 Chat 无计划
A-013	低	指纹语义待核
A-014	中	默认回调未过滤
9. B 部分：Hotspot 双向闭环
环节	现有证据	结论
宿主识别本机 AP 接口	单一候选可进入计划（L4，仅快照层）	条件性成立，受 A-003/005/006 限制
客户端识别本机 Wi-Fi 路径	走常规 Network 路径	只有本机路径，不等于发现宿主
宿主发现客户端	无发现实现	未证实
客户端发现宿主	无发现实现	未证实
双向建连	无	未证实
投递与 ACK 返回	无	未证实
B-001｜高（产品结论层面）｜热点双向通信没有任何端到端证据
证据：MANIFEST“can and cannot prove”一节；TS:3267-3277、3296-3298 只显示 Discovery 对象的撤销和关闭。
事实：包内没有发现、握手、消息或 ACK 的实现和测试。
影响：不能宣称热点可用。
证明：相关资源类仅有引用（L1/L2）。置信度：高。
已证明：证据缺失。未知：机制是否在包外存在。
补证：02–04 材料；双机（宿主、客户端各发起一次）收发与 ACK 日志。
B-002｜中｜热点接口注册表未见消费点，读取的键名也存疑
证据：HotspotReg:12、18、29；TS:5309、5336；RegistryTest:19、29、37；RS:153。
事实：
摘录中只有写入，没有读取 snapshot()，也没有传给 select。
代码读取 extra activeArray，测试使用同一字符串。
影响：热点歧义（A-003）没有利用这一信号。若键名错误，接入后集合恒为空。
证明：解析逻辑有 L4（自洽）；消费未见。
置信度：摘录内无消费，高；键名错误，中。
推断：按我的背景知识，AOSP 的活动共享接口键是 tetherArray。本次未核实，不属于包内证据。
未知：包外是否有消费点。
补证：真机打印广播 extras；全部引用点。
B-003｜中｜热点事件是单次触发，漏掉后没有专门恢复
证据：TS:5294-5352。
事实：每条广播只采集一次，失败只记日志。没有延迟复采。注册失败时明确不做轮询。
影响：广播早于 AP 接口获得地址，或 OEM 不发广播时，AP 路径可能长期缺失，直到其他事件触发。
证明：L2。置信度：结构高；实际漏采概率未知。
推断：LocalOnlyHotspot 未必触发上述广播或网络回调。代码中也没有区分 Tethering 与 LocalOnlyHotspot。
