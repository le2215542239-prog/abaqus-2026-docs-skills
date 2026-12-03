# Chapter 013: Analysis Tests / Adaptivity analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Indentation with different materials、Wave propagation with different materials、Adaptivity patch test with different materials、Wave propagation in a shock tube、Propagation of a compaction wave in a shock tube、Advection in a rotating frame、Water sloshing in a pitching tank

## 核心要点
本章覆盖 Abaqus/Explicit ALE adaptive meshing benchmark：多材料压痕、波传播、patch test、激波管、旋转坐标系平流、水箱晃荡。查"ALE 域定义、平流算法、网格约束、频率/扫掠参数对精度的影响"时用本章。

## 关键概念
- **Adaptive mesh domain**：ALE 重划分区域；域间界面保持 Lagrangian（阻止材料混合），单域则允许自由混合（传统 Eulerian 风格）。
- **Adaptive meshing frequency**：默认每 10 增量一次；激波等强材料流动问题改为 1。
- **Mesh sweeps**：每次重划分的扫掠数；网格滞后可用更多 sweep 或更高频率减小。
- **保持网格空间固定**：对每节点加 spatial adaptive mesh constraint，或基于上一增量末节点位置做重划分（均匀网格无边界变形时等效固定网格——Eulerian 域默认行为）。
- **Momentum advection 方法**：默认 element center projection；波传播问题推荐 half-index shift（色散特性略优）。
- **Eulerian boundary**：材料可进出域的边界。

## 各算例要点（考核对象 → 模型设置 → 对比结论）

### Indentation with different materials（多材料压痕）
- **考核对象**：ALE 在 11 种材料模型下的稳健性：hyperelasticity、hyperelastic+viscoelasticity、hyperfoam、Hill plasticity、Mises plasticity、rate-dependent Mises、Drucker-Prager、Drucker-Prager cap、crushable foam、low-density foam、porous metal plasticity。
- **设置**：轴对称 blank（R=600 mm、H=300 mm，CAX4R）+ 解析刚性冲头，Coulomb μ=0.1；最大压入深度 250 mm；率相关材料动态压入（ramped velocity 最大 2000 mm/s），率无关材料准静态（smooth-step amplitude）。

### Wave propagation with different materials（多材料波传播）
- **考核对象**：平流算法对短波（波长仅约 10 单元，扩散/色散最敏感）的精度；杆初速 57.14 m/s，第一步 hat 形速度脉冲生波，第二步恒速传播。
- **设置**：两技术对比——纯 Lagrangian vs 第二步转 Eulerian（ALE 域含全杆，两端 Eulerian 边界 + 网格约束固定）；momentum advection 从默认 element center projection 改为 **half-index shift**（波传播更准）；三种几何（平面应变/轴对称/三维 27.6×0.575 m 杆）× 四种材料（水 EOS、Mooney-Rivlin 橡胶、低密度泡沫、Mises 钢）；脉冲最大速度：水 492、橡胶 28、钢 250 m/s（Mach 0.3/0.12/0.035）。

### Adaptivity patch test（多材料 patch 测试）
- **考核对象**：初始畸变网格（4 m 方块 CPE4R/CPS4R、4 m 立方体 C3D8R）在 10 种材料下的重划分与变量重映射精度。
- **设置**：第一步纯 Lagrangian（底边线性变化位移、smooth-step）；第二步定义 ALE 域、每增量重划分——少数增量内消除畸变；**精确的 advection 算法保证重划分前后解变量分布基本不变**（patch test 判据）。

### Wave propagation in a shock tube（激波管）
- **考核对象**：polytropic 气体隔膜破裂激波；三种技术对比：纯 Lagrangian、双 ALE 域（界面 Lagrangian、两室气体不混合）、单 ALE 域（Eulerian 风格、自由混合）。
- **设置**：CPE4R，气体体积 20×0.333×1；ideal gas EOS（气体常数 0.2、cv=0.3）；A/B 室密度比 2:1（0.2/0.1）、初温 0.6；外壁全对称边界；算到 t=10 s；ALE 频率改 1（默认 10 不足以应对激波大流量穿网格）。
- **结论**：一维问题三种方法均可；**多维可压缩气体激波几乎必须用单域 Eulerian 方式**（高能气体膨胀穿流太大）。

