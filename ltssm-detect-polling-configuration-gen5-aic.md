# Gen5 CEM Add-in Card：Detect → Polling → Configuration → L0 训练路径证据表

- 建议文件名：`ltssm-detect-polling-configuration-gen5-aic.md`
- 建议落点：`compliance-pcie/` 仓库根目录
- 路线图位置：LTSSM-03
- 核查日期：2026-12-15
- 目标对象：**PCIe Gen5（32 GT/s、NRZ）CEM Add-in Card，endpoint 侧观察**
- link partner：抽象为对端链路伙伴；本轮不把对端实现假设成某一款 Root Complex，也不把结论外推到 System Board
- 总体状态：**PARTIALLY CLOSED / 部分关闭**
- 资料策略：只使用公开资料；PCI-SIG 官方公开资料与二手公开资料分开列出；不使用第三方规范镜像，不绕过会员限制

> 本文是一条单一训练路径的证据表，不是完整 LTSSM 状态机。路径限定为首次上电/复位释放后，从 Detect 经 Polling、Configuration 到 L0 的教学级观察。Recovery 速率切换/均衡细节、低功耗、Hot Reset、Loopback、Compliance 入口和协议层均不在本轮范围。

## 1. 固定场景与边界

### 1.1 固定场景

| 项目 | 本轮固定值 |
|---|---|
| 代际 | Gen5 |
| 速率语境 | 32 GT/s，NRZ；训练早期可能先在较低基础速率观察，具体速率切换不在本轮展开 |
| DUT | CEM Add-in Card，endpoint 侧 |
| link partner | 抽象对端，只记录“对端是否发送/接收到了可识别训练证据” |
| 触发 | 上电、fundamental reset 释放后首次训练 |
| 主路径 | Detect → Polling → Configuration → L0 交界 |
| 观察目标 | receiver detect、训练 Ordered Set、基本锁定/可识别性、Link/Lane number、宽度协商、LinkUp/L0 交界 |
| 不覆盖 | Recovery 速率切换和均衡子状态、L0s/L1/L2、Hot Reset、Loopback、Compliance 入口、协议层、System Board |

### 1.2 这条路径不等于完整一致性测试

“训练走通”只表示在指定的上电/复位和对端条件下，状态机通过了本表覆盖的阶段，并到达可观察的 L0 交界。它不自动等于：

- TX Signal Quality / Eye 通过；
- TX Jitter 通过；
- Preset/EQ 通过；
- REFCLK 测试通过；
- RX、BER、DLL、配置空间、枚举或事务层通过；
- Add-in Card 以外的 DUT 类型通过；
- 任意系统实际通道符合前面 TC-08 的 target channel 定义。

PCI-SIG 的公开 Gen5 系统实现材料把 LTSSM 主状态图与互操作/压力测试分开，并明确说明电气合规不保证系统级互操作性和鲁棒性。本文把 LTSSM 训练证据与 TX 电气判据分开保存。

### 1.3 版本化信息一律待锁定

下列内容没有同一适用版本的受控 Base/CEM/PHY Test Specification 核对时，本文不填固定数值：

- Detect、Polling、Configuration、L0 各子状态的精确进入/退出条件；
- timer、超时、重试上限和状态停留时间；
- Polling 中需要的 ordered-set 数量或连续接收计数；
- Gen5 32 GT/s 训练序列字段的完整版本差异；
- 具体速率改变、均衡和 Recovery 触发条件；
- LinkUp、Link Training、receiver error 等状态位在某一厂商 IP 中的编码；
- CEM Add-in Card 的某个工具/夹具对训练路径的额外控制。

PCI-SIG 公开 FAQ 会讨论历史版本的 Polling、Configuration 和 Recovery 条件，但条目跨代际、跨勘误，不能把其中的旧计数或定时器直接写成 Gen5 CEM 通用值。

## 2. 证据分类和记录原则

### 2.1 四类证据

| 证据类别 | 本轮要记录的内容 | 能支持的判断 |
|---|---|---|
| **LTSSM log / 状态读回** | 当前状态、substate、进入/退出时间、重复路径、LinkUp/Link Training、协商速率/宽度（若实现提供） | 状态机是否走到某阶段、卡在哪个阶段、是否重复回退 |
| **协议分析仪或 PIPE/内部信号** | TS1/TS2、Ordered Set 错误、Link/Lane number、lane 活跃情况、`rxelecidle`、`rx_signaldetect`、训练控制位、对端方向证据 | 训练序列是否出现、是否可识别、字段/ lane 关系是否合理、内部状态是否与外部 log 对齐 |
| **TX 波形/电气证据** | 适用测试点的 TX waveform、Signal Quality/Eye、TX Jitter、Preset/EQ，以及必要的 channel/package 处理状态 | 训练序列可能因电气质量、抖动、均衡或通道而损坏的候选证据 |
| **REFCLK / PERST# / 电源时序** | REFCLK 出现和稳定、`PERST#`/内部 reset 释放、电源就绪、训练开始时间关系 | 链路是否具备开始训练的时钟/复位/电源前提 |

