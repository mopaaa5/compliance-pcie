# TX Test Channel / Reference Channel 地图（Gen3--Gen6）

-   落库路径：`tx-test-channel-reference-channel-map.md`（仓库 mopaaa5/compliance-pcie 根目录）
-   范围：PCI Express Gen3 / Gen4 / Gen5 / Gen6 的 TX Test
    Channel、Reference Channel 及其在 TX Signal Quality /
    Eye、Jitter、Preset / EQ 测试中的角色
-   状态：工程量测地图；不是规范替代品，也不定义新的合规限值
-   证据口径：公开资料；PCI-SIG
    官方公开资料与厂商/实验室二手资料分开标注
-   数值策略：除明确标为"公开资料中出现、仍须按适用版本复核"的信息外，不给出可直接用于判定的损耗限值、系数或
    S 参数数值

## 1. 本小步目标与边界

### 1.1 目标

建立一张可执行的 TX 通道地图，回答每个 TX 测试项目：

1.  DUT 的哪一个 TX 参考点是规范评价点？
2.  从该点到示波器的实际采集路径包含哪些 fixture、cable、adapter？
3.  哪些物理通道实际存在于采集路径，哪些通道/package 是通过 S
    参数模型在软件中加入？
4.  是否需要把测量结果反推/去嵌入到另一个参考面？
5.  使用了哪一个版本、哪一份 S 参数文件、哪种端口映射、哪一个参考阻抗？
6.  哪个处理步骤属于规范/MOI 要求，哪个只是实验室调试或仪器实现？

本地图是方法和证据记录框架，不提供任何一代的完整官方 test
procedure，也不替代对应 Base / CEM / PHY Test Specification、官方
MOI、SigTest 版本说明及 workshop 当期测试要求。

### 1.2 范围边界

-   仅覆盖 TX Signal Quality / Eye、TX Jitter（含 pulse-width jitter
    等具体项目名称须按代际确认）、TX Preset / EQ 测试中的通道处理。
-   不展开 RX 测试、LTSSM、协议层、REFCLK
    测试本身、DP、USB、Thunderbolt。
-   REFCLK 可以作为 TX jitter 测试的同步/辅助采集信号，但 REFCLK jitter
    是独立测项，不与 TX data jitter 混称。
-   本文中的"直接测量"指在适用规范规定的测试配置/评价参考面采集或评价，不意味着示波器输入端没有
    fixture/cable，也不意味着无需校准、deskew 或 fixture 表征。

### 1.3 四种通道/模型的角色不可混淆

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  名称              典型对象                                                               在测试中的角色                                                 不能误认为
  ----------------- ---------------------------------------------------------------------- -------------------------------------------------------------- ----------------------------------------
  Breakout channel  CBB、CLB、连接器、adapter、同轴 cable、探头/转接结构                   把 DUT 测试点引到仪器；其损耗、反射、串扰等会影响原始采集      规范定义的完整 system/reference
  / fixture path                                                                                                                                          channel；也不是 DUT 本身

  Package model     DUT die-to-package/封装互连等模型，具体端点依模型定义                  在指定测试方法中补入或移除封装影响，使波形对应目标评价参考面   实际
                                                                                                                                                          CBB/CLB；也不是任意可替换的"典型封装"

  System /          规范定义或测试方法指定的系统互连模型，可能包括板级/连接器/封装等分段   在指定 TX 测项中构造目标接收端/系统参考条件；常以 S            DUT 的 breakout
  Reference channel                                                                        参数模型或实体通道实现                                         path；也不是所有测试项目通用的一条通道

  ISI / target-loss Variable ISI fixture、物理 ISI channel、或软件 S 参数通道              为特定测试构造目标损耗/ISI 条件，或补足实际 fixture/cable      任意实际系统链路；也不是 TX
  channel                                                                                  未实现的部分                                                   的激励码型或单独的 DUT 判据
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**关键约束：通道本身不是激励，也不是 DUT 判据。**
合规码型、preset、速率、SSC/clock
条件等属于激励/测试配置；通道是信号从某参考面到另一个参考面的传输条件；眼图/jitter/preset
指标才是相应测项的评价内容。

"Target
loss"也不是一个可以脱离测试项目、频率、参考面、封装归属和规范版本单独使用的数字。必须记录其定义与组成；不能只写"加到目标损耗"。

## 2. 代际地图（Gen3--Gen6）

### 2.1 状态标记

-   **有公开证据**：公开资料能支持所述流程/角色，但仍须核对产品类别、测试版本及当期
    MOI。
-   **二手流程证据**：厂商/实验室
    MOI、应用说明或公开课描述；不能单独作为规范原文。
-   **待锁定**：本轮未取得足以确认该格子的适用版本原文或至少两份相互独立、同版本证据。
-   **不适用/不推定**：现有证据不支持把其他测试项目的模型处理方式搬到该格。

