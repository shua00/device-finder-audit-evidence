# Device Finder 三模型独立审计总台账

- 文件用途：统一管理历史三模型审计、原始证据复核、升级后整体审计与整改实施之间的边界。
- 更新日期：2026-12-30
- 当前总状态：`L3-B01_REVIEW_CLOSED_WITH_RESIDUALS`；`GATE0_BASELINE_IDENTIFIED_VALIDATION_BLOCKED`；`IMPLEMENTATION_DEFERRED_PENDING_AUDIT`
- 本台账是状态索引与流程治理文件，不替代任何模型原始报告、证据 Manifest、复核报告或工程验收报告。

## 1. 当前总裁决

1. L3-B01 第二轮三个模型在原单体任务下的报告已收集、归档并完成报告级对照。
2. 这些报告产生于 A/B 拆分任务书发布之前。因此，不能称三个模型已经分别执行新版 A、B 两份任务。
3. L3-B01 的有界原始证据复核（Review 01–04、E1–E5）已经形成结项报告，状态为 **Review phase closed with explicit residual findings**。
4. 结项不等于工程问题已修复，也不等于完整仓库、完整数据面、CI、AVD 或真实设备验收已经完成。
5. 升级后整体三模型审计尚未启动：新的 Integration 基线尚未冻结，新的统一证据包尚未发布，三模型尚未收到同一版本的新审计材料。
6. CODE-COST-01/02 是独立的只读代码成本审计批次；已归档但不构成升级后整体审计，也不授权代码清理。
7. CODE-COST-03 及后续代码清理暂缓。所有代码修改统一等待升级后整体审计结束、整改计划形成并获得明确授权后再实施。

## 2. 工作线总览

| 工作线 | 范围 | 当前状态 | 与其他工作线的关系 |
|---|---|---|---|
| A. 历史三模型独立审计 | L3-B01 原单体任务下 DeepSeek、Gemini、Claude 报告 | `REPORTS_RECEIVED_AND_ARCHIVED` | 历史输入，不等于新版 A/B 已执行 |
| B. L3-B01 原始证据复核 | Review 01–04、E1–E5、九场景证据矩阵 | `REVIEW_PHASE_CLOSED_WITH_RESIDUALS` | 对历史报告作有界技术复核 |
| C. 升级后整体三模型审计 | 新 Integration 基线、统一证据包、三模型独立 A/B 审计及交叉裁决 | `NOT_STARTED` | 当前主工作线；需先冻结基线和证据包 |
| D. CODE-COST 审计 | CODE-COST-01/02 及后续成本盘点 | `01_02_ARCHIVED_03_DEFERRED` | 作为整改候选输入，不独立抢先实施 |
| E. 统一整改实施 | 审计结论去重、风险排序、依赖图、分批修复和回归 | `BLOCKED_PENDING_C_AUDIT` | 审计结束并获明确授权后启动 |

## 3. 历史 L3-B01 三模型报告台账

权威详细记录：[SECOND-ROUND-L3-B01-REPORT-LEDGER.md](SECOND-ROUND-L3-B01-REPORT-LEDGER.md)。

| 模型 | 已归档内容 | 完整性 / 独立性限制 | 当前处置 |
|---|---|---|---|
| DeepSeek V4.1 Flash Max | 原报告及完整重发；F-01–F-15、调用链、测试、能耗、建议和未解决问题 | 报告章节完整；仍受原证据包截取范围限制 | 保留，不要求无理由重做 |
| Gemini 4 Hydrogen High | F-01–F-05、一次中途截断续写、一次后续完整续写 | 中间稿与完整稿存在重叠；不得按两份独立报告计数 | 保留各原始版本，按台账引用 |
| Claude Sonnet 5.6 | A-001–A-014、B-001–B-009、交叉引用和最终章节 | 作者披露部分续写曾看到 Gemini 内容；A-013、B-004、B-XREF-002 等受影响判断不得算完全独立印证 | 保留原报告，裁决时按污染边界降权 |

**历史任务结构限制：** 三模型报告在新版 A/B 拆分任务书发布前完成。它们是原单体 L3-B01 的报告，不是新版 A、B 两项任务的分别交付。