四类证据必须带时间基准或可关联的事件编号。仅凭一张 LTSSM 状态截图，无法证明训练序列字段、波形质量或复位/时钟时序。

### 2.2 endpoint 侧观察约定

- 本文把 Add-in Card 作为 endpoint 侧 DUT；`TX`、`RX`、lane number 和训练序列字段均以 endpoint 侧观测语义记录。
- link partner 只作为“远端是否检测到、发送、接收、回应了什么”的抽象对象；不能因为对端通常是 Root Port 就把 Root Port 的具体实现写入结论。
- CBB、cable、connector、probe、示波器输入面和任何软件模型必须单独记录。训练路径证据中的 TX 波形不自动等同于 TC-08 的 Signal Quality evaluation plane。
- Add-in Card 结论不能搬到 System Board；Gen5 System Board 的适用状态和测试矩阵仍标为待锁定。

## 3. 逐段转移证据表

### 3.1 Detect：确认远端接收端存在并准备开始训练

| 字段 | 证据表内容 |
|---|---|
| 进入条件类别 | 上电/电源就绪；fundamental reset 释放或重新初始化；本端和对端 REFCLK 条件已满足；LTSSM 从初始/重新训练入口进入 Detect |
| 状态职责 | 在开始交换训练序列前，对可形成链路的未配置 lane 执行 receiver detect/远端终端存在性判断；保持发射端处于适当的初始电气状态 |
| 预期：LTSSM log/状态读回 | 可看到 Detect 以及实现提供的 `Detect.Quiet` / `Detect.Active` 等 substate；记录从 reset 释放到 Detect、Detect 子状态变化和是否回到 Quiet |
| 预期：协议分析仪或 PIPE/内部信号 | receiver-detect 控制/结果；`rxelecidle`、`rx_signaldetect` 或等效内部信号；本端是否开始执行 receiver-detect；不要把厂商状态编码当作规范编码 |
| 预期：TX 波形 | 可确认本端是否仍处于 Electrical Idle、是否出现异常早期活动或明显的连接/电气异常；本轮不以一张 TX eye 图替代 receiver-detect 证据 |
| 预期：REFCLK/PERST# 时序 | REFCLK 已出现并满足本平台启动条件；`PERST#`/内部 reset 释放事件有时间戳；电源就绪与训练开始可关联 |
| 卡住时先查 | 第一顺序：reset、电源、REFCLK 和 receiver-detect/终端；第二顺序：AC 耦合、连接器、lane 连续性、极性/路由、对端是否真正上电和退出 reset |
| 该段证据能证明 | 本端开始了正确类别的检测；远端 receiver detect 是否报告成功；训练是否有资格从 Detect 进入 Polling |
| 该段证据不能证明 | 不能证明 TS1/TS2 已双向交换；不能证明 bit/symbol lock；不能证明 lane width、速率或 L0；不能证明 TX Signal Quality/Jitter/REFCLK 的任何专门一致性限值 |
| 版本化待锁定 | Detect 子状态精确 timer、检测窗口、失败回退时间和 Gen5 适用的条款/ECN；公开 Relaxed Detect Timing 页面只证明存在版本化 ECN，不能替代当前受控正文 |

PCI-SIG 公开问答对 RX Detect 的教学定义是：判断远端接收端终端是否存在，检测到后下一状态为 Polling；这是状态职责层面的公开证据，不是本轮 Gen5 的完整 timer 或测试限值。（见官方来源 3。）

### 3.2 Polling：交换训练序列并建立可识别的基本链路

