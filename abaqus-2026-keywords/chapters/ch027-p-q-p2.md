# Chapter 027: P, Q（2/3）

> 来源：Abaqus Keywords Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：*PIEZORESISTIVITY, *PIPE-SOIL INTERACTION, *PIPE-SOIL STIFFNESS, *PLANAR TEST DATA, *PLASTIC, *PLASTIC AXIAL, *PLASTICITY CORRECTION, *PLASTIC M1, *PLASTIC M2, *PLASTIC TORQUE, *PLY FABRIC FAILURE, *PLY FABRIC HARDENING, *PML COEFFICIENT, *PORE FLUID PRESSURE, *POROUS BULK MODULI, *POROUS ELASTIC, *POROUS ELECTRODE THEORY, *POROUS FAILURE CRITERIA, *POROUS METAL PLASTICITY, *POST OUTPUT, *POTENTIAL, *PREPRINT, *PRESSURE PENETRATION, *PRESSURE STRESS, *PRESTRESS HOLD

## 核心要点
本章覆盖 P 中段至 Q 的 keyword，主题是四大类：塑性/硬化材料定义（*PLASTIC 及硬化变体）、各向异性屈服势（*POTENTIAL）、多孔介质/岩土材料（*POROUS * 系列）、以及预紧/压力穿透等载荷边界。查金属塑性硬化输入格式、Hill/Barlat 屈服准则、Gurson 多孔金属、螺栓预紧面定义时查本章。

## 关键概念
- ***PLASTIC**：定义金属塑性屈服应力-塑性应变曲线；HARDENING 参数选择硬化法则。
- ***POTENTIAL**：定义各向异性屈服势，与 *PLASTIC 联用；TYPE 选 HILL / BARLAT / BARLAT91 / HOSFORD / TRESCA。
- ***POROUS METAL PLASTICITY**：Gurson 型多孔金属塑性，可配 *VOID NUCLEATION 与 *POROUS FAILURE CRITERIA。
- ***POROUS ELASTIC**：岩土多孔弹性，TYPE=LOGARITHMIC（默认）或 POWER LAW。
- ***PRE-TENSION SECTION**：定义螺栓预紧截面（预紧节点 + 单元或面）。
- ***PRESSURE PENETRATION**：接触面间流体压力穿透载荷（Abaqus/Standard）。
- ***PIPE-SOIL INTERACTION** / ***PIPE-SOIL STIFFNESS**：管-土相互作用单元属性与本构（ASCE 砂/粘土公式）。
- ***PLASTICITY CORRECTION**：以 Ramberg-Osgood 或表格形式为硬化曲线提供塑性修正（Standard）。

## 命令与 API

### *PLASTIC（材料数据，Model 级）
关键可选参数：

| 参数 | 取值 | 含义 |
|---|---|---|
| HARDENING | ISOTROPIC（默认）/ KINEMATIC / MULTILINEAR KINEMATIC / COMBINED / JOHNSON COOK / USER | 硬化法则；USER 走 UHARD/VUHARD 子程序 |
| DATA TYPE | HALF CYCLE（默认）/ PARAMETERS / STABILIZED | 仅 COMBINED：输入半循环标定数据 / 直接给标定参数 / 稳定循环数据 |
| NUMBER BACKSTRESSES | 1–10（默认 1） | COMBINED 背应力个数 |
| STATIC RECOVERY | — | 仅 DATA TYPE=PARAMETERS，加入静态回复项 |
| RATE | 等效塑性应变率 | 仅 ISOTROPIC：给定该应变率下的曲线 |
| EXTRAPOLATION | CONSTANT（默认）/ LINEAR | 屈服应力超出给定塑性应变范围时的外推法；只能用于 RATE=0.0 的首次定义 |
| SCALESTRESS | 缩放因子 | 直接缩放屈服应力；不能与 HARDENING 同用 |
| DEPENDENCIES | n | 场变量个数 |

