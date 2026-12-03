# Chapter 006: Element Verification / Element loading options

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Continuum/Beam/Pipe/Shell-membrane-truss stress-displacement elements、Cohesive、ELBOW、Pore pressure、Heat transfer、Coupled temperature-displacement、Coupled thermal-electrical-structural、Piezoelectric、Mass diffusion、Thermal-electrical、Rigid、Mass/rotary inertia、Explicit element loading、Surface tension、Incident wave、Distributed traction and edge loads

## 核心要点

本章系统化验证每个单元族能接受的全部**载荷类型选项**（体载荷、面载荷、旋转载荷、温度载荷等）：固定全部节点、施加载荷、用反力与载荷解析值对照。需要确认某单元支持哪些 load label、或写载荷验证时查本章。

## 关键概念

- **反力验证法**：所有节点固定，施加载荷后节点反力必须与施加的载荷相等——这是本章统一的判定准则（"The calculated reactions are in agreement with the applied loads"）。
- **载荷标签（load labels）**：输入文件中标识载荷类型的代码，如 BX/BY/BZ（体力）、CENT/CENTRIF（离心）、GRAV（重力）、CORIO（科氏）、ROTA（旋转加速度）、HP/HP1–HP4（静水压力）、P/P1–P4（压力）、F1–F4（foundation）、PI/PE/HPI/HPE（管内/外压及静水内外压）、BF（体积力/通量）、S1–S4（面载荷）、CS1–CS4、R1–R3、TRVEC/TRSHR（一般/剪切面力）。
- **输入文件命名规律**：`e<族码><单元码>s<变体>d<序号>.inp`，如 ecg4sfd1.inp = CPEG4 + 全载荷组；`d1`=主载荷组、`d2..d5`=foundation F1–F4、`da/dc`=CORIO、`di`=HP+P+温度、`dr`=ROTA。
- **统一基准模型**：7×7×1 方块（连续体）、长 15 构件（梁/管/ELBOW）；E=3×10⁶、ν=0.3、热膨胀系数 0.0001、初始温度 ALL −10.0。

## 各单元族载荷验证要点

### 连续体应力/位移单元（CPS/CPE/CPEG/CAX/CGAX/C3D）
- 载荷全集：BX, BY, CENT, CENTRIF, GRAV, HP1–HP4, P1–P4, TEMPERATURE，另有 F1–F4、CORIO、HP+P+TEMPERATURE、ROTA 分组文件。
- 基准参数：离心轴 (0,1,0) 过原点；Coriolis 轴 (0,0,1)；重力向量 (0,−1,0)；密度 5×10⁻⁵；Coriolis 初始速度 dof1=10.0、dof2=5.0；静水压力基准面：低阶单元 7.0、高阶单元 3.0，高程 0.0。F2/F3/F4 用不规则网格测试。

### 梁单元（B21/B22/B23/B31/B32/B33 及 H/OS 变体）
- 载荷标签：CENT, CENTRIF, GRAV, PX, PY, PZ, P1, P2, 预定义温度, ROTA。
- 模型：长 15；密度 0.16667；离心轴 (0,0,1) 过 (7.5,0,0)；重力 (1,0,0)。
- 覆盖 12 种截面数据（Arbitrary 开/闭、Box、Circle、General、Hexagonal、I、L、Pipe、Rectangular、Trapezoidal），每种截面 × 每个单元各一组文件（如 eb22qxd1.inp 为 B22+RECT 主载荷组）。

### 管单元（PIPE21–PIPE32 及 H 变体）
- 载荷标签：CENT, CENTRIF, P1, P2, PI, PE, HPI, HPE, PX, PY, PZ, GRAV, CORIO, TEMPERATURE, F1, F2, ROTA。
- 内压作用于有效直径 3.6、外压 4.0；同时验证有效轴力输出变量 **ESF1**。
- Explicit 版本文件：pipe21_load_options_xpl.inp、pipe31_load_options_xpl.inp。

### ELBOW 单元（ELBOW31/31B/31C/32）
- 截面 r=10.0、t=1.0；密度 1.0。
- 载荷 BX/BY/BZ/GRAV/CENT/PI/CENTRIF/TEMPERATURE + ROTA；对 BX/BY/BZ/GRAV/CENT/CENTRIF/ROTA 用边界条件 **NODEFORM** 阻止截面变形。

### 壳/膜/桁架
- 轴对称壳基准：长 10、半径 5、厚 0.5，密度 1.0，静水压力基准 12.0；轴对称膜同模型；esa2sxd1.inp 中壳截面用 Gauss 积分。

### Cohesive 单元（COH2D4/3D6/3D8/AX4 及 P/T 变体）
- 除反力验证外，放开厚度方向自由变形，验证温度变化引起的热应变与解析值一致（厚度方向热应力/应变）。

### 孔隙压力单元
- 平面应变：3×5 模型，E=1×10⁸、ν=0、密度 1.4142、渗透率 1×10⁻⁵、流体比重 1.0、初始孔隙比 1.0、静水基准 5.0、sink pore pressure 14.7；重力向量 (1,1,0)。轴对称组合同模型思路。

### 热传导单元（DCCAX2/DC2D/DC3D 等）
- 材料：热导率 3.77×10⁻⁵、sink 温度 75.0、绝对零度 −460.0、比热 0.39、密度 82.9；DCCAX2/DCCAX2D 面积 0.4774648。一维/平面/轴对称/三维分组测试。