| 字段 | 证据表内容 |
|---|---|
| 进入条件类别 | Detect 报告远端接收端可用；双方开始发送/接收训练 Ordered Sets；本端具备已释放的 reset、时钟和基本电气通路 |
| 状态职责 | 双向交换 TS1/TS2 等训练序列；获得接收端能识别训练序列的基本锁定/可识别性；传递速率、lane 和训练能力信息；为进入 Configuration 准备字段 |
| 预期：LTSSM log/状态读回 | Polling、以及实现提供的 `Polling.Active` / `Polling.Configuration` 等 substate；记录状态是否单向停留、是否在 Detect/Polling 间循环、是否出现 Compliance 入口 |
| 预期：协议分析仪或 PIPE/内部信号 | 双向 TS1/TS2；Ordered Set 识别/错误；COM/符号对齐或等效锁定状态；Link/Lane number、能力和训练控制字段；PIPE `txdata/rxdata`、`rxelecidle`、lane 活跃信号；对端回应的时间关联 |
| 预期：TX 波形 | 在适用 TP 观察训练序列是否有足够的幅度/边沿/抖动裕量以被对端识别；需要注明是原始采集还是经过 fixture/channel/package 处理的波形 |
| 预期：REFCLK/PERST# 时序 | REFCLK 在整个训练段保持有效；不得把 REFCLK jitter 隐含到 TX jitter；reset 释放后没有重新拉低或内部 reset 重入 |
| 卡住时先查 | 第一顺序：TS1/TS2 是否存在、双向、可识别，PIPE/协议分析仪是否看到 Ordered Set 错误；第二顺序：lane 极性/反转、速率能力、REFCLK、基础 SI/通道和 preset/EQ；若进入 Compliance，先查测试控制和差分对连接 |
| 该段证据能证明 | 本端/对端正在进行训练序列交换；训练序列能否被内部/外部观察点识别；是否具备进入 Configuration 的证据条件类别 |
| 该段证据不能证明 | 不能证明最终 link width 已配置；不能证明 LinkUp/L0；不能证明系统枚举、DLL/事务层；不能把训练序列能看到等同于 TX Signal Quality 通过 |
| 版本化待锁定 | TS1/TS2 的精确字段、ordered-set 计数、连续接收条件、Polling timer/超时、速率选择和异常回退；PCI-SIG FAQ 中的历史计数不直接搬入 Gen5 |

### 3.3 Configuration：分配 Link/Lane number 并协商宽度

| 字段 | 证据表内容 |
|---|---|
| 进入条件类别 | Polling 已形成可识别训练；至少存在可用于配置的 lane；双方开始用训练序列交换 Link/Lane number、宽度和相关能力字段 |
| 状态职责 | 发现并确认逻辑 Link number、Lane number；确认哪些 lane 属于当前 link；协商/接受可用 link width；完成进入正常链路所需的训练配置 |
| 预期：LTSSM log/状态读回 | Configuration 及实现提供的 `Configuration.Linkwidth.*`、`Configuration.Lanenum.*`、`Complete`、`Idle` 等 substate；记录协商宽度、lane 数和是否回到 Polling/Detect |
| 预期：协议分析仪或 PIPE/内部信号 | TS1/TS2 中 Link Number、Lane Number、宽度相关字段；每个 lane 的 active/accepted 状态；宽度/速率读回；`Link Training`、`LinkUp` 或等效内部状态；状态变化与字段变化的时间戳 |
| 预期：TX 波形 | 若 Ordered Set 在正确 TP 已被观察为畸变或错误，可作为配置停滞的电气候选证据；否则不能用一张 TX eye 图替代 lane/link 字段检查 |
| 预期：REFCLK/PERST# 时序 | REFCLK 持续有效；`PERST#`/内部 reset 没有在配置阶段重新触发；电源/时钟没有造成某些 lane 单独掉出训练 |
| 卡住时先查 | 第一顺序：每条 lane 的 Link/Lane number、width 相关字段和 active/accepted 状态；第二顺序：lane reversal/极性、连接器 lane wiring、对端能力/宽度、软件/训练控制；只有在字段可识别但某些 lane 反复失锁时，再回看 TX/SI/EQ |
| 该段证据能证明 | 训练序列中已经出现配置语义；可确认当前 endpoint 观察到的 lane/link 编号和宽度协商进展；可识别降宽、缺 lane 或字段不一致 |
| 该段证据不能证明 | 不能证明 L0 已稳定；不能证明 TLP/DLLP 或配置空间/枚举；不能证明电气限值通过；不能把“某 lane 被接受”解释成系统级互操作通过 |
| 版本化待锁定 | Configuration 各子状态的精确转移、Link/Lane number 字段条件、宽度协商计数、timer、失败回退和 Gen5 32 GT/s 的版本化差异 |

PCI-SIG 公开培训材料展示了 TS1/TS2 中包含 Link/Lane number、带宽/速率支持和训练控制等字段；该材料用于确定观察字段类别，不能代替 Gen5 受控正文的完整字段定义或计数。（见官方来源 1。）

