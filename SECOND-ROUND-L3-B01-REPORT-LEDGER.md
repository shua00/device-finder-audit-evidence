# L3-B01 第二轮报告台账（r3）

## 1. 台账用途与边界

本台账整理第二轮三个独立模型在原单体 L3-B01 任务下已经输出的报告内容，并映射到现行拆分结构：

- A：基础机制与调用链审计；
- B：跨场景闭环与架构审计。

本轮报告是在 A/B 拆分任务书发布前生成的，不能倒称为模型已经分别执行了新版 A、B 任务。此处只做内容归档与缺口标记，不改写模型原始结论。

只记录已收到的文本。未显示、被 token usage limit 截断或日志未包含的内容均标记为未收到，不推测其结论。

## 2. 模型报告接收状态

| 模型 | 当前收到内容 | 完整性 |
|---|---|---|
| DeepSeek V4.1 Flash Max | 原报告及本次完整重发均含总体结论、证据清单、F-01 至 F-15、调用链、测试充分性、Hotspot/路由缺口、能耗、S-01 至 S-08 建议、未解决问题和最终置信度 | **完整**；本次重发原文已单独归档。报告仍明确声明摘录/测试材料截断与端到端证据缺口 |
| Gemini 4 Hydrogen High（日志标记 google / gemini） | 原始 F-01 至 F-05；中间续写 F-06 至 F-13 及调用链开头；另有从 F-05 后重新承接的完整续写，覆盖 F-06 起、调用链、测试、Hotspot、能耗、架构建议和最终结论 | **按后一个续写区段，现有证据边界内报告章节完整**；中间续写单独保留且标记截断/重叠，不与后续稿合并计数 |
| Claude Sonnet 5.6 | 已归档 A-001 至 A-014、调用链、测试、能耗及 B-001 至 B-003；本次新增 B-004 至 B-009、B-XREF-001/002、R1–R12、待补证与最终完整性声明 | **报告章节已续完**；但作者明确披露独立性受到部分污染，相关相邻判断须降级为受污染证据，不可当作完全独立交叉验证 |

## 3. DeepSeek 报告按 A/B 的内容映射

### A：基础机制与调用链

主要对应原报告第 1–5 节及以下发现：

- F-01：Ethernet 及非 Wi-Fi 正式 Network 不进入 LAN 路径枚举与 Wi-Fi 事件链。
- F-03：代次、Service Epoch、tombstone 与 1024 身份上限。
- F-04：快照全有或全无，失败保留旧计划。
- F-05：多个未代表候选在已有 Network 路径时被静默清空。
- F-07：legacy 选择器与 reconcile 快照的选择语义可能不一致。
- F-08：retire() 返回值与 isCurrent() 语义存在误用风险。
- F-11：事件过滤器的乐观成员判定和有界状态表。
- F-12：/31、/32 与广播地址边界。
- F-13：wifiFingerprint 字符串哨兵语义。
- F-14：Listener 计划生成时的快照一致性窗口。
- F-15：初始快照失败只记录日志。
- 第 4 节：启动、事件、协调、回收、关闭的可见调用路径。
- 第 5 节：现有测试能证明与不能证明的范围。

### A/B 边界项

- F-02：候选准入和 Listener 计划不等于 Socket 实际绑定或可路由；属于 A 的路径模型边界，同时是 B 的端到端闭环核心缺口。
- F-03：代次注册表属于 A；代次是否影响消息投递事实、ACK 和持久去重属于 B，原报告明确缺少消息层证据。
- F-06：Tether 接口注册表的实际证明范围属于 A 的源码事实；Hotspot 宿主端/客户端闭环属于 B。
- F-09、F-10：可见定时唤醒、回调注销退避及资源生命周期属于 A 的调用链证据；其真实后台可用性、能耗影响及产品边界属于 B。
  
### B：跨场景闭环与架构

主要对应原报告第 6–10 节：

- Hotspot 宿主侧只证明 Tether 广播接口名集合；未证明 AP 绑定、入站可达、客户端隔离状态、回程对称和遗漏恢复。
- 客户端侧有 Wi-Fi Network 枚举的单元级证据，但没有绑定、收发、回程证明。
- 未证明 Ethernet、LocalOnlyHotspot、VPN 覆盖、多 Network 并发、真实 Socket 路由、ACK/Inbox/Outbox 连续性。
- 无能耗实测；可见 100ms 防抖、有界重试、延迟刷新、注销退避、精确闹钟和 JobScheduler。
- 架构建议 S-01 至 S-08：拒绝、采纳、有条件采纳、暂缓均保留原报告分类，不视为已裁决的项目决策。

