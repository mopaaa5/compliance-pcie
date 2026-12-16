# Gen5 CEM Add-in Card：Detect receiver-detect 证据表

- 专题标记：PCIe例行-20261216-LTSSM03.2。
- 文档日期：2026-12-16。
- 建议文件名及仓库根目录落点：`ltssm-detect-receiver-detect-gen5-aic.md`。
- 前置：[LTSSM-03 单一首次训练路径证据表](ltssm-detect-polling-configuration-gen5-aic.md)，用户确认已落库于 `mopaaa5/compliance-pcie`，提交 `e6f208d`。
- DUT：Gen5 CEM Add-in Card，endpoint 侧观察；link partner 保持抽象，不据此评价 System Board。

**本轮 verdict：LTSSM-03.2 部分关闭，仅推进 Detect 的工程取证方法；精确进入／退出条件、失败回退、计时器、检测窗口、阈值及规范一致性结论仍待锁定。** 本文没有实际 DUT 采集数据，未执行 receiver-detect 实测，未作任何通过／失败判定。

## 1. 范围、非范围及与 LTSSM-03 的关系

### 1.1 固定场景

只观察该 AIC 在上电／复位释放后首次训练中的 Detect 阶段：电源、`PERST#`、REFCLK 和内部就绪前提，Detect 状态读回，receiver-detect 控制／完成／结果，本地 RX 辅助信号，以及 AIC 夹具、连接器、物理 lane 和 AC 耦合路径的连接证据。

这里的 Gen5（32 GT/s、NRZ）标识 DUT 的能力与本专题范围，**不表示 Detect 正在发送 32 GT/s 数据流**。PCI-SIG 公开问答说明初始训练从基础速率起步；不得把 DUT 最高能力速率写成本次检测操作的实际速率或测量判据。[O2]

不覆盖 Polling 的 TS1/TS2 字段、ordered-set 计数，Configuration 的 lane 编号／宽度协商，Recovery 速率切换／均衡，低功耗、Hot Reset、Loopback、Compliance 入口及协议层。本轮也不执行 TX Signal Quality、TX Jitter、Preset/EQ 或通道合规测试。

### 1.2 本轮具体推进到哪一层

父项 LTSSM-03.2 是“Detect receiver-detect 的精确条件、失败回退和计时器”，原关闭条件为同版本受控正文逐项核对，公开 ECN／FAQ 只能作线索。本文件细化证据表，不改变该关闭条件，也不关闭 LTSSM-03 的其他子项。

| 层次 | 本轮可交付内容 | 当前状态与边界 |
|---|---|---|
| 观察职责与证据方法 | 区分本端 TX 的终端检测、本端 RX 的活动观察；建立同 lane、同次尝试的请求—完成—结果关联 | 教学／工程方法层面部分关闭；来源支持见 §8 |
| 目标实现映射 | 记录状态、控制、完成、结果与实际 IP／寄存器／端口的对应关系 | 尚未提供目标 AIC 芯片／IP 与配置，仍待锁定；厂商示例不等于目标实现 |
| 实测事实 | 指定启动、物理 lane 和检测尝试的观测记录 | 本轮无实测；不能填入 observed 或 not observed 的实际结论 |
| 规范性判定 | 精确条件、有效窗口、阈值、时间限制、失败分支及适用测试程序 | 仍待锁定；公开教学材料和厂商指南不足以关闭 |

## 2. 先固定观察方向、接口语义和证据单位

### 2.1 receiver detect 测的是哪个方向

PCI-SIG 公开问答把 RX Detect 的职责概括为判断远端接收端终端是否存在；AMD 收发器文档进一步说明其实现通过本地 TX 发起检测，并观察受 AC 耦合电容和远端 RX 终端影响的响应。两者支持职责层面的交叉核对，不能替代同版本 Gen5 规范的检测条件／阈值。[O1]；[S1]

| 观察对象 | 本轮方向与含义 | 不可替代的对象 |
|---|---|---|
| 本端 receiver-detect 控制和结果 | endpoint 本地 TX → 实际物理路径 → link partner 的 RX 终端；结果按本端实现解释 | 不是本端 RX 的信号活动状态，也不是对端对本端的检测结果 |
| 本地 `rxelecidle` | 本地 RX 对其输入是否处于 Electrical Idle 的实现指示；适用模式、采样方式须核对 | 不能代替本地 TX 对远端 RX 终端的检测结果 |
| 本地 `rx_signaldetect` 或等效信号 | 仅在目标实现明确给出定义时，记录其本地接收观察含义 | 不能由名字推断极性、阈值、滤波，也不能默认是 `rxelecidle` 的反相 |
| Detect 状态／子状态 | 状态机所处的控制阶段；例如实现公开的 Detect.Quiet、Detect.Active | 进入 Detect.Active 本身不等于检测已完成，更不等于检测成功 |
| TX 模拟波形 | 探头所在物理位置的电压响应，可与检测尝试关联 | 不能直接代替内部判决结果或规范检测阈值 |

本地 RX Electrical Idle 的方向和模式限制有厂商公开接口文档支持。[S3] 本轮未取得目标 AIC 的 `rx_signaldetect` 定义，相关极性、有效条件和判定含义明确记为**证据不足／待锁定**。

“远端”必须落到实际连接边界：图纸和接线记录应能说明本地 TX 通过哪些走线、AC 耦合、连接器、夹具／线缆到达哪个接收终端。若路径含主动器件或测量设备终端，不能直接把检测到的终端归属于预想的最终 link partner；边界不清即待锁定。本轮不展开主动器件的训练机制。