相关文件：
- [原始任务书](TASKBOOK-L3-B01.md)
- [A 部分任务书](TASKBOOK-L3-B01-A.md)
- [B 部分任务书](TASKBOOK-L3-B01-B.md)
- [第二轮跨模型矩阵](SECOND-ROUND-L3-B01-CROSS-MODEL-MATRIX.md)

## 4. L3-B01 原始证据复核与结项

权威结项报告：[L3-B01-FINAL-CLOSEOUT-20261230.md](L3-B01-FINAL-CLOSEOUT-20261230.md)。

| 复核项 | 已确认内容 | 未关闭部分 |
|---|---|---|
| Review 01 — Snapshot ordering | Capture 在 reconcile 锁外；提交阶段串行保护可见；启动/热点入口在摘录中直接 capture→reconcile | 是否存在并发 capture/逆序提交，取决于完整 executor 与调用链；生产可达性未证实 |
| Review 02 — Multi-interface admission | 多个未代表候选在特定条件下抛错或被清空；可见链路未把 Hotspot Registry 传入候选消歧 | 被清除候选是否为真实 AP、各 OEM 接口角色与设备触发条件仍需验证 |
| Review 03 — Generation capacity | 1024 是 Service Epoch 内累计不同 Identity 的容量上限；retire 保留 tombstone | 真实增长速率、Epoch 重建、异常传播和容量耗尽恢复未证实 |
| Review 04 / E1–E5 — Path authority | 共享 PathSet/Lifecycle 已贯穿主要 Chat Listener 与 Transfer refresh 路径；外围仍有独立选择/指纹入口 | 尚需跨消费者完整时序和数据面证据；不能声称全部路径决策已统一 |

### 4.1 L3-B01 结项残留

| ID | 事项 | 当前状态 | 结论边界 |
|---|---|---|---|
| R1 | ACK Receipt 越权影响 Peer 级发现退避/预约状态 | `CONFIRMED_CONTRACT_MISMATCH_PENDING_REPAIR` | 已确认权限边界不一致；未证明旧 Lease/RouteBinding 复活或实际错误投递 |
| R2 | Fingerprint 与 Snapshot 发布/读取并发顺序 | `DETERMINISTIC_TEST_GAP` | 缺少覆盖关键交错的确定性测试；不能直接称为已发生竞态 |
| R3 | Discovery 周期资源成本 | `MEASUREMENT_PENDING` | 已观察到活动期间 15 秒 Beacon 与 1 秒接收超时唤醒；无 CPU/Wakeup/电量实测 |
| R4 | OEM STA/AP、VPN、漫游、多接口真机验收 | `DEVICE_ACCEPTANCE_PENDING` | 结构和自动化测试不能替代真机验收 |

## 5. CODE-COST 工作线

权威台账：[CODE-COST-REPORT-LEDGER.md](CODE-COST-REPORT-LEDGER.md)。

| 批次 | 状态 | 处置 |
|---|---|---|
| CODE-COST-01 | `BOUNDED_REVIEW_CLOSED_NO_CODE_CHANGE` | 只读架构/成本审查已归档 |
| CODE-COST-02 | `BOUNDED_READ_ONLY_INVENTORY_COMPLETE` | 调用点、测试迁移、构造器与 IPv4 契约盘点已归档 |
| CODE-COST-03 | `DEFERRED_PENDING_UPGRADED_AUDIT` | 不开始测试迁移或删除包装类 |
| 后续成本清理 | `DEFERRED_PENDING_UNIFIED_REMEDIATION_PLAN` | 与整体审计发现统一去重、排序后再授权 |

任何删除候选、测试迁移建议或构造器处置均不自动成为修改授权。不得在整体审计完成前以“清理”为由改变审计对象。

## 6. 升级后整体三模型审计：启动门槛与执行步骤

### Gate 0 — 审计基线冻结（已识别基线，验收阻塞，尚未通过）

必须记录并复核：
- Integration 分支精确名称；
- HEAD commit SHA 与 Tree SHA；
- 工作区/分支状态及是否存在未提交修改；
- 构建版本、构建结果和相关 CI 运行标识（如已有）；
- 本轮审计允许覆盖的源代码、测试、构建配置和文档范围；
- 明确排除的范围及其原因。

