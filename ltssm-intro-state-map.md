# LTSSM 入门状态职责地图

- 建议文件名：`ltssm-intro-state-map.md`
- 建议落点：`compliance-pcie/` 仓库根目录
- 路线图位置：PCIe 一致性测试专题第 3 项，LTSSM 入门状态职责地图
- 核查日期：2026-12-14
- 文档性质：**教学地图、诊断入口和证据记录模板**；不是 PCI Express Base/CEM/PHY Test Specification 的完整状态机替代品
- 资料范围：公开资料；PCI-SIG 官方公开资料与二手公开资料分开列出
- 规范版本策略：未有同版本受控正文核对的条款号、定时器、ordered-set 计数、精确子状态转移和限值均标为待锁定

> 本轮只做 LTSSM 入门地图。文档不展开 RX、协议层规范正文、DP、USB、Thunderbolt，也不把任何厂商 IP 的状态编码当作 PCI-SIG 的通用编码。

## 1. 先确定这张图能回答什么

LTSSM（Link Training and Status State Machine）可以作为观察链路从复位/检测、训练、配置、正常传输、恢复和低功耗路径的第一层索引。它回答的是“链路训练/状态机目前走到了哪里、停在了哪里、看到了哪些训练证据”。

它不单独回答：

- 某个 TX 眼图、TX jitter 或 preset 是否满足适用的电气限值；
- RX 是否满足接收器灵敏度、均衡或 BER 要求；
- 配置空间、枚举、DLL/协议层事务是否全部正确；
- REFCLK 是否满足某个独立时钟测项；
- Add-in Card 的判据是否适用于 System Board；
- Gen6/PAM4 的判据是否可以从 NRZ 代际搬过来。

PCI-SIG 的公开材料把 LTSSM 主状态图与互操作/压力测试分开描述，并明确提醒电气合规并不保证系统级互操作性和鲁棒性。

### 1.1 本图的阅读规则

1. “进入条件”和“退出去向”只写**教学级别的典型关系**，不是完整状态转移表。
2. 具体的 substate、计时器、ordered-set 数量、速率改变条件和异常分支必须回到适用版本的受控 Base/CEM/PHY Test Specification 核对。
3. “常见卡住原因”是排查类别，不是看到某个状态就能下出的根因结论。
4. LTSSM 状态日志、PIPE/内部调试信号、协议分析器和示波器证据要互相对齐；单看状态名不够。
5. 前面 TX 电气小步中的 Signal Quality、Jitter、Preset/EQ、target channel 只解释电气链路的一部分，不能替代复位、REFCLK、lane 映射、训练序列和协议层证据。

## 2. 主状态职责表（教学地图）

下表把常见顶层状态和教学中常见的子状态合并展示。不同代际、不同 PHY 模式、retimer/多段链路和不同 IP 实现可能有更多子状态或不同显示名称。

