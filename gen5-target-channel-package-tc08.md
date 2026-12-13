# Gen5 Target Channel / Package --- TC-08 核查记录

-   建议文件名：`gen5-target-channel-package-tc08.md`
-   建议落点：仓库根目录
-   项目：`mopaaa5/compliance-pcie`
-   对应路线图：TX Test Channel / Reference Channel 地图（小步 2.5，提交
    `d4df073`）
-   核查日期：2026-12-13
-   范围：PCIe Gen5（32 GT/s，CEM 5.0）TX Signal Quality 的 target
    channel / target loss / package model；并明确 Preset、TX Jitter
    哪些不使用该 target channel
-   不覆盖：Gen6、DP、USB、Thunderbolt、RX 测试细节、协议层
-   状态：**PARTIALLY CLOSED（部分关闭）**
-   重要限制：本记录只使用公开资料。未绕过 PCI-SIG
    会员下载限制；公开第三方托管的规范副本仅作可检索证据，不视为 PCI-SIG
    受控规范副本。

> **结论先行：** Gen5 CEM TX Signal Quality 的方向性流程、16 GHz
> 插损选档、AIC/System 两类 target budget 的区分、package 归属和若干公开
> S 参数文件名，已获得相互印证的公开证据；但 PCI-SIG 当前 PHY Test
> Specification Rev 5.1 的受控正文、同版本 CEM/MOI
> 一致性、所有模型文件的实际字节/hash/端口细节仍未公开核实。因此 TC-08
> 不能整体关闭，26.5 dB 不能作为脱离条件的通用合规限值。

## 1. 核查范围与状态定义

### 1.1 状态定义

-   **已关闭**：该字段的含义和适用边界已由足够直接的公开证据确认；不代表整个
    TC-08 关闭。
-   **部分关闭**：流程方向/主要条件已确认，但仍缺同版本受控规范、模型文件本体或完整端口/参考面证据。
-   **仍待锁定**：现有公开资料不足以可靠作出肯定判断；不得按经验补齐。

### 1.2 本轮证据层级

1.  PCI-SIG 官方公开 Webinar、官方
    Q&A、官方规范目录页：可证明其公开发布的内容。
2.  PCI-SIG PHY Test Specification Rev 5.0 Version 1.0
    的第三方可检索副本：文档内容自称 PCI-SIG 规范，但托管位置不是
    PCI-SIG；只作定位和交叉检查线索，不当作受控官方副本。
3.  Keysight PCIe 5.0 CEM TX Test Procedures Version 0.9：厂商
    MOI/测试程序，**二手总结，非规范原文**。
4.  Teledyne LeCroy QPHY-PCIE5-TX-RX Instruction Manual（May
    2024）：厂商软件手册，**二手总结，非规范原文**。
5.  PCI-SIG 2020 System Implementations
    Webinar：官方公开教育材料，属于早期 channel budget 背景；其中部分
    CEM 预算注明基于 CEM 5.0 Version 0.5，不能自动替代最终测试程序。

## 2. 逐字段核查

### 2.1 Target channel / target loss 定义

**结论：部分关闭。**

Gen5 CEM TX Signal Quality 是 end-of-channel 思路：DUT
发射信号经测试夹具实际存在的部分通道，再由示波器软件嵌入剩余通道/封装模型，使波形对应指定的接收端等效评价位置。Target
loss 是"需要补足的通道损耗"，不是 S
参数文件自身必然等于的总损耗，也不是激励。

PCI-SIG Webinar 的 Gen5 nominal channel 图注明所有损耗数值位于 16
GHz（32 GT/s Nyquist），显示： - 36 dB total system loss； - 8.5 dB Root
Complex package； - 4.2 dB Endpoint / non-root package； - 9.5 dB Add-in
Card 侧损耗（含 package）； - 26.5 dB System Board 侧损耗（含
package）。

PCI-SIG PHY Test Specification Rev 5.0 Version 1.0 的公开可检索副本
Appendix B.12 又把 TX Signal Quality 的测试台架残余损耗分开写出： -
System TX：`9.5 dB − CLB TX trace loss − 3 ft 2.92-MMPX cable loss`； -
Add-in Card
TX：`26.5 dB − mated CEM connector loss − CBB TX trace loss − 3 ft 2.92-MMPX cable loss`； -
以 16 GHz 的 insertion loss 选择可用 S4P 文件档位。

