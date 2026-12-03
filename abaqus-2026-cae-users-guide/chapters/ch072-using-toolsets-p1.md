# Chapter 072: Using toolsets（1/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Amplitude toolset（全部幅值类型）、Analytical Field toolset（expression fields 与 mapped fields）

## 核心要点
本章讲两个跨模块 toolset：Amplitude toolset（Load module 等，定义时间/频率变化曲线）与 Analytical Field toolset（Property/Interaction/Load module，定义空间变化场——表达式场 expression fields 与映射场 mapped fields）。

## 关键概念
- **Amplitude**：载荷/边界条件等的时间或频率变化系数；CAE 中创建的幅值恒为 **relative data**（inp 中可直接写 absolute）。
- **Expression field**：用数学表达式定义空间变化参数（如压力幅值），写 inp 时求值，再乘以所设 magnitude。
- **Mapped field**：从外部数据源（point cloud 文件或 ODB 网格）映射离散标量场值；纯几何映射，无保守性物理考虑。
- **Baseline correction**：地震加速度时程积分末端位移漂移的基线校正（仅 Abaqus/Standard）。

## 操作路径
**Amplitude toolset**：主菜单 Amplitude→Create/Edit 打开 amplitude editor（顶栏显示名称与类型；数据键盘输入或从文件读；可用 Amplitude Plotter plug-in 画图）。类型：
- **Tabular**：时间点+幅值表，线性插值；**Equally spaced**：固定间隔（Fixed interval+首点时间）的幅值序列，线性插值。两者都有 **Smoothing** 参数（`Use solver default`：Standard 0.25 / Explicit 0.0；`Specify` 自输，大时间间隔建议 0.05）——仅在直接积分动力学中位移/速度 BC 需要时间导数时生效，其余忽略。都可配 **Baseline Correction**：`None / Single interval / Multiple intervals`（多区间逐行输入分界时间点）。
- **Periodic**：Fourier 级数 a=A₀+Σ[Aₙcos(nω(t−t₀))+Bₙsin(nω(t−t₀))]；输入 Circular frequency ω、Starting time t₀、Initial amplitude A₀，表中逐行给 A/B 系数。
- **Modulated**：a=(A₀+A sin(ω₁(t−t₀)))cos(ω₂(t−t₀)) 形式；输入 Initial amplitude、Amplitude A、Starting time、Circular frequency 1/2。
- **Decay**：a=A₀+A exp(−(t−t₀)/td)；输入 Initial amplitude、Amplitude、Starting time、Decay time。
- **Solution dependent**：按解相关变量算幅值（超塑性成形）；输入 Initial/Min/Max amplitude（Max 常作为结束分析的控制）。
- **Smooth step**：相邻数据点间光滑升降（三次过渡）。
- **Actuator**：co-simulation 从逻辑建模程序导入执行器幅值当前值，无需额外数据。
- **Spectrum**：response spectrum 分析用；Specification units 选 `Displacement / Velocity / Acceleration / Gravity`（Gravity 需给重力加速度值）；表输入 Magnitude、Frequency（cycles/time）、Damping（临界阻尼比）。
- **User**：用户子程序 `UAMP`（Standard）/ `VUAMP`（Explicit）。
- **PSD definition**：随机响应分析的功率谱密度频率函数；units 选 `Power / Decibel / Gravity (base motion)`（Decibel 需 Reference power；Gravity 需 Reference gravity 值）；表输入 Real/Imaginary 与 Frequency（或频段号）；可 toggle `Specify data in an external user subroutine` 用 `UPSD`。