| 状态 | 教学职责 | 典型进入条件（高层） | 典型退出去向（高层） | 首要观察证据 | 常见卡住原因类别 |
|---|---|---|---|---|---|
| **Detect**（常见 `Detect.Quiet` / `Detect.Active`） | 上电、基本复位或重新训练后的起点；确认远端接收端/终端是否存在，并决定是否开始训练 | Fundamental reset 释放、链路重新初始化、训练失败返回、禁用或低功耗路径重新启动 | 检测到远端接收端后进入 Polling；未检测到或检测条件失败时留在/返回 Detect | LTSSM 状态时间线；receiver-detect/termination 结果；Electrical Idle；PIPE `rxelecidle`、`rx_signaldetect`、检测控制/结果；电源与复位日志 | `PERST#`/内部 reset 未释放；电源或时钟未就绪；AC 耦合/终端/OCT/接收检测问题；差分对接错、极性或 lane 路由错误；通道断路或连接器问题 |
| **Polling**（常见 `Polling.Active`、`Polling.Configuration`、`Polling.Compliance`） | 交换训练 Ordered Sets，获得基本接收/符号或块锁，传递速率、lane 和训练能力信息，并决定继续配置还是进入合规模式 | Detect 成功、开始发送训练序列 | 训练序列被正确识别后进入 Configuration；训练失败可回 Detect 或进入 Recovery；被测试控制导向时进入 Compliance | TS1/TS2 的出现、连续性和字段；PIPE `txdata/rxdata`；速率；lane 数；`rx_signaldetect`；协议分析器中的 Ordered Set/Link Event | TX/RX 波形或通道导致 Ordered Set 无法识别；REFCLK/复位不稳定；速率或训练能力不一致；lane 极性/反转/编号错误；测试控制意外强制 Compliance |
| **Configuration**（常见 `Configuration.Linkwidth.*`、`LaneNum.*`、`Complete`、`Idle`） | 给 lane 分配逻辑编号，协商/确认 link width，完成从训练到可用链路的配置准备 | Polling 中双方已经能识别训练序列并开始协商 | 完成配置后进入 L0；失败可返回 Recovery/Detect；定向测试可进入 Loopback/Disabled 等路径 | TS1/TS2 中 Link Number、Lane Number、宽度相关字段；每条 lane 是否被接受；协商宽度/速率；协议分析器时间戳 | lane map 或 lane reversal 错误；宽度不匹配；某些 lane 信号质量不足；训练字段不符合预期；对端能力/配置或协议控制不一致 |
| **L0** | 正常链路状态，允许 DLL/事务流量和控制信息，作为低功耗、Recovery、Hot Reset 等路径的起点 | Configuration 完成并进入正常工作 | 正常情况下可进入 L0s/L1/L2；检测到错误或速率/均衡请求时进入 Recovery；也可被 Disabled、Hot Reset 或 Loopback 事件打断 | LTSSM=L0；LinkUp/DLL 状态；实际 TLP/DLLP 流量；协商速率和宽度；错误计数；长时间稳定性 | 通道/SI margin 不足；TX/RX EQ 不合适；REFCLK/电源波动；协议错误、软件电源管理、热复位或对端异常 |
| **Recovery**（常见 `RcvrLock`、`RcvrCfg`、`Speed`、`Equalization` 等） | 在链路已训练或正在变更时恢复接收锁定、重新交换训练序列，完成速率改变或均衡重做 | L0 中检测到错误/失锁、请求改变速率、均衡重做或链路恢复事件 | 恢复成功后回 L0；某些失败分支回 Configuration/Detect，或进入测试/禁用路径 | Recovery 子状态时间线；TS1/TS2；当前速率和目标速率；EQ phase/ preset 请求；错误计数；示波器/协议分析器相关联的波形 | SI/通道损耗、jitter、preset/EQ 不足；REFCLK 质量；目标速率能力/协商不一致；某 lane 失锁或 lane 映射错误；协议层触发的恢复请求 |
| **L0s** | 快速、较浅的链路低功耗状态，通常围绕一条 lane 的 Electrical Idle 与快速恢复 | L0 中满足低功耗/空闲条件或 ASPM 策略允许 | 有数据/唤醒时返回 L0；异常或更深路径可能转入 Recovery/L1，精确分支按版本核对 | LTSSM/L0s 进入退出时间；Electrical Idle 进入/退出；ASPM 控制；时钟和唤醒事件 | ASPM/电源管理控制；Electrical Idle exit；参考时钟/电源稳定性；对端不接受相同低功耗路径 |
| **L1** | 更深的链路低功耗状态，涉及更长的唤醒和电源/时钟协同 | L0 中双方完成 L1/ASPM 进入条件，或软件请求低功耗 | 唤醒后返回 L0；更深关断/重初始化可能进入 L2/Detect，确切路径按版本核对 | LTSSM、ASPM/L1SS 控制位、PM 事件、Electrical Idle、REFCLK/电源状态、链路恢复日志 | 电源状态/时钟 gating；ASPM 能力或策略不匹配；唤醒顺序；reset/PM 协议；对端未响应 |
| **L2** | 链路的深度关闭/断电语义入口；为重新初始化或系统电源流程提供状态 | 软件/电源流程要求链路进入更深关闭状态 | 重新上电或重新初始化后通常回到 Detect/训练路径；具体路径按版本与实现核对 | PM 状态、LTSSM、PERST#/电源时序、link down、重新训练日志 | 电源时序、唤醒/复位、REFCLK 重新启动、对端状态不同步；软件控制 |
| **Hot Reset** | 通过链路传播热复位，使双方放弃当前链路工作并重新进入训练/初始化语义 | L0 或其他可接受路径收到/发出 Hot Reset 请求；常与 Secondary Bus Reset 相关 | 复位传播完成后重新训练，通常回 Detect/相应初始化路径；精确分支按版本核对 | TS1 Hot Reset bit；LTSSM；LinkUp/Link Training；协议分析器中的 reset event；软件 reset 时间戳 | reset 没有传播或被错误屏蔽；对端不在预期状态；lane/时钟/电源不稳定；软件将 Hot Reset 与 fundamental reset 混用 |
| **Loopback** | 定向测试状态，用于把收到的数据或测试模式回送，观察链路/电气 margin；不是正常链路工作的常驻状态 | 测试控制或对端通过训练序列请求 Loopback | 退出到 L0、Recovery、Detect 或 Disabled 等路径取决于测试方向和条件 | TS1 Loopback bit；Loopback master/slave 角色；回送数据/测试模式；BER/错误；LTSSM 子状态 | master/slave 角色或入口条件错误；训练序列字段错误；lane 极性/映射；测试模式/速率不一致；电气 margin 不足 |
| **Disabled** | 明确禁止当前已配置链路，提供软件/测试控制的 Link Disable 语义 | 软件设置 Link Disable、实现控制或异常处理要求停链路 | 重新启用后进入重新训练/Detect；精确路径按版本核对 | Link Disable 位；LTSSM；DLL down/DL inactive；软件控制日志；重新启用时间线 | 软件/配置位未按预期清除；对端仍认为链路可用；reset/PM 状态不同步；把 Disabled 当成电气故障 |
| **Compliance**（常见为 `Polling.Compliance` 或版本相关合规子状态） | 输出规范定义的合规模式/测试模式，方便电气测试或定向测试；不等同于普通链路训练成功 | 测试控制、特定训练失败路径或合规入口条件使 LTSSM 进入该状态 | 由测试控制、重新初始化或版本规定条件退出；精确条件/计时器待锁定 | 合规模式波形/模式标识；LTSSM；速率与 preset；测试控制寄存器/PIPE 信号；示波器 | `test_in`/测试控制强制进入；差分对接反、训练失败；误把 Compliance 波形当成正常数据；测试设备/夹具配置错误 |