两者结合，不能把 26.5 dB 理解为"所有 TX 测试都要加 26.5 dB"，也不能把
26.5 dB 当作软件中应直接加载的 S4P 文件插损。

  ---------------------------------------------------------------------------------------------------------
  TX 项目           是否使用 target   流程判断                             结论
                    channel / target                                       
                    loss                                                   
  ----------------- ----------------- ------------------------------------ --------------------------------
  Add-in Card TX    是                测量 CBB/cable/connector             **部分关闭**
  Signal Quality                      等实际路径损耗，软件补入剩余         
                                      trace/channel + Root Complex         
                                      package，使完整目标路径对应 26.5 dB  
                                      预算；具体模型按 fixture             
                                      characterization 选取                

  System Board TX   是                测量 CLB/cable                       **部分关闭**
  Signal Quality                      等实际路径损耗，软件补入剩余         
                                      trace/channel + Endpoint             
                                      package，使完整目标路径对应 9.5 dB   
                                      预算                                 

  Add-in Card TX    否（不使用 Signal 直接从 CBB 输出采集 preset           **已关闭（就 Webinar 所述 CEM
  Preset            Quality target    waveform；PCI-SIG Webinar 明确       测法）**
                    channel）         Preset/Jitter 无 package/channel     
                                      embedding                            

  System Board TX   否（不使用 Signal 直接从 CLB 输出采集；不得把 System   **部分关闭**：厂商 MOI
  Preset            Quality target    SQ 的 9.5 dB 模型自动套入            有流程，尚缺同版本官方双源确认
                    channel）                                              

  Add-in Card TX    否（不使用 Signal 使用规范指定 jitter measurement      **部分关闭**
  Jitter / PWJ      Quality target    pattern / 采集与分析流程；不把 SQ    
                    channel）         target channel                       
                                      套入；若某具体工具另有 fixture       
                                      de-embedding，必须作为独立处理记录   

  System Board TX   否（不使用 Signal 同上；不把 System SQ 的 9.5 dB       **部分关闭**
  Jitter / PWJ      Quality target    target 当作 jitter 通道              
                    channel）                                              

  System Reference  不属于 TX data    PCI-SIG Webinar 将 Reference Clock   **已关闭（测项边界）**
  Clock Jitter      target channel    Jitter 单列为 System-only            
                                      项目；它不是 TX data jitter          
  ---------------------------------------------------------------------------------------------------------

注意：PCI-SIG Webinar 对 Preset/Jitter 的表述是 "Direct connection from
CBB/CLB output to oscilloscope input" 和 "No package or channel
embedding"。这只说明该 CEM Preset/Jitter 流程不做 SQ 的 package/channel
embedding；不等于 fixture/cable
不存在，也不自动排除某些独立测量项目规定的 breakout fixture correction。

### 2.2 损耗定义：插入损耗口径与频率

**结论：部分关闭。**

已确认： - 目标频率：**16 GHz**，对应 32 GT/s NRZ 的 Nyquist
frequency。 - PHY Test Specification Rev 5.0 Version 1.0 Appendix B.12
使用文字 "Insertion loss at 16 GHz" 选择 S4P 档位。 - System TX 残余 S4P
候选档位：5.0、5.5、6.0、6.5、7.0、7.5 dB。 - Add-in Card TX 残余 S4P
候选档位：19.5、20.0、20.5、21.0、21.5、22.0、22.5 dB。 -
这些候选档位是待补足的 S4P insertion-loss
档位，不是每个测试台架都固定选同一个值。

仍待锁定： - 公开可见文本称 "insertion
loss"，但本轮没有从受控规范公开正文确认其数学定义、符号约定、mixed-mode
计算细节是否明确指定为 `Sdd21`，以及端口/方向的规范化定义。 -
不能仅凭四端口 `.s4p` 文件推定具体端口排列、差分极性或
renormalization。 - 候选 S4P 文件档位是否在 PHY Test Specification Rev
5.1 中保持不变，未能通过公开受控正文核实。

因此记录时可写
`IL @ 16 GHz per applicable Gen5 CEM fixture characterization procedure`；不可自行改写成某个未核实的
S 参数表达式。

### 2.3 Package 是否计入 target、模型归属与评价参考面

**结论：部分关闭。**

PCI-SIG 官方 Q&A（2023-03-28）明确说明：8.5 dB 是 Root Complex package
loss，4.2 dB 是 Endpoint / non-root package loss；两者都适用于 CEM
Add-in Card 和 System 测试。PCI-SIG Webinar 的 nominal channel 图也将
package loss 纳入 36 dB system budget，并分别标出 9.5 dB AIC 侧、26.5 dB
System Board 侧。

Keysight CEM TX MOI Version 0.9 对两个方向的具体实现给出更明确说明： -
**Add-in Card TX Signal Quality**：测试目标是 Root Complex Rx 侧；嵌入
Root Complex reference package model，并补足剩余 trace/channel loss。MOI
示例模型为 `RC_TL_21p5dB.s4p`，来源描述为 SigTest Phoenix
5.1.02（或更高版本）安装包的 `S-Params` 目录。 - **System Board TX
Signal Quality**：测试目标是 Endpoint Rx 侧；嵌入 Endpoint / non-root
reference package model，并补足剩余 trace/channel loss。MOI 示例模型为
`NRC_TL_6dB.s4p`，同样描述为 SigTest Phoenix
5.1.02（或更高版本）安装包内模型。

  ---------------------------------------------------------------------------------------------------------------------
  测试对象       目标接收端/评价面   软件 package model   target budget 关系                             状态
  -------------- ------------------- -------------------- ---------------------------------------------- --------------
  Add-in Card TX Root Complex Rx     Root Complex         完整路径目标为 26.5                            **部分关闭**
  SQ             等效端              reference            dB；模型文件是剩余损耗的一部分，不等于总预算   
                                     package；Keysight                                                   
                                     示例                                                                
                                     `RC_TL_21p5dB.s4p`                                                  

  System Board   Endpoint / non-root Endpoint / non-root  完整路径目标为 9.5                             **部分关闭**
  TX SQ          Rx 等效端           reference            dB；模型文件是剩余损耗的一部分，不等于总预算   
                                     package；Keysight                                                   
                                     示例                                                                
                                     `NRC_TL_6dB.s4p`                                                    
  ---------------------------------------------------------------------------------------------------------------------

