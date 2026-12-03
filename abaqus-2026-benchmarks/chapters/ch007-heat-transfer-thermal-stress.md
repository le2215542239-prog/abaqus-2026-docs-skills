# Chapter 007: Analysis Tests / Heat transfer and thermal-stress analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Convection and diffusion of a temperature pulse、Freezing of a square solid (Stefan problem)、Coupled temperature-displacement: 1-D gap conductance and radiation、Quenching of an infinite plate、Cavity radiation view factor calculations (2D/axisymmetric/3D)、Radiation analysis of a plane finned surface

## 核心要点
本章覆盖传热与热-应力 benchmark：对流-扩散输运、潜热相变（Stefan 问题）、间隙导热/辐射耦合、淬火板顺序/全耦合热应力、腔辐射 view factor 验证。查"传热单元选型、时间步准则、辐射设置、热应力耦合方式"时用本章。

## 关键概念
- **DCC 对流扩散单元**：DCC1D2/DCC2D4（无耗散控制）与 DCC1D2D/DCC2D4D（带 numerical dispersion control）；节点需给质量流率 ṁ=ρvA。
- **Peclet number**：γ=ρcvΔl/k，衡量对流相对扩散的主导程度；本章一维用 γ=20（强对流但扩散仍重要）。
- **Courant number**：C=vΔt/Δl；DCC 单元 C>1 时瞬态解不准，带耗散控制时 C=1 是稳定性上限；一维取 C=0.8，二维取 0.73。
- **潜热与 Stefan 问题**：凝固前沿温度梯度间断，固定网格最好用细密一阶单元；潜热须指定 solidus/liquidus 温度区间。
- **DELTMX**：瞬态传热自动增量的每步最大温升控制。
- **最小时间增量准则**：Δt > ρc/(6k)·Δl²，由单元尺寸与材料属性决定。
- **Cavity radiation / view factor**：单元级角系数计算，与 Howell 目录及 Siegel & Howell 解析/列表解对照。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Convection and diffusion of a temperature pulse（温度脉冲对流扩散）
- **考核对象**：DCC 单元瞬态对流-扩散精度；与 Yu & Heinrich 解析解对比。
- **一维**：域 [0,2]、流速 0.25、Gauss 脉冲；64 个 DCC1D2/DCC1D2D，γ=20、C=0.8（Δt=0.1）；另算波流出短域（0–1）情形，出流端用自然边界条件（禁导热出外、允许对流出流，输入中无需指定）。
- **二维**：1.0×0.5 矩形，25° 斜向纯对流（K=0），40×20 DCC2D4/DCC2D4D，C=0.73（Δt=0.05）。

### Freezing of a square solid（二维 Stefan 凝固）
- **考核对象**：强潜热移动边界；与 Lazaridis(1970) 数值解对比。
- **设置**：8×8 方块取 1/4；密度/比热 1.0、潜热 70.26（远超真实材料，故意严苛）、凝固点 0°、导热 1.08；solidus −0.25°、liquidus −0.15°；外边界 0.05 时间内 ramp 到 −45°（防自动增量起始步过小）；Standard 用 DS3/DS4、CPE4T/CPEG4T（粗网格，实际建议加密）；Explicit 用 CPE4RT/C3D8RT/SC8RT；自动增量限每步温升 4°；附 VUMATHT 编码演示。渐变相变可用 HETVAL 子程序。
- **结论**：粗网格下仍相当准确；温度历史围绕 Lazaridis 解振荡（间断只能在单元边界）；Explicit 与 Standard 吻合好。

### Coupled temperature-displacement: gap conductance/radiation（一维间隙耦合）
- **考核对象**：全耦合传热-应力 + 间隙导热/辐射非线性；解析解验证。
- **Case 1（开间隙）**：kg 随间隙线性变化或辐射 view factor 随间隙线性变化；求解得 θB 二次方程两解，仅 kg>0 的物理解有效。数值例：导热情形 θB=285.4°、uB=3.427×10⁻³；辐射情形 θB=222.4°、uB=3.112×10⁻³。
- **Case 2（闭间隙）**：kg=ka+kp′·p（随接触压力线性）；θB=122.6°、p=161.3（另一根 p<0 弃去）。
- **建模**：Standard 用 GAPUNIT 或 T2D2T/S4RT/S4T/S8RT 刚性面；Explicit 用 analytical/element-based rigid surface + general contact；Standard 用 full Newton。