### 2.1 关于状态名称和子状态

- `Detect.Active`、`Polling.Active`、`Recovery.RcvrLock` 等名称常见于协议分析器、PIPE 监视器和厂商 IP，但显示名称不等于所有实现的规范编码。
- PCI-SIG 公开 FAQ 确实讨论过 Polling、Configuration、Recovery 等子状态的训练序列和转移问题，但这些 FAQ 条目可能针对旧版本或特定勘误，不能直接当作 Gen5 通用定时器或计数值。
- PCI-SIG 公开 Gen5 系统实现 Webinar 的主状态图包含 Detect、Polling、Configuration、L0、L0s、L1、L2、Recovery、Disabled、Hot Reset、Loopback；同时提醒 Loopback 不是正常 Link 操作必经状态，但可用于电气 margin 测量。
- PCI-SIG 公开材料还强调 LTSSM 压力测试应覆盖 Hot Reset、Link Disable/Enable、L1、速率改变和 TX EQ redo 等场景；这解释了为什么“能到 L0”不等于所有 LTSSM 路径都已验证。

## 3. “某状态跳不过去先看哪一类证据”诊断路由

先记录**最后一个稳定状态、重复路径、速率、宽度、lane 数、训练序列和时间间隔**，再按下表选择第一类证据。状态本身是定位入口，不是根因诊断。