### 3.4 Configuration → L0：正常链路交界

| 字段 | 证据表内容 |
|---|---|
| 进入条件类别 | Configuration 已完成适用的 lane/link 配置；双方对可用宽度/速率和训练状态达成一致；没有新的 reset、失锁或回退事件 |
| 状态职责 | 从训练/配置语义切换到允许正常链路数据与控制流量的 L0；本轮只观察交界，不展开 L0 后的事务层和 Recovery |
| 预期：LTSSM log/状态读回 | Configuration → L0 的状态转移；`LinkUp`、`DL_Up`、`Link Training` 或等效状态读回；最终 negotiated width/speed；观察是否立即回到 Recovery/Detect |
| 预期：协议分析仪或 PIPE/内部信号 | 最后一段训练序列、LinkUp/Link Training 变化、第一批可识别的正常链路事件；若开始出现 TLP/DLLP，只作为“进入正常流量”的辅助证据，本轮不评价内容正确性 |
| 预期：TX 波形 | 可保存 L0 前后波形以确认链路没有明显电气崩溃；不把此波形直接当作 TX CEM Signal Quality 的合规测试结果 |
| 预期：REFCLK/PERST# 时序 | REFCLK 仍稳定；PERST# 没有重新触发；进入 L0 的时间点可与状态读回和协议分析仪事件对齐 |
| 卡住时先查 | 第一顺序：Configuration 是否真的完成、LinkUp/DL_Up/width/speed 是否一致；第二顺序：训练字段、lane 状态、reset/clock；若进入 L0 后反复 Recovery，才另开 Recovery/SI/EQ 诊断，不在本轮扩展 |
| 该段证据能证明 | 在指定首次训练场景下，endpoint 侧观察到从配置完成到 L0 的交界；可报告“训练路径到达 L0”或“未到达 L0” |
| 该段证据不能证明 | 不能证明 L0 长时间稳定、协议层正确、低功耗路径、Hot Reset/Loopback/Compliance、RX 或系统互操作通过 |
| 版本化待锁定 | LinkUp/DL_Up 的适用语义、L0 进入条件、L0 交界的必需事件、状态停留和异常回退；需同版本 Base/CEM/PHY 与平台测试计划确认 |

## 4. 逐段诊断路由

| 卡住点/重复路径 | 先看哪一类证据 | 第二类证据 | 电气小步的正确挂钩 | 不能直接下的结论 |
|---|---|---|---|---|
| Detect.Quiet 不动 | PERST#、内部 reset、电源、REFCLK、LTSSM enable | receiver-detect 控制/结果、对端上电和终端 | TX 波形只能作为连接/异常活动的辅助；先不使用 target channel 判定 | 不能写成 TX eye 失败 |
| Detect.Active ↔ Detect.Quiet | receiver detect、终端、AC 耦合、连接器和 lane 连续性 | `rxelecidle`/`rx_signaldetect`、极性/路由、对端 reset | 若训练通路有明显 SI 问题再看 Signal Quality；不能用 TX Jitter 证明远端终端存在 | 不能写成协议层错误或 CEM Signal Quality fail |
| Detect → Polling 后立即回 Detect | TS1/TS2 是否出现且可识别；REFCLK/reset 是否持续 | 速率能力、lane polarity/reversal、基础 SI | Preset/Jitter/Signal Quality 可解释“训练序列可能被损坏”的候选原因；REFCLK 单独处理 | 不能凭单个 preset 或 eye 图关闭全部原因 |
| Polling.Active 重复 | 双向 TS1、Ordered Set 错误、锁定/识别状态 | lane 极性/反转、速率能力、REFCLK | 适用的 TX Signal Quality、Jitter、Preset/EQ 是候选电气证据；target channel 只在对应 SQ 测试语境有效 | 不能采用旧版本 ordered-set 计数或 timer 作为 Gen5 结论 |
| Polling.Configuration 重复或进不了 Configuration | TS1/TS2 Link/Lane number、width 字段、每 lane 结果 | lane wiring、对端能力、PIPE/内部训练控制 | 先查字段，再决定是否回看波形；Add-in Card 的判据不能搬到 System Board | 不能只重测眼图，不看训练字段 |
| Configuration 卡住或降宽 | lane active/accepted、Link/Lane number、宽度协商 | 连接器 lane map、极性/反转、对端能力/软件配置 | 只有字段可识别但 lane 反复失锁时，才把 TX/SI/EQ 作为候选解释 | 不能把降宽直接归因于 target loss |
| Configuration → L0 失败 | LinkUp/DL_Up/Link Training、最终 width/speed、最后一组训练序列 | reset/REFCLK、lane 状态、对端事件 | 可以保存 L0 交界前后 TX 波形，但不把它当完整 TX CEM pass | 不能把“未到 L0”直接写成 TX 电气不合格 |

