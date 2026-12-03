# Chapter 005: Element Verification / Simple load tests（2/2）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Flexure of a deep beam、Simple tests of beam kinematics、Tensile test、Simple shear、Frame elements elastic/plastic、Three-bar truss、CAXA 圆柱系列（纯弯曲/温度场/压力/孔隙压力/动力学）、Thermal-electrical elements、Hydrostatic fluid elements、Fluid link、Fluid pipe、Thermal fluid pipe、Temperature-dependent film、Pressure penetration、Gasket behavior/assembly、Cohesive elements、Coriolis loading、Pipe-soil interaction、Shear panel

## 核心要点

本章是"简单载荷"单元验证的第二半：深梁 hourglass 控制、Explicit 大应变运动学、frame 单元全载荷谱、CAXA 非对称轴对称、流体/热电/gasket/cohesive 等专用单元的基本考核。查某专用单元的基准算例或 hourglass 控制选项对比时查本章。

## 各组算例要点

### 深梁挠曲（CPE4R/C3D8R，Flanagan & Belytschko 1982 考题）
- **考核功能**：hourglass control、kinematic formulation、tied contact surfaces、MPC。
- **模型设置**：半跨 0.4、深 0.1，8×4=32 单元；E=1×10⁶、ν=0、ρ=1000；顶面瞬时压力 720000。三种网格：连续网格、共节点+MPC 钉合、surface-based tie 约束。
- **验证结论（Table 1 关键数字，峰值位移 ×10⁻²）**：relax −6.638、stiffness −6.630、combined −6.743、enhanced −6.409（2D）；3D 各 kinematic formulation（average/orthogonal/centroid）下 enhanced 均约 −6.39…−6.40。Standard enhanced −6.394 与 Explicit enhanced 高度吻合；Standard 只支持 average strain + 二阶精度。

### 梁运动学简单测试（B21/B22/B31/B32/PIPE21/PIPE31，Explicit）
- **考核功能**：梁单元变形与大转动刚体旋转的数值稳定性。
- **三步设置**：Step 1 bulk viscosity=0、smooth step 幅值施加端部位移；Step 2 解除约束自由振动；Step 3 bulk viscosity=0.06 阻尼振动。固定时间增量（基于 element-by-element 稳定增量估计）。

### 拉伸与简单剪切（Explicit 运动学验证）
- **Tensile test**（CPS3/CPE3/CAX3/C3D6/M3D3/S3R/C3D4）：E=1、ν=0、ρ=1，集中载荷使总应变达 0.01；前半步线性加载、后半步保持以确认动态振荡可忽略。
- **Simple shear**（CPE4R/CPS4R/C3D8/C3D8R/M3D4R/S4/S4R）：单单元剪切至名义剪应变 300%，密度 1.346×10⁻⁴ 使每增量约 1% 剪应变；验证大变形/大转动算法（物理上不存在此材料，纯算法验证）。

### Frame 单元（FRAME2D/FRAME3D）
- **弹性**：长 75 悬臂、5 单元，六种截面（box/circular solid/general/I-beam/hollow circular/rectangular solid）× 载荷谱：集中力、重力、全局/局部均布力、节点温度热载、横向/端部/切向流体拖曳、浮力（闭端）、横向风载及端部风力、全局/局部 foundation。static 与 linear perturbation 步均测；验证局部坐标系、温度相关材料、初始应力与初始温度。风速剖面指数取 1×10⁻⁹ 使风速近似均匀。
- **塑性**：静定系统，屈服面为塑性轴力-塑性弯矩（含扭矩）交互；用户自定义与默认广义塑力量；frame2d_pps_cload.inp（PIPE 截面三单元）、frame2d_pbs_cload.inp、frame3d_pis_cload.inp（单单元轴力+弯矩+扭矩三步）。

### 三杆桁架（T2D2/T3D2 全系 + FRAME）
E=30×10⁶，载荷 −10000；解析解：位移 −1.3711×10⁻²，杆 1/3 应力 32907、杆 2 应力 41134。全部精确。三节点桁架（如 T3D3）需 MPC 消除奇异性；FRAME 单元声明 pinned connection 后由截面力算出的应力与桁架一致（frame 单元无应力输出，只有 section forces）。

### CAXA 非对称轴对称圆柱系列（CAXA4n/8n 及 R/H 变体，n=1–4）
共性：空心圆柱，E=30×10⁶，半结构对称面 θ=0；二阶单元单/少单元即准，一阶全积分 8×12、减缩积分 16×24 网格。
- **纯弯曲**：ν=0.33；端面弯矩以非均匀面力施加，压力沿 r 与 θ 的变化由用户子程序 **DLOAD** 定义（积分点 θ 存于 COORDS(3)，以角度表示）；用 equation constraint 消刚体运动。
- **非对称温度场**：温度沿坐标线性分布，结构处于无应力状态，位移场为 r、z 二次函数；热膨胀系数 1×10⁻⁴。
- **非对称压力**：内外压随 cosθ 变化，平面应变（w=0）；二阶径向 10 单元，一阶全/减缩积分 20/40 单元；压力方程由用户子程序定义。
- **非对称孔隙压力**（CAXA8Pn/CAXA8RPn）：稳态耦合渗流-应力，常渗透系数、不可压颗粒与流体；结果与对应三维模型对比。
- **模态/瞬态动力学**（CAXA+SAXA）：100 长悬臂管（外径 1.2675、壁厚 0.2），端部正弦载荷幅值 1.0×10⁴；modal dynamic、steady-state dynamic（direct-solution 与 subspace-based）、transient dynamic 多程序交叉验证；载荷对半分到 0°/180° 面 midside 节点避免壁厚方向变形。

