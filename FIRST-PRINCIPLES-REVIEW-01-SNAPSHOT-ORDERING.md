# L3-B01 原始证据复核 01：快照捕获与提交时序

状态：阶段性裁决（证据边界内）；不是最终缺陷定案，也不是修复授权。
复核对象：`capture → request/schedule → reconcile → commit`
证据基准：当前独立审计包 `main`；本复核仅使用包内文件。

## 1. 暂定结论

**结论：存在可解释的旧快照后提交风险路径，但当前证据不足以证明该竞态在生产执行模型中可达。**

更准确地说：
- **已证明**：快照捕获发生在 `reconcileLanPathSnapshot()` 获取 `lanPathReconcileLock` 之前；该锁保护的是 reconcile/提交与后续资源协调，不覆盖此前的系统 Network/Interface 采集。
- **已证明**：服务启动的初始捕获路径和热点广播触发路径在可见摘录中直接执行 `capture → reconcile`，没有经过 `requestLanPathReconcile()` 入口。
- **已证明**：网络回调路径进入一个具有 scheduled/running/rerun 状态的协调器；但证据摘录在协调器方法中途结束，未提供实际提交任务、捕获发生位置和执行器配置。
- **未证明**：不同入口是否可能并发捕获、是否可能逆序提交；`executeMaintenance()` 是否单线程串行；启动 worker 是否与维护执行器共用队列；协调器是否把 capture 本身放入唯一串行任务。
- **未发现**：本批测试中没有并发捕获/延迟提交/旧快照拒绝测试，也没有 capture sequence 或等效版本比较的可见实现。

因此，不能把“锁外采集”直接升级成“已证实竞态”，也不能把“存在 reconcile 锁”当作“已证明安全”。

## 2. 直接证据

### 2.1 Capture 本身是多次系统读取

`LanPathReconcileSnapshot.capture(NetworkReader)` 依次读取：
- `allNetworks()`；
- 每个 Network 的 `capabilities()`；
- 符合筛选条件的 `linkProperties()`；
- 最后 `activeNetwork()`；
- 最后 `localInterfaceCandidates()`。

这些操作构成一次逻辑快照，但不是由 Android API 提供的原子系统快照。类注释中的 “one complete, immutable observation” 是返回对象不可变和逻辑聚合的保证，不代表底层读取在同一瞬间完成。

证据：
- `01-network-path/source/LanPathReconcileSnapshot.java`，第 49–70、72–157 行。
- 测试 `LanPathReconcileSnapshotTest` 第 100–145 行验证一次调用只执行一次枚举，并复用同一返回对象；它没有验证跨线程并发或系统读取期间拓扑变化。

### 2.2 Reconcile 锁在 Capture 之后才取得

TrackingService 可见路径：
- `captureLanPathReconcileSnapshot(cm)` 直接调用 `LanPathReconcileSnapshot.capture(...)`。
- `reconcileLanPathSnapshot(snapshot, reason)` 内部才进入 `synchronized (lanPathReconcileLock)`。
- 锁内再通过 `lanDispatchGate.withPathWrites(...)` 调用 `lanPathLifecycle.reconcileCompletePlan(paths.paths())`，撤销退役 token，随后发布 Chat plan 并刷新监听/Transfer 资源。

证据：
- `TrackingService.network-path-excerpts.txt` 原始行 2990–2993；
- 同文件原始行 3381–3434。

这能证明提交临界区串行化，但不能单独证明传入提交的快照是最新的。

### 2.3 可见的三个触发路径并不完全相同

**网络回调路径：**
- Default Network 和 Wi-Fi callback 分别调用 `requestDefaultNetworkPathReconcile()` / `requestLanPathReconcile()`。
- 协调器字段包含 `scheduled`、`running`、`rerunRequested`、pending event flags 和有限重试状态。
- 但当前摘录只到 `requestLanPathReconcile()` 的 1800 行附近，方法主体、实际 Runnable、执行器与 capture 位置没有提供。

证据：`TrackingService.network-path-excerpts.txt` 原始行 1765–1800、12810–12880。

**服务启动路径：**
- 先注册网络回调，再注册热点广播接收器；
- 随后启动 worker 直接执行 `captureLanPathReconcileSnapshot(lanCm)` 和 `reconcileLanPathSnapshot(initial,...)`。

证据：同文件原始行 1175–1202。

**热点广播路径：**
- `onReceive()` 内调用 `executeMaintenance("hotspot-path-refresh", ...)`；
- maintenance lambda 中直接执行 capture 和 reconcile。

证据：同文件原始行 5299–5326。

