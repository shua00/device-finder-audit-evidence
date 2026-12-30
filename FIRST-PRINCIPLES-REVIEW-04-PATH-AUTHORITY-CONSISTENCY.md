# L3-B01 原始证据复核 04：Network / Chat / Transfer 路径选择权威与状态一致性

状态：阶段性裁决（证据边界内）；不是最终缺陷定案，也不是修复授权。
复核对象：NetworkSnapshotProvider、LanPathReconcileSnapshot、LanPathLifecycle、LanChatListenerPathPlan、TrackingService 可见路径选择/资源协调摘录。
证据边界：仅使用独立审计包内文件。TrackingService 为部分摘录，部分选择器/资源消费者的完整调用链未提供。

## 1. 暂定结论

**当前设计存在一个共享 LAN Path Lifecycle 权威，但外围仍保留多个独立的网络/路径选择与状态判定入口。源码证明它们并非全部消费同一份 Path Snapshot；但尚不足以证明运行时已经发生实际冲突或错误投递。**

需要区分四个概念：

1. `NetworkSnapshotProvider`：采集当前默认网络的 transport/IP/route/capability 信息，并形成网络刷新签名/Peer Route 相关观察；不是 LAN Path Set。
2. `LanPathReconcileSnapshot + LanPathSet + LanPathLifecycle`：多 Network LAN 路径的共同观察、筛选、Generation 和完整计划发布，是本批设计中的 LAN Path 生命周期权威。
3. `LanChatListenerPathPlan`：从共享 Path Set 投影 Chat listener primary/secondary，不应成为第二套 Path Lifecycle。
4. `selectWifiLanNetwork()` / `selectLanTransferPath()` / `buildWifiLanFingerprint()`：仍然存在的独立选择或校验逻辑。部分可能是旧主 Socket 兼容路径，部分是单路径 Transfer 入口；其与共享 Path Snapshot 的调用关系并未全部提供。

阶段性标签：**共享生命周期已建立；选择器/校验器并存已证实；跨模块发生真实路径矛盾尚未证实。**

## 2. NetworkSnapshotProvider 不等于 LAN Path Lifecycle

`NetworkSnapshotProvider.capture()` 只围绕一个 active/default Network 读取 capabilities 与 LinkProperties，推导逻辑 transport、local IP、subnet、interface、gateway、Internet/validated 和签名。VPN 被视为逻辑 transport，即使底层 capabilities 同时包含 Wi-Fi。

它提供：
- active Network 的单一逻辑快照；
- 完整性判断；
- transport 和 link/capabilities fingerprint；
- `shouldPublishNetworkSnapshot(captureSequence, latestSequence, complete)` 纯判定函数。

测试验证 sequence 相等且 complete 时允许发布，不相等或不完整时拒绝。但证据包没有提供该 helper 的生产调用点，也没有证明它控制 LAN Path Lifecycle 的发布。

因此不能将 NetworkSnapshotProvider 的 sequence freshness guard 当作 LAN Path Snapshot 的 freshness guard，也不能将其 transport/IP 状态当作所有本地 LAN Path 的集合。

证据：
- `01-network-path/source/NetworkSnapshotProvider.java` 第 30–34、94–110、160–202、230–246 行；
- `01-network-path/tests/NetworkSnapshotProviderTest.java` 第 120–126 行。

## 3. LAN Path 共享权威及消费者边界

### 3.1 共享发布点

TrackingService 的可见 reconcile 路径：
1. 取得 snapshot.pathSet；
2. 计算旧/新计划受影响的 Path Identity；
3. 通过 `lanDispatchGate.withPathWrites()` 调用 `lanPathLifecycle.reconcileCompletePlan(paths.paths())`；
4. 撤销 retired owner tokens；
5. 发布 Chat listener projection；
6. 清理退役资源；
7. reconcile Chat listener resources；
8. 调用 `refreshLanTransferResources(snapshot, reason)`。

源码注释明确说明 Transfer 消费 common Path Set/Lifecycle，而不是 Chat state。

证据：`TrackingService.network-path-excerpts.txt` 原始行 3381–3433（审计摘录文件第 414–466 行）。

