# Chapter 011: Material Verification / Mechanical properties（1/2）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Elastic、Viscoelastic、Mullins effect and permanent set、Hysteretic、Temperature/field-variable-dependent elastic、Large-strain & nonlinear viscoelasticity with hyperelasticity、Viscoelastic cylinder、Rate-independent/rate-dependent plasticity、Annealing temperature、Temperature/field-dependent inelastic、Barlat、Johnson-Cook、Porous metal、Drucker-Prager、Drucker-Prager/Cap、Paperboard、Equation of state、Progressive damage（ductile metals / fiber-reinforced / anisotropic）

## 核心要点

本章是材料力学性能验证第一半：弹性、粘弹性、Mullins 效应、塑性各模型、EOS 与渐进损伤。材料模型选型、参数标定核对、找基准 inp 时查本章。共性：多为单单元均匀变形测试，本构路径以 20 个固定增量积分。

## 关键概念

- **应变能势函数族**：polynomial（N=1/2）、Ogden、Arruda-Boyce、hyperfoam——粘弹性/Mullins 测试均以这些为主响应。
- **Prony series**：时域粘弹性的剪切/体积松弛表征（g、k、τ 三组系数，N=1…6 阶）。
- **Mullins effect**：橡胶循环加载的应力软化；Ogden-Roxburgh 模型；损伤变量演化有 exponential 与 slow decay 等形式。
- **硬化曲线表**：屈服应力-塑性应变表格（如 Drucker-Prager：6.0E3@0 → 12.0E3@1.0）。
- **屈服面比率验证**：Barlat 模型用 yield stress ratio（S11/YIELDPOT）与 Lankford r-value（PE22/PE33）对照解析解。
- **损伤输出变量**：TSAIWUCRT、MSTRESSCRT、TSAIWUFI、MSTRESSFI（各向异性损伤起始判据）。

## 各组算例要点

### 弹性材料
- orthotropic（engineering constants vs stiffness coefficients 两途径）与 anisotropic（刚度系数 2.24×10¹¹ 量级）弹性；结果与解析/近似解吻合。

### 粘弹性
- **大应变时域粘弹性+超弹性**（B31/CAX4R/CPE4 系/C3D8 系/M3D4）：8 种材料组合——polynomial N=1（C10=8、C01=2，D1=0.1）到 N=6 Prony（τ 从 0.281×10⁻⁷ 到 0.281×10³ 跨 10 个量级）、Ogden N=2、Arruda-Boyce；含耦合传热属性（conductivity 0.01）；另用 creep compliance / stress relaxation 测试数据输入。
- **Large-strain viscoelasticity with hyperelasticity（Explicit）**：volumetric relaxation（plane stress/strain）与 uniaxial relaxation 两测试，Prony 参数或 test data 输入。
- **Nonlinear large-strain viscoelasticity**：三/四网络（含一纯弹性网络），蠕变模型含 strain-hardening power law、hyperbolic-sine、Bergstrom-Boyce、Darveaux、modified Darveaux；两步（加载→保持）验证蠕变。
- **粘弹性圆柱内压（固体火箭发动机）**：内径 10 mm、外径 50 mm 粘弹性圆柱 + 0.5 mm 钢壳；CAX8R 单排单元；瞬态内压；考核时间相关材料自动增量与多 Prony 项、动力学分析中的粘弹性。

### Mullins effect 与永久变形（SAX1/CPS4R/CPE4R(H)/C3D8R(H)/T2D2）
- 三类：①循环位移/载荷测试（加载-卸载-更大加载-卸载），主响应用不同应变能势；②标定能力测试——用预设系数生成卸载数据，再由标定恢复系数（uniaxial/biaxial/planar tension）；③import 测试——Standard 加载卸载后导入 Explicit 继续加载。

### Bergström-Boyce 迟滞（CAX4/CPE4）
- 复现 Bergström & Boyce (1998) 实验：氯丁橡胶（15/40/65 pph 炭黑，μ=0.6/1.08/1.71 MPa，锁伸 λL=2.8284，D=0.01）与未填充丁腈橡胶（0.87 MPa，2.4495）；圆盘（h=13 mm、D=28 mm）单轴压缩与平面应变压缩（140 mm²）；恒应变率、循环、插 relaxation 段；含蠕变应变率正则化参数 E 的测试；应变度量为对数应变。

### 温度/场变量相关弹性（Explicit，19 类单元）
- 单单元组合全部可用单元×isotropic/orthotropic/anisotropic/lamina 弹性；顶节点速度 ramp 至 0.2、底部固定；温度 0°→100°（或场变量 0→100）线性变化；密度 7850。

### 率无关塑性（C3D8/CAX4/CPE4/CPS4）
- **Drucker-Prager + 线弹性**：E=300.0E3、ν=0.3、摩擦角 40°、剪胀角 40°、第三不变量比 K=0.78（含时）或 1.0；hyperbolic 与 exponent 屈服形式用参数退化为等效线性形式验证（exponent：b=1.0 且 a 取特定值；提取文本中退化条件公式部分缺失）。
- **Drucker-Prager + porous elasticity**：对数体积模量 κ=1.49、ν=0.1、摩擦/剪胀角 10°、初始孔隙比 4.1。
- 含 Standard↔Explicit import 测试（带/不带 reference configuration 与 state）。
- 另覆盖 cap plasticity 与 cap hardening（cap plasticity I、hardening I 数据）。