本轮已于 2026-12-30 重新读取 Integration 分支：当前远端 HEAD 为 `760615d1740aa4e4aa2b47c68bb42bc2ed28789b`，Tree 为 `8adb341a7e8c5ef86ff037e01cf13409f797a1a9`。它恰好与 CODE-COST-02 基线相同，但这是本次重新读取的结果，不是沿用旧值。该提交时间为 2026-12-29 14:12:29Z，提交说明为 `CI: validate installed Cuttlefish launcher without assuming internal binary name`。GitHub 远端分支接口不能证明用户本地工作区干净或不存在未提交文件，因此工作区状态仍待本地确认。

### Gate 1 — 统一证据包制作（待开始）

建议证据域：
1. `01-network-path`：Network、Snapshot、PathSet、Lifecycle、Generation、路径准入与协调。
2. `02-discovery-listening`：发现广播、接收监听、资源 Owner、接口和热点观察。
3. `03-messaging-ack`：消息发送/接收、ACK、分片、持久化、Peer 状态与 fallback。
4. `04-integration-evidence`：TrackingService/跨模块调用链、构建配置、自动化测试、双 AVD 与已有设备证据。

要求：
- 所有证据来自同一个冻结基线；
- MANIFEST 逐项列出文件、用途、行数/范围、测试和明确缺口；
- 对截取文件保留原始行号，并注明不是完整文件；
- 不把测试清单当成测试通过证据；测试通过需提供执行结果；
- 不把源码存在、单测、集成测试、AVD、真机证据混为一档；
- 不通过外部源仓库搜索弥补证据包缺失；应由审计组织者有意识地补充同基线材料；
- 新证据包发布前不得向模型声称审计覆盖完整数据面。

### Gate 2 — 三模型独立审计（待开始）

- 三个模型收到相同版本的 MANIFEST、证据文件和任务书。
- A 部分先独立完成；每个模型只可在自己的后续 B 部分看到自己的 A 报告。
- 不向模型提供其他模型的新轮次报告。
- 每个模型单独归档原始输出、续写、截断记录和接收时间/顺序。
- 统一使用“源码事实、可达调用链、机制闭环、自动化测试、AVD、真机”证明等级。
- 每个发现记录严重程度、证据位置、触发条件、置信度、未知项和最小补证。

### Gate 3 — 跨模型对照与独立性审查（待开始）

- 先归档三份原始报告，再生成矩阵。
- 分开标记报告一致、真正独立印证、模型间冲突、独立性污染、证据不足。
- 模型数量/共识不作为缺陷成立的证据。
- 对争议项回到同基线原始源码和测试复核。

### Gate 4 — 补证与整体审计结项（待开始）

- 对未闭合调用链补齐源码上下文；
- 对竞态补确定性测试证据；
- 对跨路径发送/接收/ACK 补端到端证据；
- 对 OEM/热点/VPN/漫游场景区分自动化证据与设备验收；
- 对资源能耗报告实测值或代理指标；无测量不得声称 near-zero energy；
- 输出整体报告、未验证事项、残余风险和结项裁决。

### Gate 5 — 统一整改计划（审计结项后）

把 L3-B01 R1–R4、CODE-COST-01/02 候选项和新审计发现统一去重，形成：
- 问题唯一 ID 与严重度；
- 代码/测试影响范围；
- 依赖关系和实施顺序；
- 是否需要架构决策；
- 回归测试、CI、AVD/真机验收标准；
- 资源/能耗影响；
- 是否需要单独设备验证。

### Gate 6 — 分批实施（另行明确授权）

- 只在 Integration 进行代码修改；
- 每批一个清晰目标和边界；
- 每批运行相关测试、构建及 CI，并跟踪至终态；
- 任何失败都要修复并重测，CI 未结束不算完成；
- 每批评估事件驱动、空闲 CPU/Wakeup/流量、轮询/定时器、扫描、Listener/Socket/MulticastLock 生命周期及 Wi-Fi/Mobile/VPN/Hotspot/STA+AP/漫游行为；
- 生产分支运行时代码仍冻结；生产推广必须另行明确批准。

## 7. 本轮治理约束

