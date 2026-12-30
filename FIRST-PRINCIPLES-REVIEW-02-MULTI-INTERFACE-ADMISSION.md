# L3-B01 原始证据复核 02：多接口候选消歧与 Hotspot AP 保留

状态：阶段性裁决（证据边界内）；不是最终产品缺陷定案，也不是修复授权。
复核对象：`LanNetworkPath.enumerateLocalInterfaceCandidates()` → `LanPathReconcileSnapshot.capture()` → `LanPathSet.select()`。
证据边界：仅使用独立审计包内源码、TrackingService 摘录和对应单测。

## 1. 暂定结论

**多候选处理的行为已由源码直接证明；其对真实 Hotspot AP 的误丢弃风险成立，但哪些候选是 AP、哪些是 Ethernet/USB/P2P/虚拟接口，在当前模型中无法可靠区分。**

已证明的行为：
1. 本地候选枚举会收集所有 up、非 loopback、带 site-local IPv4 的接口，不识别接口角色。
2. Cellular/VPN 接口名会被排除；Wi-Fi Network 已代表的接口名/地址会被排除；与已选 Network 路径子网重叠的候选也会被排除。
3. 过滤后若有多个候选：
   - 当前没有 Android Network 路径时，抛出 IOException；
   - 已有 Android Network 路径时，直接清空全部候选。
4. 过滤后恰好一个候选时，该候选进入 Path Set。
5. Hotspot Registry 在 TrackingService 摘录中被更新，但在可见的 Snapshot capture / LanPathSet.select 调用链中没有被传入或用于候选消歧。

因此，“多候选导致热点候选被清空/拒绝”是源码可证明的控制流；“某个真实设备上被清掉的候选一定是 AP”则仍需设备接口证据。

## 2. 候选来源与身份信息

### 2.1 本地枚举范围过宽，角色未知

`LanNetworkPath.enumerateLocalInterfaceCandidates()` 遍历所有 NetworkInterface：
- 只要求 interface up 且非 loopback；
- 收集 site-local IPv4；
- 不按 Ethernet、USB tether、P2P、热点 AP、虚拟网卡等 transport/角色分类；
- 代码注释明确说明不猜测 OEM 接口名，并将结果定义为 candidates。

证据：`01-network-path/source/LanNetworkPath.java` 第 49–86 行。

这是保守的 OEM 兼容策略，但产生了一个事实：candidate 不等于 hotspot interface，也不等于可绑定/可达路径。

### 2.2 Network 正式枚举与本地候选枚举存在角色信息落差

`LanPathReconcileSnapshot.capture()` 只将 Wi-Fi Network 生成正式 Android Network Path；Cellular/VPN 用于收集 excluded interface 名；其他 transport 不生成正式 Network Path。随后仍会调用 `localInterfaceCandidates()`，把本地接口候选交给 `LanPathSet.select()`。

证据：`LanPathReconcileSnapshot.java` 第 72–157 行。

因此，Ethernet 等未进入正式 Network Path 的 transport，若同时拥有 site-local IPv4，可能重新以无 Network 归属的 LOCAL_INTERFACE_CANDIDATE 身份进入后续选择。是否应纳入 LAN Path 是产品策略问题，但当前候选模型无法证明其是 AP。

## 3. LanPathSet.select 的精确行为

源码第 28–82 行依次执行：

1. 验证并加入 Android Network Paths，同时记录已代表的 interfaceName 和 localAddress。
2. 对本地候选做完整性验证。
3. 排除 Cellular/VPN 的 interfaceName。
4. 排除已由 Android Network 表示的 interfaceName。
5. 排除已由 Android Network 表示的相同 localAddress。
6. 排除与已选 Network Path 子网重叠的候选。
7. 对剩余候选数量分支处理：
   - `eligibleCandidates.size() > 1 && selected.isEmpty()`：抛出 `IOException`；
   - `eligibleCandidates.size() > 1 && !selected.isEmpty()`：`eligibleCandidates.clear()`；
   - `eligibleCandidates.size() == 1`：加入唯一候选。

这意味着：
- AP-only + 两个未代表候选：整个 capture 失败，提交阶段不会收到新快照；调用方保留上一个完整计划（若此前无计划，则不会建立本次计划）。
- STA + AP + 另一个未代表接口：所有剩余候选一起被清空，AP 不会进入 Path Set，但 Wi-Fi Network Path 仍可保留。
- STA + 单个独立 AP 候选：候选可能被加入。
- 如果 Ethernet 是唯一未代表候选，它也可能被加入；模型没有证据把它识别为 AP。

证据：`01-network-path/source/LanPathSet.java` 第 28–82 行；调用方 fail/defer 语义见 `LanPathReconcileSnapshot.java` 第 144–157 行。

## 4. 子网重叠规则：不要过度定性

`overlapsSelectedSubnet()` 使用两侧 prefix 的较小值计算共同网络前缀。对于两个 CIDR 地址段，只要较短前缀内相同，它们就存在地址空间重叠。此规则在数学上是合理的“重叠检测”，并不天然是实现错误。

但它会将以下情况一并排除：
- 真实重复接口/同一二层 LAN 的重复观测；
- STA 与 AP 分属不同接口但地址空间重叠的场景；
- 由于网络规划或设备配置产生的部分重叠网段。