数据行（HARDENING=ISOTROPIC 或 COMBINED + HALF CYCLE）：`屈服应力, 塑性应变, 温度, 场变量…`；JOHNSON COOK 单行：`A, B, n, m, 熔点, 转变温度`；KINEMATIC 至多两行（屈服应力, 塑性应变[, 温度]）。

### *POTENTIAL（Model 级）
- TYPE=HILL（默认，Standard/Explicit 均可）：数据行为 6 个应力比 + 温度 + 场变量。
- TYPE=BARLAT / BARLAT91 / HOSFORD / TRESCA：仅 Abaqus/Explicit；BARLAT/BARLAT91/HOSFORD 可用 POWER 参数给势函数指数。BARLAT 需 3 行共 18 个系数；BARLAT91 需 6 个系数；HOSFORD/TRESCA 无数据行。
- DEPENDENCIES：场变量个数。

### *PRE-TENSION SECTION（Model 级，Standard）
- 必需：NODE（预紧节点号或含恰好一个节点的节点集）。
- 必需且互斥：ELEMENT（一个桁架/梁单元）或 SURFACE（连续单元的预紧面名）。
- FOLLOWER=NO（默认，法向固定）/ YES（大位移时更新法向）。
- 可选数据行：法向三分量；省略时 Standard 自动算平均法向。

### *PRESSURE PENETRATION（History，Step 级，Standard）
- 必需：MAIN、SECONDARY（接触对主/从面名）。
- 可选：AMPLITUDE、OP=MOD/NEW、PENETRATION TIME（默认 0.001×当前步时间）、WETTED FRONT=NODE/MID ELEMENT（仅二维）。
- 数据行：`从面暴露节点/集, 主面暴露节点/集（解析刚体面可留空）, 流体压力幅值, 临界接触压力（默认 0，仅脱开时穿透）`。

### *PIPE-SOIL STIFFNESS（紧随 *PIPE-SOIL INTERACTION 之后）
- DIRECTION=AXIAL/VERTICAL/HORIZONTAL（或 1/2/3）；ASCE 公式（TYPE=CLAY/SAND）必须给 DIRECTION。
- TYPE=LINEAR（默认）/ NONLINEAR / CLAY / SAND / USER（UMAT，配 PROPERTIES、VARIABLES）。
- LINEAR 数据行：正/负相对位移刚度、温度、场变量；ASCE 公式各行给土体重度、承载系数、极限位移等。

### 其他 keyword 速查
- *PIEZORESISTIVITY：压阻系数，必须与 *ELECTRICAL RESISTIVITY 联用；TYPE=ISOTROPIC/CUBIC/ORTHOTROPIC/ANISOTROPIC。
- *PLANAR TEST DATA：超弹性平面试验数据；SMOOTH=n 平滑；Marlow 模型行含侧向应变。
- *PLASTIC AXIAL / *PLASTIC M1 / *PLASTIC M2 / *PLASTIC TORQUE：FRAME 单元轴向力/弯矩/扭矩随塑性位移/转角的表格；仅与 *FRAME SECTION 联用（M2、TORQUE 仅 FRAME3D）。
- *PLY FABRIC FAILURE（Explicit）：NUM FIBERS=1（默认，任一纤维向失效即失效）/2；数据行给等效塑性应变、最大/最小主对数应变阈值，0 或省略表示不用该准则。
- *PLY FABRIC HARDENING（Explicit）：双向织物面内剪切塑性硬化，TYPE=JOHNSON COOK 或 TABULAR。
- *PML COEFFICIENT：*PERFECTLY MATCHED LAYER 的子选项，给 PML 系数模拟无限域。
- *PORE FLUID PRESSURE：在 STATIC 或 DYNAMIC, EXPLICIT 中指定已知孔隙流体压力场；无数据行。
- *POROUS BULK MODULI：固相颗粒与渗透流体体积模量；不能与多孔金属塑性同用；对粘性单元可配 *ELASTIC, TYPE=TRACTION 定义 Biot 系数。
- *POROUS ELECTRODE THEORY：在材料块中激活多孔电极电化学框架（Standard），无参数无数据行。
- *POROUS FAILURE CRITERIA（Explicit）：多孔金属失效准则数据行。
- *POST OUTPUT（Standard，History）：从重启动文件恢复额外 .dat/.odb/.fil 输出；ITERATION 用于直接循环分析，CYCLE 用于低周疲劳。
- *PREPRINT：ECHO/MODEL/HISTORY/CONTACT/PARSUBSTITUTION/PARVALUES/MASS PROPERTY 打印开关（YES/NO）。
- *PRESSURE STRESS（Standard，History）：FILE 从结果文件读等效压力应力（BSTEP/BINC/ESTEP/EINC），或 USER 走 UPRESS；数据行给节点集与参考压力（压为正）。
- *PRESTRESS HOLD（Standard，STATIC 步内）：初始平衡解期间保持钢筋预应力不变；数据行每行 4 对数据。