**Expression fields**（Property/Interaction/Load module → Special→Analytical Field→Create）：
- 选坐标系类型，参数名：Rectangular/Global=`X,Y,Z`；Cylindrical=`R,Th,Z`；Spherical=`R,Th,P`（Th/P 以弧度计）。表达式由参数名+运算符构成，**大小写敏感**、按 Python 语法求值（出错抛标准 Python 错误）。
- 求值位置按区域类型：node/vertex→节点；edge→单元边中点；surface/face→面质心；cell→单元质心。最终值=magnitude×表达式值；复数幅值的实/虚部都乘；beam/shell 梯度值（如温度梯度）不受影响；分析时仍叠加 amplitude。
- 局部坐标系规则：Load module 中选实例级 datum csys（如 `Part-1-1.Datum-1`）→ 计入实例装配变换；Property module 中选 part 级 csys → 不计入。
- 求值出错（如除零）时符号不再按比例显示，可改 symbol density 换采样点。
- 支持的运算符/函数：`+ − * / %`、`1/A`、`ceil(A)`、`fabs(A)`、`floor(A)`、`fmod(A,B)`、`frexp(A)[]`、`modf(A)[]` 等（页面还列三角/对数等函数，完整清单见原文 Operations and functions）。

**Mapped fields**：
- 数据源二选一：**point cloud data file**（XYZ format：每行 `X,Y,Z,value`，空格/tab/逗号分隔，CSV 常用；Grid format：每文件一平面，首列 X、首行 Y、左上角为忽略的 dummy 值，多平面各一文件，缺值自动插值补齐）或 **ODB mesh-to-mesh mapping**（先在 Visualization 打开源 ODB 显示 undeformed contour——也可用 deformed 但映射仍从未变形网格——选好变量/步/帧，以当前 viewport 快照为源；源数据可在节点/质心/积分点；创建后源数据存入 mapped field 对象、不可再编辑源规格，只能改 default 值与 mapper controls；体积映射仅支持 nodal temperature 与 material density；mesh-based nodal 目标区须声明 surface 或 volumetric）。
- 仅标量数据；局部坐标系（rectangular/cylindrical/spherical）可简化点定义；cylindrical/spherical 数据转 Cartesian 离散值；可缩放源坐标（单位换算）。
- **Mapper Controls**：`Tolerance type`=`Relative`（默认，平均单元特征尺寸分数）/`Absolute`；`Positive normal search distance`（默认 0.05，仅 surface 目标）；`Negative normal search distance`（默认 0.15，仅 surface）；`Neighborhood search distance`（surface/volumetric 均适用；三遍映射：先插值→邻域距离加权→未映射点用 **Default unmapped field value**（默认 0）；邻域设极小可禁用距离加权）。
- 支持属性：loads（pressure、body/surface heat flux、concentration flux、surface pore fluid flow）、BC（temperature、pore pressure、acoustic pressure、electrical potential、normalized concentration、mass flow）、预定义场（nodal temperature、pore pressure、saturation、void ratio）、相互作用（concentrated/surface film、surface radiation）、density 分布、shell thickness 分布。不支持 output request frequency time points。
- 符号显示：模型须先划分网格；native mesh 缺失或映射失败时符号不按比例显示并提示。mapped 压力载荷须请求输出变量 `P`（分析时自动改名 `PDLOAD`）才能在 Visualization 可视化。
- 元素支持：常用单元（含 shell）按拓扑（形状/节点数/积分点数）支持；不支持的类别见原文列表。

## 常见误区
- **以为 CAE 幅值可用 absolute data**：toolset 创建的都是 relative。
- ** mapped field 未划网格就看符号**：看不到按比例符号。
- **指望 mapped field 保守映射**：纯几何映射，注意能量/载荷总量。
- **忘记 mapped 压力要请求 P 输出**：后处理看不到 PDLOAD。

## 要点速记
1. 地震加速度时程用 Tabular+Baseline Correction。
2. 频谱分析用 Spectrum，随机响应用 PSD definition。
3. 表达式参数名大小写敏感，柱/球坐标角度按弧度。
4. mapped field 目标映射失败先查 tolerance 与元素类型。
5. 创建 mesh-to-mesh 映射前先在源 ODB 摆好 viewport 快照。

## 关联
- **ch073**：mapped field 创建步骤与搜索控制细节、attachment points
- **ch059**：midsurface 厚度赋值
- **外部概念**：UAMP/VUAMP/UPSD、baseline correction、PDLOAD