当前代码没有足够的接口角色、路由表或二层隔离信息来区分上述情况。故准确表述应是：**策略选择了 fail-closed 的重叠排除；其在 STA+AP 同网段/重叠网段场景可能牺牲真实 AP 路径可见性。** 不能仅凭这一点断言其应无条件保留 AP。

证据：`LanPathSet.java` 第 90–105 行。

## 5. Hotspot Registry 是否参与消歧

`LanHotspotInterfaceRegistry` 仅从 `TETHER_STATE_CHANGED` 的 `activeArray` 解析接口名，并以不可变 Set 发布。缺失 extra 时清空集合。

TrackingService 摘录可见两处更新：
- hotspot receiver onReceive；
- sticky broadcast 注册返回值。

但当前 capture 调用只调用 `LanPathReconcileSnapshot.capture(cm, SDK_INT)`，其 Android adapter 的 `localInterfaceCandidates()` 直接调用 `LanNetworkPath.enumerateLocalInterfaceCandidates()`；`LanPathSet.select()` 参数也没有 Registry。当前提供的 TrackingService 摘录未显示其它消费点。

因此，**在本批可见调用链中，Registry 没有帮助 LanPathSet 从多个候选中识别 AP**。但证据包并非 TrackingService 全文件，不能将此结论扩大成整个应用绝无消费者。

证据：
- `LanHotspotInterfaceRegistry.java` 第 1–31 行；
- `LanHotspotInterfaceRegistryTest.java` 第 1–43 行；
- `TrackingService.network-path-excerpts.txt` 原始行 5307–5310、5330–5337；
- `LanPathReconcileSnapshot.java` 第 49–70、144–157 行。

## 6. 测试证明范围

现有 `LanPathCandidateAdmissionTest` 只有一个测试：Wi-Fi 与 radio0 同网段，radio0 被排除，Path Set 保留 Wi-Fi。它没有覆盖：
- 两个或更多未代表候选；
- AP-only 多候选抛异常；
- STA+AP+第三接口时 AP 被清空；
- Ethernet/USB/P2P 与 AP 混合；
- STA+AP 同网段或部分重叠；
- Hotspot Registry 是否改变候选选择。

`LanHotspotInterfaceRegistryTest` 只验证 activeArray 解析、替换和缺失 extra fail-closed，不验证 Registry 与候选选择集成。

证据：
- `LanPathCandidateAdmissionTest.java` 第 1–40 行；
- `LanHotspotInterfaceRegistryTest.java` 第 1–43 行。

## 7. 本轮裁决表

| 命题 | 结论 |
|---|---|
| 本地候选枚举能区分 AP 与 Ethernet/USB/P2P | 否，已证实不区分 |
| 多候选且无 Network Path 时抛异常 | 是，已证实 |
| 多候选且已有 Network Path 时清空全部候选 | 是，已证实 |
| STA+AP+第三个候选时 AP 一定被丢弃 | 若 AP 与第三候选都通过前置过滤并同时留在 eligibleCandidates，成立；具体设备条件需验证 |
| Hotspot Registry 在可见 capture/select 链中参与消歧 | 否，已证实当前链路没有传递/读取它 |
| 整个应用绝无 Registry 消费点 | 未证实，TrackingService 仅为摘录 |
| 重叠前缀算法本身错误 | 未证实；数学上实现了 CIDR 重叠判断，争议在策略是否适合 AP |
| 当前测试证明多候选策略正确 | 否 |

**最终阶段性标签：候选消歧的 fail-closed 行为已证实；对 AP 路径的误丢弃风险高可信，但设备角色归属和真实触发频率未证实。**

## 8. 下一步最小验证集

先不改架构，补齐可重复的纯 JVM/Robolectric 组合测试：
1. STA + AP 两候选：AP 保留；
2. STA + AP + Ethernet 三候选：明确拒绝原因，不静默清空；
3. AP-only + 两个候选：结果显式为 ambiguous，不把未知候选当作可达路径；
4. 同网段与部分重叠网段分别测试，断言策略；
5. Cellular/VPN excluded interface + AP 候选，验证排除精确性；
6. Registry activeArray 提供 AP 接口名时，与候选集成测试；缺失/过期/伪造/广播未送达时必须安全降级；
7. 单一 Ethernet 候选不得仅因“唯一”就自动宣称为 AP 或可达路径。

如果将 Registry 接入候选选择，必须保留它是弱观察信号：active tether interface 可以提高候选优先级，但不能单独证明 IP 已就绪、Socket bind 成功或对端可达。仍需本机验证与发送/接收证据。

## 9. 资源与架构边界

- 当前枚举是事件触发的全接口枚举；修复不能改成周期扫描。
- 多候选消歧应复用已取得的接口/路由观察，不额外启动持续探测或第二套传输。
- Registry 的 Set 快照内存成本很小，但广播更新可能遗漏或受 OEM 限制；必须有明确的未知状态，不能把空集合一概解释为“没有 AP”。
- 任何候选进入计划仍只代表本机接口观察，不代表 Socket 路由/回程可用。
- 无能耗实测；不得声称 near-zero energy。

## 10. 完整性声明

本复核覆盖 LanPathSet、LanNetworkPath、LanPathReconcileSnapshot、LanHotspotInterfaceRegistry、TrackingService 指定摘录及两份相关单测。由于 TrackingService 是部分摘录，Registry 在包外是否存在其它消费者仍未知；由于没有真实设备接口/路由观测，不能确定被清空的某个候选是否为有效 AP。