### 2.2 总览矩阵

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  代际           TX 测项        测试点/观察点                                               通道处理的公开证据                                                      本轮结论
  -------------- -------------- ----------------------------------------------------------- ----------------------------------------------------------------------- --------------------------------------------
  Gen3           Eye / Signal   按 Base 或 CEM 测项区分 silicon、Add-in Card、System        公开二手资料可见 CBB3/CLB3 等 fixture；尚未取得足够同版本证据确认每类   **待锁定**
                 Quality        Board；具体 TP 与测试对象映射待锁定                         TX eye 的完整实体/软件通道构成                                          

  Gen3           Jitter         具体 TX jitter 项目、TP、采集配置待锁定                     不能从 Eye 测试的 fixture 关系推断 jitter 也使用同一通道                **待锁定**

  Gen3           Preset / EQ    依对应 PHY Test Specification 的 TX preset / EQ 项目定义    有公开二手资料列出 TX preset / initial EQ 等测试项目；通道处理、是否    **待锁定**
                                                                                            embedding/de-embedding 未双源关闭                                       

  Gen4           Eye / Signal   CEM Add-in Card / System Board 的 TX Signal Quality 属      厂商 Gen4 MOI 描述使用实体 CBB4/CLB4 与 Variable ISI；Add-in Card       **二手流程证据；规范细节待锁定**
                 Quality        end-of-channel 测试；具体 DUT 类型和评价点按对应 PHY/CEM    Signal Quality 使用 reference package S 参数模型；物理 ISI 与 package   
                                项目确认                                                    model 是不同环节                                                        

  Gen4           Jitter / Pulse 通过对应 CBB/CLB fixture 获取波形，具体项目的评价 TP        Keysight Gen4 procedure 将 PWJ 与 preset                                **待锁定**
                 Width Jitter   与处理链待按 MOI 核对                                       波形采集流程关联，但本轮未找到同版本官方公开原文完整确认是否/何处进行   
                                                                                            de-embedding                                                            

  Gen4           Preset / EQ    CBB4（Add-in Card）或 CLB4（System                          厂商 MOI 说明 CBB4/CLB4 采集 preset 波形；Gen4 公开程序中"package model **二手流程证据；是否有其他模型处理待锁定**
                                Board）输出采集；按具体项目核对                             applied"段落明确针对 Signal Quality，不能外推到 Preset                  

  Gen5           Eye / Signal   CEM Add-in Card TX Signal Quality 目标为经过 worst-case     PCI-SIG 公开 Gen5 Webinar 明确：CBB5 + cable 的物理损耗，与软件嵌入的   **官方公开 Webinar 有证据；适用产品类别/完整
                 Quality        channel + package 后的接收端等效观察点；System Board        channel + package S 参数模型组合；并明确与 Gen4"物理 loss channel +     TP 映射待锁定**
                                项目需另查对应定义                                          emulated package"不同                                                   

  Gen5           Jitter         Webinar 中 TX Jitter（Pulse Width Jitter）列为独立 TX       PCI-SIG 公开 Webinar 明确 Preset/Jitter 连接为 CBB/CLB                  **官方公开 Webinar
                                测项；具体项目按适用 PHY Test Spec                          输出直连示波器，No package or channel embedding                         有证据；其他测试形态/版本差异待锁定**

  Gen5           Preset / EQ    CBB/CLB 输出直接采集；preset 波形按 SigTest 等规定流程分析  PCI-SIG 公开 Webinar 明确无 package/channel embedding；不要把 Signal    **官方公开 Webinar 有证据；System Board
                                                                                            Quality 的 26.5 dB 模型处理复制到 preset                                分支逐项待锁定**

  Gen6           Eye / Signal   PAM4（64.0 GT/s）与 CEM System Board / Add-in Card          可公开检索到 Gen6 CEM 的 System Board TX eye 要求摘要及 Gen6 PAM4       **待锁定**
                 Quality        等对象必须按 Gen6 对应测试定义分别核对                      测试概览，但尚未取得公开、同版本、可交叉核对的完整 TX test channel S    
                                                                                            参数/embedding 程序                                                     

  Gen6           Jitter         PAM4 TX jitter                                              不从 Gen5 NRZ/PWJ 流程推断 Gen6；本轮无足够公开双源证据关闭             **待锁定**
                                项目名称、TP、参考接收机/分析方法及是否独立测项，逐项核对                                                                           

  Gen6           Preset / EQ    Gen6 TX equalization 的激励/设置和测量定义须依 Gen6 PHY     不从 Gen5 preset 测试的"直连、无 embedding"推断 Gen6                    **待锁定**
                                Test Spec / MOI                                                                                                                     
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 2.3 各代说明

#### Gen3

