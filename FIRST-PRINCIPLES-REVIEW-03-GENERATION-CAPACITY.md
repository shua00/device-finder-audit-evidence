# L3-B01 原始证据复核 03：Generation Registry 容量上限与 Service Epoch

状态：阶段性裁决（证据边界内）；不是已证实生产故障，也不是修复授权。
复核对象：`LanPathGenerationRegistry`、`LanPathLifecycle`、`LanPathIdentity`。
证据边界：仅使用独立审计包内源码、测试清单及 TrackingService 指定摘录。

## 1. 暂定结论

**1024 上限确实是 Service Epoch 内累计不同 Path Identity 的硬上限，而不是当前活动 Path 数量上限。达到上限后，新身份无法进入；即使此前身份已经全部退役，也不会释放容量。**

源码和生命周期测试证明 tombstone 保留/重新出现的代次语义，但证据包没有包含 Registry 容量边界测试，也没有包含 Service Epoch 的创建、销毁、重建完整调用链。

因此：
- **已证实**：同一 Epoch 内最多跟踪 1024 个不同身份；达到上限后，新身份抛出 IllegalStateException。
- **已证实**：退役不删除身份记录，且退役会预留下一代。
- **已证实**：旧身份重新出现可获得更高 generation；snapshot-only 更新不增加 generation。
- **未证实**：实际服务在真实运行中能否积累到 1024 个身份、所需时间及触发概率。
- **未证实**：服务重启/TrackingService 重建是否必然创建新的 Service Epoch 并清空 Registry。
- **未证实**：容量耗尽异常在上层是否被捕获、是否造成当前计划无法提交、是否能自动恢复。
- **未证明**：当前证据包存在容量耗尽单元测试或长时间 churn 压力测试。

阶段性标签：**容量上限的永久拒绝语义已证实；真实可达性与恢复能力待补证。**

## 2. Registry 的实际容量语义

`LanPathGenerationRegistry`：
- `MAX_TRACKED_PATHS = 1024`；
- 内部 `HashMap<LanPathIdentity, Long>` 同时保存活动身份和已退役身份；
- `currentOrCreate()` 对新身份先检查容量，首次 generation 为 1；
- `advance()` 对已存在身份递增 generation；对新身份也先检查容量；
- `retire()` 直接委托 `advance()`，因此不会删除 Map entry；
- `requireCapacityForNewIdentity()` 在 `generations.size() >= 1024` 时抛出 `IllegalStateException`。

这不是“最多 1024 条同时活动路径”。如果一个 Epoch 先后观察到 1024 个互不相同的身份，即使当前活动路径数量降到 0 或 1，第 1025 个新身份仍会失败。

证据：`01-network-path/source/LanPathGenerationRegistry.java` 第 17–25、34–56、59–88 行。

## 3. Lifecycle 如何把容量上限传导到完整计划提交

`LanPathLifecycle.reconcileCompletePlan()`：
1. 校验输入完整且 Path Identity 不重复；
2. 对新计划中从未跟踪过的身份计数；
3. 若 `trackedPathCount + additions > MAX_TRACKED_PATHS`，在变更前抛出异常；
4. 为新计划中的身份获取当前 generation；
5. 对旧计划中被移除的身份调用 `generations.retire(identity)`；
6. 最后发布新的 Snapshot。

该预检查避免因已知容量不足而先修改部分 Registry 状态，再失败。但容量已满时，只要新计划包含任何此前未跟踪过的身份，完整计划就不能发布。若新计划只使用已跟踪身份，仍可继续更新/恢复。

这意味着容量耗尽并不必然让所有路径都停止工作；它阻断的是需要引入新身份的计划。旧身份的快照更新和再次出现仍可使用已有 tombstone 记录。

证据：`01-network-path/source/LanPathLifecycle.java` 第 64–128 行。

## 4. Tombstone 与 Generation 语义

### 4.1 退役后不复用旧代次

Lifecycle 测试证明：
- 移除 AP 时，旧 token 不再 current；
- 同一 identity 再出现时 generation 从 1 变成 2；
- 完整空计划会退役所有活动路径，之后同身份恢复会获得下一代；
- snapshot-only 变化保持 Path Generation 不变，只推进 snapshot revision。

证据：`01-network-path/tests/LanPathLifecycleTest.java` 第 18–59、78–95 行。

这证明 tombstone 设计的安全收益：在同一 Service Epoch 内，旧代次不会因路径短暂消失后重新出现而重新有效。

### 4.2 retire 返回值与“活动路径”不是同一概念

Registry 的 `retire(identity)` 返回的是下一 incarnation 预留的 generation，而不是刚刚退役的 token。由于 `isCurrent(version)` 只比较 Service Epoch、Identity 和 Registry 当前 generation，该预留 token 在 Registry 层比较时会匹配，即使该路径尚未重新出现在当前完整计划中。

Lifecycle 的 `versionFor(identity)` 则只从当前 Snapshot 取值，能够区分当前计划成员。故调用方不能把 Registry 的 generation 匹配直接等同于“路径当前活动/可发送”；活动成员关系应通过当前 Snapshot 或其 `versionFor` 语义核验。

证据：`LanPathGenerationRegistry.java` 第 59–75 行；`LanPathLifecycle.java` 第 118–124 行。

此项是 API 语义边界提醒，不单独定性为缺陷；需审查调用方是否把 token-current 当作 active-path。

## 5. Identity 的 churn 可能来源与边界

`LanPathIdentity` 定义：
- Android Network Path：`kind + Network + interfaceName`；
- Local Interface Candidate：`kind + interfaceName`；
- 地址、prefix、broadcast 不属于 identity。