### 2.2 控制、完成和结果必须分别解释

AMD 的公开示例使用 `CH*_TXDETECTRX`、`CH*_PHYSTATUS` 和 `CH*_RXSTATUS`；Altera R-Tile 的 PIPE Direct 示例使用 `lnX_pipe_direct_txdetectrx_i`、`lnX_pipe_direct_phystatus_o` 和 `lnX_pipe_direct_rxstatus_o`。这些是各自实现的端口名，不能拼成所有 Gen5 AIC 必有的接口，也不能把厂商编码冒充 PCI-SIG 状态编码。[S1]；[S2]

尤其要核对以下区别：

- 名称带 `RxStatus` 的接口可以承载 receiver-detect 结果；必须按当前操作和模式解释，不能只按名字认定它在报告本地 RX 的输入活动。[S1]；[S2]
- `PhyStatus` 可能同时承担复位／时钟就绪、功耗状态变化、速率变化和检测操作的完成通知。孤立脉冲不能证明 receiver-detect 成功。[S2]
- 某些状态读回有延迟，状态历史可能因 FIFO 溢出而丢失；“日志里没有转换”不能直接写成“没有发生转换”。[S4]
- 日志的 reset 域、清除方式、读取副作用和跨时钟域关系必须按目标实现核对；不得普遍假定 `PERST#` 一定清空全部历史。

### 2.3 一条可审计记录的单位

本文件采用以下工程记录约定，不把它当作规范条文：以 **同一次启动、同一 endpoint 物理 TX lane、同一次检测尝试** 为单位，关联“前提记录 → 控制／操作身份 → 对应完成／有效事件 → 新鲜的结果”。每段保留时间戳或可解释的事件顺序。

若目标 IP 不暴露原始 PIPE，可采用其文档明确说明的等效事件、状态寄存器或调试日志；必须记录映射依据和有效性。不能为了填表而假设不存在的端口，也不能把读取到的复位默认值／上次锁存值当作本次结果。物理 lane 标识采用封装／板图／连接器映射，本轮不推导 Configuration 的逻辑 lane number 或最终链路宽度。

## 3. 逐观察点证据表

下表“证据成立”只表示所述事实有可追溯的观测支持，是本文件的工程取证要求，**不是 PCIe 一致性判据**。实际取值、编码、时序和限值均须按目标实现与适用受控正文另行核对。

### 3.1 前提：电源、复位与时钟

| 观察点／测谁 | 给什么激励／前提 | 在哪观察 | 什么现象算该类证据成立 | 卡住时先查什么 | 该证据不能证明什么 |
|---|---|---|---|---|---|
| E01 电源与板级就绪：AIC 上供给检测相关电路的电源和实现提供的就绪状态 | 本次上电；保留板卡、供电配置和启动身份 | AIC 对应供电点、板级 power-good／内部就绪信号；标明采样位置与时基 | 记录实际电源变化及就绪指示，并能与复位和检测尝试对应；电源轨身份可核查 | 供电路径、板级电源管理、内部 reset 是否保持；先分开“电压测量”和“数字就绪标志” | 一个 power-good 标志不能证明所有模拟电源和内部检测电路均符合要求；无适用限值不能判电源时序合规 |
| E02 `PERST#` 与内部 reset：AIC 输入和目标检测逻辑所在 reset 域 | 本次复位释放；记录复位来源和路由 | AIC 端 `PERST#`、实际芯片输入及实现提供的内部 reset／ready；注明是否跨域或有同步延迟 | 外部复位事件与内部释放状态分别有记录，可关联到当前启动；若内部不可见，明确留空 | 输入路径、极性、内部 POR／复位控制、复位域及日志是否仍属本次启动 | `PERST#` 释放不能独自证明内部逻辑已出复位；不能据此推定检测开始时间或复位保持时间合规 |
| E03 REFCLK 与工作时钟：AIC 实际使用的时钟路径 | 明确本次时钟架构和源，按目标实现记录时钟前提 | AIC 的实际 REFCLK 路径及实现提供的 PHY 时钟／稳定指示；日志采样时钟另列 | 观察到相应时钟或有语义明确的有效指示，记录与内部 reset 的相对顺序；区分测得与软件宣告 | 时钟源、路由／使能、使用的时钟域、工作时钟与日志时钟是否混淆 | 有时钟不等于 REFCLK jitter 合格；时钟稳定指示不等于 receiver-detect 完成；不据此判断 TX jitter |

E01 是工程取证分解，具体电源轨及合格条件本轮未锁定。E02、E03 的“外部前提与内部状态分开”可参照 AMD 的 reset 和时钟接口说明，但其中器件、模式、端口和时序不能外推为全部 CEM AIC 要求。[S5]；[S6]

PCI-SIG 的公开 **Relaxed Detect Timing** ECN 页面指向“Fundamental Reset 结束至进入 Detect”的版本化时序议题；它不能代替 `PERST#` 保持、REFCLK 前置、电源就绪、Detect.Quiet／Active 停留或单次 receiver-detect 检测窗口的要求。本轮不摘取该 ECN 的数值，也不据其公开摘要判定适用。[O3]

### 3.2 核心链：Detect 状态、请求、完成和结果