### 热-电单元（DC…E 全系）
1 m 导体，恒定电流密度 6.58×10⁵ A/m²（电势差或集中电流施加）；热导率 45 W/m°C、电导率 6.58×10⁶ 1/Ωm；一端 0 V/零温度梯度，另一端 0.1 V/100°C；假设电能全部转热，稳态一维解析解对比。

### 流体类单元
- **Hydrostatic fluid（F2D2/F3D3/F3D4/FAX2）**：fluid cavity 生成的不可压流体块，受压竖向压缩、水平膨胀，弹簧阻抗产生内压；二维模型因无面单元用实体元定义腔面、首步移除实体元。
- **Fluid link（FLINK+F2D2）**：两腔流体交换，一腔加压一腔恒零压；验证 bulk viscosity 与质量流率（压差、温度函数）两种定义的传输率。
- **Fluid pipe（FP2D2/FPC2D2/FP3D2/FPC3D2）**：井筒流（竖直 500 m、水平 1000 m、斜段，D=0.1 m）；层流/湍流两工况；connector 模拟两弯头，损失系数 0.64；流体 ρ=1000 kg/m³、μ=0.001 Pa·s。
- **Thermal fluid pipe**：热流管单元验证（同属管道流族）。

### 其他专用单元
- **Temperature-dependent film**（CPE3T/CPE4RT/CPS3T/CPS4RT/DC2D4/S4RT）：无限板顶面温度相关膜系数+sink 温度的瞬态传热；Standard 10 个 DC2D4，Explicit 壳单元方案用单个 S4RT。
- **Pressure penetration**：六种构型（变形体-刚面、双变形面、单/双端暴露流体压力）；E=1×10⁵、ν=0.3；接触状态变化中动态确定压力渗透区。
- **Gasket behavior**（GK 全系）：厚度方向 pressure-closure 行为与横向剪切/膜解耦，由 gasket behavior definition 的 suboptions 定义；单自由度节点单元只考虑厚度行为；验证广义应变与广义应力计算。
- **Gasket assembly**：1 mm 厚圆柱垫圈夹于两同轴管（内管 r=10–24 mm、外管 r=25–50 mm），外压 300 MPa；验证垫圈与网格的各种连接方法；厚度方向用 user-specified normal 定义。
- **Cohesive elements**（COH3D8/COH3D6/COH2D4/COHAX4）：三种本构响应——GASKET（垫圈/小胶斑）、CONTINUUM（有限厚度胶层）、TRACTION SEPARATION（零厚度胶层）；纯法向与两个纯剪切模式位移加载；材料覆盖 linear elastic、hyperelastic、hyperfoam、Mises plasticity、Drucker-Prager；结果与解析一致。输入文件命名 `lk_<单元>_<ts|co|gk>_..._<std|exp>.inp`。
- **Coriolis loading（direct-solution steady-state dynamics）**：桁架/二维/三维单元四步流程，Steps 2/4 激活 Coriolis 载荷；附加反力与相移与解析值一致；CPE4 全局+子模型验证。
- **Pipe-soil interaction（PSI24/PSI26/PSI34/PSI36）**：单 PSI 单元指定位移历史；轴向与横向竖向响应对称、竖向响应正负位移不同；另测各向同性模型、局部坐标系、温度与场变量相关属性。
- **Shear panel（SHEAR4）**：单单元 2% 名义剪应变，E=1.0×10⁷、ν=0.3；等效剪流与反力与解析解吻合。

## 常见误区

- **把 simple shear 300% 当物理实验**：该算例纯验证大应变算法，线性弹性在此应变下无物理对应。
- **三节点桁架忘记 MPC**：T3D3 类测试需 MPC 消除奇异性，否则刚阵奇异。
- **在 frame 单元上找应力输出**：frame 单元按截面属性建模，只有 section forces；应力须由轴力/面积换算。
- **Explicit 拟静态验证不用 smooth amplitude**：瞬时加载引入振荡，应用 smooth step 并验证后半步响应平稳。

## 要点速记

1. hourglass 控制选项对比的基准题是 Flanagan-Belytschko 深梁；enhanced 峰值位移约 −6.4×10⁻²。
2. CAXA 单元非均匀载荷通过 DLOAD/用户子程序定义，θ 取自 COORDS(3)。
3. 专用单元（gasket、cohesive、PSI、fluid）各有独立本构定义体系，不要用普通材料模型套。
4. cohesive 三种响应（ts/co/gk）选型决定厚度假设，验证算例命名即体现。
5. Explicit 验证惯例：单位密度/单位时间、smooth 加载、后半步保持以检查稳态。

## 关联

- **ch004**：第一半的膜/实体/梁壳基本载荷测试。
- **ch006**：Element loading options——载荷选项的系统化验证。
- **ch008**：connector 单元验证与 cohesive/流体单元同属连接类。
- **外部概念**：Flanagan-Belytschko hourglass 控制、Timoshenko 深梁理论。