**参考面限制：** - Keysight MOI 将 PCIe 5.0 描述为 die-pad-to-die-pad
标准，并要求把相应接收端 package model 与 trace loss 加入捕获波形。 -
因此最终评价语义是远端接收端等效参考面，而不是"示波器 BNC/SMA/MMPX
输入端"。 - 本轮公开资料足以确认 Root Complex Rx / Endpoint Rx
这两个方向性评价端点，但不足以从受控规范图表确认所有物理 TP
编号、die-pad 与 package pin
的严格边界，以及所有夹具图上的精确校准参考面。故精确 reference-plane
坐标仍部分关闭。

不得将 Add-in Card 的 Root Complex package model 与 System Board 的
Endpoint package model 互换；不得把 8.5 dB 与 4.2 dB
相加后再随意叠加到任意一个 S4P 文件。必须按测试方向、模型实际内容和已测
fixture loss 做损耗账本，避免 package 重复计算。

### 2.4 S 参数文件清单、来源、版本与 hash

**结论：部分关闭。**

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  文件名/文件组                                         来源及用途                   版本线索                         Hash / 本体可追溯性                                           结论
  ----------------------------------------------------- ---------------------------- -------------------------------- ------------------------------------------------------------- --------------
  `RC_TL_21p5dB.s4p`                                    Keysight MOI 示例：Add-in    Keysight MOI Version 0.9 指向    本轮未取得公开独立文件下载；SHA-256、文件大小、完整 S         **部分关闭**
                                                        Card TX SQ 的 Root Complex   SigTest Phoenix 5.1.02           参数内容未查到                                                
                                                        reference package/channel    或更高版本安装目录 `S-Params`                                                                  
                                                        模型                                                                                                                        

  `NRC_TL_6dB.s4p`                                      Keysight MOI 示例：System    Keysight MOI Version 0.9 指向    本轮未取得公开独立文件下载；SHA-256、文件大小、完整 S         **部分关闭**
                                                        Board TX SQ 的               SigTest Phoenix 5.1.02           参数内容未查到                                                
                                                        Endpoint/non-root reference  或更高版本安装目录 `S-Params`                                                                  
                                                        package/channel 模型                                                                                                        

  `NRC_reference_package_PCIE5_08_01_2019_4ports.s4p`   Teledyne LeCroy              手册 May 2024；QualiPHY/MAUI     文件本体/hash 未在公开手册中提供；不能确认与 Keysight         **部分关闭**
                                                        QPHY-PCIE5-TX-RX Instruction 10.7.x.x 及以后；文件名中含      `NRC_TL_6dB.s4p` 是否等价                                     
                                                        Manual 中列出的默认          2019-08-01 日期线索                                                                            
                                                        reference package                                                                                                           
                                                        文件名；手册说明用户自定义                                                                                                  
                                                        package S4P                                                                                                                 
                                                        的端口映射须与默认文件一致                                                                                                  

  `PCI-SIG distributed S4P set`（未逐一列名）           PHY Test Specification Rev   Rev 5.0 Version 1.0，2022-03-28  本轮无法从公开官方页面下载附件；未获得逐文件清单、hash 或内容 **仍待锁定**
                                                        5.0 Version 1.0 Appendix     文档版本信息；官方目录发布日期                                                                 
                                                        B.12 称 S4P                  2022-04-14                                                                                     
                                                        文件随规范分发，并按 fixture                                                                                                
                                                        characterization 结果选取                                                                                                   

  `CEM 5.0 Fixture Characterization spreadsheet`        PCI-SIG Q&A 说明根据 fixture 与适用 PHY Test Specification /  公开官方 Q&A                                                  **仍待锁定**
                                                        characterization spreadsheet CEM fixture revision 绑定        说明其存在，但本轮未取得可合法公开下载的附件本体及版本/hash   
                                                        输入值决定所用 S                                                                                                            
                                                        参数文件；PHY Test Spec B.12                                                                                                
                                                        也引用该表                                                                                                                  
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

文件名使用规则： - `RC_TL_21p5dB.s4p` 与 `NRC_TL_6dB.s4p` 是 Keysight
MOI 中的具体示例，不可声称它们是所有实验室唯一允许的文件。 - LeCroy
默认文件名是另一家工具链的文件标识，不能因命名中同为 NRC/reference
package 就认定与 Keysight 文件等价。 - 文件名包含 `21p5dB` 或 `6dB`
不足以证明其完整频率响应、参考阻抗、端口方向或与某个规范模型完全相同。 -
未拿到文件本体时，hash 一律写
`NOT AVAILABLE / 未公开取得`，不能用文件名或供应商安装包版本代替 hash。