| 观察点／测谁 | 给什么激励／前提 | 在哪观察 | 什么现象算该类证据成立 | 卡住时先查什么 | 该证据不能证明什么 |
|---|---|---|---|---|---|
| E04 Detect 状态／子状态：endpoint LTSSM | 本次启动；已记录 E01～E03；由正常训练控制进入检测流程 | 目标实现的状态读回、内部 trace／ILA／SignalTap 或等效日志；原始码与译码表同时保存 | 在有效时基和当前启动中读取到可按该版本译码的 Detect；若公开子状态，分别记录 Quiet／Active；注明当前值还是历史值 | 编码版本、时钟域、读回延迟、FIFO 溢出、记录缺口、reset／清除行为；再看前提和控制 | Detect 或 Active 标签不证明检测操作已执行／完成；分析仪推断的状态不能冒充芯片读回；厂商数值不是规范编码 |
| E05 检测控制：本地 TX、逐物理 lane 的 receiver-detect 请求或等效操作事件 | 目标实现处于允许该操作的模式和前提；本轮不强制注入额外测试控制 | 实现提供的 TX detect 控制、可追溯的内部操作事件或明确等效的寄存器记录 | 请求身份、lane、模式和尝试可关联；控制有效性的解释有目标文档依据 | 是否真的发起、是否受 reset／lane 使能／模式控制；请求与其他操作是否混淆 | 看到请求不证明模拟检测执行完成；不能补出未观测的完成或结果，也不证明请求条件符合规范 |
| E06 检测完成／结果有效：与 E05 对应的操作 | 已识别本次检测请求；接口语义和有效区间可解释 | PHY 完成／有效指示、目标日志或等效事件；与请求同一时间线 | 有可归属于本次检测的完成／有效事件；能排除同接口上的其他操作通知和旧事件 | 事件归属、采样遗漏、有效脉冲捕获、工作／采样时钟、接口复用、内部 reset | 孤立 `PhyStatus` 不证明检测成功；未看到完成不能直接认定规范超时或 receiver 不存在 |
| E07 检测结果：同一 lane、同一次已完成尝试 | E05／E06 或文档明确的等效证据链成立；结果解释与当前模式匹配 | 本次有效窗口内的结果接口／寄存器／日志；保存原始值及译码依据 | 可确认是本次新鲜结果，并译为实现定义的 receiver-present 或 receiver-not-detected；逐 lane 保存，未执行项单列 | 默认值／锁存旧值、结果有效时刻、lane 对应、使能掩码、是否把无效／未执行项译成失败 | present 不证明对端身份、高速数据接收或完整训练；not-detected 不直接证明板卡／线缆／电容损坏；不推出最终宽度 |

E05～E07 的接口分类由不同厂商实现示例交叉支持。[S1]；[S2] 本轮没有目标 AIC 的实际端口表／寄存器定义，不能给这些接口填写统一编码或有效保持周期。E04 的延迟与溢出风险有 R-Tile 公开说明，但是否存在、怎样读取，仍以目标实现为准。[S4]

### 3.3 辅助信号和物理连接

| 观察点／测谁 | 给什么激励／前提 | 在哪观察 | 什么现象算该类证据成立 | 卡住时先查什么 | 该证据不能证明什么 |
|---|---|---|---|---|---|
| E08 本地 RX 辅助观察：`rxelecidle`、`rx_signaldetect` 或等效内部信号 | 记录本地 RX 的工作模式、信号有效条件和相同启动时间线；不强制假定对端已发数据 | 目标 RX／PHY 接口或日志；按厂商定义处理异步信号与采样 | 保存原始状态及有效性；能解释该信号观察的是本地 RX 的什么现象；定义缺失则写证据不足 | 信号定义、极性、适用模式、滤波／异步采样、目标 RX 状态以及相反方向的物理路径 | 本地 RX idle／activity 不等于本地 TX 检测到远端终端；不证明 CDR／锁定、双向训练或 receiver-detect 成功 |
| E09 AIC 夹具／连接器／物理 lane 路径：本地 TX 到实际远端 RX 终端 | 保留当前接线和设备状态；明确有源端点与测量设备接入位置 | 板图、连接器 pin／lane 映射、夹具 revision、线缆／适配器编号和接线照片；必要时配合板级路径检查 | 每个待测物理 TX lane 有可核查的终端路径和对应关系，记录仪器输入／分支负载；无法确定的段落显式标空 | 插接、方向、TX/RX 路径、物理 lane 对应、夹具／线缆连续性、link partner 就绪与终端可用性 | 名称含 CBB 或“合规夹具”不保证当前接法提供有效 link partner；检测到终端不验证全部极性／lane 映射或后续宽度 |
| E10 AC 耦合与分段连续性：该物理 TX 路径上的器件和连接 | 使用可解释的板级检查方法；记录断电／测量配置及图纸、BOM、装配版本 | AC 耦合器件位置、焊接和连接路径；按元件两侧分别核查导通／连接，保存方法和实际读数 | 能说明耦合器件实际装配、所处路径和可检查分段的状态；测量结果与电路结构相符 | 漏装／装配与图纸不符、局部开短路、错误路径、重复或意外耦合段、检测终端路径改变等类别 | 跨 AC 耦合电容测得直流不导通，不能直接判 lane 断路；分段导通不证明检测动态响应或高速信号质量合格 |
| E11 TX 模拟响应：本地 TX 检测尝试在指定物理点的波形 | 有 E05 的尝试标识；记录探头、终端和负载对物理路径的影响 | 明确命名的 AIC／夹具采集点；保存原始波形、时基、触发和仪器配置，并与 E05～E07 关联 | 在记录的带宽／采样／负载条件下观察到可与该次尝试对应的响应；无响应时记录采集能力和缺口 | 触发／捕获、探点、负载和终端路径、该次控制是否真的执行；不直接跳到眼图分析 | 没看到常规数据眼图不等于没有检测操作；看到瞬态不能自行推出内部阈值、present 结果或 Detect 一致性通过 |