### 4.1 证据保存最小集

每次运行至少保存以下内容，并给出统一时间基准：

1. endpoint LTSSM log，包含 Detect、Polling、Configuration、L0 及可用 substate；
2. 状态读回寄存器或内部信号快照，标明厂商 IP 和版本；
3. 协议分析仪或 PIPE 采样，覆盖 TS1/TS2、Link/Lane number、Ordered Set 错误和 LinkUp/Link Training；
4. lane 数、协商宽度、速率和 lane-specific 结果；
5. `PERST#`、REFCLK、电源就绪和训练开始事件；
6. 若提出电气候选根因，保存对应 TX waveform、测试点、DUT 类型、参考面、channel/package 处理和工具版本；
7. 原始文件与处理后文件分开命名，禁止把 embedding/de-embedding 后数据称为 RAW。

## 5. 四问验收

### 5.1 测谁？

固定写法：

- DUT：Gen5 CEM Add-in Card，endpoint 侧；
- lane：具体 lane 编号和实际连接宽度；
- link partner：抽象对端，记录其训练回应，不对其具体实现作假设；
- 速率：训练阶段观测到的当前速率和最终 negotiated speed；本轮不把 Recovery 速率切换展开为独立测试；
- 调试对象：Detect、Polling、Configuration、Configuration→L0 交界；
- 资料版本：适用 Base/CEM/PHY Test Specification、MOI、工具版本、DUT revision；未取得同版本受控正文则标证据不足。

### 5.2 给什么激励？

本轮训练激励/条件包括：

- 上电和 fundamental reset 释放；
- REFCLK 和电源按平台条件提供；
- 对端处于允许训练的状态；
- endpoint 和 link partner 交换适用的训练 Ordered Sets；
- 如使用 compliance test fixture 或控制软件，记录其启动方式和配置。

TX Signal Quality pattern、TX Jitter pattern、Preset/EQ 请求、REFCLK 测量和 LTSSM 训练序列分别记录。`target channel` 是传输条件，不是训练激励；26.5 dB 也不是训练 pattern 或 LTSSM 判据。

### 5.3 在哪观察？

至少区分：

1. **状态观察面**：endpoint LTSSM 状态寄存器、内部调试端口或协议分析仪 LTSSM log；
2. **训练序列观察面**：PIPE/内部 `txdata/rxdata`、协议分析仪、训练序列解码器；
3. **电气采集面**：Add-in Card 的规定 TX 测试点、CBB/连接器/探头/示波器输入；记录 calibration/acquisition reference plane；
4. **时序观察面**：REFCLK、`PERST#`、电源就绪、训练开始、LinkUp/DL_Up；
5. **评价面**：本轮只评价“状态路径是否到达 L0 交界”。TX SQ/Jitter/Preset 的评价面必须按各自测试方法单独记录。

### 5.4 哪条判据定通过？

本轮“训练路径走通”的通过条件是：

- Detect 中 receiver-detect 证据与 reset/clock 前提相容；
- Polling 中能追溯到双向训练序列和可识别性证据；
- Configuration 中能追溯到 Link/Lane number、lane 状态和宽度协商证据；
- Configuration → L0 的状态读回、LinkUp/DL_Up/width/speed（以实现可提供者为准）和时间线相互一致；
- 没有把缺失的版本条款、timer、ordered-set 计数或厂商编码假设成规范事实。

这只能形成：

```text
LTSSM training path: PASS / FAIL / INCOMPLETE
```

它不能形成：

```text
TX electrical compliance: PASS
RX compliance: PASS
Protocol/configuration compliance: PASS
System interoperability: PASS
```

如果缺少状态日志、训练序列、reset/REFCLK 时序、Link/Lane number 或适用版本，结论必须写：

```text
LTSSM-03: EVIDENCE INSUFFICIENT
Training path verdict: NOT CLOSED
Electrical verdict: NOT ASSESSED
```

## 6. 与前面 TX 电气小步的边界