### 2.5 Add-in Card 与 System Board 适用范围

**结论：部分关闭；System Board
不再是完全无证据，但仍不能按规范级关闭。**

**Add-in Card：** - PCI-SIG Webinar 第 34 页明确给出 CBB5 + cable
实体采集，再由示波器 embedding channel + package S 参数的 TX Signal
Quality 连接示意。 - PHY Test Specification Rev 5.0 Version 1.0
的公开可检索副本 B.12 给出 Add-in Card TX SQ 的 26.5 dB target-loss
计算式。 - Keysight MOI Version 0.9 有 Add-in Card TX Signal Quality
测试步骤，明确加载带 trace loss 与 Root Complex package model 的
waveform。 - 结论：流程方向和 26.5 dB
预算语境**部分关闭**；最新版本规范/文件附件/精确参考面仍待锁定。

**System Board：** - PCI-SIG 官方 Webinar 的 nominal channel 图显示 9.5
dB AIC 侧预算（含 package），26.5 dB System Board 侧预算（含
package）；官方 Q&A 说明两类 package loss 均适用于 CEM AIC 与 System。 -
PHY Test Specification Rev 5.0 Version 1.0 的公开可检索副本 B.12 给出
System TX SQ 的 9.5 dB target-loss 计算式。 - Keysight MOI Version 0.9
单独列出
`[PHY 2.7] System Board Transmitter Signal Quality Test`，说明该测试是
end-of-channel test，需用 InfiniiSim embedding 最大允许 channel
loss，并加入 Endpoint reference package。 - 结论：System Board TX SQ
的存在及厂商 MOI 中的 9.5 dB / Endpoint package
流程有公开证据，故可从"完全存疑"推进到**部分关闭**；但尚未取得同版本官方受控规范正文与独立第二份同版本
MOI 对该完整流程的确认，不能写成规范级已关闭。

**Preset/Jitter：** AIC 与 System Board 都有独立测试程序/项目；它们不是
Signal Quality target-channel 流程。不能把 AIC 的 26.5 dB 或 System 的
9.5 dB 自动施加到 Preset/Jitter。REFCLK jitter 是 System-only
独立测项，不并入 TX data jitter。

### 2.6 26.5 dB 的完整语境

**结论：部分关闭；数值语境可解释，但不能作为通用限值。**

26.5 dB 至少有三个容易混淆的上下文：

1.  **PCI-SIG Webinar 的 nominal channel budget（第 32 页）**\
    32 GT/s 的 Nyquist frequency 为 16 GHz；图中把 26.5 dB 标为 System
    Board 侧损耗并注明包含 package loss。相邻的 Add-in Card 侧预算为 9.5
    dB（也包含 package loss），整条 nominal system channel 为 36 dB。
2.  **PCI-SIG Webinar 的 Add-in Card TX Signal Quality 测试（第 33--34
    页）**\
    测量目的是观察 Add-in Card TX 信号经过 worst-case channel 后在 Root
    Complex Rx 侧的结果。示意图将 CBB + cable
    的实测物理损耗，与软件嵌入的 channel + package
    模型相加，目标总损耗为 26.5 dB。
3.  **PHY Test Specification Rev 5.0 Version 1.0 公开副本 Appendix
    B.12**\
    对 Add-in Card TX SQ，target loss 计算为
    `26.5 dB − mated CEM connector loss − CBB TX trace loss − 3 ft 2.92-MMPX cable loss`。其后按
    16 GHz insertion loss 从若干 S4P 候选档位中选择最接近的文件。这里
    26.5 dB 是完整目标路径预算，S4P 是扣除实测路径损耗后的剩余部分。

因此： - **26.5 dB 对应 Add-in Card TX Signal Quality
的接收端等效完整通道目标**，不是 Preset/Jitter 的 target。 - 它与 Gen5
nominal system channel 的 System Board
侧预算数字相同，但在测试步骤里代表 Add-in Card TX 到 Root Complex Rx
的完整目标路径；不要只按名称"System Board 26.5"误读成 System Board DUT
的 TX target。 - System Board TX Signal Quality 对应的是另一侧 9.5 dB
预算，由 CLB 实测路径扣除后选取剩余 S4P 模型。 - 26.5 dB 在 Webinar
中是该版演示的 worst-case channel 语境；PHY Test Specification Rev 5.0
Version 1.0 公开副本 B.12 也出现该数值及公式，但本轮没有拿到 Rev 5.1
受控正文、同版本 CEM fixture spreadsheet 和可核验 S4P 附件。 - 所以
**不能将 26.5 dB 无条件称为"当前所有 Gen5 TX 测试的规范限值"**，也不能用
26.5 dB 单点插损代替完整通道 S 参数合规性。