## 4. Gemini 已收到内容的映射

以下仅为日志中已显示的五项发现摘要，编号在台账中使用 G 前缀以免与其他模型编号冲突：

- G-01：快照对象不可变，但系统读取跨多次调用，且部分调用方在锁外捕获；提交边界未见捕获序号/过期快照校验。报告认为存在旧快照覆盖新拓扑风险。
- G-02：多未代表接口的候选选择存在风险；热点接口注册表有写入但未见读取，候选可能被静默清除或误准入。
- G-03：Ethernet 未纳入正式 Network 路径；Wi-Fi 缺少可用 RFC1918 IPv4、Cellular/VPN 接口名缺失等情况可能使整个快照失败。
- G-04：热点广播覆盖和恢复存在缺口；Tether 广播接口信息有限，未见 LocalOnlyHotspot 覆盖，广播早于地址就绪时未见可靠补偿。
- G-05：LOCAL_INTERFACE_CANDIDATE 的身份只含接口名；同名接口快速重建可能无法推进 Path Generation。

原始 Gemini F-01 至 F-05 已归档；中间续写区段另含 F-06 至 F-13 和调用链开头，但在调用链中途截断。随后收到的完整续写从 F-05 后重新承接，重复部分发现编号并补齐其余章节。两份续写必须分别保存，不得拼接或将重复内容算作独立证据。

## 5. Claude 已收到内容的映射

当前日志包含 Claude 的实质性报告内容，而不只是开头：

- A-001 至 A-010：快照失败关闭、多地址冲突、多候选热点路径退役、Ethernet 候选误分类、子网重叠、广播地址准入、无过期快照保护、提交后清理补偿、地址变化不推进代次、1024 tombstone 上限。
- A-011 至 A-014：两套路径选择规则分歧、Wi-Fi 歧义时 Chat 无计划、指纹语义待核、默认网络回调绕过语义过滤。
- 已提供主要调用链、Listener/Lease/Socket 生命周期可见机制、测试证明等级矩阵、能耗与资源分析，以及 A 部分发现索引。
- B-001 至 B-003：热点双向通信缺少端到端证据、热点接口注册表未见消费且广播 extra 键名存疑、热点事件单次触发且缺少专门恢复。

**续写状态：** 本次日志中 Claude 的 A-001 至 A-014、调用链及 B-001 至 B-003 区段与此前归档内容重叠，已核实旧归档包含该段，不重复建立副本。另收到 B-004 至 B-009、B-XREF-001/002、架构建议和最终完整性声明，已单独归档。该续写明确披露独立性污染，裁决时应单独标注。

## 6. 跨模型待裁决项（不是共识结论）

1. **快照一致性与过期提交**：Gemini、Claude 明确指出多次系统读取及锁外捕获/缺少过期序号校验风险；DeepSeek 强调完整快照和单一提交点，但未在现有报告中充分裁决捕获顺序是否可能造成旧快照后提交。需回到摘录调用点与完整调度实现证据核验。
2. **Generation tombstone 上限**：DeepSeek 记录每 Epoch 1024 上限及满额失败关闭；Gemini 将其判断为长生命周期服务中可能永久阻断协调。需核验 Epoch 创建/销毁和服务重建语义，不能仅凭上限直接断言必然永久失效。
3. **候选接口消歧与 Hotspot 角色识别**：三个模型已显示内容都指出候选接口分类/热点识别存在缺口，但各自触发条件与影响表述不完全相同；需区分源码直接事实、拓扑示例和设备概率推断。
4. **Ethernet 支持边界**：报告指出当前证据包中的 LAN 路径模型没有把 Ethernet 纳入正式 Network 路径；这证明的是当前证据包范围，不足以单独证明产品全局没有其他实现。
5. **Hotspot 双向闭环与真实路由**：现有报告共同指出证据不足，但“未证明”不等于“设备上必然失败”。需要 Socket 绑定、收发、返回路径、ACK 和设备测试证据。
6. **低能耗**：DeepSeek 列出可见定时器和后台拉活机制；目前没有实测数据，不能对 near-zero energy 作肯定判断。

## 7. 本轮完整性与下一步