公开的 Teledyne LeCroy 2013 PCIe Gen3 seminar slides 列出 Add-in Card TX
Signal Quality、Add-in Card TX Preset、System Board TX Signal
Quality、System Board TX Preset 等测试项目，并提到 CBB3/CLB3
fixture。但该资料属于厂商公开研讨会材料（二手总结，非规范原文），不能据此推断所有项目的完整通道模型、参考面或
embedding 状态。

Gen3 需要后续补齐： - Base silicon TX 测项与 CEM Add-in Card/System
Board 测项的区分； - 每个项目的规范 TP； - CBB3/CLB3、cable、adapter 的
S 参数或校准/去嵌入方式； - 眼图、jitter、preset 各自的通道处理差异。

#### Gen4

公开的 Keysight PCIe 4.0 CEM TX Test Procedure Version 0.7（厂商
MOI，二手流程证据）描述了 CBB4、CLB4、Variable ISI Channel 的使用。其
Add-in Card TX Signal Quality 测试被描述为 end-of-channel
测试，并要求构造最大允许通道损耗；流程中另使用 SigTest 分发目录中的
`refpkg_rootcomplex_5db_thru.s4p` 对波形应用 package model。System Board
Signal Quality 同样要求构造 end-of-channel 条件，但 fixture/ISI pair
需结合实际 cable、fixture、adapter loss 核验。

这说明至少要把以下内容拆开记录： 1. 实际 CBB/CLB + cable + adapter 的
breakout path； 2. 实体 Variable ISI channel； 3. 软件应用的 package
model； 4. DUT 波形最终对应的评价参考面。

Gen4 MOI 中关于 package model 的步骤位于 Signal Quality
测试段，不能据此认定 Preset/Jitter 同样应用该模型。Gen4
各测试项目的精确处理矩阵仍须回到同版本官方 PHY Test Specification/MOI
关闭。

#### Gen5

PCI-SIG 2023-01-25 公开教育 Webinar（官方公开材料，但属于教育
Webinar，不等同于规范正文）给出了较清楚的区别：

-   TX Signal Quality：CBB5 + cable 是物理采集路径；scope 软件嵌入
    channel + package S 参数文件。Webinar 说明根据已测 CBB/cable loss
    选择不同 reference S 参数文件，使总通道损耗满足 Webinar 所述目标。该
    Webinar 中出现的 26.5 dB
    是该公开演示/版本语境中的数值，**不得脱离规范版本、项目类别和损耗定义作为通用限值**。
-   TX Preset / Jitter：CBB/CLB 输出直接连接示波器；Webinar 明确写明 No
    package or channel embedding。
-   Gen5 TX Jitter 与 REFCLK Jitter 是不同测项；Webinar 将 Reference
    Clock Jitter 列为 System only 的独立项目。

Webinar 的公开演示不能自动证明所有 Gen5 PHY/CEM 版本、所有产品形态和所有
System Board 子项目都使用完全相同流程。尤其不能把 Add-in Card
的通道图直接复制到 System Board。

#### Gen6

Gen6 引入 PAM4，不能把 Gen3--Gen5 的 NRZ 眼图、jitter、preset
处理链直接套用。公开的 PCI-SIG Gen6 specification 页面确认 Gen6 采用
PAM4；公开的 CEM Rev 6.0 可见 System Board TX eye
条款摘要，但当前可用公开证据不足以锁定 Gen6 的完整 TX reference channel
S 参数、端口映射、软件 embedding/de-embedding 顺序，以及各 TX
测项之间是否共享模型。

因此 Gen6 矩阵刻意保留待锁定，不按 Gen5 的通道损耗或 Gen5 MOI 猜测。

### 2.4 参考面与 S 参数文件记录要求

每次测试至少记录以下字段；没有证据的字段填
`UNKNOWN / 待锁定`，不可留空后仍宣称测试链路合规。

  ------------------------------------------------------------------------------------------------
  字段                                必须记录的内容
  ----------------------------------- ------------------------------------------------------------
  Specification                       Base / CEM / PHY Test Specification 的
                                      revision、version、发布日期或受控副本标识

  MOI                                 发布方、文档名、版本、发布日期、适用测试软件版本

  DUT                                 silicon / Add-in Card / System Board；厂商/板卡版本；lane
                                      编号；方向

  Test item                           Signal Quality / Eye、Jitter 的具体子项、Preset/EQ
                                      的具体子项

  Rate / signaling                    GT/s、NRZ/PAM4、编码/测试模式；不能只写 Gen

  Test point                          规范定义的 TP 名称、连接器/焊盘/封装端点及图表/章节引用

  Acquisition plane                   示波器/探头输入参考面；实际采集点和 fixture 端口

  Evaluation plane                    最终判据对应的评价参考面；是否与 acquisition plane 相同

  Fixture path                        CBB/CLB 型号、revision、序列号、连接器/adapter/cable
                                      型号和长度

  S-parameter file                    文件名、版本/来源、SHA-256、文件格式、端口数、单端/混合模

  Port mapping                        每个 S
                                      参数端口对应的物理端口、方向、极性、差分对定义；必要时列出
                                      mixed-mode 转换约定

  Reference impedance                 每端口参考阻抗、单端/差分定义、renormalization 状态

  Frequency coverage                  S 参数频率范围、步进/插值方法、外推情况

  Package model                       文件名、版本、适用 DUT 端点、是否已包含在 channel model 内

  Target channel/loss                 target 的规范定义、频点/频段、是否含 package、是否含
                                      breakout/cable

  Processing                          embedding / de-embedding / equalization / filtering /
                                      resampling 等操作及顺序

  Tool                                示波器型号、软件版本、SigTest 版本、脚本/配置文件 hash

  Evidence                            规范条款/图表、MOI 页码、校准记录、原始波形与处理后文件名
  ------------------------------------------------------------------------------------------------