| 前面小步 | 对本路径可提供的辅助证据 | 不能单独解释/关闭的现象 |
|---|---|---|
| Preset / EQ | Polling 中训练序列识别困难、Configuration 前某些 lane 反复失锁时，可作为电气候选原因；Recovery 的 EQ 细节本轮不展开 | reset、REFCLK、receiver detect、Link/Lane number、width/capability、软件控制 |
| TX Jitter | 可帮助判断训练序列采样裕量或锁定困难的电气可能性 | REFCLK jitter；训练控制、lane wiring、协议字段和状态转移 |
| TX Signal Quality / Eye | 可帮助判断训练序列是否因幅度、损耗、反射或串扰而难以识别 | 远端接收端是否存在、复位/电源、训练字段、宽度协商、LinkUp、枚举 |
| Target channel / package | 仅在适用的 TX Signal Quality 测试中把波形转换到规定评价参考面 | 不是 LTSSM 激励；不证明实际系统任意通道是规范通道；不自动适用于 Preset/Jitter |
| REFCLK | Detect/Polling 重复或训练不稳定时的独立时钟候选证据 | 不能并入 TX jitter；必须单独记录和判定 |

### 6.1 26.5 dB 的边界

前置 TC-08 已将 26.5 dB 记录为 Gen5 CEM Signal Quality 某一完整目标路径语境中的数字。本轮只保留以下纪律：

- 26.5 dB 不是 Detect、Polling、Configuration 或 L0 的训练计时器、训练条件或状态判据；
- 26.5 dB 不是通用 Gen5 TX 限值；
- 26.5 dB 不能替代 receiver detect、TS1/TS2、Link/Lane number、宽度协商或 LinkUp 证据；
- 26.5 dB 只在相应 TX Signal Quality 项目、DUT 类型、测试点、参考面、package/channel 归属和适用版本下解释；
- 不把 Add-in Card 的 26.5 dB 语境搬到 System Board；Gen5 System Board 适用状态继续待锁定。

### 6.2 明确不能用 TX 电气判据解释的卡住现象

即使 Preset、TX Jitter、TX Signal Quality 在各自正确测试点通过，仍不能单独解释：

- Detect 长时间不动且 receiver detect 没有成功；
- `PERST#`、内部 reset、电源或 REFCLK 未按时序释放；
- lane 极性、lane reversal、连接器 lane wiring 或 lane numbering 错误；
- TS1/TS2 的 Link/Lane number、宽度字段或训练控制字段错误；
- 对端没有发送回应，或 link partner 状态与本端不同步；
- L0 交界处的 LinkUp/DL_Up、配置空间或协议层问题；
- 软件/测试控制导致的 Compliance、Disabled、Hot Reset、Loopback 入口；这些入口本轮也不展开。

## 7. 来源与可信度

### 7.1 PCI-SIG 官方公开资料（5 条）

1. **PCI-SIG — Troubleshooting PCI Express Link Training and Protocol Issues**（公开冻结版培训材料）  
   https://pcisig.com/sites/default/files/files/02_01_Troubleshooting_PCI_Express_Link_Training_and_Protocol_Issues_FROZEN.pdf  
   用途：主 LTSSM 状态图；Detect.Active 的 receiver-detect 职责；训练过程中的 TS1/TS2、Link/Lane、Data Rate、时间戳、Link Event/Link Up、Ordered Set Error 等观察对象。  
   限制：公开培训材料，不是当前 Gen5 受控规范正文；材料中出现的旧版本计时/计数不搬入本表。

2. **PCI-SIG — Seamless Transition to PCIe 5.0 Technology in System Implementations Webinar**  
   https://pcisig.com/sites/default/files/files/PCI-SIG-Seamless_Transition_to_PCIe_5.0_in_System_Implementations_FINAL.pdf  
   用途：公开主状态图、Link Training/Status State Machine 的教学边界、LTSSM stress test 与电气合规/系统互操作的边界。  
   限制：教育 Webinar，不替代当前 CEM/PHY 受控测试程序；不从其中推导本轮的 timer 或 ordered-set 数值。

3. **PCI-SIG — PCIe 5.0 Protocol and Electrical Compliance Testing Deep Dive Webinar Q&A**  
   https://pcisig.com/blog/pcie%C2%AE-50-protocol-and-electrical-compliance-testing-deep-dive-webinar-qa  
   用途：Gen5 训练从基础速率开始、到最高能力速率的公开教学背景；AIC/endpoint、协议测试与 L0/non-loopback 的边界；TX、REFCLK 和协议观察不混为一项。  
   限制：官方公开 Q&A，不是完整的受控 Base/CEM/PHY 条款。