| 观察到的现象 | 第一类证据 | 第二类证据 | 与 TX 电气小步的挂钩 | 先不要误判为 |
|---|---|---|---|---|
| Detect.Quiet 长时间不动 | 复位/电源/REFCLK 是否释放和稳定；LTSSM 是否被 IP 保持在 reset | receiver-detect 控制和结果、远端终端、`rx_signaldetect`/`rxelecidle` | TX Signal Quality 眼图不能证明 reset、REFCLK 或接收检测控制正确；target channel 也不能替代 receiver-detect 证据 | “TX eye pass，所以一定能进入 Polling” |
| Detect.Active 与 Detect.Quiet 循环 | 电气 receiver detect、终端、AC 耦合、OCT、连接器/线缆连续性 | lane 极性、差分对连接、远端供电和复位 | 需要在实际采集路径和正确参考面看 Signal Quality/通道；但 TX 判据只能解释波形质量，不直接证明终端检测成功 | 直接把它归为协议层或配置空间问题 |
| Detect → Polling 后很快返回 Detect | 训练序列波形、REFCLK、双方速率能力和复位时序 | TS1/TS2 是否可识别、lane map/极性 | TX eye/jitter/preset 可帮助判断 Ordered Set 是否被电气损坏；REFCLK jitter 仍要单独测 | 把 REFCLK jitter 当成 TX data jitter，或只看单个 TX preset |
| Polling.Active 重复，进不了 Polling.Configuration | PIPE/协议分析器中的 TS1/TS2、Ordered Set 错误、Link/Lane number 字段 | lane 反转/极性、速率协商、SI/均衡 | 对应前面 Preset/EQ、Signal Quality、Jitter 的电气证据；target channel 只在适用的 Signal Quality 测试中有意义 | 直接套用旧版本训练序列计数或定时器 |
| 进入 Polling.Compliance 或合规模式但没有预期测试 | 测试控制寄存器/`test_in`/合规模式触发源 | 差分对是否 TX/RX 接反、训练失败路径、夹具连接 | Compliance 波形可作为电气观察对象，但不等同于正常 L0 TX 判据；不能用合规模式波形替代普通链路训练证据 | 把 Compliance 进入本身判成 DUT 电气不合格 |
| Polling → Configuration 后卡住 | 每 lane 的 TS1/TS2 Link/Lane number、宽度接受、lane 激活情况 | capability/配置协商、lane reversal、协议分析器事件 | 如果 Ordered Set 在正确 TP 已明显损坏，再回看 Signal Quality、jitter、preset/EQ；否则先看 lane/协议字段 | 只重测 TX 眼图而不看 lane 编号 |
| Configuration 完成不了，宽度变窄或反复重来 | 协商宽度、每 lane 的训练结果、lane map/反转/极性 | 对端能力、软件策略、连接器 lane wiring | 低质量 lane 可能与 Signal Quality/EQ 有关；Add-in Card 的结果不能搬到 System Board | 把所有降宽都归为“通道损耗不够” |
| Recovery.Speed / Equalization 阶段反复 | 当前/目标速率、EQ phase、preset 请求/响应、TS1/TS2、错误计数 | REFCLK 相位噪声/抖动、通道损耗、lane-specific SI、功耗/温度 | 这里最直接挂钩前面 Preset/EQ、Signal Quality、TX Jitter；target channel 必须按适用项目、DUT 类型和参考面使用 | 用 NRZ 的电气判据解释 PAM4，或把 REFCLK jitter 当 TX jitter |
| L0 与 Recovery 频繁往返 | 错误计数、接收锁定、速率、EQ、REFCLK 和长时间波形 | 事务/协议错误、供电/温度、retimer/多段链路状态 | TX Signal Quality/Jitter/Preset 只能解释电气链路可能性；必须与协议错误和系统时序并查 | “TX 电气 pass，所以 Recovery 一定是软件 bug” |
| L0s/L1 进入或唤醒失败 | ASPM/PM 控制、Electrical Idle、REFCLK/电源/唤醒事件 | 对端 PM 状态、软件策略、复位/时钟 gating | 这不是 Signal Quality target channel 的替代测试；REFCLK 与 TX jitter 继续分开 | 用普通 L0 TX 眼图 pass 判定低功耗路径必然正确 |
| L2 后无法重新建立链路 | 电源、REFCLK、PERST#/reset 和重新初始化顺序 | 对端 PM/软件状态、重新 Detect 的 receiver-detect | 不属于单一 TX preset/jitter 判据能关闭的问题 | 把 L2 唤醒失败当作 TX channel target-loss 问题 |
| Hot Reset 后停在 Detect/Polling | TS1 Hot Reset bit、双方 LinkUp/Link Training、reset 时间线 | 电源/REFCLK、lane wiring、对端是否传播/接受 reset | TX 波形可用于判断训练序列是否损坏，但不能证明 reset 传播语义正确 | 把 Hot Reset 等同于 fundamental reset |
| Loopback 进入不了或 BER 很差 | Loopback bit、master/slave 角色、回送模式、速率和 lane 映射 | 电气 margin、通道/夹具、测试模式 | Loopback 可用于电气 margin，但不等于正常 Link L0；AIC 与 System Board 判据不能互搬 | 把 Loopback pass 当作完整系统互操作 pass |
| Disabled 无法重新启用 | Link Disable 控制位、DLL/DL 状态、软件日志 | reset/PM、对端状态 | 与 TX electrical 小步没有直接一一对应关系 | 把 Disabled 状态本身解释成信号完整性失败 |

### 3.1 证据的最小组合

对一个卡住点，至少保存：

