# Chapter 012: Analysis Tests / Acoustic analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：A simple coupled acoustic-structural analysis、Point-loaded fluid-filled spherical shell、Acoustic radiation impedance of a sphere in breathing mode、Acoustic-structural interaction in an infinite acoustic medium、Acoustic-acoustic tie constraint (2D/3D)、A simple steady-state dynamic acoustic analysis (baffled piston)、Acoustic analysis of a duct with mean flow、Real exterior acoustic eigenanalysis、Coupled exterior acoustic eigenanalysis、Acoustic scattering from a rigid sphere、Acoustic scattering from an elastic spherical shell

## 核心要点
本章覆盖声学 benchmark：声-固耦合、无限域吸收边界与声学无限单元、acoustic tie 约束、含平均流管道、外部声学特征值、刚性/弹性球散射。查"声学单元选型、nonreflecting/impedance 边界、ACIN 无限单元、散射/辐射验证"时用本章。

## 关键概念
- **声学单元族**：AC1D2、AC2D3/4/6/8（Explicit 用 AC2D4R）、AC3D4/6/15、ACAX4/8；材料参数为密度 + bulk modulus（声速 c=√(K/ρ)）。
- **Acoustic infinite elements（ACIN3D3/4/6/8、ACINAX2/3）**：基于球辐射模态的无限向基函数；reference point 取在辐射中心；比阻抗边界基函数更丰富，复杂波型更准。
- **Absorbing/nonreflecting boundary**：圆形/球形只需给终止半径；椭圆/长球形须另给尺寸与方向；二维条件仅是渐近精确，低频更具挑战。
- **Acoustic radiation impedance**：Bayliss-Gunzburger-Turkel 一阶条件对球呼吸模态理论上精确；可直接给终止球面半径定义球辐射阻抗。
- **Acoustic-structural coupling**：显式 ASI 单元（ASI2A/ASI3A）或 tie constraint（内部自动生成耦合）；切向速度自由度无刚度须约束。
- **Acoustic-acoustic tie constraint**：连接网格不匹配的声学区域；较细一侧表面定义为 secondary surface。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Simple coupled acoustic-structural analysis（简单声-固耦合）
- 点质量 m=4 + 弹簧 k=1 + 阻尼 c=0.08（2% 临界阻尼）接一维声学介质（单 AC1D2，集中质量；ρ=0.4008、K=10、volumetric drag 0.04、阻抗边界 0.01/0.25）；两自由度耦合方程与解析解对比；频率提取不考虑阻抗边界与 volumetric drag（声学介质实测频率 0.22 cycles/time 仅由刚度/质量决定）。

### Point-loaded fluid-filled spherical shell（充液球壳点载）
- 半径 2.286 m 半球壳（t=0.0254 m、钢）+ 水（ρ=1000、K=2.25 GPa）；轴上 1 N 点载荷；100–1000 Hz、5 Hz 步；两模型：220 SAX1 + 15848 ACAX4 + 220 ASI2A 显式耦合 vs 80 SAX2 + 965 ACAX8 + tie constraint 内部生成耦合；对照 Stepanishen/Cox 驱动点导纳解析解（经 dummy part 写入 ODB 便于同图对比）。

### Acoustic radiation impedance of a sphere（球呼吸模态辐射阻抗）
- 单半径球腔内表面均布径向速度；解析阻抗（Junger & Feit）；单层 15×ACAX8 + ASI3A；外边界 r 处 Bayliss 一阶条件（对呼吸模态全频率精确）；选参数使波数=频率(Hz)、内边界压力值=阻抗值；切向速度自由度须约束。对照：默认平面波吸收条件（Bayliss 一阶在 r→∞ 的极限，仅对平面波垂直入射精确）；ACIN3D3/4/6/8 与 ACINAX2/3 无限单元结果与球辐射阻抗紧密吻合。Standard 稳态 0–20 Hz + Explicit 1 Hz 瞬态。

### Acoustic-structural interaction in an infinite medium（无限介质声-固耦合）
- **考核对象**：吸收边界 vs 声学无限单元 vs 28 单位半径大网格参考解。内半径 4 的带加筋壳（加筋故意破坏对称、产生非平凡入射场）；测试网格外半径 8（椭圆/长球情形 Y 向拉伸 1.2）；水介质；瞬态加 volumetric drag ≈10% 声速（超出推导近似的严格范围，作为严苛测试）。
- **结论**：稳态两频率（分别考验边界条件与网格离散极限）；impedance boundary 与 surface impedance 两种施加方式结果相同；圆形/椭圆形条件与参考解重合，球形/长球形小偏差；无限单元结果类似；Explicit 瞬态两种边界结果亦非常接近；三维边界条件略优于二维（二维仅渐近）。