### 率相关塑性
- **Standard**：Mises，E=200.0E3，硬化表 200@0/220@0.0009/220@0.0029；率参数 D=40.0、p=5.0；温度相关组 D=30/p=3@10°、D=50/p=7@20°；幂律以分段线性输入。
- **Explicit**（CPE4R/CPS4R/C3D8R）：8 单元，上下节点等值反向速度 ramp；C3D8R 两用（面内约束=平面应变、自由=平面应力），平面应力状态除动态振荡外正确。

### 退火温度（C3D8/C3D8R/CPS4/T3D2）
- 单单元塑载-卸载→升温至 annealing temperature 使等效塑性应变（与运动硬化模型的 shift tensor）退火归零→降温→再次塑载。

### 温度/场变量相关非弹性（Explicit，15 类单元 × 10 模型）
- Mises、Drucker、Hill's potential、crushable foam（volumetric/isotropic hardening）、ductile failure、率相关 Hill、率相关 Mises、Drucker-Prager/Cap、porous metal——统一单单元拉伸速度加载。

### 专用塑性模型
- **Barlat**（C3D8R，Explicit）：不同 off-axis 角单轴拉伸；验证屈服应力比与 r-value 对四种材料（含 2090-T3）与解析解一致。
- **Johnson-Cook**（13 类单元，Standard+Explicit）：与等效硬化 Mises 对照；E=124 GPa、ν=0.34；OFHC 铜（Johnson & Cook 1985）；单轴拉/压与简单剪切。
- **Porous metal**（C3D8R/CPE4R/CPS4R，Explicit）：16 个单单元问题一个文件；C3D8R 双角色（平面应变/平面应力）。
- **Drucker-Prager 扩展（第三应力不变量）**：16 个单单元，associated 与 nonassociated 流动法则。
- **Drucker-Prager/Cap**：12 个单单元；element 4/7 的面外边界对应静水拉/压。
- **Paperboard**（C3D8R/S4R）：MD/CD 单轴拉伸与 Xia (2002)、ZD 压缩加卸载与 Andersson (2006) 对照；plane stress 与 3D 结果一致；Explicit=Standard。
- **EOS linear（USUP 类）**：与线弹性+ Mises/Johnson-Cook 平行对照；E=207 GPa、ν=0.29、ρ0=7890 kg/m³；EOS 等效参数 c0=4563.115 m/s、剪切模量 80.233 GPa；s=0、Γ0=0 退化为弹性体积响应。

### 渐进损伤
- **韧性金属**（16 类单元）：ductile/shear/Hosford-Coulomb 起始判据 × Mises/Hill/Drucker-Prager（Explicit 另含 EOS+Johnson-Cook）；Johnson-Cook 判据（ductile 特例）；ductile 判据以塑性应变-应力三轴度-等效塑性应变率表格定义（Explicit 可加 Lode angle）；可指定损伤起始度量初始条件；双轴拉伸（桁架/梁单轴）。
- **纤维增强（Hashin）**：CPS/M3D/S/SC/STRI 共 31 类壳膜单元；off-axis 角系列拉/压；能量型损伤演化+线性软化；一阶单元默认最大退化 1.0，二阶指定 0.95；0°（纤维向）与 90°（基体向）与解析解一致。
- **各向异性广义损伤**：带圆孔长板单轴拉伸，off-axis −45°；TSAIWU 与 MAX STRESS 判据；与基于 LaRC05 常数的手算一致；壳单元用 plane stress orthotropic failure measures。

## 常见误区

- **粘弹性 Prony 项跨度大时用固定增量**：文档用自动增量能力（粘弹性圆柱算例）处理多 Prony 项。
- **标定 Mullins 系数用加载段数据**：标定基于卸载测试数据。
- **二阶纤维增强单元沿用默认最大退化**：应指定 0.95（文档对二阶单元的做法）。
- **EOS 与弹性对照时参数未退化**：c0、s=0、Γ0=0 才使 EOS 体积响应等同于弹性体积响应。

## 要点速记

1. 材料验证基本单元是单单元均匀变形，20 固定增量积分本构路径。
2. 粘弹性验证三件套：松弛、蠕变、测试数据输入。
3. Mullins 三测试：循环响应、系数标定、Standard→Explicit import。
4. 率相关塑性参数：幂律 D/p，可分段线性化、可温度相关。
5. Barlat 验证看 S11/YIELDPOT 与 PE22/PE33。
6. 损伤判据按金属（ductile/shear/Hosford-Coulomb/J-C）与复合材料（Hashin/TSAIWU/MAX STRESS）分族查证。

## 关联

- **ch012**：蠕变、混凝土、阻尼、热膨胀等材料验证第二半。
- **ch005**：cohesive 单元中的材料模型验证。
- **外部概念**：Bergström-Boyce 迟滞模型、Johnson-Cook 本构、LaRC05 判据。