1. LTSSM 状态和子状态时间线；
2. 速率、宽度、lane 数和 lane-specific 状态；
3. TS1/TS2/Compliance/Loopback 等训练序列或模式证据；
4. PIPE 或等效内部调试信号（例如 receiver detect、Electrical Idle、LinkUp、Link Training、协商速率/宽度）；
5. 如果怀疑电气问题，保存**与该 DUT 类型、测试点、速率和参考面匹配**的 TX Signal Quality/Jitter/Preset 证据；
6. REFCLK 单独的时钟证据；
7. 复位、电源、软件控制和协议分析器事件的时间关联。

厂商公开调试资料也采用类似分层：先看是否达到 L0，再看是否频繁 Recovery；然后根据观察到的 Detect/Polling、速率、宽度和 lane 信号选择电气、时钟、lane 或协议证据。

### 3.2 哪些现象不能由前面的 TX 电气判据单独解释

以下现象即使 TX Signal Quality、TX Jitter、Preset/EQ 在适用测试点通过，也不能单独下结论：

- Detect 长时间不动且 receiver detect 未成功；
- `PERST#`、内部 reset、电源或 REFCLK 没有按时序释放；
- lane 极性、lane reversal、lane numbering 或连接器布线错误；
- TS1/TS2 字段、Link/Lane number、宽度协商或其他训练协议字段错误；
- 进入 Compliance、Hot Reset、Disabled、Loopback 的控制条件不正确；
- L0s/L1/L2 的 ASPM、电源、时钟 gating 和唤醒流程错误；
- 系统级枚举、配置空间、事务/完成包或 DLL/协议层错误；
- 另一端、retimer、连接器或多段链路的状态没有同步。

反过来，LTSSM 卡在 Polling/Recovery 也不能自动证明 TX 电气不合格；必须把波形、通道、REFCLK、训练序列和控制信号放在同一条证据链中。

## 4. 四问验收：LTSSM 观察与一致性判据的边界

### 4.1 测谁？

记录：

- Root Port、Endpoint、Add-in Card、System Board、retimer 或其他链路角色；
- lane 编号、实际 lane 宽度和方向；
- 代际/速率以及 NRZ/PAM4 模式；
- 观察的是 LTSSM、TX Signal Quality、TX Jitter、Preset/EQ、REFCLK、Loopback 还是 Hot Reset；
- 适用的 Base/CEM/PHY Test Specification、MOI、工具版本和 DUT revision。

**本地图不定义 Gen6/PAM4 的 LTSSM 电气判据。** NRZ 的眼图、jitter、preset 或 EQ 判据不能搬到 PAM4。Add-in Card 的判据也不能搬到 System Board；Gen5 System Board 的具体适用状态和一致性要求仍按同版本受控资料锁定。

### 4.2 给什么激励？

把激励、通道和观察状态分开写：

- LTSSM bring-up：复位释放、REFCLK、对端存在、训练序列、速率/宽度能力、软件控制；
- TX Signal Quality：适用 test pattern、preset、CBB/CLB/target channel 和参考面；
- TX Jitter：适用 jitter pattern、采集设置和算法；
- Preset/EQ：规范规定的 preset/EQ 请求和响应；
- Hot Reset/Loopback/Compliance：定向控制或训练序列请求；
- REFCLK：独立的时钟源、测量点和时钟判据。

`target channel` 是传输条件，不是激励；`TX jitter` 不是 `REFCLK jitter`；Loopback/Compliance 模式也不等于正常 L0 数据流。

### 4.3 在哪观察？

至少分三层记录：

1. **LTSSM 观察面**：IP 状态寄存器、PIPE/调试端口、协议分析器或仪器 LTSSM log；
2. **电气采集面**：CBB/CLB、die/pad、fixture connector、probe 或示波器输入；注明 calibration/acquisition reference plane；
3. **评价面**：该具体测试项目规定的参考面，例如某个接收端等效面、训练序列观察面或状态机内部观察点。

TX 电气测试中的 embedding/de-embedding 不能被默认为 LTSSM 状态机证据。必须记录 RAW waveform、处理后的 waveform、模型状态、工具版本和对应 LTSSM 时间戳。

### 4.4 哪条判据定通过？

分两层，不混写：

1. **LTSSM/互操作观察结论**：在指定初始化、速率、宽度、复位、低功耗、Hot Reset、Loopback 或 Compliance 场景下，状态转移和稳定性符合适用测试计划；所有观察证据可追溯。
2. **电气一致性结论**：在相应 DUT 类型、TP、速率、参考面和模型处理下，TX Signal Quality、TX Jitter、Preset/EQ 或 REFCLK 的专门判据满足对应规范/MOI。