这两个直接入口没有在可见代码中通过 request coordinator 汇合。它们是否由同一个串行 executor 执行，证据包没有提供 `executeMaintenance()` 实现或启动 worker 的完整创建/调度代码。

## 3. 生命周期实现与测试证明范围

`LanPathLifecycle.reconcileCompletePlan()` 是同步方法，负责校验完整路径集、计算 fingerprint、推进 revision、分配/退役 generation，并更新 `currentSnapshot`。它没有输入 capture timestamp、sequence 或 source revision，也没有在自身内部判断输入快照是否比当前快照更新。

证据：`LanPathLifecycle.java` 第 64–129 行。

当前测试：
- Snapshot 测试验证一次 capture 的读取次数、完整性拒绝和路径投影；
- Lifecycle 测试验证 generation、revision、移除/重现及无效输入不替换当前快照；
- 未发现多线程、乱序提交、慢 capture 被新 capture 超越、或 capture sequence 拒绝旧结果的测试。

证据：
- `LanPathReconcileSnapshotTest.java` 第 100–145、212–269 行；
- `LanPathLifecycleTest.java` 第 18–127 行。

## 4. 风险判定

若所有调用入口最终都在同一个串行执行上下文中完成 **capture + reconcile**，则虽然锁不覆盖 capture，仍可能不存在旧快照后提交竞态。

若两个或多个入口可并发 capture，且提交只依赖到达 `lanPathReconcileLock` 的先后，则可能出现：
1. 事件 A 开始 capture，读取较早拓扑，因系统 IPC/接口枚举较慢而延迟；
2. 事件 B 后开始 capture，读取较新拓扑并先完成；
3. B 先提交；
4. A 后提交，将旧拓扑覆盖新计划。

这是一条**条件性竞态模型**，不是当前包内已观察到的运行事实。

特别注意：`lanPathLifecycle` 的 revision 只在提交时递增，表示提交次数/计划变化，不表示系统观察的新旧顺序；它不能自行识别旧快照。

## 5. 本轮裁决

| 命题 | 结论 |
|---|---|
| Capture 与提交在同一锁内 | 否，已证实 capture 在锁外 |
| 提交阶段有串行保护 | 是，已证实 |
| 网络回调请求经过协调器 | 是，已证实 |
| 启动/热点直接入口绕过请求协调器 | 在可见摘录中是 |
| 三类入口最终共用单线程串行 capture executor | 未知 |
| 旧快照逆序提交在当前生产执行模型中可达 | 未证实 |
| 有 capture sequence / freshness guard | 当前证据包未见 |
| 现有测试证明不存在乱序提交 | 否 |

**最终阶段性标签：待补证的并发正确性风险（中高优先级复核），不是已证实缺陷。**

## 6. 要关闭此问题，必须补充的最小证据

1. 完整的 `requestLanPathReconcile()` 方法后半段：实际任务提交点、任务内部 capture/reconcile 顺序、running/rerun 状态更新。
2. `executeMaintenance()` 的执行器实现及队列语义；证明是否单线程、是否可能并行、拒绝/重试如何处理。
3. 启动 worker 的 executor 创建点及调度上下文，确认是否与维护任务共用串行队列。
4. 所有 capture/reconcile 调用点的完整清单，特别是启动、热点广播、网络回调和任何手动恢复入口。
5. 一个可控并发测试：让 A 在 capture 后暂停，B capture 并提交较新拓扑，再释放 A；断言旧 A 不得覆盖 B。若架构保证严格串行，则测试应证明入口共用串行队列并覆盖重入/拒绝重试。

只有在证据证明无法保证串行顺序时，才需要评估 capture 开始时分配单调序号，并在提交边界拒绝较旧序号。不要在尚未查明执行器前直接引入额外状态或锁。

## 7. 能耗与架构边界

本问题属于正确性/并发问题。当前捕获由事件触发，不能因修复而引入周期轮询或主动探测。若增加序号，其常态 CPU/内存成本很小，但应避免为每个回调额外创建线程或频繁重复枚举。

本轮没有能耗实测；不能据此宣称 near-zero energy。仍需在后续测试中统计回调风暴下的 capture 次数、接口枚举次数、执行器排队/唤醒及 Listener/Socket/MulticastLock 生命周期。

本轮不授权修改生产/集成代码；本复核只在独立审计仓库归档。

## 8. 完整性声明

本复核已覆盖证据包内 Snapshot、Lifecycle、TrackingService 指定摘录以及对应两份单元测试。由于 TrackingService 摘录明确不完整，且没有包含完整协调器、`executeMaintenance()` 和启动 executor 实现，本问题无法在本证据包边界内最终定案。