**文件名相同不等于模型相同。** 必须记录来源、版本和 hash；不得只记
`channel.s4p`。端口映射与参考阻抗不明时，S 参数不可视为可审计的模型。

## 3. Embedding / De-embedding 顺序与证据链

### 3.1 术语

-   **Embedding**：把一个通道/封装/fixture
    的传输特性按规定方向加入测量波形或仿真链，使结果表现为信号经过该模型后的响应。
-   **De-embedding**：从测量结果中移除已知 fixture/cable/adapter
    等网络的影响，把结果转换到另一个参考面。
-   **Physical channel**：通过实体板卡、走线、连接器或 ISI fixture
    实现。
-   **Software-emulated channel**：通过 S
    参数/传输函数在示波器或分析软件中加入。
-   **Calibration /
    deskew**：仪器/线缆的校准、通道时延对齐等；不能自动等同于对 DUT
    参考面的 de-embedding。

Embedding 与 de-embedding
的方向相反，不能仅凭软件菜单名称判断实际处理。必须看模型端口、级联方向、输入/输出参考面及最终评价面。

### 3.2 处理顺序的审计表达

对每次测量画出实际信号链，至少使用下列形式：

``` text
DUT TX reference point
  -> physical breakout / fixture / cable / adapter
  -> oscilloscope acquisition plane
  -> [optional de-embedding: remove named physical segment]
  -> [optional embedding: add named reference channel / package model]
  -> [specified analysis / reference receiver / equalization, if applicable]
  -> evaluation reference plane
  -> test-specific metric
```

这只是记录模板，不是对任何一代规范流程的预设。实际顺序必须由适用规范/MOI
确认；不能因为上图"看起来合理"就改变规定顺序。

### 3.3 原始波形与模型处理后波形必须分开

每个项目至少保存：

1.  **RAW**：仪器原始采集数据，不覆盖、不重采样、不应用参考通道模型。
2.  **CAL/DEEMBED**：如测试方法要求，保存校准或去嵌入后的中间数据；记录被移除的网络。
3.  **EMBED**：如测试方法要求，保存应用目标通道/package
    后的数据；记录嵌入的模型文件与方向。
4.  **ANALYSIS**：分析工具实际输入的文件；若工具内部隐式处理，必须记录配置、软件版本及报告中的处理状态。
5.  **RESULT**：测项判据与结果；关联以上文件的 hash。

不得把经过 embedding 的波形命名成"原始波形"；不得把未 embedding
的采集数据描述成"已在接收端参考面评价"。

### 3.4 每个结果的强制状态字段

``` text
embedding_enabled: true | false
deembedding_enabled: true | false
embedded_models:
  - file:
    sha256:
    ports:
    direction:
    reference_impedance:
deembedded_segments:
  - segment:
    s_parameter_file:
    sha256:
    ports:
acquisition_reference_plane:
evaluation_reference_plane:
processing_order:
tool_and_version:
```

若工具将模型内置且不能导出中间波形，至少保存： - 测试软件名称与版本； -
所选 test profile / test item； - 模型选择界面/配置导出； -
模型文件名与可获得的 hash； - 报告中 embedding 状态； - 采集 RAW
文件； - 处理结果及可复现的运行配置。

### 3.5 结果解释规则

-   RAW 与 EMBED 的眼图不同是预期可能现象，不代表 DUT
    自身发生变化；差异来自模型链。
-   de-embedding
    后的波形也不是"更真实"的唯一波形，它只是在模型假设成立时转换到指定参考面。
-   如果 RAW、DEEMBED、EMBED 三者没有清晰区分，报告中的眼图/jitter
    结果无法审计。
-   模型 S
    参数超出有效频率范围、端口映射错误、阻抗定义不一致、模型方向反接或重复加入，均可能产生看似合理但错误的波形。
-   同一个通道模型不得在物理 fixture 已包含该段损耗时再次
    embedding，除非规范明确要求；必须证明没有重复计算。