“到达 L0”不是 TX 电气 pass；“TX 眼图 pass”也不是 LTSSM、枚举、低功耗或 Hot Reset pass。PCI-SIG 公开材料明确将电气合规与系统级互操作/鲁棒性分开，并把 LTSSM stress tests 作为另一类验证。

### 4.5 证据不足时的结论格式

若缺少适用版本、状态日志、训练序列、参考面、工具配置或控制事件，结论只能写：

```text
LTSSM observation: INCOMPLETE / EVIDENCE INSUFFICIENT
Electrical compliance: NOT ASSESSED
Root cause: NOT DETERMINED
```

不能把“状态卡住”直接写成“TX 眼图失败”，也不能把“TX 眼图通过”直接写成“链路训练通过”。

## 5. 与前面 TX 电气小步的边界

| 前面小步 | 可以帮助解释的 LTSSM 现象 | 不能单独关闭的现象 |
|---|---|---|
| TX Signal Quality / Eye | Polling 或 Recovery 中训练序列可能因幅度、损耗、反射、串扰而无法可靠识别；L0 到 Recovery 的电气风险 | Detect receiver presence、reset、REFCLK、lane wiring、TS1/TS2 字段、ASPM、Hot Reset、协议层 |
| TX Jitter | Polling/Recovery 中采样裕量、锁定、速率改变或均衡过程可能受影响 | REFCLK jitter；软件/协议触发的 Recovery；低功耗/复位路径 |
| Preset / EQ | Recovery equalization/preset 请求是否可能是电气瓶颈；高数据率训练失败的候选证据 | 不是完整 LTSSM 转移判据；不能搬到另一 DUT 类型或 PAM4 |
| Target channel / package | 仅在对应 TX Signal Quality 测试中，帮助把观察波形转换到规定的参考通道/评价面 | 不是 LTSSM 激励；不证明实际系统任意通道等于规范通道；不自动适用于 Preset/Jitter |
| REFCLK 测试 | Detect/Polling/Recovery 重复中的时钟稳定性候选原因 | 不能并入 TX data jitter；必须作为独立时钟测项和证据链处理 |

纪律再次明确：

- NRZ 判据不搬 PAM4；本轮不定义 Gen6/PAM4 的数值判据。
- Add-in Card 判据不搬 System Board；Gen5 System Board 的适用状态和同版本要求仍待锁定。
- REFCLK 与 TX jitter 分开。
- TX target channel 只在它对应的测试项目、DUT 类型、TP、频率和参考面上有效。

## 6. 来源与可信度

### 6.1 PCI-SIG 官方公开资料（5 条）

1. **PCI-SIG — Troubleshooting PCI Express Link Training and Protocol Issues**（公开冻结版 PDF）  
   https://pcisig.com/sites/default/files/files/02_01_Troubleshooting_PCI_Express_Link_Training_and_Protocol_Issues_FROZEN.pdf  
   公开材料可观察到主 LTSSM 状态、训练序列/Ordered Set、Link Event、Link Up、Data Rate、时间戳等调试证据。它是公开演示/培训材料，不替代适用版本的受控 Base/CEM/PHY Test Specification。

2. **PCI-SIG — Seamless Transition to PCIe 5.0 Technology in System Implementations Webinar**  
   https://pcisig.com/sites/default/files/files/PCI-SIG-Seamless_Transition_to_PCIe_5.0_in_System_Implementations_FINAL.pdf  
   公开主状态图列出 Detect、Polling、Configuration、L0、L0s、L1、L2、Recovery、Disabled、Hot Reset、Loopback；还把 Hot Reset、Link Disable/Enable、L1、Speed Change、Tx EQ Redo 列为 LTSSM stress test 类别，并指出电气合规不保证系统级互操作性。文档中的版本背景和测试清单不能替代当前受控测试程序。

3. **PCI-SIG — Seamless Transition to PCIe 5.0 Technology in System Implementations Webinar Q&A**  
   https://pcisig.com/blog/seamless-transition-pcie%C2%AE-50-technology-system-implementations-webinar-qa  
   公开问答说明 RX Detect 的教学目的，是判断远端接收端终端是否存在，检测到后进入 Polling；具体条款仍需同版本 Base Specification 核对。