这证明架构意图不是让 Chat 决定 Transfer 路径；两者应以中立 Path Set/Lifecycle 为共同依据。

### 3.2 Chat 是投影，但 primary 选择仍有策略

`LanChatListenerPathPlan.from(paths, preferredNetwork)`：
- 如果 snapshot 给出 preferred Network，必须在 Path Set 中找到完全相同的 Android Network；
- 否则优先选择第一个 Android Network Path；
- 没有 Android Network 时才选择第一个 candidate；
- 另一个重载可在 Wi-Fi selection ambiguous 时保留旧 primary identity，但该 identity 必须仍在当前 Path Set 中。

TrackingService 的 `projectLanChatListenerPathPlan()` 在 ambiguous Wi-Fi selection 时尝试保留前一个 primary；否则使用 snapshot.preferredWifiNetwork()。

这属于对共享 Path Set 的消费者投影，不是另一个 generation registry。但它有自己的 primary 稳定策略，必须和旧主 Socket 的 Network 选择保持一致。

证据：
- `01-network-path/source/LanChatListenerPathPlan.java` 第 28–88 行；
- `TrackingService.network-path-excerpts.txt` 原始行 3368–3378（摘录文件第 401–412 行）。

### 3.3 Transfer 资源入口声称消费共享快照，但单路径 selector 仍存在

TrackingService 可见代码同时包含：
- `selectWifiLanNetwork(cm)`：从 ConnectivityManager 的 Wi-Fi Network 中选 active Wi-Fi；否则仅一个候选时选它；多个非默认 Wi-Fi 时拒绝猜测；
- `selectLanTransferPath(cm)`：再次调用该 selector，选择单个 Wi-Fi Path；没有 Wi-Fi 时从未表示的 local candidates 里交给 `LanTransferPathSelector.select()`；
- `currentLanNetworkPath()`：调用 `selectLanTransferPath()`；
- `captureLanPathReconcileSnapshot()`：构造完整多路径 snapshot；
- `refreshLanTransferResources(snapshot, reason)`：在共享 reconcile 完成后被调用。

这说明单路径选择器仍存在，但不能只凭其存在就断言 Transfer 的所有 listener/discovery/pairing 都绕开共享 Path Set。可见 reconcile 注释反而说明 Transfer refresh 消费 common Path Set/Lifecycle。由于 Transfer refresh 实现和完整调用点不在证据包中，必须将其标为调用链缺口。

证据：
- `TrackingService.network-path-excerpts.txt` 原始行 2918–3055（摘录文件第 119–258 行）；
- 同文件原始行 3427–3429（摘录文件第 460–464 行）。

## 4. 独立选择规则是否一致

### 4.1 Wi-Fi Network 主选择规则：大体同构，但不是同一份捕获结果

`selectWifiLanNetwork()` 的规则：
- active Network 属于 Wi-Fi 候选时优先 active；
- 否则只有一个 Wi-Fi 候选时选择它；
- 多个非默认 Wi-Fi 候选时抛异常。

`LanPathReconcileSnapshot.capture()` 的 preferred Wi-Fi 规则：
- active Network 属于已枚举 Wi-Fi Network 时优先 active；
- 否则只有一个 Wi-Fi Network 时选择它；
- 多个非默认 Wi-Fi Network 时标记 ambiguous，不任意选一个。

二者的选择政策大体同构，属于降低主路径分歧的设计；但它们各自执行系统枚举/读取，不共享同一个 immutable observation。网络在两次读取之间变化时，选择结果可能不同。该时序差异是条件性风险，不是当前已观察到的故障。

证据：
- `TrackingService.network-path-excerpts.txt` 原始行 2922–2952；
- `LanPathReconcileSnapshot.java` 第 70–157 行。

### 4.2 Chat ambiguous 时保留旧 primary，传统 selector 则拒绝多候选

当多个非默认 Wi-Fi 网络存在且 active 不在候选中：
- Path Snapshot 把 preferred Network 设为 null 并标记 ambiguous；
- Chat projection 可以保留前一个仍存在于 Path Set 的 primary；
- `selectWifiLanNetwork()` 直接抛异常，不沿用前一个 primary。