## 4. 不可移植项（禁止直接套用）

1.  **NRZ 判据不能搬到 PAM4（Gen6）。** PAM4
    的电平、眼图结构、噪声/抖动分析及判据定义不同；Gen5 NRZ
    的模板、阈值、接收机模型和通道处理不得直接套用 Gen6。
2.  **Add-in Card 判据不能搬到 System Board。** 两者 DUT
    位置、路径组成、fixture、目标参考面和系统通道含义不同。Gen5 System
    Board 的具体适用测试项及判据，本轮标为**存疑/待锁定**，不从 Add-in
    Card 推导。
3.  **Eye 的 reference channel 不自动套用到 Preset/Jitter。** Gen5
    PCI-SIG Webinar 对 Signal Quality 与 Preset/Jitter
    给出了明确不同的处理方式；Gen4 也必须按具体项目检查，不能跨项外推。
4.  **REFCLK 与 TX data jitter 分开。** REFCLK jitter 是时钟测项；TX
    data jitter
    是数据发射端测项。即便同步采集，也要分别记录激励、TP、测量带宽/算法和判据。
5.  **实际系统链路的任意通道不等于规范测试通道。**
    "真实板上链路""实验室长线""某个 retimer 前后的 S
    参数"不能因为损耗接近就替代规范定义的 reference/target channel。
6.  **实体 ISI 与软件 embedding 不可重复叠加。**
    必须逐段确认目标损耗已由实体实现还是软件补入。
7.  **Package model 不等于完整 channel。**
    除非模型文件定义和规范明确说明，否则不可假设 package
    已包含或未包含在 reference channel 中。
8.  **相同总损耗不等于相同通道。** S
    参数频率响应、反射、群时延、串扰及端口定义不同，即使某个频点的插损相同，也不能视为等价。
9.  **不同版本的 MOI/SigTest 模型不可混搭。**
    新版本测试软件中的模型文件不能自动替代旧版本 MOI
    指定文件，反之亦然。

## 5. 验收意识四问

每个 TX 通道相关测试必须能回答以下四问：

### 5.1 测谁？

至少写清： - DUT 类型：silicon / Add-in Card / System Board； - lane /
port； - Gen 与 GT/s； - NRZ 或 PAM4； - TX 测试项目及子项：Signal
Quality/Eye、Jitter（具体 jitter 类型）、Preset/EQ； - 对应规范
revision/version 和测试程序版本。

### 5.2 给什么激励？

把激励和通道模型分开描述。

激励字段包括： - compliance pattern / 规范指定码型； - TX preset / EQ
setting； - 速率、调制、SSC/clock 条件； - compliance toggle / pattern
generator / 其他控制方式。

通道字段包括： - 实际 CBB/CLB/cable/adapter； - 物理 ISI channel； -
package model； - reference/system channel S 参数； -
embedding/de-embedding 状态。

不能写"给 26.5 dB 激励"；损耗是通道条件，不是激励。

### 5.3 在哪观察？

必须写清： - DUT 规范测试点； - 实际采集点（fixture
connector、SMA/MMPX、probe tip 等）； - acquisition reference plane； -
哪些物理段已在采集路径内； - 哪些模型在软件中插入或移除； -
模型级联的方向和端口映射； - 最终评价参考面。

若规范 TP 与仪器采集面不同，要说明如何转换以及转换证据。

### 5.4 哪条判据定通过？

通过条件应拆成两层： 1. **通道与处理链合规**：所用
fixture/channel/package 模型、端口映射、参考阻抗、embedding/de-embedding
顺序符合适用规范及 MOI。 2. **DUT
测项合规**：在正确评价参考面，使用正确测试配置/算法，TX
指标满足该版本对应测项的判据。

通道模型"看起来合理"不能替代 DUT pass；DUT 指标偶然 pass
也不能弥补通道配置错误。

## 6. 证据不足触发条件（不可声称通道符合要求）

以下任一项缺失，报告必须标为
`INCOMPLETE / 待核对`，不能写"通道符合规范"：

-   [ ] 适用 Base/CEM/PHY Test Specification 的 revision、version 不明；
-   [ ] 适用 MOI、测试软件、SigTest 版本不明；
-   [ ] DUT 类型/接口类别不明（silicon、Add-in Card、System Board）；
-   [ ] 测试项目不明确，或把 Eye/Jitter/Preset 混写；
-   [ ] 规范 TP、acquisition reference plane 或 evaluation reference
    plane 缺失；