### Acoustic-acoustic tie constraint（声学 tie 约束，2D/3D）
- **2D**：5000×1000 mm 管道下区分 5 子域（AC2D6/AC2D3/AC2D4/AC2D4/AC2D8；Explicit 换 AC2D4R/AC2D3），交界面节点不重合，tie 连接（细面为 secondary）；上部 5000×80 mm AC2D4 参考域；验证稳态与瞬态波传播。材料 K=0.142 MPa、ρ=1.21 kg/m³。
- **3D**：20 m 长、1 m 方截面管道；AC3D15 棱柱区（Explicit 用 AC3D6）与 AC3D4 四面体区各 10 m 长，tie 连接（棱柱侧为 secondary）；验证固有频率与波传播。

### Steady-state dynamic acoustic analysis（baffled piston）
- 半径 10、高 15 圆柱（ρ=1、K=39.4784 → c=2）；顶面与侧面默认 nonreflecting；挡板条件=平面挡板上什么都不施加；活塞-介质作用以界面均布 volumetric acceleration 模拟；ACAX8；轴线上声压与解析解对比。

### Duct with mean flow（含平均流管道）
- 一维单元柱（空气参数，长 4，Mach 0.5），50–300 Hz；reverberant 端（不设任何载荷/边界/阻抗）与 open 端（默认 nonreflective 阻抗）两工况；一端 prescribed 声压实部/虚部；理论：reverberant 设边界牵引为零；open 端仅剩右行波，其边界项与静止流体默认辐射条件相同——故 Mach 0.5 的 open 端分析与静止流体做法一致；reverberant 情形分别做实/复频率分析。

### Real exterior acoustic eigenanalysis（实外部声学特征值）
- 模型 1：轴对称声学扇形层（内径 1、外径 3，水介质），21–3730 Hz；模型 2 终端接声学无限单元。reverberant（不加阻抗/无限元）与 open（球面 nonreflective 阻抗或无限元）两工况；解析共振波数由特征方程隐式确定、Newton 法近似求解。

### Coupled exterior acoustic eigenanalysis（耦合外部声学特征值）
- 水层（内径 1、外径 1.3）+ 内表面 0.01 厚轴对称壳 + 外表面声学无限单元；36–3000 Hz 含上/下分支共振（Junger & Feit 第 10.3 章）。两种过程：**real eigenvalue extraction**——含有限/无限声学单元质量刚度但不含辐射阻尼，无限元刚度矩阵强制对称化，模态为实值（对应仅 acoustic accession to inertia 的解析解）；**complex eigenvalue extraction**——以实模态为基投影全部矩阵，含辐射阻尼。壳共振模态形状与是否耦合流体无关，便于模态识别。

### Acoustic scattering（刚性球 / 弹性球壳散射）
- **弹性球壳**：R=0.1 m、h=0.001 m 薄球壳受平面入射波；AC3D20 流体域外径 0.25 m、周向角 10°（轴对称足够）；壳 S8R + tie 耦合；入射波载荷参考幅值 1，standoff point 在球心、source point 在 +x 轴；两模型分别用球面 nonreflecting 与无限单元+tie；direct-solution steady-state 1500–5000 Hz；解析解取共轭以符合 Abaqus 时谐符号约定。刚性球散射为配套算例。

## 常见误区
- **在频率提取中验证含阻抗/阻尼的声学系统**：阻抗边界与 volumetric drag 不进频率分析，所得频率仅代表无阻尼系统。
- **声学无限单元 reference point 放错**：必须放在辐射中心（如球心）。
- **tie 约束主次面选反**：较细网格面应为 secondary surface。
- **二维吸收边界当精确条件用**：二维圆形/椭圆条件仅渐近精确，低频误差大；三维球形/长球形更可靠。
- **时谐解析解直接对比**：注意 Abaqus 符号约定，必要时取复共轭。

## 要点速记
1. 声-固耦合优先 tie constraint（自动生成 ASI），显式 ASI 单元亦可。
2. 无限域优先声学无限单元（基函数丰富），简单波型用阻抗边界即可。
3. 球呼吸模态用 Bayliss 一阶/球辐射阻抗（理论精确）。
4. 辐射阻尼问题用 complex eigenvalue extraction；real 提取只含 added mass。
5. 含流管道 open 端按静止流体默认辐射条件处理。

## 关联
- **ch015**：水下冲击（USA）声学-结构耦合。
- **ch021**：无限单元（弹性波传播）。
- **ch005**：稳态动力/特征值过程通用说明。
- **外部概念**：Junger & Feit 声学辐射理论；Bayliss-Gunzburger-Turkel 吸收边界；Stepanishen/Cox 导纳解。