### Propagation of a compaction wave in a shock tube（砂土压实波）
- 与激波管同构，介质换成砂：EOS 模型（固相 Mie-Grüneisen：ρs=2070 kg/m³、c0=1480 m/s、s=1.93、Γ0=0.880；压实参数 600 m/s、初始孔隙率 0.049758、压实压力 6.5 MPa）；左室全压实砂 423 MPa，右室 virgin 部分饱和；隔膜移除后压实波右进、稀疏波左回，右室砂永久塑性压实；同样三技术对比，ALE 频率 1。

### Advection in a rotating frame（旋转坐标系平流）
- **考核对象**：以绝热温度为标量验证平流守恒性。两互补工况：①网格固定、材料旋转（1256.64 rad/s，0.005 s 转 360°；Eulerian 边界 + 约束固定网格；正确平流下角动量守恒→角速度恒定）；②材料固定、网格旋转（边界节点 amplitude 曲线驱动，每 10 增量重划分、5 sweeps；内部节点故意允许滞后以考验几何复杂网格的平流）。
- **设置**：2×2 m 域、80×80 CPS4R；初始温度峰 1.0 位于 (−0.5, 0)；tracer particles 监测材料运动与温度；弹性区小变形保证温度场不变。

### Water sloshing in a pitching tank（水箱晃荡）
- **考核对象**：自由表面晃荡的 ALE 长时程能力（算 14 s，还可更远）。
- **设置**：水箱 90×80×60 cm、水深 60 cm、初始倾角 0.8°，绕水面中点按正弦俯仰；水 CPE4R、箱 R2D2、无摩擦接触；重力 + geostatic 初始应力平衡自重；忽略表面张力。
- **水建模要点**：Newtonian 粘性剪切 + 线性 EOS 体积响应；bulk modulus 作为不可压缩约束的罚参数——非受限问题可比真实值低 2–3 个数量级；剪切粘度取"等效剪切模量×预期稳定时间增量"量级，保持偏应力比压力低若干数量级；定义剪切模型后 hourglass 力按剪切刚度计算，极低/零剪切强度流体默认 hourglass 参数不足，须加大 hourglass scaling factor。

## 常见误区
- **激波/大流量问题用默认重划分频率 10**：材料穿网格太快，须改 frequency=1。
- **波传播用默认 momentum advection**：element center projection 色散略差；短波问题换 half-index shift。
- **双域 ALE 用于多维气体激波**：域间 Lagrangian 界面阻止混合，多维问题须单域。
- **无粘性流体默认 hourglass 控制**：零剪切强度使默认 hourglass 力不足，必须提高 scaling factor。
- **把水当真实高体积模量建模**：非受限晃荡中过高 bulk modulus 浪费稳定步长；低 2–3 个数量级仍表现不可压缩。

## 要点速记
1. ALE 三选一：纯 Lagrangian、多域（不混合）、单域（Eulerian 式混合）。
2. 强流动穿网格时 frequency=1；网格滞后加 sweep 或提频率。
3. 固定网格用 Eulerian 边界 + 约束或"回到上一增量位置"控制。
4. 波传播动量平流选 half-index shift。
5. patch test 判据：重划分前后解变量分布不变。
6. 流体晃荡：EOS 罚体积模量 + 小剪切粘度 + 加大 hourglass scaling。

## 关联
- **ch004**：铜杆冲击的 Eulerian/ALE 变体；**ch008**：Eulerian 分析（CEL）。
- **ch026**：本章涉及的塑性/泡沫材料模型细节。
- **外部概念**：ALE 描述、平流（advection）算法、激波管 Riemann 问题、Mie-Grüneisen 压实模型。