### 2.7 Preset、Jitter 与 REFCLK 边界

**结论：部分关闭。**

-   PCI-SIG Webinar 第 36 页：Preset/Jitter 连接为 CBB/CLB
    输出直接到示波器输入，明确标注 No package or channel embedding。
-   PCI-SIG Webinar 第 5 页把 TX Signal Quality、TX Jitter（Pulse Width
    Jitter）、TX Preset 列为不同测项；Reference Clock Jitter 单列为
    System-only。
-   Keysight MOI Version 0.9 目录及正文分别列出 AIC/System
    Preset、AIC/System BASE Jitter、AIC/System Signal Quality；其 System
    Jitter 步骤使用 32 GT/s Jitter Measurement Pattern（Base
    Specification setting #47）并用对应 SigTest 模板分析。
-   Keysight MOI 对 System Board Signal Quality 则明确要求 embedding
    最大 allowable channel loss 与 Endpoint package
    model；两条处理链不同。

注意：MOI 在部分采集流程中会复用已采集/保存的 waveform
或设置。不能据此误读成 Jitter 测试也应用了 Signal Quality 的
channel/package
embedding。每次分析必须确认实际加载的数据文件是否已被模型变换。

REFCLK jitter 不属于 TX data jitter；即使同一台示波器采集了 data 与
clock，也必须分别标注测项、TP、工具和判据。

## 3. S 参数、package 与参考面记录规范

每个测试报告必须记录：

  --------------------------------------------------------------------------------------------
  字段                                最低要求
  ----------------------------------- --------------------------------------------------------
  Specification                       PHY Test Specification revision/version、CEM
                                      revision/version、发布日期

  MOI                                 发布方、文档版本、发布日期、适用工具版本

  DUT                                 Add-in Card 或 System Board；lane、方向、32 GT/s

  Test item                           Signal Quality / Preset / TX Jitter / REFCLK
                                      Jitter，不可只写 TX

  Target                              AIC TX SQ = 26.5 dB 完整目标路径语境；System TX SQ = 9.5
                                      dB 完整目标路径语境；附规范公式引用及版本

  Frequency                           16 GHz；同时保存完整频率响应，不以单频点代替 S 参数

  Physical path                       CBB5/CLB5
                                      revision、connector、trace、cable、adapter、实际测量值

  Package model                       RC / NRC endpoint 类型、文件名、版本、hash、模型端点说明

  Channel S4P                         文件名、来源、版本、hash、端口数、单端/混合模约定

  Port mapping                        端口到物理连接、差分正负极性、输入/输出方向

  Reference impedance                 各端口参考阻抗及 renormalization 状态

  Calibration plane                   VNA 校准参考面、fixture characterization 测量面

  Acquisition plane                   示波器实际采集输入面

  Evaluation plane                    Root Complex Rx（AIC TX SQ）或 Endpoint Rx（System TX
                                      SQ）的等效评价面

  Embedding                           是否启用、模型级联顺序、方向、软件工具与版本

  RAW trace                           原始采集文件及 SHA-256

  Processed trace                     模型处理后文件及 SHA-256

  Analysis                            SigTest/其他工具版本、template、SSC 状态、测试
                                      pattern、preset

  Result                              对应 CEM/PHY test item 判据及报告
  --------------------------------------------------------------------------------------------

## 4. 验收意识四问

### 4.1 测谁？

-   DUT 是 CEM Add-in Card 还是 System Board/root complex；
-   32 GT/s、lane、TX 方向；
-   测项是 Signal Quality、Preset、TX Jitter/PWJ 还是 REFCLK Jitter；
-   适用 PHY Test Specification / CEM revision 和 MOI 版本。

不能只写"Gen5 TX"。AIC TX SQ 与 System TX SQ 目标端点和预算不同。

### 4.2 给什么激励？

-   **Signal Quality**：使用适用 CEM 测试程序规定的 compliance waveform
    / compliance pattern 和选定 TX preset；按项目要求设置 SSC/时钟条件。
-   **Preset**：逐项输出规范规定的 P0--P10 等 preset
    waveform，依测试程序执行。
-   **TX Jitter/PWJ**：使用指定 32 GT/s Jitter Measurement Pattern（公开
    Keysight MOI 指向 Base Specification setting #47）及对应时钟/SSC
    条件。
-   **REFCLK Jitter**：单独按 System REFCLK 测项配置，不把它作为 TX data
    jitter 激励。

通道模型是传输条件，不是激励。26.5 dB/9.5 dB 不是 pattern，也不是
preset。

### 4.3 在哪观察？

-   **AIC TX Signal Quality**：从 CBB5 的 TX 路径采集；实际
    CBB/cable/connector 损耗先表征，再在软件中补入剩余 channel + Root
    Complex package model；目标等效评价端为 Root Complex Rx。
-   **System TX Signal Quality**：从 CLB5 的 TX 路径采集；表征
    CLB/cable/adapter 损耗，再补入剩余 channel + Endpoint package
    model；目标等效评价端为 Endpoint Rx。