-   [ ] target channel / target loss 的规范定义和来源不明；
-   [ ] 目标损耗是否包含 package、fixture、cable 不明；
-   [ ] S 参数文件名、来源、版本或 SHA-256 缺失；
-   [ ] S 参数端口数、端口定义、端口映射或级联方向缺失；
-   [ ] 单端/差分/混合模约定不明；
-   [ ] reference impedance / renormalization 状态缺失；
-   [ ] S 参数频率范围不足、插值/外推未说明；
-   [ ] 实际 breakout path（CBB/CLB/cable/adapter/probe）未记录；
-   [ ] embedding/de-embedding 是否启用未记录；
-   [ ] 物理已实现的通道段与软件模型重复/遗漏情况未核实；
-   [ ] RAW 与处理后波形无法区分或无法追溯；
-   [ ] 处理顺序、工具版本或分析配置缺失；
-   [ ] 用某一代/某一 DUT 类别/某一 TX
    项目的模型替代另一项，但没有适用性证据；
-   [ ] 只凭单个插损点或总损耗相近就声称 S 参数通道等价；
-   [ ] 引用厂商 MOI/公开课时将其误标为 PCI-SIG 规范原文。

## 7. 来源与可信度

### 7.1 PCI-SIG 官方公开资料

1.  **PCI-SIG --- PCI Express 5.0 Compliance Testing
    Webinar（2023-01-25，公开 PDF）**\
    https://pcisig.com/sites/default/files/files/PCI-SIG%20PCIe%205.0%20Compliance%20Webinar_1.25.23_FINAL.pdf
    -   官方公开教育 Webinar；不是 PHY Test Specification 正文。
    -   第 5 页列出 TX Signal Quality、TX Jitter、TX Preset
        等测试项目，并把 REFCLK Jitter 单列为 System only 项目。
    -   第 34--35 页描述 Gen5 Signal Quality 使用 scope 软件 embedding
        channel + package S 参数，并与 Gen4 物理 loss channel + package
        embedding 作比较。
    -   第 36 页描述 TX Preset/Jitter 从 CBB/CLB 输出直连示波器，No
        package or channel embedding。
    -   其中出现的 target loss 数字仅作为该 Webinar
        版本语境的公开事实，不作为跨版本通用判据。
2.  **PCI-SIG --- PCI Express 6.0 Specification 页面**\
    https://pcisig.com/pci-express-6.0-specification
    -   官方公开产品/规范介绍页面，确认 Gen6 采用 PAM4 等架构变化。
    -   完整规范下载受 PCI-SIG 会员访问条件限制；本文不尝试绕过限制。
3.  **PCI-SIG --- Compliance Program**\
    https://pcisig.com/developers/compliance-program
    -   官方公开页面说明当前 compliance program 测试范围/测试对象。
    -   不提供本地图所需的完整通道 S 参数及各测试项目的处理步骤。

### 7.2 二手总结、非规范原文

1.  **Keysight --- PCI Express 4.0 CEM TX Test Procedures Version 0.7**\
    https://www.trsrentelco.com/sites/default/files/resources-pdfs/Keysight_Technologies_PCIe_G4_TX_Procedure.pdf
    -   **二手总结，非规范原文；厂商 MOI/测试程序。**
    -   描述 CBB4、CLB4、Variable ISI channel、Gen4 Add-in Card/System
        Board TX 测试。
    -   Signal Quality 流程包含 `refpkg_rootcomplex_5db_thru.s4p`
        package model 的应用说明。
    -   文档自身说明其测试程序内容可能变化，不替代完整测试计划。
2.  **Tektronix --- PCIe Gen4 TX CEM MOI**\
    https://download.tek.com/document/Tx_Tektronix_4.0%20Test%20Procedure%201_0.pdf
    -   **二手总结，非规范原文；厂商 MOI。**
    -   列出 Gen4 CEM TX Signal Quality、Preset、Pulse Width
        Jitter，以及 System Board 对应项目。
    -   用于交叉确认 Gen4 测试项目与 fixture
        流程存在，不作为所有细节的独立规范证据。
3.  **Teledyne LeCroy --- PCI Express 3.0 Characterization, Compliance,
    and Debug for Signal Integrity Engineers**\
    https://cdn.teledynelecroy.com/files/whitepapers/designcon2013_slides_pcie_gen3_seminar.pdf
    -   **二手总结，非规范原文；厂商公开研讨会 slides。**
    -   用于确认公开资料中 Gen3 TX Signal Quality、Preset、System Board
        等项目和 CBB3/CLB3 fixture 的历史测试背景。
    -   不据此关闭 Gen3 各测项的 embedding/de-embedding 细节。
4.  **Tektronix --- PCIe Gen5 TX Tech Brief**\
    https://www.tek.com/fr-fr/documents/technical-brief/pcie-gen-5-tx-tech-brief
    -   **二手总结，非规范原文；厂商技术简报。**
    -   概述 Base silicon 与 CEM 系统/卡级 TX
        测试的观察位置、de-embedding/embedding 概念。
    -   与 PCI-SIG Gen5 Webinar 的方向性信息相互参照，但不能替代对应版本
        MOI。