4. **PCI-SIG — LTSSM FAQ 公开检索页**  
   https://pcisig.com/faq?keys=LTSSM  
   公开 FAQ 讨论 Polling、Configuration、Recovery、L0/L0s/L1、Disabled 等状态/子状态问题，并展示 Ordered Set 和错误报告边界。FAQ 条目涉及不同历史版本和勘误，本文只用其说明“应观察哪些证据”，不把其中的计数或定时器当成 Gen5 通用值。

5. **PCI-SIG Developers Conference 2024 — Troubleshooting LTSSM Transactions and Timing in PCIe 6.0**  
   https://pcisig.com/developer/education/troubleshooting-ltssm-transactions-and-timing-pcie-60%C2%AE  
   公开活动页说明 LTSSM 链路启动包含复杂的分支状态机和严格时序；下载链接指向会员区域，本文没有使用其中受限内容。该页面只用于证明“完整时序/版本化状态机需要受控资料”，不用于填入 Gen6 数值或状态细节。

### 6.2 二手公开资料（6 条；均为二手总结，非规范原文）

1. **Tektronix — Characterizing a PCIe Device’s Performance Using the LTSSM Monitor**  
   https://download.tek.com/document/LTSSM%20AN%2064W-74023-0.pdf  
   厂商应用说明，介绍用 LTSSM monitor、状态触发和日志来隔离异常，并把 Detect/Polling/Configuration/Recovery 与 L0 训练路径分开。用于观察方法，不作为规范状态转移或限值原文。

2. **Intel/Altera — Debugging Link that Fails To Reach L0**  
   https://docs.altera.com/r/docs/683411/current/debugging-link-that-fails-to-reach-l0  
   厂商公开调试指南，给出 Detect/Polling 循环、PIPE TS1/TS2、`rxelecidle`、`rx_signaldetect`、OCT、Signal Integrity、Compliance 触发等排查入口。它把原因映射到具体 FPGA IP 实现，不能直接当作所有 PCIe 设备的规范根因。

3. **AMD/Xilinx — PCIe Debug K-Map: General Debug Checklist**  
   https://xilinx.github.io/pcie-debug-kmap/pciedebug/build/html/docs/UltraScale%2B_Devices_Integrated_Block_for_PCIExpress/debug_faq.html  
   厂商公开调试文档，建议先看 LTSSM 是否到 L0，再看 Recovery 频率、眼图、`phy_link`、协商宽度/速率和 ILA 信号。用于诊断路由，不作为 PCI-SIG 一致性判据。

4. **TI Precision Labs — Retimer Functions in PCIe Protocol Interface**  
   https://www.ti.com/content/dam/videos/external-videos/en-us/9/3816841626001/6306852224112.mp4/subassets/retimer_functions_in_pcie_-_slides.pdf  
   厂商培训幻灯片，给出 LTSSM 用于速率协商、训练、EQ 和低功耗路径的概览，并展示 Detect、Polling、Configuration、L0、Recovery、Loopback、Compliance 等状态。是教学二手资料，不能替代状态机规范。

5. **Anritsu — PCI-Express Generation 4 Rx Test Solution Application Note**  
   https://dl.cdn-anritsu.com/en-en/test-measurement/files/Application-Notes/Application-Note/mp1900a-pcie-ef1300.pdf  
   厂商应用说明，展示 LTSSM log 中的 Detect、Polling、Configuration、Recovery、Loopback 子状态和速率；还把重复 Detect/Polling 与极性、trace pair、供电等测量系统因素联系起来。资料是 Gen4 测试工具示例，不能把其状态编号或故障结论普遍化。

6. **Intel/Altera — F-Tile Avalon-ST IP for PCIe User Guide（检索线索，未落链接）**  
   本轮只在第三方镜像站检索到该厂商用户指南的公开副本，含 Detect/Polling/Recovery 循环、REFCLK、EQ timeout、lane reversal、PIPE 信号等调试流程；按既有纪律不落第三方托管副本链接，只保留检索线索。正式引用前须在 Intel/Altera 官方文档站核对官方版本，在此之前该条只作二手调试方向参考，不作为证据引用。

### 6.3 可信度与冲突处理