### 耦合单元
- **Coupled temperature-displacement**（桁架等）：长 7、面积 3；Coriolis 轴 2D 取 (0,0,1)、3D 取 (0,1,0)。
- **Coupled thermal-electrical-structural**（QAX3/QAX4 等）：7×7、内径 1.0；E=30×10⁶、热膨胀系数 0.0、热导率=电导率=3.77×10⁻⁵、Joule heat fraction 0.0、密度 82.9。载荷标签扩展到 BR, BZ, BF, CBF, CS1–CS4, GRAV, F1–F3, P1–P3, R1–R3, S1–S3；tes_qax3_sload.inp 为 surface-based 载荷版本。
- **Piezoelectric**：桁架长 1.0、面积 0.1；介电项 5.872×10⁻⁹、压电耦合矩阵；密度 5×10⁻⁵。
- **Mass diffusion**（DC2D3–DC2D8）：溶解度 1.0；扩散率多值（3.77×10⁻⁵ 至 11.31×10⁻⁵，各向异性分量不同）；载荷 BF, S1–S4。
- **Thermal-electrical**：热导率=电导率=3.77×10⁻⁵、Joule heat fraction 0.0；一维/平面/轴对称分组。

### 刚体、质量与转动惯量单元
- **R2D2**：长 1.0、厚 0.1，载荷 CENT, BX, BY。
- **MASS/ROTARYI**：各向同性质量 100；各向异性 100/200/300；转动惯量 100/200/300；离心轴 (0,0,1) 过原点、重力 (0,1,0)、旋转加速度轴 (0,0,1)；ROTARYI 与各向异性 MASS 还在局部坐标系与有限转动下测试。

### Explicit 单元加载验证
- 全部可用单元重力加载：E=193.1×10⁹、ν=0.3、ρ=7850；**nonstructural mass** 计入单元质量，同时相应降低材料密度保持有效密度——因 GRAV 同时作用于结构质量与非结构质量，解析解不变。Step 1 重力 y 向（前半步 ramp 至 10、后半步保持），Step 2 改 x 向。
- 均匀体力组：密度 785，Step 1 x 向（轴对称单元 r 向）体力 1.0×10⁵，Step 2 y 向。

### 表面张力载荷（C3D8R/CPE4R/CAX4R）
- 1000 单元单位立方体/正方形在外表面施加 3.8×10⁻⁶ kN/mm 表面张力，内部流体为 linear EOS（USUP 型：c0=1805 mm/s、s=0、Γ0=0），黏度 η=1.5×10⁻⁸ Ns/mm²，密度 9.2×10⁻⁵ g/mm³。
- **验证结论**：立方变球，解析半径 0.620，数值解 0.6197（粗网格下仍高度吻合）；CAX4R 只建一半正方形。

### 入射波载荷（声学单元 AC 全系）
- 1 m 流体柱、截面 10⁻⁴ m²；一阶四边形 100 单元/三角形 200，二阶减半；空气 ρ=1.21 kg/m³、K=1.424×10⁵ Pa。
- 一端阻抗边界模拟无反射；平面波源 (−10,0,0)、球面波源 (−100000,0,0)，standoff 点 (0,0,0)。
- 两种激励：压力幅值 ramp 至 1.826 Pa（4.4 ms）或加速度阶跃 1 m/s²；用首节点 POR 应等于 1.826 Pa 校验。另测 total wave formulation 与默认 scattered wave formulation 结果一致性。

### 分布面力与边载荷（TRVEC/TRSHR）
- 覆盖几乎全部单元族（含 SFM 面单元、R2D2/R3D3/R3D4/RAX2 刚体元）。
- 单单元/双单元测试，单元由 kinematic coupling 约束固定，每个面施加一般面力+剪切面力组合，输出参考节点合力验证。
- 输入文件按族命名：tracload2d/cpeg/cax/cgax/3d/css8/ccl/shl/sc/rsax/m3d/max…inp。

## 常见误区

- **ELBOW 施加体载荷/旋转载荷不加 NODEFORM**：会引入截面变形模式，反力不再对应载荷解析值。
- **改材料密度后忘调 nonstructural mass**：Explicit 验证中二者共同决定 GRAV 下的有效质量。
- **把 load label 当单元关键字**：BX/CENT/HP 等是载荷类型标签，出现在 *DLOAD/*DSLOAD 数据行而非单元定义。
- **忘记静水压力需要 datum 与 elevation**：HP 类载荷必须定义基准面，低阶/高阶单元取值不同。

## 要点速记

1. 载荷选项验证的统一判据：全固定节点反力=施加载荷。
2. 命名即索引：`d1` 主载荷组、`d2–d5` foundation、`da/dc` CORIO、`di` 静水+压力+温度、`dr` ROTA。
3. 查某单元支持的载荷标签，直接看对应页面的输入文件列表。
4. 管内压用 PI/HPI、外压用 PE/HPE，有效直径不同；轴力校核看 ESF1。
5. 表面张力基准：立方→球半径 0.620（数值 0.6197）。
6. 入射波校验用 POR=1.826 Pa（压力 ramp）与 total/scattered formulation 对照。

## 关联

- **ch004/ch005**：同一单元族的基本载荷精度验证。
- **ch007**：Patch tests——常应变验证。
- **ch010**：nonstructural mass、reference mesh 等杂项验证。
- **外部概念**：*DLOAD/*DSLOAD 载荷标签体系、kinematic coupling。