E08 的 Electrical Idle 接口限制见 [S3]；目标 `rx_signaldetect` 未获定义。E09～E11 是基于实际电路与测量边界的工程取证方法，AC 耦合／RX 终端会影响检测响应的实现依据见 [S1]。“跨电容直流不导通不能直接判断线”属于电路原理推论，不是本文引用的 PCI-SIG 判据。

对极性或物理 lane 路由的核查只在此记录连接证据：**终端检测为正不能验证极性／lane 映射全部正确；检测为负也不能单凭这一点归因于极性／lane 反转。** 不进入后续训练中的自动纠正、逻辑编号和宽度协商。

## 4. 失败／卡住诊断路由：只确定下一类证据

“卡住”在本表仅表示当前记录出现持续停留、循环或未见预期事件；在适用时间规则未锁定前，不能把它改写为规范超时。先检查记录是否有效，再检查硬件与控制类别；各行都不是根因定论。

| 当前观察 | 首查证据／类别 | 下一类证据 | 允许的描述 | 不允许直接下的结论 |
|---|---|---|---|---|
| Detect.Quiet 不动 | E04：当前值／历史值、译码、时钟、延迟、溢出与采集缺口 | E01～E03 的电源／复位／时钟前提；E05 的控制、lane 使能与实现模式 | 在所记录区间仅观察到 Quiet；是否有有效请求／完成分别报告 | “超过某时间必定不合规”“对端不存在”“TX 眼图失败” |
| Detect.Active ↔ Quiet 循环 | E04～E07：每次循环是否对应真正的检测请求、完成和有效结果 | E09～E10 的终端路径、连接、AC 耦合；E01～E03 是否在循环间变化 | 观察到重复状态变化；逐次标注有效结果或证据不足 | 直接把循环判为规范重试失败，或给出未经锁定的最大重试次数 |
| Detect.Active 持续、未见完成 | E05～E06：请求是否被当前实现接受、完成通知是否漏采／与其他操作混淆 | 内部 reset、工作／采样时钟、PHY 模式、日志捕获能力 | 已观察请求／状态，完成证据不足 | “receiver-detect 报告失败”“receiver 不存在”或“规范超时” |
| receiver-detect 有效完成并报告未检出 | E07：新鲜结果、lane、当前模式、译码与该次完成的关联 | E09～E10 的终端路径与装配；link partner 终端可用性；本端控制／电源／时钟 | 本 lane、本次尝试 `receiver-detect not observed`，保留原始结果 | 仅凭负结果判连接器、线缆、电容或 link partner 已损坏 |
| 只有部分 lane 未检出 | E05～E07：逐物理 lane 的使能、请求、完成、结果和未执行项 | E09～E10 的局部路径／映射与耦合；局部 reset／供电／模式差异 | 分 lane 报告 observed、有效负结果或证据不足；未测试 lane 单列 | 用位图直接推算最终宽度、逻辑 lane 编号或 Configuration 失败 |
| 报告 present，但状态／重复记录相互矛盾 | E04、E06、E07：旧值、操作归属、状态延迟、时基、reset／历史保留 | E09：仪器终端或实际连接边界是否改变；再核对前提变化 | 存在矛盾，证据不足；保留矛盾而不选取有利的一条 | 为凑出“成功”而丢弃负记录，或凭 present 认定已满足退出 Detect 的全部条件 |
| 只有 `rxelecidle`／`rx_signaldetect` 变化 | E08：定义、模式、极性、异步捕获和本地 RX 方向 | 回到 E05～E07 查本地 TX 的检测证据；E09 查各方向路径 | 本地 RX 辅助信号发生变化；receiver-detect 结论仍待证据 | 把 RX activity／idle 当成远端 RX 终端存在／不存在 |
| 换接线、复位或接入仪器后结果改变 | E09～E11：实际路径和负载差异；E01～E03 的前提差异 | 新的启动／尝试身份、结果有效性和可比条件 | 变更与观测差异相关，需保留各自条件 | 仅凭“换后恢复”证明唯一根因或宣称原件不合规 |

诊断只到上述证据类别，不新增一个“等待固定时间再失败”的规则，也不补写 Detect 的精确失败回退分支。

## 5. 四问验收与报告用语

### 5.1 测谁、给什么、在哪看、按什么判