1. 本台账建立和更新只发生在独立审计仓库 `main`。
2. 不因本台账建立而修改 Integration 或 Production 代码。
3. 不触发 CI、不部署、不安装 APK、不操作设备。
4. 不把审计授权理解为修改授权。
5. 不将历史基线的结论直接套用于升级后新基线；每条新结论必须引用本轮证据版本。
6. 任何未交付材料明确标为缺失/待补，不推测其内容。
7. 生产权威分支继续承担治理文档与生产基线职责；Integration 是后续开发、测试和审计对象。
8. 远端 Peer 协同信息只作为观察证据和候选线索；本机独立验证并保留最终决策权，不在本轮审计前启动第二套传输系统或完整协同运行时。

## 8. 当前下一步

**唯一下一步：关闭 Gate 0 的验证阻塞。** 确认本地 Integration 工作区状态，判断 E2 Cuttlefish preflight 失败是否属于本轮审计必须通过的环境门槛，并取得与审计范围相匹配的成功构建/CI证据，或书面限定本轮不以该预检作为准入条件。

Gate 0 通过后再制作统一证据包。当前不启动 CODE-COST-03，不做任何代码修改。


## 9. Gate 0 本次只读核对记录（2026-12-30）

### 9.1 Integration 基线

- Repository: `shua00/rebackmyphone3`
- Branch: `integration/device-finder-mainline`
- HEAD: `760615d1740aa4e4aa2b47c68bb42bc2ed28789b`
- Tree: `8adb341a7e8c5ef86ff037e01cf13409f797a1a9`
- Commit time: `2026-12-29T14:12:29Z`
- Commit message: `CI: validate installed Cuttlefish launcher without assuming internal binary name`
- Remote tree: 544 entries; recursive Git tree response was not truncated.
- GitHub branch metadata reports no branch protection / required status checks. This is repository configuration metadata, not a source correctness judgment.
- Remote GitHub API does not expose the user's local uncommitted worktree state. That part of Gate 0 remains unverified.

### 9.2 CI evidence on this exact HEAD

Only one Actions run was returned for this exact `head_sha`:

- Workflow: E2 Cuttlefish Ethernet Capability Preflight
- Run: [52538543762](https://github.com/shua00/rebackmyphone3/actions/runs/52538543762)
- Run number: 18
- Status: `completed`
- Conclusion: `failure`
- Job: `Create current Cuttlefish phone with Ethernet and verify Wi-Fi coexistence`
- Failed step: `Extract matching host and product artifacts`. Its script runs `unzip -q`, then checks `/usr/lib/cuttlefish-common/bin/launch_cvd` and `$CF_HOME/product/android-info.txt`.
- The job log confirms host virtualization/TAP prerequisites passed and the 1.3 GB product ZIP download completed. The extraction/check step then exited 1 without printing which command failed; because the script uses `set -e` and quiet unzip, the exact failing subcommand is **not proven** by the available log excerpt.
- Subsequent Cuttlefish creation step: skipped.
- Diagnostics/evidence upload steps: completed successfully; uploaded artifact `e2-cuttlefish-ethernet-preflight-52538543762` is only 631 bytes, so it does not provide substantive guest/device evidence.

No successful Android build or complete integration CI run for this exact HEAD was returned by the queried Actions runs endpoint. This is a query-bounded statement; it is not proof that no other external validation exists.

### 9.3 Gate 0 decision

`BASELINE_IDENTIFIED_VALIDATION_BLOCKED`

The source baseline is now identified, but it is **not yet accepted as a validated upgraded audit baseline** because:
1. the only Actions run returned for this exact HEAD is failed;
2. no successful build/full validation evidence on this exact HEAD was returned;
3. local worktree cleanliness cannot be established through the remote branch API.

Before Gate 0 can pass, determine the exact failed command in the E2 extraction/check step (or classify it as an environment/tooling limitation with evidence), decide whether E2 Ethernet preflight is a required acceptance gate for this audit scope, obtain a successful relevant build/CI baseline or explicitly document the accepted validation boundary, and confirm the local Integration worktree state. Do not silently treat the failed E2 run as success.

No CI was triggered or rerun during this read-only check. No source code, tests, workflow, Production branch, device, or deployment was changed or operated.


Additional log review:
- Job ID: `162550019787`.
- Host prerequisites, package installation, current Cuttlefish build resolution, and product ZIP download steps completed successfully.
- The failure occurred in the combined extraction/host-tool/product-metadata step. The current job log does not expose the exact failing command, so no root cause is assigned.
- No rerun, workflow edit, or artifact mutation was performed.