- 官方公开材料用于确认状态名称、教学级职责、公开观察对象和互操作测试方向。
- 厂商资料用于提供可操作的调试入口，例如查看 PIPE、协议分析器、ILA、LTSSM log、眼图和错误计数；它们的根因映射与状态编码受具体 IP、工具和版本影响。
- 任何来源出现具体条款号、定时器、ordered-set 数量、速率切换窗口或 pass/fail 限值时，若没有同版本受控正文核对，本文只记录为待锁定，不采用其数值。
- PCI-SIG 官方公开材料与厂商二手资料若对某个状态转移描述不一致，先保留差异，再按适用 Base/CEM/PHY Test Specification 的受控版本关闭；不以“多数厂商都这么写”替代规范证据。

## 7. 待锁定清单

本轮共 **12 条待锁定项**。它们是后续把教学地图收敛为某一代际、某一种 DUT 和某一测试计划时的关闭入口。

| 编号 | 待锁定主题 | 当前状态 | 关闭条件 |
|---|---|---|---|
| LTSSM-01 | 适用 Base/CEM/PHY Test Specification 版本 | 待锁定 | 为目标 Gen/DUT/测试计划指定受控版本并记录 revision/date |
| LTSSM-02 | 完整顶层状态与 substate 图 | 待锁定 | 取得同版本受控正文中的主状态图和异常分支，逐项与本教学表对照 |
| LTSSM-03 | Detect/RCV 检测、Polling、Configuration 的精确进入/退出条件 | 待锁定 | 按同版本条款核对 receiver detect、训练序列、lane/link 编号和状态转移 |
| LTSSM-04 | 各状态 timer、计数、超时和重试上限 | 待锁定 | 受控正文逐项核对；旧 FAQ/厂商 IP 数值不得直接移植 |
| LTSSM-05 | TS1/TS2/EIEOS/SKPOS 观察字段与版本差异 | 待锁定 | 明确目标速率、编码/调制和受控条款中的字段/观察方式 |
| LTSSM-06 | Recovery speed/equalization 子状态和 TX EQ 关联 | 待锁定 | 用对应代际 PHY/CEM 测试方法确认 EQ phase、preset 请求/响应和评价面 |
| LTSSM-07 | L0s/L1/L2 与 ASPM/电源/REFCLK 的精确路径 | 待锁定 | 受控版本状态图、PM 条款和目标平台的时钟/电源要求一致 |
| LTSSM-08 | Hot Reset 的触发、传播和退出路径 | 待锁定 | 同版本 Base/CEM/平台测试计划给出可复现的事件、观察点和通过条件 |
| LTSSM-09 | Loopback master/slave、入口/退出和测试模式 | 待锁定 | 同版本测试方法确认训练字段、角色、速率、模式和 BER/电气评价边界 |
| LTSSM-10 | Compliance 入口/退出与合规模式的测试目的 | 待锁定 | 明确是规范要求、平台控制还是工具操作；保存控制信号和波形证据 |
| LTSSM-11 | Add-in Card/System Board 的状态测试适用范围 | 待锁定 | 取得同版本 CEM/PHY/MOI 对两类 DUT 的独立测试矩阵；不从 AIC 外推 System Board |
| LTSSM-12 | PAM4/Gen6 的独立 LTSSM/电气地图 | 待锁定 | 单独取得 Gen6 受控版本和测试方法；NRZ 判据不得直接复用 |

## 8. 本轮结论与下一步建议

### 8.1 本轮结论

本文件完成的是一张**状态职责与证据路由地图**：

- Detect 先看 reset/电源/REFCLK/receiver detect；
- Polling 先看 TS1/TS2、锁定、速率和 lane 证据；
- Configuration 先看 lane/link 编号、宽度和能力协商；
- Recovery 重点看速率改变、均衡、通道/SI、jitter 和 REFCLK；
- L0s/L1/L2、Hot Reset、Loopback、Disabled、Compliance 必须回到各自的控制/电源/测试语义；
- TX 电气小步是某些状态异常的候选证据，不是 LTSSM 的总判据；
- “状态卡住”只说明观察点，不自动等于某项电气失败。

### 8.2 下一步只建议一小步

建议下一步只关闭 **LTSSM-03：Detect → Polling → Configuration 的 Gen5 CEM 单一训练路径证据表**。选择一个明确 DUT 类型（先固定 Add-in Card 或 System Board 其中之一），逐字段记录 receiver detect、TS1/TS2、lane/link number、协商宽度/速率、LTSSM log 和实际 TX/REFCLK 观察点；不扩展到 Recovery、低功耗或协议层。

### 建议 README 索引行

```markdown
- [LTSSM 入门状态职责地图](ltssm-intro-state-map.md)
```