## 代码示例
```text
** 金属塑性 + Hill 各向异性屈服势
*MATERIAL, NAME=AL6061
*PLASTIC, HARDENING=ISOTROPIC
 390., 0.00, 20.
 420., 0.05, 20.
*POTENTIAL, TYPE=HILL
 1.0, 1.1, 0.9, 1.0, 1.0, 1.0, 20.

** 螺栓预紧（连续体网格）
*PRE-TENSION SECTION, NODE=PTN1, SURFACE=BOLTSURF
 0., 0., 1.

** 管-土相互作用（砂土轴向，ASCE 公式）
*PIPE-SOIL INTERACTION
*PIPE-SOIL STIFFNESS, TYPE=SAND, DIRECTION=AXIAL
 18.0, 0.5, 25.0, 0.6, 0.002, 20.
```
- **说明**：第一段演示 *PLASTIC 定义各向同性硬化并与 *POTENTIAL, TYPE=HILL 联用；第二段用面方式定义预紧截面并显式给法向；第三段演示 PSI 单元紧跟 PIPE-SOIL STIFFNESS 的砂土 ASCE 输入。

## 常见误区
- **EXTRAPOLATION 与多条应变率曲线混用**：只能出现在 RATE=0.0 的第一次 *PLASTIC 上；后续选项必须省略或保持一致。
- **SCALESTRESS 与 HARDENING 同用**：二者互斥。
- **Barlat 类势在 Standard 中使用**：TYPE=BARLAT/BARLAT91/HOSFORD/TRESCA 仅 Abaqus/Explicit 可用。
- ***PIPE-SOIL STIFFNESS 脱离 *PIPE-SOIL INTERACTION**：必须紧随其后。
- **TYPE=CLAY/SAND 不写 DIRECTION**：ASCE 公式必须指定方向。
- **预紧节点集含多个节点**：NODE 引用的节点集必须恰好含一个节点。

## 要点速记
1. 写 *PLASTIC 先选 HARDENING；COMBINED 再选 DATA TYPE 与背应力个数。
2. 各向异性屈服用 *POTENTIAL，Hill 通用于 Standard/Explicit，Barlat 系列仅 Explicit。
3. Gurson 材料三件套：*POROUS METAL PLASTICITY + *VOID NUCLEATION +（Explicit）*POROUS FAILURE CRITERIA。
4. 螺栓预紧 = *PRE-TENSION SECTION（NODE + ELEMENT 或 SURFACE），大位移时开 FOLLOWER。
5. 压力穿透载荷给主/从面 + 暴露节点 + 压力幅值 + 临界接触压力。
6. *POROUS BULK MODULI 不能与多孔金属塑性同用。

## 关联
- **ch026**：P, Q（1/3）*PERMEABILITY、*PHYSICAL CONSTANTS、*PIEZOELECTRIC 等前置 keyword。
- **ch028**：P, Q（3/3）*PRE-TENSION SECTION 之后的 *PRINT、*PSD-DEFINITION 等。
- **ch036**：*VOID NUCLEATION 的完整定义。
- **外部概念**：Hill48/Barlat Yld91/Yld2004-18p 屈服准则、Gurson-Tvergaard-Needleman 模型、ASCE 管土指南。