- DeepSeek：完整重发已单独归档；不要求重做已完成部分。新版 A/B 结构下的正式补充仅在确有范围缺口时进行。
- Gemini：现有日志已包含一份从 F-05 后承接并完成当前证据边界内章节的续写；另有一份 F-06 至 F-13 的中间续写片段，单独保留并标记截断/重叠。不得把两段当作两份独立审计。
- Claude：B-004 至 B-009 等后续章节已收到并单独归档；A 与 B 报告章节现已续完，但独立性污染需在最终裁决中降权。不得要求重审已完成部分，除非后续证据确实改变结论。
- 三个模型的报告均是在新版 A/B 拆分任务书发布前生成；完整性仅指原单体报告在当前证据包边界内章节完成，不代表已分别执行新版 A、B。
- 第三轮报告到达后，先独立归档，不混入第二轮的模型原始结论。
- 最终裁决必须基于原始证据复核，不以模型数量或共识代替证据。

**当前台账状态：DeepSeek 完整重发已归档；Gemini 原 F-01 至 F-05 与后续完整续写均已收到，同时保留一份中途截断的重叠续写；Claude 已收到 A-001 至 A-014、B-001 至 B-009 及最终章节，但续写存在明确披露的独立性污染。三者均未因此自动视为已执行新版 A/B 任务。**


## 8. r3.log 最新版本核对与本次归档

最新读取来源：`https://github.com/shua00/tempfs/blob/main/rz/1229/r3.log`  
日志 SHA：`f414cb05cd6d62c0140c3cd1fa2f07734ce5efbd`；1,397 行，约 87,950 字符。

本次按日志标记边界逐段核对：

- 第 1–215 行：DeepSeek 完整重发，归档至 `second-round/DEEPSEEK-REISSUED-FULL-OUTPUT.md`。
- 第 217–338 行：与既有 `GEMINI-OWN-PRIOR-OUTPUT.md` 中 F-01 至 F-05 原文重合，已验证旧归档包含该完整区段，不重复归档。
- 第 339–360 行及第 506–762 行：Claude 开头/续写与既有 `CLAUDE-OWN-PRIOR-OUTPUT.md` 重合；已验证旧归档包含第 506–762 行正文，不重复归档。
- 第 361–505 行：Gemini 中间续写片段（F-06 至 F-13，调用链未完成），单独归档至 `second-round/GEMINI-CONTINUATION-PARTIAL-01.md`。
- 第 763–1007 行：Claude B-004 至 B-009 等续写，单独归档至 `second-round/CLAUDE-B-CONTINUATION.md`；保留其独立性污染披露。
- 第 1008–1397 行：Gemini 从 F-05 后重新承接的完整续写，单独归档至 `second-round/GEMINI-CONTINUATION-FULL-02.md`；与中间片段存在发现编号/主题重叠，不拼接。

归档提交：
- DeepSeek 重发：`9de054e5aa42b504b4e4c121729ca1cb85c95051`
- Gemini 中间片段：`09a626e2633209fcf5e8e900f8b76923e995440b`
- Claude B 续写：`4b46df6dbb57262e71af2c131fa580bd44e9370a`
- Gemini 完整续写区段：`687ed6e648cf4fe15961c3fa523f8f2140f2b6c1`

第 506–762 行已与既有 Claude 归档核验为包含关系；第 217–338 行已与既有 Gemini 归档核验为包含关系，因此没有建立重复副本。所有归档只发生在独立审计仓库 `shua00/device-finder-audit-evidence` 的 `main`；未访问或修改原项目仓库，未触发 CI、部署或设备操作。


## 9. 跨模型对照矩阵

已建立报告级对照文件：
- `SECOND-ROUND-L3-B01-CROSS-MODEL-MATRIX.md`
- https://github.com/shua00/device-finder-audit-evidence/blob/main/SECOND-ROUND-L3-B01-CROSS-MODEL-MATRIX.md

矩阵逐项对照快照乱序提交、全有或全无采集、多候选消歧、Ethernet、Hotspot 观察与恢复、Generation 1024 上限、同名接口重建、选择器/指纹分裂、AP-only 发送校验、Socket/ACK 闭环、能耗及 Peer 协同边界。区分报告一致、包内事实、影响推断、证据缺口和待裁决，不把模型共识升级为事实。

矩阵特别保留 Claude 对 B 续写中接触 Gemini 材料的污染披露，并将 A-013、B-004、B-XREF-002 降为非独立交叉印证；Gemini 中间续写与完整续写不重复计数。

本矩阵为报告级整理，不是源码逐行最终裁决，也不授权修改项目代码。下一阶段按矩阵第 4 节顺序复核原始证据，优先处理捕获/提交时序、多候选消歧、Generation 上限和多选择器状态一致性。


## 10. 第一项原始证据复核：快照捕获与提交时序