| 验收问题 | 本轮必须明确的内容 | 可得结论及边界 |
|---|---|---|
| 测谁？ | 指定 Gen5 CEM AIC 的板卡／芯片／IP／固件或配置版本、endpoint、本次启动、物理 TX lane、检测尝试；link partner 仅记录必要的实际连接边界和状态 | 结论属于这块 AIC、该 lane、该次操作；不属于全部 lane、所有启动、System Board 或整条链路 |
| 给什么激励／前提？ | 本次上电／复位释放、实际供电／时钟／内部就绪、自然训练控制发起的检测操作，以及所接终端路径 | Detect 操作与合规数据码型／preset 分开描述；软件加载的 target/reference channel 不是物理接收终端，也不是本次训练激励 |
| 在哪观察？ | 分开写 AIC 端电源／PERST#／REFCLK 位置、LTSSM 状态／内部接口、TX 检测采集点、本地 RX 辅助观察点；标明方向、lane、时基、延迟、有效窗口及终端边界 | 数字接口、原始模拟波形和连接记录相互关联；不能把观察面写成未经确认的规范评价参考面 |
| 哪条判据定通过？ | 先锁定适用于该 AIC 的受控版本链与确实适用的检验项目／程序，再核对条件、时间、阈值、结果有效性及所需测试覆盖 | 本轮未取得上述完整证据，不设通过／失败判据，不声称符合规范；只可按下表报告观察事实或证据不足 |

### 5.2 observed、not observed 和证据不足的严格区分

以下是本文的**工程报告词汇约定**，不是 PCI-SIG 原文的测试结论分类。

| 报告用语 | 允许使用的证据条件 | 必须附带的限制 |
|---|---|---|
| `receiver-detect observed` | 同一启动、lane、尝试的检测操作身份、有效完成与新鲜 receiver-present 结果可关联；或目标文档明确的等效证据链成立 | 只表示目标实现报告本次检出了接收终端；不表示完整 Detect 规范条件成立，也不表示随后训练或电气一致性通过 |
| `receiver-detect not observed` | 同一尝试有有效完成通知，以及明确可译码的 receiver-not-detected 结果；未执行、默认值、无效状态不在此列 | 只表示目标实现在这些记录条件下报告本次未检出；不等于物理上绝对不存在 receiver，也不等于一致性失败 |
| **证据不足** | 请求／操作身份、完成、结果有效性、lane／尝试关联、目标接口定义或采集完整性缺失；或有效证据相互矛盾 | 写明具体缺口；不得把“没采到完成／结果”写成一个有效的未检出结果，更不得写 pass／fail |

即使 observed／not observed 的观测链成立，规范判定仍可能是证据不足。两层结论须分别记录。未使能或本轮未观察的 lane 写“未执行／未覆盖”，不得合并到负结果中。

### 5.3 证据不足触发条件

下列任一缺口均不得据现有记录声称“符合／不符合 PCIe Detect 规范”；其中影响观测链有效性的缺口，还会阻止 observed／not observed 分类。

| 触发项 | 缺口 | 对结论的直接影响 |
|---|---|---|
| G01 | 没有适用 Base／CEM／ECN 版本链，或检验项目／测试程序适用性未确认 | 规范性结论证据不足；公开 FAQ／ECN 摘要不能补齐 |
| G02 | DUT、芯片／IP／配置、物理 lane、启动或尝试身份无法对应 | 不能把记录归属于目标检测，观测结论证据不足 |
| G03 | 电源、PERST#、内部 reset、REFCLK 或实际时钟架构缺少必要记录 | 无法核查检测前提；即使有有效原始结果，也须单列前提证据不足，不解释为合规或根因 |
| G04 | 状态编码／读回模式不明，或拿厂商编码当规范编码 | 状态证据不足；不能根据标签判断正确转移 |
| G05 | 没有对应请求／操作身份或完成；`PhyStatus` 归属不明 | 不形成有效的本次检测结果链，不能分类为有效负结果 |
| G06 | 结果是默认值／旧值、有效窗口未知、原始值不能按当前模式译码 | 观测结论证据不足，不能用 present／absent 的猜测填表 |
| G07 | lane 映射、使能／未执行项、终端路径、夹具或仪器负载不清 | 不能把某结果归属于预定的 lane／终端；物理边界证据不足 |
| G08 | 日志溢出、采样遗漏、跨时钟域／读回延迟未解释，或时间线无法关联 | 缺少事件不是未发生事件；无法关联者标证据不足 |
| G09 | 只有本地 RX 辅助信号、某个状态标签、TX 瞬态或一张眼图 | 缺少 receiver-detect 控制／完成／结果的等效链，不能替代检测结论 |
| G10 | 时间规则、检测窗口、阈值、失败回退未锁定，或采用未确认的数字／通道损耗作判据 | 不得下规范超时、合格／不合格或损耗导致失败的结论 |

### 5.4 可直接复用的最小记录骨架

下列字段是本文建议的记录格式，不是硬件信号名，也不是对真实 DUT 的实测结果。`UNKNOWN` 要用实际证据填入；不能用公开示例的默认值补齐。

```yaml
record_kind: detect_observation
dut:
  role: Gen5_CEM_Add-in_Card_endpoint
  board_revision_and_id: UNKNOWN
  silicon_ip_firmware_configuration: UNKNOWN
  physical_tx_lane_and_connector_mapping: UNKNOWN
attempt:
  startup_id: UNKNOWN
  attempt_id: UNKNOWN
  lane_enabled_and_operation_executed: UNKNOWN
prerequisites:
  power_and_ready_evidence: UNKNOWN
  perst_and_internal_reset_evidence: UNKNOWN
  refclk_architecture_and_clock_evidence: UNKNOWN
  physical_path_and_actual_remote_termination: UNKNOWN
observations:
  raw_state_and_vendor_decode_revision: UNKNOWN
  capture_clock_timestamps_latency_overflow: UNKNOWN
  detect_request_or_equivalent_operation: UNKNOWN
  completion_and_operation_association: UNKNOWN
  fresh_result_raw_value_and_validity: UNKNOWN
  local_rx_auxiliary_signals_and_semantics: UNKNOWN
  raw_waveforms_probe_loading_and_connection_records: UNKNOWN
conclusion:
  observation_status: EVIDENCE_INSUFFICIENT
  normative_status: NOT_ASSESSED
  root_cause: UNDETERMINED
  missing_evidence: UNKNOWN
```