5.  **Keysight --- How to Test PCIe 6.0 Transmitter Compliance**\
    https://www.keysight.com/in/en/use-cases/test-pcie-6-0-transmitter-compliance.html
    -   **二手总结，非规范原文；厂商产品/应用介绍。**
    -   确认 Gen6 TX PAM4 测试及测量设备需求背景；没有提供足以关闭本地图
        S 参数模型及处理顺序的完整公开细节。
6.  **PCI Express CEM Revision 6.0 的公开副本摘要（非 PCI-SIG
    官方托管）**\
    （非官方托管副本链接已在验收时移除，仅保留检索线索说明）
    -   **非官方公开副本/二手可访问材料，不能作为规范受控副本。**
    -   可见 System Board TX 64 GT/s eye requirement
        的摘要内容；本轮不摘录限值，也不据此确认 Gen6 channel model
        流程。

### 7.3 交叉核对与可信度结论

  -----------------------------------------------------------------------------------------------------------
  主题                    公开证据                可信度/限制
  ----------------------- ----------------------- -----------------------------------------------------------
  Gen5 Signal Quality     PCI-SIG                 流程方向有交叉支持；具体限值/模型文件仍须适用版本原文/MOI
  embedding channel +     Webinar；Tektronix Gen5 锁定
  package                 brief                   

  Gen5 Preset/Jitter no   PCI-SIG Webinar 第 36   有官方公开 Webinar 直接陈述；不能无条件推广到所有 Gen5
  embedding               页                      测试形态/后续版本

  Gen4 CBB4/CLB4/Variable Keysight Gen4           两份厂商二手流程材料可交叉确认 fixture
  ISI                     procedure；Tektronix    体系；具体模型和项目边界仍待规范原文确认
                          Gen4 MOI                

  Gen4 package model 用于 Keysight Gen4 procedure 单份可见流程证据；待同版本独立来源/规范确认
  Signal Quality                                  

  Gen3 CBB3/CLB3 与 TX    Teledyne LeCroy 公开    单份二手总结；只确认历史测试背景，不关闭模型细节
  测试类别                seminar                 

  Gen6 PAM4               PCI-SIG Gen6            架构/测试背景可交叉确认；TX 通道模型处理流程仍待锁定
                          页面；Keysight Gen6     
                          brief                   

  Gen6 System Board TX    非官方可访问 CEM Rev6   仅作检索线索，不作为最终限值或流程证据
  eye                     摘要                    
  -----------------------------------------------------------------------------------------------------------

**不一致处理原则：** 若厂商 MOI 与官方规范/当期 workshop MOI
不一致，以适用版本的受控规范和 PCI-SIG
当期测试程序为准；无法取得公开证据时保留待锁定，不以厂商工具默认值补齐。

## 8. 待锁定清单

以下按主题分组。每项只有达到关闭条件才可从待锁定移除。

### A. 规范版本与测试对象

-   **TC-01 Gen3 适用版本**：Base/CEM/PHY Test Specification 版本、TX
    测项名称和 TP。\
    关闭条件：取得同版本公开可引用资料或用户提供的受控规范摘录，逐项映射。
-   **TC-02 Gen4 适用版本**：PHY/CEM 对应 revision/version、官方 MOI 与
    SigTest 版本。\
    关闭条件：将厂商 MOI 对照适用规范/当期官方测试程序，记录差异。
-   **TC-03 Gen5 Add-in Card vs System Board**：哪些 TX 项目适用于哪类
    DUT；尤其 System Board Signal Quality/Preset/Jitter 的适用范围。\
    关闭条件：官方同版本项目表、测试设置和判据条款相互对应。
-   **TC-04 Gen6 测试对象和版本**：Base/CEM/PHY Test Spec
    与公开可引用的测试程序版本。\
    关闭条件：取得可用的适用版本资料；会员规范不可访问部分明确标记来源受限，不绕过访问控制。

### B. 通道模型与损耗定义

-   **TC-05 Gen3 breakout/reference channel**：CBB3/CLB3、cable、adapter
    的路径组成、参考面及 S 参数。\
    关闭条件：fixture 版本、端口图、S 参数文件、参考阻抗和 TP
    有可追溯证据。
-   **TC-06 Gen4 target loss / Variable ISI**：各 TX 项目的实体 ISI
    使用方式、目标损耗定义及 fixture pair 选择依据。\
    关闭条件：同版本规范/MOI 给出 target 定义，并有 fixture/cable
    实测损耗与所选 ISI 的记录。
-   **TC-07 Gen4 package model**：`refpkg_rootcomplex_5db_thru.s4p`
    的正式来源、版本、端口/阻抗、适用项目和评价参考面。\
    关闭条件：取得模型随附说明或官方/同版本 MOI，验证
    hash、端口映射和模型方向。