-   **Preset/Jitter**：CBB/CLB 输出直接到示波器；不自动加入 SQ target
    channel/package 模型。
-   对每项明确 acquisition plane、evaluation
    plane、模型端口和级联方向。不能把示波器输入端说成最终规范评价面。

### 4.4 哪条判据定通过？

必须同时满足两层：

1.  **测试通道/处理链正确**：适用版本要求的 fixture
    characterization、S4P 文件、package
    归属、端口映射、参考阻抗、物理损耗扣除、embedding 状态和顺序均正确。
2.  **DUT 测项判据通过**：使用对应 DUT
    类型、测试项目、preset/pattern、SigTest/template 和适用 CEM/PHY
    版本判据。

通道预算相加到目标数字不等于完整 S 参数通道合规；眼图/jitter pass
也不能弥补错误的 package 或参考面。

## 5. 证据不足触发条件

出现任一项时，结论必须标记 `INCOMPLETE / PENDING`，不得下 PASS 或 FAIL：

-   [ ] 未确认实际适用 PHY Test Specification
    revision/version（当前官方目录可见 Rev 5.1；不能默认 Rev 5.0 v1.0
    仍是最新）。
-   [ ] 未确认对应 CEM 5.0 revision/version 和 workshop 当期测试要求。
-   [ ] 只有 Webinar 数字，没有对应 test item、DUT 类型和参考面。
-   [ ] 把 26.5 dB 用作 System Board TX 的 target，而未区分 System TX SQ
    的 9.5 dB 方向。
-   [ ] 把 26.5 dB 当作 S4P 文件本身必须具备的 insertion loss。
-   [ ] 未记录 16 GHz insertion loss 的测量来源与 fixture/cable loss
    扣除过程。
-   [ ] S4P 文件名/版本/来源不明，或没有 SHA-256。
-   [ ] Package 文件本体未取得，却声称其与另一厂商同名/相近模型等价。
-   [ ] RC 与 NRC/Endpoint package 归属不明。
-   [ ] package 是否已经包含在 S4P 中不明，存在重复 embedding 风险。
-   [ ] S 参数端口映射、差分极性、级联方向或参考阻抗不明。
-   [ ] 未记录 VNA calibration plane / fixture characterization plane。
-   [ ] acquisition plane 与 evaluation plane 混淆。
-   [ ] 未确认物理 CBB/CLB/cable/adapter 已包含的损耗，导致重复或遗漏。
-   [ ] 对 Preset/Jitter 错误启用 Signal Quality channel/package
    embedding。
-   [ ] 将 REFCLK jitter 与 TX data jitter 合并成同一个判据。
-   [ ] 只引用厂商 MOI，却将其表述为 PCI-SIG 规范原文。
-   [ ] 只凭单频点插损相同，就认定完整 S 参数通道等价。
-   [ ] 没有保存 RAW waveform、处理后 waveform、工具版本与 template
    配置。
-   [ ] 用 Add-in Card 流程推导 System Board，或反向推导，而无独立证据。
-   [ ] 只凭 SigTest pass/fail，没有证明通道模型和处理链配置正确。

## 6. TC-08 总 Verdict 与子项关闭表

**总 Verdict：PARTIALLY CLOSED（部分关闭）。**

  ---------------------------------------------------------------------------------------------------------------------
  子项              核查主题               当前结论          关闭条件
  ----------------- ---------------------- ----------------- ----------------------------------------------------------
  TC-08.1           26.5 dB                **部分关闭**      取得适用 Rev 5.1/当期 CEM 规范受控正文及同版本 MOI，确认
                    的适用项目与完整语境                     AIC TX SQ 的预算、公式、评价端和是否有版本变更；与
                                                             Webinar/Rev 5.0 公开线索对照

  TC-08.2           9.5 dB System TX SQ    **部分关闭**      同版本规范与独立 MOI 双源确认；确认公式中的 CLB/CBB
                    target 及 AIC/System                     trace、connector、cable loss 计算定义
                    方向区分                                 

  TC-08.3           插损定义、16 GHz       **部分关闭**      取得适用版本规范/fixture spreadsheet，明确 insertion loss
                    频点与 S4P 选档                          数学定义、端口方向、mixed-mode 约定、插值与选档规则

  TC-08.4           RC/NRC package         **部分关闭**      同版本官方图/条款确认 die-pad/TP/评价面；取得 RC/NRC
                    归属与评价参考面                         模型说明并核对端口、模型边界、损耗归属

  TC-08.5           S4P                    **仍待锁定**      合法取得 PCI-SIG 分发文件及 fixture
                    文件清单、文件本体与                     spreadsheet；逐文件记录
                    hash                                     filename、version、SHA-256、端口映射、参考阻抗、频率范围

  TC-08.6           Add-in Card TX Signal  **部分关闭**      同版本官方 PHY/CEM 与官方/独立 MOI 确认 CBB 路径、RC
                    Quality 适用流程                         package、26.5 dB 目标、最终评价面

  TC-08.7           System Board TX Signal **部分关闭**      同版本官方 PHY/CEM 与独立 MOI 确认 CLB 路径、Endpoint
                    Quality 适用流程                         package、9.5 dB 目标、最终评价面；不得从 AIC 外推

  TC-08.8           Preset/Jitter 不使用   **部分关闭**      取得同版本官方项目表/流程确认 Preset、AIC/System Jitter
                    SQ target                                的直接采集与任何 fixture correction 边界；REFCLK
                    channel，REFCLK 独立                     继续独立列项
  ---------------------------------------------------------------------------------------------------------------------