如保存处理后的波形，应另列处理方法、模型／参数、处理顺序和文件身份，保留原始波形；不得把后处理波形改称检测电路的实际输入，或拿通道模型代替 E09 的物理接线记录。本轮不规定 Detect 波形应使用任何 TX reference channel。

## 6. 待锁定子项与关闭条件

本轮将父项 LTSSM-03.2 的剩余工作细化为 **10 条：LTSSM-03.2.1～LTSSM-03.2.10，全部待锁定**。这些是父项的工作拆分，不新增或重编号 LTSSM-03 的其他父级条目。§2～§5 的工程证据方法已形成，但不能替代下列规范与目标实现核对。

| 子项编号 | 待锁定主题 | 本轮已有公开证据／缺口 | 精确关闭条件 |
|---|---|---|---|
| LTSSM-03.2.1 | 适用受控版本链与检验项目 | 官方页面能说明存在 Gen5 相关资料及版本化 ECN，不能提供完整适用要求。[O1]；[O2]；[O3]；[O4] | 合法取得并标明适用 Base、CEM、相关 ECN，以及确实适用的测试规范／程序版本；记录适用 DUT 类别和要求出处，确认版本之间的适用关系。不能因为 PHY Test 文档名含 5.1 就假定其他文档均为同一修订号 |
| LTSSM-03.2.2 | 电源、PERST#、REFCLK 与内部就绪的精确前提 | 只有实现示例，目标 AIC 时钟架构、reset 域和前提尚未提供。[S5]；[S6] | 受控正文与目标板卡／IP 文件共同明确相关前提、信号定义、顺序及适用条件；将板级输入和内部状态逐项映射，并保存可关联观测。任何时间／电压限值须按该版本核对 |
| LTSSM-03.2.3 | Detect.Quiet／Detect.Active 的精确进入、执行和退出条件 | 可确定状态观察与检测职责不能混为一项；不能由厂商状态名补出完整条件。[O1]；[S1]；[S4] | 对适用受控正文的各条件和例外逐项核对，再映射目标实现的状态译码、PHY 工作模式、控制资格和退出条件；未经核对不声称“具备进入下一状态的全部条件” |
| LTSSM-03.2.4 | 请求—完成—结果的目标接口契约 | 两家厂商有公开示例，但目标 AIC 接口／当前模式未知。[S1]；[S2] | 取得目标芯片／IP 及配置对应的接口定义，锁定操作身份、接受条件、完成通知、原始结果编码、有效性、锁存／清除规则、复用语义和 lane 关联；给出相应实测证据。厂商编码始终保留为实现编码 |
| LTSSM-03.2.5 | 时间规则、检测窗口、重试与失败回退 | 公开 ECN 仅提供特定复位至 Detect 时序议题的线索；没有本轮所需完整规则。[O3] | 在同一适用受控版本链下核对检测窗口、Quiet／Active 时间条件、超时、失败分支、重试／回退要求及 ECN 生效范围；确认哪些条件根本不适用。未锁定前不填写任何定时器、次数或窗口数值 |
| LTSSM-03.2.6 | 终端存在的电气定义、检测响应与判决阈值 | 官方公开资料支持“检测远端终端”的职责，厂商解释实现原理；没有规范判决边界。[O1]；[S1] | 合法取得适用受控电气定义、检测条件与评价位置，核对目标实现及适用测试方法；阈值／限值需要同版本规范依据和独立、可追溯的适用测试依据核对，不得用厂商公式或 Webinar 数字替代 |
| LTSSM-03.2.7 | 多 lane 的检测范围、结果聚合及未检出处理 | 已规定逐物理 lane 留证；规范允许的检测集合和聚合条件未知 | 同版本正文确认参与检测的 lane 条件、使能／未执行／未检出的区分、结果聚合与失败处理；目标实现掩码和路径逐项对应。只关闭 Detect 层面，不借机推断 Configuration 宽度 |
| LTSSM-03.2.8 | AIC 实际终端路径、AC 耦合与观察边界 | 可给出连接与电路取证方法；目标夹具、路径、器件装配及检测边界未提供。[S1] | 固定 AIC／夹具／连接器／线缆 revision 和逐 lane 路径、耦合位置、实际终端、仪器负载与观察点，留存可复核连接／分段检查记录；相关器件要求、数值与适用条件由受控正文和板级资料核对，不沿用 TX target channel |
| LTSSM-03.2.9 | 本地 RX 辅助信号的有效定义 | R-Tile 可说明一个 Electrical Idle 实现；目标 `rx_signaldetect` 的定义查不到。[S3] | 取得目标 PHY／IP 对 `rxelecidle`、`rx_signaldetect` 或等效信号的方向、极性、模式、滤波／异步采样、有效性定义；确认其与检测操作的关系。即使关闭，也不得将它们改称本地 TX 的检测结果 |
| LTSSM-03.2.10 | 采集完整性、时间关联及历史记录行为 | 公开实现存在状态读回延迟与溢出提示；目标系统行为未知。[S4] | 固定工具／IP 版本、状态译码、工作与采样时钟、时间戳／延迟关系、溢出与缺口检查、reset 域、历史清除和读取副作用；提供能将一次尝试的前提／控制／完成／结果关联的原始记录 |