已新增阶段性复核：
- `FIRST-PRINCIPLES-REVIEW-01-SNAPSHOT-ORDERING.md`
- https://github.com/shua00/device-finder-audit-evidence/blob/main/FIRST-PRINCIPLES-REVIEW-01-SNAPSHOT-ORDERING.md

阶段性结论：capture 在 `lanPathReconcileLock` 之外；提交阶段有锁和 Path Write Gate；网络回调进入 request coordinator，但服务启动与热点广播在可见摘录中直接 capture→reconcile。当前证据没有给出完整 coordinator 后半段、`executeMaintenance()` 执行器或启动 worker 执行器，因此不能证明这些入口并发，也不能证明它们共用串行执行上下文。旧快照逆序提交是条件性竞态模型，尚非已证实缺陷。

对应测试覆盖单次 capture 和生命周期单线程行为，没有并发乱序提交测试。关闭该问题需补齐执行器/调用点证据，或用可控 A/B 延迟提交测试证明 freshness guard/串行保证。不得仅凭锁外 capture 直接加 captureSequence，也不得因提交有锁就宣称安全。

本复核仅更新独立审计仓库；不修改原项目代码或触发 CI/部署/设备操作。


## 11. 第二项原始证据复核：多接口候选消歧

已新增阶段性复核：
- `FIRST-PRINCIPLES-REVIEW-02-MULTI-INTERFACE-ADMISSION.md`
- https://github.com/shua00/device-finder-audit-evidence/blob/main/FIRST-PRINCIPLES-REVIEW-02-MULTI-INTERFACE-ADMISSION.md

阶段性结论：本地候选枚举收集所有 up、非 loopback、site-local IPv4 接口，不区分 AP/Ethernet/USB/P2P 等角色；多候选且无 Android Network Path 时抛 IOException，多候选且已有 Network Path 时清空全部候选。此行为由源码直接证明。其导致有效 AP 被丢弃的具体设备触发条件仍需接口/路由证据。CIDR 重叠算法本身实现了前缀重叠判断，争议主要是 fail-closed 策略是否适用于 STA+AP 重叠网段，不宜直接判算法错误。

Hotspot Registry 在可见 capture/select 链中没有被传递或读取；但 TrackingService 仅为摘录，不能据此断言全应用无消费者。现有候选测试仅覆盖一个同网段 radio0 排除用例，没有多候选/STA+AP+第三接口/Registry 集成测试。

建议下一步验证多候选组合和 Registry 作为弱观察信号的接入边界；不能把 tether active 当作 Socket bind 或对端可达证明。不得增加周期扫描或第二套传输。


## 12. 第三项原始证据复核：Generation Registry 容量与 Service Epoch

已新增阶段性复核：
- `FIRST-PRINCIPLES-REVIEW-03-GENERATION-CAPACITY.md`
- https://github.com/shua00/device-finder-audit-evidence/blob/main/FIRST-PRINCIPLES-REVIEW-03-GENERATION-CAPACITY.md

阶段性结论：1024 限制的是一个 Service Epoch 内累计跟踪的不同 Path Identity，不是同时活动路径数。Retire 保留 tombstone、不释放容量；同一 identity 再出现可获更高 generation。达到上限后，新身份被拒绝，但已有身份仍可沿现有路径更新。Lifecycle 对新计划做容量预检查，避免已知容量不足时部分修改 Registry。

当前证据没有 Registry 容量专项测试，也未包含 Lifecycle 初始化点、Service Epoch 生成/销毁和异常捕获调用链。因此不能断言目标设备上容易达到 1024、Service 重建必然清空 Registry，或容量异常会导致 Service 崩溃。需补充边界测试、Epoch 生命周期和异常传播证据；不能简单删除 tombstone 释放容量，以免旧 token 复活。

Registry 是同步 HashMap 生命周期原语，不引入线程、Timer、Socket 或 Probe；此问题是身份累计/恢复语义，不是已证明的持续能耗问题。


## 13. 第四项原始证据复核：Network / Chat / Transfer 路径权威一致性

已新增阶段性复核：
- `FIRST-PRINCIPLES-REVIEW-04-PATH-AUTHORITY-CONSISTENCY.md`
- https://github.com/shua00/device-finder-audit-evidence/blob/main/FIRST-PRINCIPLES-REVIEW-04-PATH-AUTHORITY-CONSISTENCY.md

阶段性结论：共享 LAN Path Lifecycle 已建立；Chat listener plan 从共享 Path Set 投影；TrackingService 明确将 Transfer refresh 设计为消费 common Path Set/Lifecycle，而非 Chat state。NetworkSnapshotProvider 是 active/default Network 的逻辑 transport/route 观察，不等同于 LAN Path Set。