**为什么不是"已关闭"：** 1. PCI-SIG 官方目录当前公开列出 PHY Test
Specification Revision 5.1（2024-05-03）；本轮未取得其受控正文，不能确认
Rev 5.0 Version 1.0 Appendix B.12 的数字和公式在 Rev 5.1 是否原样保留。
2. PCI-SIG 官方 Webinar 和官方 Q&A 能支持流程与预算语境，但 Webinar
属教育材料，不等同于规范正文。 3. PCI-SIG PHY Test Specification Rev 5.0
Version 1.0
的可检索正文来自第三方托管副本；官方目录可验证文档身份和日期，但实际下载链接受会员访问限制。
4. Keysight MOI Version 0.9 能补充 AIC/System
两套实际步骤和示例文件名，但它是厂商 MOI，不足以独立关闭规范级判据。 5.
公开 S4P 文件本体、fixture characterization spreadsheet、hash
和完整端口/参考阻抗细节仍未获得。

## 7. 来源与可信度

### 7.1 PCI-SIG 官方公开资料

1.  **PCI-SIG --- PCIe 5.0 Protocol and Electrical Compliance Testing
    Deep Dive Webinar**（2023-01-25；PDF 页脚标注 2023-04-27）\
    https://pcisig.com/sites/default/files/files/PCI-SIG%20PCIe%205.0%20Compliance%20Webinar_1.25.23_FINAL.pdf\
    重点：第 5 页 TX SQ/Jitter/Preset/REFCLK Jitter 项目表；第 32 页
    nominal channel、16 GHz、36 dB、8.5 dB/4.2 dB package、9.5 dB/26.5
    dB 方向预算；第 33--35 页 AIC TX SQ 观察点与 embedding；第 36 页
    Preset/Jitter 直连、无 package/channel embedding。\
    可信度：官方公开教育 Webinar；非规范正文。
2.  **PCI-SIG --- PCIe 5.0 Protocol and Electrical Compliance Testing
    Deep Dive Webinar Q&A**（2023-03-28）\
    https://pcisig.com/blog/pcie%C2%AE-50-protocol-and-electrical-compliance-testing-deep-dive-webinar-qa\
    重点：Q1 说明 Signal Quality 不使用 ISI board，而由 scope embedding
    S 参数；Q6 明确 Root Complex 8.5 dB 与 Endpoint 4.2 dB package
    均适用于 CEM AIC/System；Q16 对 REFCLK 的独立说明。\
    可信度：PCI-SIG 官方公开 Q&A；作者为 Teledyne LeCroy
    人员，内容是官方发布的 Webinar 答疑，不是规范正文。
3.  **PCI-SIG --- PCI Express Architecture PHY Test Specification Rev
    5.0 Version 1.0 官方目录页**\
    https://pcisig.com/PCIExpress/Specs/Test/ArchitecturePHYTest_5.0_1.0\
    重点：官方目录确认文档名称、版本、发布日期 2022-04-14，适用于 PCIe
    CEM 5.0 Add-in Cards 和 System Boards。\
    可信度：官方目录元数据；正文下载链接指向会员区域。
4.  **PCI-SIG --- PCI Express Architecture PHY Test Specification
    Revision 5.1 官方目录页**\
    https://pcisig.com/PCIExpress/Spec/Test/ArchitecturePHYTest_5.1\
    重点：官方目录确认 Rev 5.1、发布日期 2024-05-03，适用 CEM 5.0 Add-in
    Cards/System Boards。\
    可信度：官方目录元数据；受控正文未在本轮公开取得。
5.  **PCI-SIG --- Seamless Transition to PCIe 5.0 Technology in System
    Implementations Webinar**（2020-12-09）\
    https://pcisig.com/sites/default/files/files/PCI-SIG-Seamless_Transition_to_PCIe_5.0_in_System_Implementations_FINAL.pdf\
    重点：早期 PCIe 5.0 channel loss budget、16 GHz、36 dB、9.5 dB
    AIC、16 dB system board 等预算背景；部分脚注明确基于 CEM 5.0 Version
    0.5。\
    可信度：官方公开教育 Webinar；早期版本背景，不替代最终 PHY Test
    Spec。
6.  **PCI-SIG --- PCI Express Base / Test Specification Overview**\
    https://pcisig.com/specification-overview/pci-express-base\
    重点：官方目录可查 PHY Test Specification Rev 5.1 和 Rev 5.0 Version
    1.0 的版本列表。\
    可信度：官方目录；不提供本轮所需的公开模型附件。