关闭“接口映射或记录方法”与关闭“规范条件”须分开记账。公开材料的相互印证可以支持工程解释，但**不等于同版本受控规范与适用测试程序的双源确认**。本文件没有为上述待锁定项填入任何检测时间、ordered-set 计数、重试次数、检测阈值或限值。

## 7. 与前面 TX 电气小步的关系及边界纪律

| 前置专题／边界 | 本轮如何关联 | 不能作出的迁移 |
|---|---|---|
| TX Preset／EQ | 必要时保留目标配置作为实验身份；检测证据首先看本轮 E01～E11 | Detect 停留、复位未释放或无有效完成，不能用 preset 系数合格／不合格直接解释；本轮不测 EQ |
| TX Jitter 与 REFCLK | REFCLK 是单独的时钟前提和观察对象；若另有 jitter 报告，应保留各自信号、测试点与方法 | REFCLK jitter 不能归入 TX jitter；有时钟或检测到终端不表示任一 jitter 项通过 |
| Signal Quality／眼图 | 原始波形可帮助确认观测点和响应；需要时再另开适用的电气量测 | 没有数据眼图不等于没有 receiver-detect 操作；眼图好坏不能代替请求／完成／结果，也不能解释所有 reset／状态／连接问题 |
| target／reference channel、package 与 TC-08 | 物理连接记录与离线通道处理分别保存；沿用 [TC-08 部分关闭的基线](gen5-target-channel-package-tc08.md) | **26.5 dB 不是通用限值，也不是 Detect 判据**；不得用它认定终端检测应成功／失败。本轮不重新论证该 Webinar 数字，不变更 TC-08 的部分关闭状态 |
| AIC 与 System Board | 本文所有观察对象、接线证据和待锁定项均限定 AIC endpoint | AIC 判据不搬到 System Board；**Gen5 System Board 适用状态仍存疑／待锁定**，本轮不关闭父项 LTSSM-03.10 |
| NRZ 与 PAM4 | 本轮限定 Gen5 NRZ 能力的 DUT | NRZ 判据不搬到 PAM4；本轮不扩展其他代际的检测或电气要求 |
| 检测观察与完整一致性 | 即使获得有效 present 结果，也只形成限定条件下的检测事实 | 不推导 Polling／Configuration／L0、协议、互操作或完整电气一致性通过 |

PCI-SIG 公开问答明确提示电气合规与互操作结果不能简单互推；公开 PHY Test 页面也说明其测试范围并非一个器件的全部测试。本轮只用这些资料支持范围纪律，不把它们当作 Detect 判据原文。[O1]；[O4]

## 8. 来源清单与可信度

### 8.1 使用原则与统计口径

本轮只使用公开可访问页面，不进入会员下载、不绕付费墙，不引用第三方规范镜像或二手规范副本。资料核查日为 2026-12-16。

来源共 **10 个页面：PCI-SIG 官方公开来源 4 条，厂商公开资料 6 条**。这是页面数量，不是独立规范证据数量；同一 R-Tile 指南的三个页面只属于同一指南。同一厂商的多个页面也不能自动算多个独立交叉验证来源。

PCI-SIG 网站上的 FAQ、Webinar Q&A、ECN 摘要和目录页属于官方发布渠道，但不是本轮所需的完整受控正文。厂商自己的接口文档可以直接支持“该实现怎样工作”，在回答 PCIe 规范要求时统一标注为**二手总结，非规范原文**。本文不把这两种层级互换。

### 8.2 PCI-SIG 官方公开来源（4 条）

| 编号 | 来源与公开日期 | 本轮采用的内容 | 不足与使用限制 |
|---|---|---|---|
| O1 | [Seamless Transition to PCIe 5.0 Technology in System Implementations Webinar Q&A][O1]；2021-01-21，页面作者列为 Astera Labs | 远端 RX 终端检测的教学职责；电气合规与互操作不能简单互推 | PCI-SIG 官方承载的公开问答，含厂商讲者解释；不是规范正文。不引用其中的检测时间、条款号或计数作为本轮要求 |
| O2 | [PCIe 5.0 Protocol and Electrical Compliance Testing Deep Dive Webinar Q&A][O2]；2023-03-28，页面作者列为 Teledyne LeCroy | 初始训练与最高速率能力的区别，避免把 Gen5 能力写成 Detect 的数据速率 | 官方承载的教育问答；不能提供本轮精确状态转移、窗口或电气阈值 |
| O3 | [Relaxed Detect Timing — Base ECN 公开页面][O3]；2021-12-08，页面关联 Base 5.0 | 确认复位结束至进入 Detect 存在版本化时序议题 | 仅作线索；未访问会员下载。不能用摘要关闭 ECN 适用性，更不能扩大到单次检测窗口和全部前提 |
| O4 | [PCI Express Architecture PHY Test Specification Revision 5.1 — 公开页面][O4]；2024-05-03 | 文档身份、版本和电气测试范围的公开元数据 | 未取得受控正文；目录存在不证明本轮具体 Detect 项目、条款或判据已锁定 |

### 8.3 厂商公开资料（6 条；二手总结，非规范原文）