-   **TC-08 Gen5 target channel/package**：公开 Webinar 中 target loss
    数字与具体测试类别、频率/损耗定义、package 是否计入的完整对应关系。\
    关闭条件：同版本 PHY/CEM 规范及 MOI 双源确认；不能仅凭 Webinar
    数字关闭。
-   **TC-09 Gen6 reference/system channel**：Gen6 PAM4 TX
    各项目所用通道模型、S 参数文件、端口映射、参考阻抗和损耗定义。\
    关闭条件：Gen6 适用版本的可审计模型清单及对应 MOI
    流程；公开证据不足则维持待锁定。

### C. 测项处理顺序

-   **TC-10 Gen3/Gen4 Jitter**：各 jitter 子项是否需要 fixture
    de-embedding、package model 或 channel embedding。\
    关闭条件：逐项取得规范/MOI 的 acquisition/evaluation plane
    与软件处理步骤；不得由 eye 测试外推。
-   **TC-11 Gen3/Gen4 Preset/EQ**：Preset
    波形采集与分析是否有模型处理，是否与 Signal Quality 不同。\
    关闭条件：每个项目独立列出 RAW、处理链和评价面，并由同版本证据支持。
-   **TC-12 Gen5 System Board TX**：Preset/Jitter/SQ 各自处理链是否与
    Add-in Card 完全一致。\
    关闭条件：系统板项目的官方 test setup 和 MOI 逐项确认；不能从
    Webinar 的单一连接图推断。
-   **TC-13 Gen6 PAM4 TX Eye/Jitter/Preset**：各项目
    embedding/de-embedding 顺序及参考接收机/分析处理。\
    关闭条件：逐测项获取适用版本方法，明确原始采集、模型级联、分析和判据的顺序。

### D. 证据链与实验室记录

-   **TC-14 S
    参数可审计性**：各代模型文件的来源、hash、端口映射、参考阻抗、频率范围及
    mixed-mode 定义。\
    关闭条件：每个文件建立模型 manifest，并能从报告追溯到实际文件。
-   **TC-15 RAW/processed
    traceability**：仪器原始波形、去嵌入/嵌入中间波形和分析输入的关联。\
    关闭条件：每个结果具备唯一文件名/hash、工具版本、模型状态和处理顺序。
-   **TC-16 REFCLK 与 TX data jitter 边界**：Gen3--Gen6
    各版本中独立时钟测项和 TX data jitter 测项的具体关系。\
    关闭条件：逐版本项目表和 MOI 对照；确认同步采集不等于测项合并。

## 9. 本轮结论与下一步建议

本轮可以锁定的是**通道角色必须分层、每个测项必须单独声明 embedding
状态、RAW 与处理后波形必须分开留证**。Gen4/Gen5
已有可引用的公开流程证据，但仍需按具体规范版本和 DUT 类别收敛；Gen3/Gen6
的通道模型细节不应凭相邻代际推断。

下一步建议只推进一个小步：**先关闭 TC-08（Gen5 target channel/package
的定义与适用范围）**，以 PCI-SIG Gen5 Webinar
的公开描述为线索，逐项核对适用 PHY/CEM 版本的 target loss 定义、package
归属、参考面和 S 参数文件清单；未取得同版本双源证据的字段继续标待锁定。

------------------------------------------------------------------------

## 附录 A：每次 TX 通道测试的最小记录模板

``` yaml
specification:
  base_revision:
  cem_revision:
  phy_test_spec_revision:
  version:
moi:
  publisher:
  document:
  version:
  date:
dut:
  type: silicon | add_in_card | system_board
  board_revision:
  lane:
  rate:
  signaling: NRZ | PAM4
test:
  item:
  pattern:
  preset_or_eq:
  test_point:
  acquisition_reference_plane:
  evaluation_reference_plane:
fixture_path:
  cbb_clb:
  cables:
  adapters:
  probes:
  calibration_and_deskew:
models:
  target_channel:
  package_model:
  s_parameter_files:
    - filename:
      sha256:
      port_map:
      reference_impedance:
      frequency_range:
      mixed_mode_convention:
processing:
  embedding_enabled:
  deembedding_enabled:
  order:
  tool:
  tool_version:
waveforms:
  raw_file:
  intermediate_files:
  analysis_input:
  result_report:
  hashes:
evidence:
  spec_clause:
  moi_section:
  calibration_record:
status: PASS | FAIL | INCOMPLETE | PENDING
```

## 附录 B：引用资料的使用限制

-   PCI-SIG 公开 Webinar 可用于确认 Webinar
    展示的流程，不等于完整规范条文。
-   厂商 MOI 可用于理解具体仪器/软件操作，不等于 PCI-SIG
    对所有实现的强制要求。
-   非官方规范副本仅可作为定位条款的线索；最终限值、适用范围和判据必须回到合法取得的适用版本规范/官方测试程序。
-   本文没有复制受限规范全文，也没有尝试绕过会员下载限制。