这不必然是错误：Chat listener 可以继续使用已验证、仍在计划中的既有路径，而新建 socket/bind 操作可能应拒绝猜测。但必须明确“保留已存在路径”和“允许新建/重绑 socket”是不同操作。若调用方把二者混为一谈，就可能出现 listener 仍活动但独立发送校验/新 socket selector 拒绝的状态。

证据：
- `LanPathReconcileSnapshot.java` 第 134–157 行；
- `LanChatListenerPathPlan.java` 第 68–79 行；
- TrackingService 原始行 2922–2952、3368–3378。

### 4.3 Transfer local candidate 路径与共享 Path Set 的准入策略并非同一调用

`selectLanTransferPath()` 在没有 Wi-Fi Network 时，使用 `enumerateUnrepresentedLanCandidates(cm)` 和 `LanTransferPathSelector.select()`。共享 LAN snapshot 则通过 `LanPathReconcileSnapshot.capture()`、`LanPathSet.select()` 对 Android Wi-Fi paths 与 local candidates 共同消歧。

这两个选择入口使用不同 selector。由于 `LanTransferPathSelector` 源码不在 Manifest 中，无法比较其候选数量、子网重叠、优先级和 fail-closed 规则，也无法证明它与 `LanPathSet.select()` 的结果一致。

因此，这是一个明确的**规则重复/待对照点**，不是已证实结果不一致。

证据：
- TrackingService 原始行 2999–3024、3033–3055；
- `LanPathSet.java` 第 28–105 行；
- Manifest 未包含 `LanTransferPathSelector`。

## 5. 独立 fingerprint 校验可能形成第二状态源

可见 `isWifiLanSendPathAvailable()` 在 API 23+：
- 调用 `buildWifiLanFingerprint(cm)`；
- 对 `NO_WIFI`、`ERROR`、`UNAVAILABLE` 返回 false；
- 若之前无 known fingerprint，则把当前 fingerprint 直接设为 known 并返回 true；
- 若与 known 不同，则请求 LAN Path reconcile 并返回 false；
- 只有 fingerprint 相等才返回 true。

而共享 Path Snapshot 自己也维护 `wifiFingerprint` 和 preferred Network，并在 startup/reconcile 时更新 TrackingService 的 `wifiLanFingerprint`。

该 guard 可能是对旧主 UDP Socket 的额外安全闸，不一定是第二套 Path Lifecycle。但它用自己的系统读取和 fingerprint 字符串决定发送是否允许，且 fingerprint 变化时只请求 reconcile、当前这次调用返回 false。它不是直接查询当前完整 Path Set/Lifecycle 的成员资格。

因此，Chat 的旧发送入口可能出现：
- shared Path Lifecycle 认为某条路径仍在完整计划中；
- fingerprint guard 因另一次读取不一致或哨兵值拒绝本次发送；
- 后续 reconcile 再更新状态。

是否会造成可见消息失败、是否只影响传统 primary socket，仍需完整调用点和发送路径测试。

证据：TrackingService 原始行 3150–3170（摘录文件第 259–280 行）；startup 设置见原始行 1196–1198。

## 6. Generation/Listener 状态校验

可见 Chat primary listener reconciliation 使用 active listener 的 `pathVersion`，并通过 `lanPathLifecycle.isCurrent(pathVersion)` 判断其 token 是否仍 current；Lifecycle 的 `isCurrent` 委托 Generation Registry。

这提供了 listener resource 对 Path Generation 的生命周期校验。它与当前计划成员关系并不完全同义：Registry `isCurrent` 比较 Epoch/Identity/Generation，而 Lifecycle `versionFor()` 才只对当前 Snapshot 成员返回 version。对于已退役旧 token，generation advance 会使其失效；但调用方不能把任意 Registry-current token 直接理解为 active plan member。

本批可见 listener 使用的是已发布 listener instance 的旧 pathVersion；当前摘录未显示错误用法，但应纳入调用方审计。

证据：
- TrackingService 原始行 3437–3444；
- `LanPathLifecycle.java` 第 118–124 行；
- `LanPathGenerationRegistry.java` 第 59–75 行。

## 7. 本轮裁决表