### 7.2 二手总结，非规范原文

1.  **Keysight --- PCI Express 5.0 CEM TX Test Procedures Version 0.9**\
    公开可检索副本为第三方托管（非 Keysight 官方链接，本文不给出该托管链接，仅作检索线索）。\
    **二手总结，非规范原文；厂商 MOI/测试程序。**\
    重点：Add-in Card TX SQ 使用 Root Complex reference package
    model，示例文件 `RC_TL_21p5dB.s4p`；System Board TX SQ 使用 Endpoint
    reference package model，示例文件 `NRC_TL_6dB.s4p`；分别说明
    end-of-channel embedding。Preset/Jitter 流程与 SQ 分开。\
    版本：Version 0.9，文档标注 2022-03-24。该文档引用 PHY Test
    Specification Rev 5.0 Version 0.9；不能将它与 Rev 5.0 Version 1.0 或
    Rev 5.1 混为同一版本。
2.  **Teledyne LeCroy --- QPHY-PCIE5-TX-RX PCIe 5.0 Compliance Test
    Software Instruction Manual**\
    https://cdn.teledynelecroy.com/files/manuals/qphy-pcie5-tx-rx-im.pdf\
    **二手总结，非规范原文；厂商软件手册。**\
    版本：May 2024；MAUI/QualiPHY 10.7.x.x 及以后。\
    重点：Package S-parameter File、Breakout Channel S-parameter
    File、de-embedding 开关、端口映射变量；公开列出默认文件名
    `NRC_reference_package_PCIE5_08_01_2019_4ports.s4p`，并要求自定义文件端口映射与默认文件一致。另说明
    Gen5 Signal Quality 使用 package S4P embedding。
3.  **Keysight --- D9350PCIC Transmitter Test Software for PCIe 5.0**\
    https://www.keysight.com/us/en/assets/3126-2001/data-sheets/D9350PCIC-Keysight-Transmitter-Test-Software-for-PCIe-5-0.pdf\
    **二手总结，非规范原文；厂商软件数据表。**\
    说明 CEM Gen5 需要 fixture/cable loss characterization，并选择含额外
    package model 和 trace loss 的 S
    参数文件。只作方向性佐证，不用来关闭数值。
4.  **Wilder Technologies --- PCIe Gen-5 U.2 Performance Report**\
    https://wilder-tech.com/wp-content/uploads/2025/03/910-0078-100-Rev-B-PCIe-Gen-5-U2-Performance-Report-2-29-2024.pdf\
    **二手总结，非规范原文；厂商 fixture 性能报告。**\
    可作 fixture characterization 实施背景；不将其测量样例视为 PCI-SIG
    的通用 target loss 判据。

### 7.3 第三方托管的规范副本（仅定位线索）

**PCI Express Architecture PHY Test Specification, Revision 5.0, Version
1.0**\
（第三方托管副本，本文不给出该托管链接，仅作检索线索。）

该页面托管了自称 PCI-SIG PHY Test Specification Rev 5.0 Version
1.0（文档页标注 2022-03-28）的文本。Appendix B.12 可检索到 System TX 9.5
dB、Add-in Card TX 26.5 dB 公式及 16 GHz S4P 插损档位；Appendix B.13
指向随文档分发的 fixture characterization spreadsheet。\
**使用限制：** 这是第三方托管副本，不是 PCI-SIG
官方受控下载。本文只把它作为核对线索；最终关闭必须由合法取得的适用版本受控规范/附件完成。不得把第三方托管页面当作官方来源链接。

## 8. 最终结论

TC-08 当前为 **PARTIALLY CLOSED**。

已取得足够公开证据建立如下 Gen5 CEM TX Signal Quality 方向模型：

``` text
Add-in Card TX SQ:
CBB5 / measured breakout path
  + residual channel / trace model
  + Root Complex reference package model
  -> Root Complex Rx equivalent evaluation plane
  -> 26.5 dB full-path target context at 16 GHz

System Board TX SQ:
CLB5 / measured breakout path
  + residual channel / trace model
  + Endpoint (non-root) reference package model
  -> Endpoint Rx equivalent evaluation plane
  -> 9.5 dB full-path target context at 16 GHz

Preset / TX Jitter:
CBB5 or CLB5 output -> oscilloscope
No Signal Quality channel/package embedding

REFCLK Jitter:
Independent System-only clock test item; not TX data jitter
```

以上是公开材料支持的流程图，不应替代适用版本规范/MOI
的具体连接图和测量步骤。

**剩余关闭重点：** 获取适用 Rev 5.1 / CEM 5.0 的受控正文及同版本 fixture
characterization 附件；合法取得并 hash 所有实际使用的 S4P
文件；核实端口映射、参考阻抗、mixed-mode
插损定义和参考面。未完成这些步骤前，不得把 TC-08 标记为 CLOSED。

### 建议 README 索引行（由仓库维护者落地）

``` markdown
- [Gen5 Target Channel / Package — TC-08](gen5-target-channel-package-tc08.md)
```