### Quenching of an infinite plate（无限板淬火）
- **考核对象**：顺序耦合 vs 全耦合热-应力；与 Landau et al.(1960) 对比。
- **设置**：914.4 mm 厚板，表面膜系数 193.1 W/m²°C；屈服应力随温度线性下降；半厚度 10 单元（Explicit 20 单元 + mass scaling）；广义平面应变用 CPEG4I/CPEG8R（参考节点零转角 + 右边 equation constraint 等位移）或轴对称 CAX8R/CAX4I；传热用 DC2D8/DC2D4；验证异网格温度插值（CAX8R 应力模型读 DC2D4 温度场）；全耦合用 CPEG4HT/CPEG8RHT/CAX4T/CAX4RT、Explicit 用 CAX3T/CAX4RT/C3D8RT；二阶模型一律减缩积分（更便宜且应力更准）。

### Cavity radiation view factor calculations（角系数验证，2D/轴对称/3D）
- **考核对象**：单元级腔辐射角系数；对照 Howell 目录与 Siegel & Howell 解析解。
- **2D**：两无限长正对平行板 F=0.2361（Abaqus 0.2361，精确吻合）。
- **3D**：正对矩形 c=1 时 0.7370 vs 0.7374；同边垂直矩形 0.1746（精确）；不同尺寸同轴方块 0.4974（精确）；变参数（间距、每面单元数、反射次数 NR）系列展示参数影响，如 60° 夹角等宽板 NR=2 时 0.4969 vs 解析 0.5000，NR≥8 收敛到 0.4994。
- **轴对称**：平行圆盘底面 1/2/4 单元时 F=0.6853/0.6836/0.6820 vs 解析 0.6800（加密趋近）；无限长同心圆柱 8 单元/面时 0.9998/0.4999/0.4998 vs 1.0/0.5/0.5。
- **误差水平**：多数工况 4 位有效数字吻合；粗离散下角系数略偏高，加密收敛。

### Radiation analysis of a plane finned surface（鳍片表面火灾工况）
- **考核对象**：cavity radiation 工程 benchmark（Glass et al., 1989 标准热问题集）。
- **设置**：三阶段——稳态预热（内流体 100°C、环境 38°C）→ 30 min 火灾（外流体 800°C 辐射+强制对流）→ 60 min 冷却；用 radiation periodic symmetry 只建单鳍；外界用一排单元模拟、发射率 1.0、节点温度 prescribed；自然对流膜系数随温度变化（500(θw−θf)^⅓ 与 2(θs−θa)^⅓），用 FILM 用户子程序；瞬态自动增量 DELTMX=5°C，初始增量按 Δt>ρcΔl²/6k 取 10 s。
- **误差**：所有测点所有阶段 Abaqus 结果均在 Glass et al. 多程序均值的一个标准差之内（如火灾末鳍尖 649.9 vs 均值 652.2±4.9°C）。

## 常见误区
- **Courant 数超 1**：DCC 单元瞬态解失真甚至不稳定（带耗散控制时 C=1 即稳定上限）。
- **潜热不设温度区间**：凝固须在 solidus/liquidus 区间内释放潜热；区间过窄 + 粗网格导致温度振荡。
- **瞬态传热起步增量过小**：把突变边界温度改为短时间 ramp，避免自动增量卡在小步长。
- **忽略最小时间增量准则**：Δt < ρcΔl²/(6k) 时瞬态传热解出现非物理振荡。

## 要点速记
1. 对流占优传热带 numerical dispersion control（DCC…D 单元），控制 C<1。
2. 相变潜热问题用细密一阶单元，接受前沿"跳跃"式振荡。
3. 热应力优先顺序耦合（传热→应力），网格可不同（自动插值）；强耦合再用 CPE*T/CAX*T。
4. 二阶单元配减缩积分，应力更准且更省。
5. 腔辐射验证角度系数可用 Howell 目录；粗网格角系数略偏大。
6. 温度相关膜系数用 FILM 子程序。

## 关联
- **ch002**：热载荷屈曲（方板热屈曲）；**ch016**：热固结（soils）。
- **ch028**：NAFEMS T1–T4 传热 benchmark。
- **外部概念**：Stefan 问题、Peclet/Courant 数、Stefan-Boltzmann 辐射、HETVAL/FILM/VUMATHT 用户子程序。