4. **PCI-SIG — LTSSM FAQ 公开检索页**  
   https://pcisig.com/faq?keys=LTSSM  
   用途：公开讨论 Polling、Configuration、Recovery 的训练字段和观察问题，支持把 TS1/TS2、Link/Lane number 作为证据类别。  
   限制：条目跨 PCIe 2/3 等历史版本和勘误；其中出现的训练计数、timer 和超时不用于关闭 Gen5 LTSSM-03。

5. **PCI-SIG — PCI Express Architecture PHY Test Specification Revision 5.1 官方页面**  
   https://pcisig.com/PCIExpress/Spec/Test/ArchitecturePHYTest_5.1  
   用途：官方页面确认该 PHY Test Specification 与 PCI Express CEM 5.0 Add-in Cards/System Boards 相关，并列出适用的 Base/CEM/测试文档关系。  
   限制：正文及受控附件需要按 PCI-SIG 访问条件取得；本轮不绕过会员限制、不以页面元数据填入 LTSSM 条款或数值。

### 7.2 二手公开资料（6 条；均标注为“二手总结，非规范原文”）

1. **Intel/Altera — Debugging Link that Fails To Reach L0**  
   https://docs.altera.com/r/docs/683411/current/debugging-link-that-fails-to-reach-l0  
   二手总结，非规范原文。用于 Detect.Quiet/Active、Polling.Active、Polling.Configuration 的 PIPE/SignalTap 观察路由，以及 receiver detect、TS1/TS2、SI、OCT、差分对连接等排查类别。状态编码和根因映射受具体 FPGA IP 影响。

2. **Intel/Altera — F-Tile Avalon-ST PCIe Configuration, Debug and Extension Options**  
   https://docs.altera.com/r/docs/683140/25.3/f-tile-avalon-streaming-ip-for-pci-express-user-guide/configuration-debug-and-extension-options?contentId=Uprh7hLzeXyNXgcCfPo83A  
   二手总结，非规范原文。用于说明坏 lane、Electrical Idle exit、Polling.Active 和 link width 诊断的工程观察入口；厂商 IP 参数和状态不能当作 Gen5 CEM 通用值。

3. **AMD/Xilinx — PCIe Debug K-Map: General Debug Checklist**  
   https://xilinx.github.io/pcie-debug-kmap/pciedebug/build/html/docs/UltraScale%2B_Devices_Integrated_Block_for_PCIExpress/debug_faq.html  
   二手总结，非规范原文。用于“先看是否 L0，再看 Recovery、eye、phy_link、协商宽度/速率和 ILA 信号”的分层诊断方法；不用于定义 PCI-SIG 通过条件。

4. **Tektronix — Characterizing a PCIe Device’s Performance Using the LTSSM Monitor**  
   https://download.tek.com/document/LTSSM%20AN%2064W-74023-0.pdf  
   二手总结，非规范原文。用于状态触发、LTSSM log、训练路径和示波器证据的关联方法；不用于规范状态转移、timer 或限值。

5. **Anritsu — PCI-Express Generation 4 Rx Test Solution Application Note**  
   https://dl.cdn-anritsu.com/en-en/test-measurement/files/Application-Notes/Application-Note/mp1900a-pcie-ef1300.pdf  
   二手总结，非规范原文。用于 LTSSM log 中 Detect、Polling、Configuration、L0/Loopback 等观察方式和重复路径的工具示例；Gen4 工具状态/超时不搬到 Gen5。

6. **TI Precision Labs — Retimer Functions in PCIe Protocol Interface**  
   https://www.ti.com/content/dam/videos/external-videos/en-us/9/3816841626001/6306852224112.mp4/subassets/retimer_functions_in_pcie_-_slides.pdf  
   二手总结，非规范原文。用于训练从 RX detection 开始、交换基础训练序列、协商速率、配置 lane 和进入 L0 的教学概览；不用于 Gen5 CEM 条款或限值。

### 7.3 来源使用规则

- 官方公开材料用于确认状态名称、教学级职责、公开观察对象和版本边界。
- 二手资料用于提供 PIPE、ILA、SignalTap、协议分析仪和 LTSSM log 的工程观察方法；不把厂商 IP 状态编码、默认 timer、内部寄存器或工具 pass/fail 当作 PCI-SIG 原文。
- 本轮没有引用第三方规范镜像副本。
- 若来源给出条款号、timer、ordered-set 计数、超时/重试数值，而没有同版本受控正文核对，统一标为待锁定。

## 8. LTSSM-03 关闭状态与剩余条件

### 8.1 总 verdict

**LTSSM-03：PARTIALLY CLOSED / 部分关闭。**

已经可以关闭到教学级的内容：

