# Chapter 005: Analysis Tests / Mode-based dynamic analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Free vibrations of a spherical shell、Eigenvalue analysis of a beam under various end constraints and loadings、Vibration of a cable under tension、Free and forced vibrations with damping、Verification of Rayleigh damping options、Eigenvalue analysis of a cantilever plate、Vibration of a rotating cantilever plate、Response spectrum analysis of a simply supported beam、Linear analysis of a rod under dynamic loading、Random response to jet noise excitation、Random response of a cantilever subjected to base motion、Double cantilever subjected to multiple base motions、Analysis of a cantilever subject to earthquake motion、Residual modes for modal response analysis

## 核心要点
本章覆盖基于模态的线性动力 benchmark：频率提取（eigenvalue）、modal dynamic、response spectrum、steady-state dynamic、random response、residual modes。查"频率精度、模态叠加法误差来源、谱分析组合方法、随机响应设置"时用本章。

## 关键概念
- **Eigenvector normalization**：默认最大位移分量归一（符号跨平台一致），或按广义质量归一（符号可能随求解器/平台变）；物理量叠加结果与归一化无关。
- **Modal participation factor / generalized mass / effective mass**：每模态的三个派生量，用于判断模态对载荷的参与程度。
- **Modal dynamic**：广义坐标对线性分段输入精确积分——只要模态足够，结果即"精确"。
- **Response spectrum**：峰值响应估计；组合方法 ABS（恒保守）、SRSS、ten-percent、CQC、NRL。
- **Steady-state dynamic**：频域响应幅值/相位；modal damping 与 structural damping 在固有频率附近差异显著。
- **Random response**：PSD 输入 → PSD/RMS 输出；moving noise 相关定义或用 UPSD/UCORR 子程序自定义交叉谱。
- **Residual modes**：把截断模态的静态残余柔度作为附加基向量，提高模态叠加精度。
- **Base motion / secondary base**：多支点激励时在 frequency 步声明 secondary base，各支座可独立激励（可带时移）。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Free vibrations of a spherical shell（球壳自由振动）
- **考核对象**：全部壳单元的频率精度 + 重根特征值算法（球对称使每个 n 有 2n+1 个同频模态）。
- **设置**：t/R=1/100 与 1/20；SAX1/SAX2（80 节点环向）、SAXA1n/SAXA2n、通用壳整球模型；为取到 n=3 需算 18 个特征值，n=9 需 100+（测试限定 20 个）。
- **误差**：薄壳低阶模态与膜理论吻合好；二阶单元 n=2 前五个值几乎精确；一阶单元（除 S3R）前五特征值误差 <2%，S3R 约 5%；膜理论对高阶/厚壳失效（n=9, t/R=0.05 明显偏离，与 Kalnins 一致）；一阶三角单元因方向性同 n 特征值离散更大。

### Eigenvalue analysis of a beam（梁特征值）
- **考核对象**：预应力（几何非线性初始应力矩阵）、间隙开闭、弹簧支座、equation constraint 分段梁下的频率。
- **设置**：127 mm 圆截面梁，10×B23；预拉力 4448 N / 44482 N。
- **误差**：三阶频率与 Timoshenko 精确解吻合到 0.1% 量级（如简支 596.1/2384.6/5367.6 Hz vs 596.1/2384.3/5364.7）；预应力提高频率；间隙闭合=简支端（931.2 Hz 系列）；方程约束分段梁结果相同。

### Eigenvalue analysis of a cantilever plate（悬臂板）
- 宽厚比 100:1 薄板，2×4/5×10/10×20 网格 × 9 种壳单元；二阶单元（S9R5/STRI65/S8R5/S8R）2×4 网格前四阶频率即收敛；S3R 常弯曲应变需细网格；同自由度下二阶单元高阶模态更准。

### Vibration of a rotating cantilever plate（旋转板振动）
- **考核对象**：离心力初始应力刚化 + load stiffness（软化）效应。
- **设置**：328×28×3 mm 钢板装在 R=150 mm 轮上；Case A 振型面含转轴（无 load stiffness），Case B 垂直（load stiffness 显著，频率明显更低）；转速 25/50/75 rev/s 分步加载（*DLOAD 的 CENT / CENTRIF 类型，差异可忽略；CENTRIF 一阶单元用集中质量、二阶用一致质量，CENT 恒一致质量）；须开几何非线性。附 substructure preload 演示：加载后生成含 load stiffness 的子结构。
- **结论**：与 Rayleigh quotient 解（Lindberg, 1986）非常接近。

### Verification of Rayleigh damping options（瑞利阻尼）
- 单自由度系统验证直接积分与模态叠加的 Rayleigh damping（c=αm+βk）；由对数衰减率反算阻尼比与精确解对比；固定步 0.01 s（每周期 25 步）；模态法积分器精确故结果精确，直接积分亦相当准确。

