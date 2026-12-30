# L3-B01 第四项复核：最小补充证据请求

状态：待补充材料；本文件只定义证据需求，不代表相关缺陷已成立。

## 目的

关闭 `FIRST-PRINCIPLES-REVIEW-04-PATH-AUTHORITY-CONSISTENCY.md` 中关于 Network、Chat、Transfer 路径选择与状态校验是否分裂的未决问题。

当前证据包只包含 TrackingService 的选定摘录和 Network/Path 基础类。不得用推测填补缺失调用链，也不得把本请求理解为要求修改生产代码。

## 必须补充的实现材料

### E1. Transfer selector 与准入规则
- `LanTransferPathSelector.java` 完整文件；
- 其直接依赖的候选排序、准入或绑定 helper（若有）；
- 对应单元测试；
- 调用方实际传入的 PathSet/candidate 集合及其来源。

需要回答：
1. 它是否重新枚举接口或 Network，还是只消费传入快照？
2. 是否与 `LanPathSet.select()` 使用相同候选准入、子网重叠、歧义处理和优先级？
3. 是否可能选择共享 Lifecycle 当前 Snapshot 未包含的候选？
4. 对 ambiguous / empty / incomplete 输入是拒绝、保留旧资源还是部分接受？

### E2. Transfer 资源刷新完整闭环
- `refreshLanTransferResources()` 完整方法；
- 其直接调用的 listener/socket 创建、更新、drain、close 和 owner-token 方法；
- Transfer listener/connection 持有的 Path Identity、PathVersion、Network 或 lease 字段定义；
- 对应生命周期和并发测试。

需要回答：
1. Transfer 是否严格消费 reconcile 同一轮的 PathSet/Snapshot 与 Lifecycle version？
2. 是否在 refresh 内再次调用单路径 selector 或重新读取系统网络？
3. 发布失败、创建失败、关闭失败时旧资源如何处理？
4. 新旧资源切换是否有 generation/lease 防止旧连接继续被使用？

### E3. 独立单路径 selector 的实际影响面
- `currentLanNetworkPath()` 全部调用点及其直接调用方法；
- `selectLanTransferPath()` 全部调用点；
- `selectWifiLanNetwork()` 全部调用点；
- 如存在反射、接口包装或方法引用，也需包含可追踪的实际引用。

需要回答：这些方法影响的是诊断/兼容入口、一次性发送、Transfer 监听资源，还是主要生产数据面？不得仅凭方法名推断用途。

### E4. Fingerprint send guard 的完整调用链
- `isWifiLanSendPathAvailable()` 完整方法；
- 全部调用点及其直接发送入口；
- `buildWifiLanFingerprint()` 完整实现；
- fingerprint 初始化、更新、失效和重建的所有可见写入点；
- 对应测试。

需要回答：
1. guard 是否只保护 legacy primary UDP socket，还是会阻断所有 Chat Path；
2. fingerprint mismatch 时本次发送如何处理、是否排队/重试/触发 reconcile；
3. 它与当前 Path Snapshot 的 Network、地址和 generation 是否可追溯关联；
4. 哨兵值、Wi-Fi 漫游、VPN、STA+AP 和多个 Wi-Fi Network 下的行为。

### E5. Chat send / receive / ACK 端到端链
- Chat target/path 选择与发送入口；
- socket 创建及 Network bind / local bind；
- dispatch、发送失败、fallback；
- listener 注册、接收、消息身份校验；
- ACK ingress receipt、route binding、回执发送；
- lease、generation、socket/listener owner 的定义及关键调用点；
- 覆盖 Path A 失效后实际发送失败切换 Path B 的测试（若有）。

需要回答：消息、Peer、endpoint、socket、listener generation、lease 是否在 ACK ingress 与后续异步处理之间保持同一绑定；路径撤销是否能阻断旧 ACK/旧 socket/旧 listener。

## 最小跨消费者测试矩阵

至少提供可重复的自动化测试，覆盖：
1. 单一 Wi-Fi Network 稳定状态；
2. active Wi-Fi 切换；
3. 多个非默认 Wi-Fi 候选且 active 不在候选；
4. STA+AP 同时存在，AP 与 STA 子网相同及不同；
5. Wi-Fi + VPN；
6. Wi-Fi 丢失后只剩 local interface candidate；
7. Path A retire 与 Path B 可用的真实 dispatch failure；
8. 发送期间 path generation / listener lease 被撤销；
9. fingerprint 变化与 Path Snapshot 发布先后顺序不同。

每个场景应同时记录：
- captured Path Snapshot 与 PathSet；
- Lifecycle 当前成员及每条 PathVersion；
- Chat primary/secondary；
- Transfer 选择结果与资源 owner；
- legacy fingerprint guard 决策；
- 实际 socket/network binding；
- dispatch、接收和 ACK 最终结果。

## 证据质量要求

- 文件应来自同一个明确的代码基线，记录统一的 commit/build 标识；不要混用不同版本的实现与测试。
- 提供完整文件或可审计的完整方法上下文，避免只提供命中行。
- 保留原始行号或文件内行号。
- 明确标注未包含的调用方、反射引用、测试和设备验证。
- 代码存在、调用链可达、机制闭环、自动化测试证明、真机证明分别标记。
- 不得因本请求列出某个场景就暗示该场景当前已失败。

## 暂定处置

在 E1–E5 证据到齐前：
- 不宣称 Chat 与 Transfer 已经发生实际路径冲突；
- 不宣称共享 Path Lifecycle 已贯穿全部数据面；
- 不建议新增第三套 selector、轮询或第二套传输系统；
- 不修改生产运行时代码，不触发 CI，不部署，不操作设备。

补证完成后再做一次逐消费者 authority matrix 和跨消费者场景裁决。