- 场景固定为 Gen5 CEM Add-in Card endpoint 首次训练；
- Detect 的 receiver-detect 证据类别；
- Polling 的 TS1/TS2、锁定/可识别性和训练字段观察类别；
- Configuration 的 Link/Lane number、lane active/accepted、宽度协商观察类别；
- Configuration→L0 的 LinkUp/DL_Up/width/speed 和状态时间线交界证据；
- LTSSM 训练路径与 TX Signal Quality、TX Jitter、Preset/EQ、REFCLK 判据之间的边界；
- 卡住时先看 reset/clock/receiver detect、训练序列/字段、lane/width，再决定是否回看电气波形的诊断顺序。

### 8.2 剩余待锁定项

本轮共 **10 条待锁定子项**：

| 编号 | 子项 | 当前状态 | 关闭条件 |
|---|---|---|---|
| LTSSM-03.1 | Gen5 CEM AIC 首次训练适用的 Base/CEM/PHY Test Specification 版本链 | 待锁定 | 指定受控版本、发布日期、DUT 类别和适用测试计划，并保存版本标识 |
| LTSSM-03.2 | Detect receiver-detect 的精确条件、失败回退和计时器 | 待锁定 | 同版本受控正文逐项核对；公开 ECN/FAQ 只能作线索 |
| LTSSM-03.3 | Polling TS1/TS2 的精确字段、连续计数和超时/重试 | 待锁定 | 同版本正文核对 ordered-set 数量、字段条件和回退规则 |
| LTSSM-03.4 | Gen5 训练早期速率与最终速率的精确观察/切换边界 | 待锁定 | 同版本 Base/CEM/PHY 条款和工具 MOI 对齐；不从一般教学图推导 |
| LTSSM-03.5 | Configuration Link/Lane number 和宽度协商的完整子状态图 | 待锁定 | 取得同版本受控状态图和字段定义，逐 lane 建立可审计映射 |
| LTSSM-03.6 | Configuration→L0 的 LinkUp/DL_Up 语义和必需事件 | 待锁定 | 以适用版本受控正文、CEM/MOI 和目标 IP 读回定义建立一致证据链 |
| LTSSM-03.7 | endpoint 侧 PIPE/状态寄存器与协议分析仪字段的映射 | 待锁定 | 记录具体硬件/IP、工具版本、状态编码、采样点和时间基准 |
| LTSSM-03.8 | CBB/连接器/探头对训练序列观测的影响和校准面 | 待锁定 | 记录 AIC 具体夹具 revision、采集面、校准/deskew 和 RAW 波形 |
| LTSSM-03.9 | AIC 训练路径与 TX 电气结果的关联边界 | 部分关闭 | 对同一 DUT、lane、速率和 TP 建立状态日志与 TX waveform 的时间关联；不把相关性写成因果 |
| LTSSM-03.10 | Gen5 System Board 的对应适用状态 | 待锁定 | 另取得同版本 System Board 测试矩阵；不得从本 AIC 证据外推 |

在 LTSSM-03.1～03.7 未关闭前，不能声称“Gen5 CEM AIC Detect→Polling→Configuration→L0 路径符合规范”；最多只能报告某一次实验的 `training path observed / not observed`。在 LTSSM-03.8～03.9 未关闭前，不能把训练路径和 TX 电气结果做成可复现的一致性结论。

## 9. 本轮结论与下一步建议

本文件把单一 AIC endpoint 首次训练路径拆成四个可审计交界：

```text
reset/power/REFCLK ready
  -> Detect: receiver detect evidence
  -> Polling: TS1/TS2 and basic lock/recognition evidence
  -> Configuration: Link/Lane number and width evidence
  -> L0 boundary: LinkUp/DL_Up/negotiated width/speed and correlated timeline
```

这条路径可以用于定位下一条证据应该看哪里，但不能替代任何 TX 电气、RX、协议、低功耗或系统互操作判据。

### 下一步只建议一小步

建议下一步关闭 **LTSSM-03.2：Gen5 CEM AIC Detect receiver-detect 证据表**，只核对 `PERST#`/REFCLK/电源就绪、Detect 状态读回、receiver-detect 控制/结果、`rxelecidle`/`rx_signaldetect` 和 AIC 夹具/连接连续性；暂不进入 Polling 的 ordered-set 计数和 Configuration 宽度协商。

### 建议 README 索引行

```markdown
- [Gen5 CEM Add-in Card：Detect → Polling → Configuration → L0 训练路径证据表](ltssm-detect-polling-configuration-gen5-aic.md)
```