### Cantilever subject to earthquake motion（地震悬臂柱）
- **考核对象**：El Centro N-S 地震下 modal dynamic vs 直接积分 vs response spectrum；含 baseline correction（分段二次修正加速度记录使均方速度最小）。
- **设置**：10×B23（前六阶至 60 Hz，四阶误差约 0.1%）；精确基准解由 cantilever_exact.f 给出（六阶模态位移精度 0.01%）；直接积分用 Hilber-Hughes α=0.0（梯形规则，无数值阻尼但有相位误差），固定步 0.01 s。
- **误差**：modal dynamic 与基准完全一致；直接积分 10 s 后一阶模态相位误差约 4%、二阶 46%、其余 >100%——加速度迹线严重失真；要六阶模态 10 s 后相位误差 <5%，步长需 ~10⁻⁵ s。
- **Response spectrum**：精确峰值位移 59.2 mm、速度 0.508 m/s。位移谱：ABS 高估位移 14%/速度 28%；SRSS 低估位移 3%/速度 22%。速度谱：ABS 高估位移 20%；SRSS 高估位移 4%。模态分离良好时 SRSS=ten-percent=CQC，NRL≈ABS。

### Response spectrum of a simply supported beam
- Biggs(1964) 双支座 +g→−g 0.1 s 线性斜坡加速度；谱表：5 Hz→2.0g、6 Hz→1.667g、6.098→1.640g、7 Hz→1.429g、8 Hz→1.453g；演示加速度/速度/位移三种谱输入（换算 a=ωv=ω²u）。

### Linear analysis of a rod（杆线性动力全过程验证）
- **考核对象**：四种线性动力过程全验证。3 自由度 T3D2 杆（L=30、A=2、ρ=1/90、E=5），固有频率 0.1748/0.4775/0.6522 Hz。
- 工况：突加端部载荷（10% 临界阻尼）、基底加速度（base motion）、response spectrum（位移谱+SRSS）、steady-state（0.01–10 Hz 扫频，另加 10% structural damping 对照——固有频率附近与 modal damping 差异显著）、random response（不相关白噪声，PSD 输出）。
- **结论**：所有工况 Abaqus 结果与精确解一致；附 Lanczos/subspace 求解器与两种归一化组合的对照输入文件。

### Random response to jet noise（喷气噪声随机响应）
- **考核对象**：random response + moving noise 相关定义；Olson(1972) 五跨连续梁。
- **设置**：每跨 4×B23；白噪声 S0=1.0、波速 c0=6.0；节点等载 0.25；每模态 1% 临界阻尼；另用 UPSD/UCORR 子程序自定义 21 个复频函数与相关矩阵。
- **结论**：前 15 阶频率与 Olson 精确值吻合；两种加载方式结果在数值精度内相同；各节点 RMS 位移/转角与 Olson 良好一致（位移差约 3–6%）。

### Random response cantilever / Multiple base motions / Residual modes
- **Random base motion**：前 10 阶频率与 Johnsen & Dey(1978) 差 <0.1%；高频近固端差异源于 B23 内部轴向自由度产生的轴向模态，加密可消除。
- **Multiple base motions**：双悬臂桥模型（20×B23，El Centro 记录）；三种 base 组织：无 secondary base、一端 secondary（NODE21）、两端均 secondary；验证等时/时移激励；与隐式动力对照。
- **Residual modes**：4 质量 5 弹簧系统（频率 10.155/20.222/28.258/34.963 Hz），3 Hz 谐激励，加入对应载荷的单个 residual mode 与 0.02 模态阻尼，验证稳态精度。

### Free and forced vibrations with damping / Vibration of a cable under tension
- 阻尼自由/受迫振动与张力索振动为补充验证算例（提取内容较短，详见原页面）。

## 常见误区
- **模态截断未检查**：modal dynamic 精度完全取决于所取模态数；唯一可靠方法是加模态重算对比。
- **直接积分大步长算长时程**：梯形规则相位误差随 Δt/T 增长，高阶模态长时程响应完全失真（0.01 s 步长下二阶以上 10 s 后误差 >46%）。
- **modal damping 与 structural damping 混用**：共振频率附近两者结果差异显著。
- **误读广义坐标符号**：质量归一化下特征向量符号可随平台变化，勿直接比较广义坐标，比较物理叠加量。

## 要点速记
1. 地震时程首选 modal dynamic（广义坐标精确积分）；模态取到关心的最高频率（通常 33 Hz）以上。
2. 直接积分固定步长要按最高阶参与模态的相位误差核算。
3. Response spectrum 只给峰值估计：ABS 恒保守，SRSS 可低估；模态分离好时用 SRSS。
4. 旋转机械振动须开几何非线性以计入离心初始应力与 load stiffness。
5. 随机响应用 moving noise 或 UPSD/UCORR 定义交叉谱；网格离散化引入节点距量化误差。
6. 截断误差大时在频率步加 residual modes。

## 关联
- **ch004**：直接积分动力 benchmark（Hilber-Hughes 算子、能量平衡）。
- **ch003**：特征值屈曲与频率提取共用 eigensolver。
- **外部概念**：Lanczos / subspace iteration 求解器；SRSS/CQC/NRL 组合规则；Rayleigh 阻尼 α/β 标定。