但旧 Wi-Fi selector、Transfer 单路径 selector 和独立 fingerprint send guard 仍存在。传统 selector 与 snapshot preferred 的规则大体同构，但不是同一份系统快照；Chat 在 Wi-Fi selection ambiguous 时可以保留仍在当前 Path Set 的旧 primary，而传统 selector 拒绝歧义。Transfer 单路径 selector 的准入规则、refresh 实现和完整调用点未包含在证据包中，因此不能定性为已发生跨模块冲突。

需补充 LanTransferPathSelector、refreshLanTransferResources、currentLanNetworkPath 全调用点、fingerprint guard 调用点，以及 Chat send/receive/ACK 调用链和跨消费者一致性测试。避免再引入第三套路径权威；不以轮询解决。


## 14. 第四项复核的最小补证请求

已新增：
- `EVIDENCE-REQUEST-04-PATH-AUTHORITY-CLOSURE.md`
- https://github.com/shua00/device-finder-audit-evidence/blob/main/EVIDENCE-REQUEST-04-PATH-AUTHORITY-CLOSURE.md

该请求把未决证据分为 E1–E5：Transfer selector 与准入规则、Transfer 资源刷新闭环、独立单路径 selector 调用面、fingerprint send guard 完整调用链、Chat send/receive/ACK 端到端链。另列出最小跨消费者自动化测试矩阵与证据质量要求。

在补证到齐前，暂不宣称 Chat/Transfer 已发生实际路径冲突，也不宣称共享 Lifecycle 已贯穿全部数据面；不提出第三套 selector、轮询或第二套传输系统。生产代码、CI、部署和设备均未触碰。


## 15. L3-B01 final closeout — 2026-12-30

Final report: `L3-B01-FINAL-CLOSEOUT-20261230.md`
https://github.com/shua00/device-finder-audit-evidence/blob/main/L3-B01-FINAL-CLOSEOUT-20261230.md

**Disposition: REVIEW PHASE CLOSED WITH LIMITATIONS.** The bounded review now records E1–E5, the nine-scenario evidence matrix, resource/energy observations, confirmed findings, plausible risks, unknowns and follow-up acceptance criteria.

- Shared PathSet/Lifecycle use across principal Chat Listener and Transfer resource refresh paths is confirmed.
- The old single-path Transfer selector chain and `LanTransferPathSet` wrapper have no observed active production consumer within the reviewed app Java/Kotlin source scope. This is not a repository-wide proof of absence; retain as cleanup candidates only.
- Fingerprint Guard remains a separate compatibility/eligibility observation surface. A stale-state race is plausible but not demonstrated; deterministic interleaving tests remain open.
- A confirmed Receipt authority mismatch remains OPEN: an ACK admitted for message-level persistence may also clear Peer-level probe/backoff/reservation state after its originating Listener has retired. No Lease/RouteBinding resurrection or wrong-route delivery is established.
- Discovery has a 15-second Beacon schedule and 1-second receive timeout while active. No CPU/wakeup/battery measurement; near-zero idle energy is not demonstrated.
- OEM STA/AP, VPN, roaming, AP-only and physical multi-interface acceptance remains open.

No code/test/workflow/CI/branch/deployment/device operation occurred as part of this closeout. Review-phase closure does not close R1–R4 engineering/acceptance actions.


## 16. Code-Cost closeout — 2026-12-30

Bounded Code-Cost review completed; detailed report: `CODE-COST-01-CLOSEOUT-20261230.md`
https://github.com/shua00/device-finder-audit-evidence/blob/main/CODE-COST-01-CLOSEOUT-20261230.md

**Disposition: REVIEW CLOSED — NO CODE CHANGE.**
- Keep Snapshot, PathSet, Validator, Identity, Version, Generation Registry, Lifecycle and Resource Owner as distinct authority boundaries.
- The legacy single-path selector chain and Transfer-specific PathSet wrapper are cleanup candidates, subject to whole-scope caller inventory; migrate wrapper-mediated tests before deleting the wrapper.
- Consolidate IPv4 containment/overlap/broadcast math only after parity tests preserve Android /31-/32 path validity versus local-candidate broadcast requirements.
- Retain legacy Discovery/TCP constructor adapters pending caller/API inventory.
- Active per-Path Discovery/TCP/Pairing resources can multiply threads; Discovery has 1-second receive timeout and 15-second Beacon, and TCP/Pairing core workers can remain until resource close. No energy measurement; no near-zero-energy claim.
- No runtime/test/workflow/build/schema change, CI, merge, deployment or device operation occurred.
