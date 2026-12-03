# Chapter 022: Other Material Properties / Heat Transfer Properties

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Thermal Properties；Conductivity；Specific Heat；Latent Heat；Curing Processes in Polymers；Acoustic Medium；Poroelastic Acoustic Medium

## 核心要点
本章覆盖热分析与声学分析所需的材料属性：热导率、比热、潜热、聚合物固化（反应动力学/放热/收缩）、声学介质与多孔弹性声学介质。做热传导、热应力、固化残余应力或声学仿真时查阅。

## 关键概念
- **热导率 k**：传导传热必须定义；可各向同性（默认）、正交（k₁₁、k₂₂、k₃₃）、横观各向同性（2–3 面各向同性，k₂₂=k₃₃ 给两个值）、全各向异性（6 分量）；正交/各向异性须用局部取向；含能量方程的不可压流体动力分析仅支持各向同性。短纤维复合材料由横观各向同性单向复合材料取向平均计算（仅 Standard）。
- **比热 c**：瞬态传热与绝热应力分析必须定义；默认给定容比热 c_v（固体/液体中 c_v≈c_p 不区分）；相变大内能变化应用潜热而非比热。
- **潜热 L**：在固相线–液相线温度区间释放，按单位质量给定；可定义多个对应多次相变；Abaqus/Standard 可用平滑过渡（U 在两端一、二阶导数为零）并可用缩放因子扩展温区；有相变动力学时用 `HETVAL`（Standard）/ `VHETVAL`（Explicit）；潜热总使分析非线性，非必要不定义。
- **声学介质**：纯静水压力弹性介质，p = −K_f·ε_v（体积应变）；必须同时定义密度与体积模量；K_f 可为温度/场变量函数但在子空间投影与直接稳态动力步中取步初值。
- **体积粘性阻力（volumetric drag）γ**：唯象耗散；稳态动力中可为频率函数，直接积分（含 Explicit）中取频率无关（用第一个输入值）。
- **空化（cavitation，仅 Explicit）**：绝对压力（动压+初始静压）降至空化极限时自由体积膨胀；用 total wave formulation 与伪压力；可定义线性变化初始静水压力（两点插值）。
- **多孔弹性声学介质**：频域公式，主变量为结构位移与孔隙压力；流体复密度/复体积模量可直接输入（Biot-Atalla 模型）或由 Biot-Johnson 理论计算。

## 命令与 API

### 多孔吸声材料模型（Abaqus/Standard）
| 模型 | 说明 |
|---|---|
| **Craggs (1978)** | 以电阻率、孔隙率、结构因子、波数表达；映射为密度、γ、K_f；所有声学过程可用 |
| **Delany-Bazley (1970)** | 经验模型，频率+流阻率驱动；仅稳态动力；特性阻抗 Z_c 与传播常数 k_c 的幂律常数内置 |
| **Delany-Bazley-Miki (1990)** | 上者的 Miki 修正常数版；仅稳态动力 |
| **一般频变复 K/复 ρ** | 稳态动力中直接给复体积模量与复密度（实部为正、K 虚部为正、ρ 虚部为负）；可由 (Z_c, k_c) 或 (Z_c, c) 数据按标准公式换算 |

### 固化建模（Cure，基于 Lindeman 2021 / Li 2004）
- **固化度（degree of cure）α**：0（未固化）→1（完全固化）；不可逆，只增不减。
- **反应动力学四选一**：Kamal 方程（速率型、Arrhenius 速率常数、环氧类准确）、Grindling 方程（处理 T 低于 T_g 后的扩散控制转变，须给 T_g）、表格（α̇ 为转化率/温度/场变量函数）、`UCURE` 用户子程序（须给 α̇ 对温度与 α 的导数）。
- **玻璃化温度 T_g**：DiBenedetto 模型（λ 参数 + 未固化/全固化两端 T_g）或表格。
- **最大转化率**：可为温度函数，默认 1。
- **固化放热**：q̈ = ρ·H_R·α̇（密度×反应比热×转化速率）。
- **固化收缩应变**：率形式 ε̇_sh = C_sh·α̇；系数矩阵四种形式：volumetric、isotropic、orthotropic、anisotropic（后两者须局部取向）；与超弹性组合时仅支持 iso/volumetric。
- 力学属性（弹性/粘弹/热膨胀）可通过场变量依赖固化度 α 与 (T_g − T)；用 `*USER DEFINED FIELD, TYPE=SPECIFIED` 挂接 DOC 与 TGTDIFF 场变量。
- 适用过程：瞬态含位移自由度、瞬态传热、瞬态热电耦合；其他过程中固化度保持常数；无位移自由度单元忽略收缩应变。

keyword 示例骨架：`*CURE KINETICS, DEFINITION=KAMAL`、`*CURE MAX CONVERSION`、`*CURE SHRINKAGE, TYPE=ISO`、`*CURE HEAT GENERATION`。

## 参考表
固化输出：`DOC`（固化度）、`DOCR`（固化速率）、`DDOCRDTEMP`、`CURESE`（固化收缩应变）、`TG`、`TGTDIFF`。
声学输出：`POR`（动压幅值；CAE 中名 PAC；散射波公式下不含入射波）、`PPOR`（相位，Standard）、`PABS`（绝对压力，Explicit）。
声学精度：二阶声学单元更准；每波长至少 6 节点；稳态流场用声学流速定义（线性摄动步），Ma≤0.1 内忽略对流项足够准确。

## 常见误区
- **用比热模拟相变**：大的相变焓变应使用潜热。
- **Kamal 模型不给起始条件**：不给 α₀、m 或 A 中任一非零值，固化度全程为零。
- **Grindling 忘了给 T_g**：该模型必须指定玻璃化温度。
- **直接积分过程给频率相关 γ**：频率依赖仅在稳态动力中生效，否则取第一个值。
- **空化场景仍用散射波公式**：含空化须用 total wave formulation。

## 要点速记
1. 传导必给 k，瞬态/绝热必给 c，相变给 L；三者即可覆盖常规热分析。
2. 固化分析四要素：动力学（Kamal/Grindling/表格/UCURE）、T_g、放热、收缩。
3. 固化残余应力依赖力学属性随 α 与 T_g−T 的演化，用场变量依赖实现。
4. 声学介质密度+体积模量必须同给；耗散用 volumetric drag。
5. 多孔吸声先选模型：全过程序用 Craggs；稳态动力可选 Delany-Bazley(-Miki) 或复参数直接输入。

## 关联
- **ch021**：热膨胀系数（固化热应变）与粘性模型。
- **ch027/ch028/ch029**：旧版 special-purpose 固化建模（`ABQ_Cure_*` 参数表），本章功能为其通用替代。
- **ch020**：多尺度复合材料的固化/热属性均匀化。
- **外部概念**：Biot 多孔弹性理论；DiBenedetto 方程；Kamal-Sourour 动力学。