| 编号 | 来源及页面版本 | 本轮采用的内容 | 适用性限制 |
|---|---|---|---|
| S1 | [AMD AM002 — TX Receiver Detect Support for PCI Express Designs][S1]；rev. 1.3，2023-10-26 | 本地 TX 发起检测，AC 耦合与 RX 终端影响响应；检测控制、完成和结果接口关系 | **二手总结，非规范原文。** GTY／GTYP 实现文档，其中 Gen5 支持限定 GTYP；不把其器件模式、编码、周期、公式或阈值写成所有 AIC 的要求 |
| S2 | [Altera R-Tile Avalon Streaming IP for PCI Express User Guide — Command and Status Signals][S2]；26.1，2026-06-05 | PIPE Direct 的 detect 控制、结果与多用途完成通知 | **二手总结，非规范原文。** 仅用于接口分类；特定模式的端口不代表目标 AIC 必定暴露 PIPE，也不代表所有模式下语义相同 |
| S3 | [同一 R-Tile 指南 — Receive Signals][S3]；26.1，2026-06-05 | 本地 RX Electrical Idle 指示及异步／模式相关限制 | **二手总结，非规范原文。** 不能代替目标 `rx_signaldetect` 定义，也不能给本地 TX 的检测结果作替代判据 |
| S4 | [同一 R-Tile 指南 — Hard IP Status Interface][S4]；26.1，2026-06-05 | 延迟 LTSSM 读回、历史记录溢出风险 | **二手总结，非规范原文。** `pX_ltssm_state_delay_o`、`pX_ltssm_st_hipfifo_ovrflw_o` 是实现接口；不据此规定所有 AIC 的状态编码／时延／日志行为 |
| S5 | [AMD PG347 — Resets][S5]；version 3.4，2026-11-25 | `PERST#` 路由、内部复位来源与实现 reset 关系 | **二手总结，非规范原文。** 用于区分外部输入与内部 reset；不得把特定 CPM 配置外推为通用 CEM AIC 时序 |
| S6 | [AMD PG345 — Clock and Reset Signals Interface Ports][S6]；version 1.1，2026-11-25 | 实现中的参考时钟／GT 时钟与 reset 接口分类 | **二手总结，非规范原文。** 仅作实现取证示例；不摘取频率、容差或时序数值作为本轮合规要求 |

### 8.4 本轮未找到／未取得的证据

- 未取得适用版本的完整受控 Detect 条件、失败回退、检测窗口、计时器、阈值和对应检验程序。
- 未提供目标 AIC 的芯片／IP、配置、接口定义、厂商状态编码、板级时钟／reset 域及物理路径身份。
- 未找到可直接用于该未指定目标 AIC 的 `rx_signaldetect` 定义；不从相似名称的其他器件推断。
- 未取得真实 DUT 的本次启动记录、逐 lane 请求／完成／结果或可关联模拟波形。

因此，资料之间对“检测职责”和“接口分类”的相互支持，只够支撑本文工程证据表；不能据此填补规范数值、声称真实测试已执行，或把父项 LTSSM-03.2 全部关闭。

## 9. 本轮收口与下一步一小步建议

**本轮收口：LTSSM-03.2 部分关闭，关闭范围限于观察职责、证据链和诊断分类的方法整理；10 条子项仍待锁定。** 父项的精确条件、失败回退和计时器未关闭，TC-08 与 LTSSM-03 其他条目保持原状态。

下一步只建议推进 **LTSSM-03.3 的最小公开证据子集：Polling 中双向 TS1／TS2 的“可观察／可解码”证据表**，继续固定同一 Gen5 CEM AIC endpoint 场景，先建立观察点与工具有效性的对应；精确字段条件、连续计数、超时和重试仍须同版本受控正文。此处只提出建议，本文件不展开该内容。

---

[O1]: https://pcisig.com/blog/seamless-transition-pcie%C2%AE-50-technology-system-implementations-webinar-qa
[O2]: https://pcisig.com/blog/pcie%C2%AE-50-protocol-and-electrical-compliance-testing-deep-dive-webinar-qa
[O3]: https://pcisig.com/PCI%20Express/ECN/Base/RelaxedDetectTiming
[O4]: https://pcisig.com/PCIExpress/Spec/Test/ArchitecturePHYTest_5.1
[S1]: https://docs.amd.com/r/en-US/am002-versal-gty-transceivers/TX-Receiver-Detect-Support-for-PCI-Express-Designs?contentId=9tE~SfFi1i0MxJMZ_wqnuA
[S2]: https://docs.altera.com/r/docs/683501/26.1/r-tile-avalon-streaming-ip-for-pci-express-user-guide/command-and-status-signals?contentId=taTkg_bQYf5XVHNlJZMFVw
[S3]: https://docs.altera.com/r/docs/683501/26.1/r-tile-avalon-streaming-ip-for-pci-express-user-guide/receive-signals?contentId=FnilzsVUE9SJH9OxekEzvw
[S4]: https://docs.altera.com/r/docs/683501/26.1/r-tile-avalon-streaming-ip-for-pci-express-user-guide/hard-ip-status-interface?contentId=KxHt0B~RGG4eBeB79TqItg
[S5]: https://docs.amd.com/r/en-US/pg347-cpm-dma-bridge/Resets?tocId=2cxCTozLUbmaiarnunfnBQ
[S6]: https://docs.amd.com/r/en-US/pg345-pcie-phy-versal/Clock-and-Reset-Signals-Interface-Ports
