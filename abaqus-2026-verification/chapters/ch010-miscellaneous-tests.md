# Chapter 010: Element Verification / Miscellaneous tests

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rebar in Standard/Explicit、Beam rebar line reinforcement、Convection elements、Continuum shells basic modes、Transverse shear for shells、Linear dynamic with fluid link、Rigid bodies with temperature DOFs、Unbounded acoustic regions、Poroelastic acoustic elements、Nonstructural mass、Mass adjust、Reference mesh、Bending stabilization

## 核心要点

本章汇集无法归入前几章的单元杂项验证：rebar 加强、对流换热单元、continuum shell 模式、刚体热自由度、声学无限元、非结构质量等。使用这些专项功能前查本章找基准算例。

## 各组算例要点

### Rebar（加强筋）
- **Standard 膜单元 rebar**：考核运动学（0°/30°/90° 方向、大剪应变下方向更新、相对第二等参方向的输出角）、预应力、与材料定义的兼容性（elastic 基体+elastic/弹塑性/hyperelastic/hypoelastic rebar 五种组合）、与指定温度和场变量的兼容性；膜、连续体、壳单元相互对照。
- **Explicit element-based rebar**（CPS4R/C3D8/M3D4R/S4R/SC8R/S4RSW 等 16 类）：加强层定义在单元截面内；连续体 rebar 位于距单元边 1/3 处、方向角 0/45/90°；壳/面/膜单元用截面定义程序，连续体单元用 element-based rebar 程序。
- **Beam rebar line**（B21/B22/B31/B32/PIPE21/PIPE31，Standard+Explicit）：单轴拉伸、扭转、纯弯曲模式；B31/B32 还测 ARBITRARY/BOX/CIRC/HEX/I/L/RECT/TRAPEZOID 截面；覆盖 multistep、restart、import、prestress、mass scaling 场景。

### 对流换热单元温度脉冲输运（DCC1D2–DCCAX4D 全系，Standard）
- 2.0 长流体柱、截面 1.0、16 单元；conductivity 0.0015625、比热 1.0、密度 1.0；初始 Gauss 脉冲（峰值 1.0，中心 0.25），t=0 全体节点给定质量流率 0.25；验证脉冲随对流的输运与扩散。

### Continuum shell 基本模式（SC8R，Standard）
- 与 S4R、C3D8R 对照（各 2×2×0.1）；几何线性：三单元各加载一种模式、共 18 步；非线性：18 组单元每组一步；E=3000、ν=0。验证 SC8R 基本变形模式与壳/实体一致。

### 壳横向剪切输出（S4/S4R/S8R/S8RT，Standard）
- 考核 TSHR13/TSHR23（横向剪切应力）与 SF4/SF5/SE4/SE5（截面力/截面应变）输出；10×1×1.5 复合板、三层各 0.5、每层 3 积分点共 9 点；正交各向异性弹性（plane stress），E 量级 25×10⁶。

### 流体链接线性动力学（FLINK+F2D2，Standard）
- 两气动容器间流体传输；腔参考节点 1 与 11；载荷施加于节点 4（y 向），节点 3-4、13-14 等位移约束，接地弱弹簧防求解问题；流体恒温 200.0。

### 带温度自由度的刚体（26 类 …T 耦合单元）
- 基于 NAFEMS（英国国家有限元方法与标准局）推荐算例：T2 一维辐射传热、T3 一维瞬态、T4 二维对流、热单元 patch test、温度相关膜条件——模型与原算例相同但单元赋予刚体。
- **等温刚体约束**：单单元集中模型——Step 1 从 100 对流冷却到环境 20，Step 2 指定热流 q 加热；热属性全为 1；另用 HEATCAP 单元并入第二电容；解析解为指数冷却/线性加热公式（h、热容、面积参数；提取文本中公式符号缺失）。

### 无界声学区域（ACIN2D2–ACINAX3 声学无限元）
- 10 单位长管道平面波传播：一端激励，另一端声学无限元模拟无限延伸；对照模型用精确平面波吸收阻抗边界。无限元对管问题非精确但应与阻抗边界结果相当。
- 流体：bulk modulus 1.28×10⁵、密度 1.25、声速 320.0；Standard 两步：steady-state dynamic（频率 1 与 10）+ 瞬态（正弦激励）。

### 多孔弹性声学单元一维稳态解
- 侧向固定的多孔材料柱，端部谐和压力的 direct steady-state dynamic 分析；解析解为 Allard & Atalla (2009) §6.5–6.6 的两种压缩波；10/100/1000 单元三个模型验证收敛；模型一分为二验证 poroelastic-poroelastic tie 约束。骨架：孔隙率 0.94、曲折度 1.06、E=4.4×10⁶。

### 非结构质量与质量调整
- **Nonstructural mass**：三种指定形式——区域总质量（均匀密度）、区域总质量（非均匀密度）等；参考单元（无非结构质量）与测试单元（调低密度+非结构质量使总质量相等）动态响应对照，约束节点反力历史几乎一致；膜/壳分有无 nodal thickness 两种情况。
- **Mass adjust**：用 mass adjustment 直接把测试单元集总质量调成参考值；输入文件 massadjust_tot_continuum.inp、massadjust_tot_beamshell.inp（Explicit）。

### 参考网格（C3D5/C3D6/C3D8/C3D8I/C3D8R，Explicit）
- 指定 reference mesh 后，Explicit 按参考构形→初始构形的变形梯度计算初始应力。两分析序列：第一次正常分析得应力；第二次以第一次初始网格为参考网格、以其位移场调整节点坐标（Adjusting Nodal Coordinates + external field）后的构形为初始网格；零增量处报告的初始应力应与第一次分析结果一致。

### 全积分线性单元弯曲稳定化（C3D8H，Standard）
- hyperelastic 材料下 bending stabilization 验证；三单元同位移场、同材料但定义途径不同：内置 hyperelastic、UHYPER、UMAT；非均匀变形场下三者响应一致。

## 常见误区

- **非结构质量验证不改材料密度**：总质量必须保持与参考模型一致，否则动态响应不可比。
- **等温刚体当普通刚体用**：等温刚体约束把整个刚体锁成单一温度自由度，热容需 HEATCAP 补充。
- **声学无限元期待精确解**：管道问题中无限元非精确，只能与阻抗边界结果相当。
- **reference mesh 手工改坐标**：应使用位移场 external field + Adjusting Nodal Coordinates 流程，保证变形梯度正确。

## 要点速记

1. rebar 验证三轴：运动学（含大应变方向更新）、材料兼容、温度/场变量兼容。
2. 对流单元基准：Gauss 脉冲 + 质量流率 0.25，追踪输运与扩散。
3. NAFEMS T2/T3/T4 是刚体热自由度验证的标准题源。
4. 声学无限元与阻抗边界对照，不追求精确。
5. nonstructural mass / mass adjust 验证判据：约束节点反力历史与参考模型几乎一致。
6. 初始应力传递用 reference mesh + 位移场调坐标的两分析序列。

## 关联

- **ch006**：Explicit 加载验证中的 nonstructural mass 处理。
- **ch004**：continuum shell（SC 系）的简单载荷验证。
- **ch014**：质量缩放与动力学程序。
- **外部概念**：NAFEMS 热基准、Allard 多孔声学、等温刚体约束。