| 命题 | 结论 |
|---|---|
| 存在共享 LAN Path Lifecycle | 是，已证实 |
| Chat listener plan 从共享 Path Set 投影 | 是，已证实 |
| Transfer refresh 被设计为消费 common Path Set/Lifecycle | 是，TrackingService 注释与调用已证实 |
| NetworkSnapshotProvider 等同于 LAN Path Set | 否，已证实数据模型/职责不同 |
| 传统 Wi-Fi selector 与 snapshot preferred 规则完全相同 | 大体同构，但不是同一捕获结果 |
| Chat ambiguous 时可保留旧 primary | 是，前提是 identity 仍在当前 Path Set |
| 传统 selector 在多个非默认 Wi-Fi 时也保留旧 primary | 否，源码显示拒绝歧义 |
| Transfer 单路径 selector 与 LanPathSet 使用同一准入规则 | 未证实；selector 源码缺失 |
| 共享 Path Lifecycle 与独立 fingerprint guard 可能暂时给出不同发送判断 | 条件性风险，尚无实际故障证据 |
| 已证明跨模块发生错误发送/接收/ACK | 否 |
| 已证明所有消费者都只使用统一 Path authority | 否，独立 selector/guard 可见且完整调用链缺失 |

**最终阶段性标签：共享生命周期权威已建立，但旧主路径选择、Transfer 单路径选择和 fingerprint 发送闸门仍形成并行判断面；属于高优先级调用链一致性复核项，尚非已证实功能缺陷。**

## 8. 关闭问题所需的最小补证

1. `LanTransferPathSelector` 完整源码及测试：与 `LanPathSet.select()` 的候选准入/排序/歧义规则逐项对照。
2. `refreshLanTransferResources()` 完整实现：证明其使用 snapshot.pathSet、Lifecycle versions，还是再次调用 `selectLanTransferPath()`。
3. `currentLanNetworkPath()` 的全部调用点：确定单路径 selector 实际影响哪些 Transfer/Chat 入口。
4. `isWifiLanSendPathAvailable()` 的全部调用点及发送主链：确认它是否只保护 legacy primary socket，还是影响所有 LAN Chat 目标。
5. Chat primary socket/listener 的创建、绑定、发送、接收、ACK 路径：逐一记录使用的 Network、Path Identity、Path Generation、Listener Lease 和 fingerprint。
6. 可控测试：在 active Wi-Fi 切换/多个非默认 Wi-Fi/STA+AP/Network callback 乱序时，比较 shared Path Snapshot、Chat primary、Transfer resource owner、legacy fingerprint guard 的决策。
7. 测试应分别断言：允许已存在且仍 current 的 listener 继续服务；禁止基于歧义新建/重绑 socket；路径被 retire 时旧 lease/token/dispatch 立即失效；Transfer 不得自行选出共享计划已拒绝的候选。

## 9. 架构与能耗边界

- 不建议再引入第三套路径权威。优先让所有消费者接收同一 immutable Path Snapshot / Lifecycle version，再各自做受约束的角色投影。
- NetworkSnapshotProvider 可以继续作为默认 Network/Peer Route 观察来源，但不能把它扩展成 LAN Path 生命周期的竞争权威。
- 旧 fingerprint guard 若保留，应明确其保护对象和失效语义，并由共享 snapshot/version 驱动，避免重复读取系统状态产生不必要的不一致窗口。
- 本批没有能耗测量；重复 ConnectivityManager 读取可能增加事件处理时的系统调用，但不能据此量化能耗。不要用轮询解决状态分歧。
- 所有修复仍应维持事件驱动，不新增持续扫描、定时探测或第二套传输。

## 10. 完整性声明

本复核覆盖 Manifest 列出的 NetworkSnapshotProvider、LanPathReconcileSnapshot、LanPathSet、Lifecycle、ChatListenerPathPlan、TrackingService 指定摘录及 NetworkSnapshotProvider/Lifecycle 测试。证据包未包含 LanTransferPathSelector、Transfer refresh 实现、完整 Chat send/receive/ACK 调用链和 LanChatListenerPathPlan 专项测试。因此本轮能确认多个判断入口并存，但不能最终证明其在实际业务路径上造成矛盾。
