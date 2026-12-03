# Chapter 025: Material Tests / Elasticity

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：粘弹性杆/板、粘塑性桁架、橡胶试验数据拟合、泡沫数据拟合、橡胶单轴拉伸、动脉层各向异性超弹性

## 核心要点
本章考核弹性类材料模型：粘弹性（Prony 级数、WLF 时温移位）、粘塑性、超弹性（polynomial/neo-Hookean/Mooney-Rivlin/Yeoh/Ogden/Arruda-Boyce/Van der Waals/Marlow）、hyperfoam 泡沫与各向异性 Holzapfel-Gasser-Ogden 模型，重点是试验数据拟合流程与模型选型结论。标定橡胶/泡沫/生物组织材料时查阅。

## 关键概念
- **超弹性应变能势族**：polynomial（$N$ 阶；$N{=}1$ 即 Mooney-Rivlin）、reduced polynomial（去掉第二不变量依赖；$N{=}1$ neo-Hookean、$N{=}3$ Yeoh）、Ogden（指数可取任意实数，最灵活）、Arruda-Boyce（eight-chain）、Van der Waals（Kilian）、Marlow（直接由试验数据定义偏量部分）。$\mu_i$/$C_{ij}$ 描剪切行为，$D_i$/$D$ 引入压缩性。
- **拟合流程**：做试验 → Abaqus 最小二乘拟合常数（polynomial 线性最小二乘；Ogden/AB/VdW 用 Twizell–Ogden 型非线性最小二乘）→ Drucker 稳定性检查（切线刚度须正定，输入处理器会对失稳应变状态发警告）→ 单单元验证（C3D8RH）→ 有限元分析。
- **Drucker stability criterion**：$d\tau:d\varepsilon>0$；失稳会导致结果发散（如 polynomial $N{=}2$ 单轴拉伸名义应变约 440% 处失稳）。
- **WLF 时温移位**：$\log A=-C_1(\theta-\theta_0)/(C_2+(\theta-\theta_0))$；$\theta\le\theta_0-C_2$ 时材料退化为弹性；可用用户子程序 **UTRS**（Standard）/**VUTRS**（Explicit）自定义移位函数。
- **hyperfoam 参数关系**：$\mu_0=\sum\mu_i$；$K_0=\sum 2\mu_i(1/3+\beta_i)$；$\beta_i=\nu_i/(1-2\nu_i)$；指定 POISSON 参数时 $\beta_i$ 直接由有效 Poisson 比算出。
- **Poynting effect**：泡沫简单剪切时产生垂直剪切方向的横向拉应力，剪切试验数据应包含它。
- **HGO 模型分散参数 κ**：κ=0 纤维完全取向；κ=1/3 随机分布（各向同性）；例中取 0.226。

## 模型设置与对比结论
- **粘弹性杆恒轴载**：瞬时/长期端部位移与 Poisson 比有精确解并与 Abaqus 吻合；应力-时间全过程解由本构积分方程反演（Pipkin 关系+微分方程）给出；载荷控制与位移控制的有效时间常数差 10 倍；Abaqus 结果与精确解吻合良好，减小每步蠕变应变增量容差可更贴近；频域数据自动转 Prony 级数，与时域数据结果一致；大/小应变结果差别可忽略。
- **粘弹性板瞬态热载（Collingwood et al.）**：Standard 顺序热-应力（DC2D8→CPE8R），Explicit 耦合（CPE3T/CPE4RT）；传热最小可用时间增量 $\Delta t>\rho c\,\Delta l^2/(6k)$（网格最小时为 4.17e-4 s），过小会虚假振荡；1 s 温度与 Carslaw–Yeager 精确解对比（Standard 因步长偏大精度有限，如 X/L=0.5 处 89.9 vs 精确 92.2；Explicit 92.3）；稳态应力 −0.0138 MPa、应变 2.99e-3，与以长期模量 $E_L=6.83$ MPa、$\nu_L=0.4984$ 的弹性解一致；加 WLF 移位后达平衡时间显著缩短。
- **粘塑性桁架**：与四阶 Runge-Kutta 精确解及 Symonds–Ting 刚-粘塑性解对比；固定步长分三段（2.5/10/25 µs）；首个半周期应力峰值达静屈服 2.38 倍、耗散约 99% 初始动能；最终塑性应变 6.59%（Symonds–Ting 估计 6.75%）；末端出现小相位误差；平面应力单元与桁架单元结果一致。
- **橡胶拟合（Treloar 数据）**：三类试验数据同时拟合——Ogden $N{=}3$ 最佳，VdW 次之，AB 与 Yeoh 也够准；Mooney-Rivlin 只一阶近似、$N{=}2$ 有局部失稳。仅单轴数据时结论反转：VdW/AB/Marlow 明显优于 Ogden；polynomial 去掉第二不变量依赖后大幅改善；Yeoh 对未测量模式也给良好三阶近似、无失稳；neo-Hookean 是良好一阶近似。工程结论：数据不全时优先 reduced polynomial / AB / VdW，Ogden 无法屏蔽第二不变量依赖。Marlow 对有数据的变形模式精确再现。
- **泡沫拟合**：单轴压缩+简单剪切数据拟合 N=2/N=3 hyperfoam；N=3 在五种变形模式下 Drucker 失稳，N=2 全通过；压缩拟合准至 80% 应变、剪切准至约 50%；仅用压缩数据时剪切行为差（压缩数据无法表征剪切中的拉伸方向）；压缩主导应用可只用单轴压缩数据。有效 Poisson 比为零（无侧向位移）。
- **橡胶单轴拉伸（hypertest）**：单 cube 拉至 600% 应变（polynomial N=2 因约 440% 处失稳改 400%）；六种势函数对照。
- **动脉外膜各向异性（Gasser–Holzapfel–Ogden 2006）**：10×3×0.5 mm 条带，轴向/环向/15° 斜切三种；两族胶原纤维对称分布、平均取向 49.98°、κ=0.226（对照 κ=0）；Standard 用 C3D8H（不可压缩 hybrid），Explicit 无不可压缩约束机制须引入少量压缩性并用 C3D8R、smooth step 幅值+双精度保准静态；1/8 对称网格 20×10×2、全模型 40×20×4；纤维分散显著影响软组织力学响应。

## 常见误区
- **只用单轴数据拟合 Ogden/一般 polynomial**：未测量模式（等双轴、平面）可严重失真甚至失稳。
- **忽略 Drucker 警告继续分析**：失稳应变区间内结果不可信。
- **Explicit 模拟不可压缩橡胶**：必须引入少量压缩性（C3D8R），并用 smooth step 防惯性效应。
- **传热瞬态步长小于 $\rho c\Delta l^2/(6k)$**：引发虚假温度振荡。
- **泡沫只拟合压缩数据去算剪切**：剪切含拉伸方向，必须用剪切数据。

## 要点速记
1. 数据齐全用 Ogden；数据有限用 Yeoh/Arruda-Boyce/Van der Waals/Marlow。
2. 拟合后必查 Drucker 稳定性警告。
3. 用单个 C3D8RH 单元先验证各变形模式再建真模型。
4. 粘弹性热问题用 WLF 移位并遵守最小时间增量准则。
5. 生物软组织用 HGO 模型并通过 κ 表征纤维分散。
6. 泡沫压缩主导问题可用单轴压缩数据，剪切问题不行。

## 关联
- **ch020**：Cook 膜（neo-Hookean hybrid 单元）。
- **ch024**：Ogden 充液囊。
- **ch026**：塑性/蠕变与 crushable foam。
- **外部概念**：Treloar 橡胶经典数据、时温等效原理、Poynting 效应。