因此：
- DHCP 地址变化通常不会创造新身份；
- 同一 local-interface 名称下地址变化通常不会创造新身份；
- 不同 Android Network 实例即使接口名相同，也可能形成不同身份；
- 不同接口名的 local candidate 会形成不同身份；
- 同一身份反复断开/重连只增加 generation，不增加 Map size。

在 Wi-Fi Network 身份不断变化、虚拟/热点接口名不断变化或设备网络栈 churn 的情况下，Map 可能逐步积累不同身份。但本证据包没有设备运行日志或长期 churn 统计，不能推断 1024 在真实设备上容易达到。

证据：`01-network-path/source/LanPathIdentity.java` 第 7–30 行；`LanPathGenerationRegistry.java` 第 34–56 行。

## 6. Service Epoch 是否构成自然恢复边界：未知

Registry 构造器要求传入非空 `serviceEpoch`，Generation Token 包含该 Epoch。新 Epoch 下的 token 与旧 Epoch 不匹配。

但当前包内：
- Lifecycle 构造器只接收调用方传入的 Service Epoch；
- TrackingService 摘录可见 Lifecycle 被使用，却没有包含其完整字段初始化/创建代码；
- 没有服务创建、销毁、进程重启、重绑或异常恢复的完整证据。

所以不能断言 Service Epoch 等于 Android Service onCreate 生命周期，也不能断言每次 Service 重建都会产生新的 Epoch。更不能未经证据就把“重启服务即可释放容量”当作可靠恢复方案。

证据：`LanPathLifecycle.java` 第 58–62、129–135 行；`LanPathGenerationRegistry.java` 第 26–32 行；TrackingService 摘录仅在部分位置引用 `lanPathLifecycle`，未提供初始化点。

## 7. 异常传播与计划恢复：未知

Lifecycle 在容量不足时抛出 `IllegalStateException`，但本批 TrackingService 摘录未包含所有 reconcile 调用方的异常捕获边界。不能据此判断：
- 是否仅记录日志并保留旧计划；
- 是否会导致维护任务异常退出；
- 是否会重复调度；
- 是否有新的 Service Epoch 恢复路径；
- 是否存在影响 Listener/Transfer 的后续副作用。

需要完整调用方证据，不应把抛异常直接说成服务崩溃。

## 8. 测试覆盖评估

Manifest 列出：
- `LanPathLifecycleTest.java`；
- 没有列出独立的 `LanPathGenerationRegistryTest.java`；
- 当前 Lifecycle 测试覆盖 generation 生命周期，但未覆盖 1024 容量边界、1025th identity 拒绝、退役后容量不回收、异常后当前计划不变、服务 Epoch 变更隔离。

当前可见 Lifecycle 测试第 129–134 行只验证构造的 Service Epoch 值及空 Lifecycle 不会返回 Path Version。

故“容量边界的行为由源码证明”，但“边界在测试中已验证”不成立。

## 9. 本轮裁决表

| 命题 | 结论 |
|---|---|
| 1024 限制当前活动 Path 数量 | 否，已证实限制 Epoch 内累计不同 Identity |
| Retire 删除身份记录 | 否，已证实保留 tombstone |
| Retire 后同身份重现可获更高 generation | 是，Lifecycle 测试已证明 |
| 退役身份释放容量 | 否 |
| 达到上限后新身份会失败 | 是，源码已证明 |
| 容量耗尽时已有身份仍可用 | 代码路径允许；真实运行调用方行为待验证 |
| Service 重建必然清空 Registry | 未证实 |
| 1024 在目标设备上可达 | 未证实 |
| 当前测试覆盖容量上限 | 否，Manifest 中没有对应 Registry 容量测试 |
| 容量异常会导致 Service 崩溃 | 未证实 |

## 10. 最小补证与验证建议

先补证，不直接修改容量策略：

1. 找到 `LanPathLifecycle` 的唯一/全部创建点，确认 Service Epoch 的生成方式、生命周期和重建条件。
2. 找到完整 reconcile 调用栈，确认容量异常如何捕获、日志/指标如何记录、当前计划是否保留。
3. 对 Registry 增加边界测试：1024 个身份成功、1025th 新身份失败、retire 不减少 tracked count、旧身份再次出现可递增 generation。
4. 对 Lifecycle 增加原子性测试：容量不足的新完整计划失败后，旧 Snapshot、旧 Path Version、已有身份的 generation 都不发生部分变化。
5. 增加高 churn 模拟：大量不同 Android Network identity / local interface identity 进入和退出，记录达到上限所需事件数；不需要真机网络扫描。
6. 如果证实 Service Epoch 可自然重建，仍需验证重建是否会安全撤销旧 Listener/Socket/ACK token，而非仅清空 Registry。
7. 若要更改上限/回收策略，必须先证明 tombstone 回收不会让旧 generation/token 复活。不得为了释放容量而简单删除已退役身份。

## 11. 资源与架构边界

- Registry 使用 HashMap，操作为同步 O(1) 查找/更新；不创建线程、Timer、Socket、Probe 或 Android callback。
- 容量问题来自长期身份累计，不是每秒 CPU 或网络流量问题。
- 不应以周期性清理/轮询作为修复。
- 若引入回收机制，必须先解决旧 token 永不复活的安全不变量；Epoch 分区/代际隔离可能是设计方向，但当前不构成方案批准。
- 当前无长期设备 churn 或内存实测，不声称 near-zero energy。

## 12. 完整性声明

本复核覆盖 GenerationRegistry、Lifecycle、Identity 及 Manifest 列出的 Lifecycle 测试。证据包未包含 Registry 专项测试、Lifecycle 初始化调用点和 Service Epoch 生命周期完整实现。因此，容量语义已定案，实际可达性、异常影响和恢复路径仍待补证。
