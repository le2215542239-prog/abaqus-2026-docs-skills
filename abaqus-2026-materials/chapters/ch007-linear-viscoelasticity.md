# Chapter 007: Elastic Mechanical Properties / Linear Viscoelasticity

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Time Domain Viscoelasticity、Frequency Domain Viscoelasticity、Structural Relaxation in Glass

## 核心要点
线性黏弹性的两大域：时域（Prony 级数、蠕变/松弛/频变试验标定、TRS 温度移位）与频域（储能/损耗模量、稳态谐响应）；外加玻璃结构松弛的 TNM 模型。聚合物、橡胶、玻璃的时间/频率相关耗散建模时查阅。

## 关键概念
- **时域黏弹性**：应力为松弛模量的遗传积分；假定"长期弹性"（常应变下应力趋于定值）。各向同性时剪切与体积行为独立；大应变基于 Kirchhoff 应力与 standard-push-forward 变换，无量纲松弛函数与变形幅值无关（仍为线性黏弹性）。
- **Prony 级数**：g_R(t)=1−Σḡᵢ(1−e^(−t/τᵢ))；项数不限；仅一个模量有该松弛时间时另一项留空/置零。hyperfoam 组合时 ḡᵢ=k̄ᵢ 必须相等；耦合牵引-分离弹性法向/剪切松弛数据必须相同。
- **非各向同性黏弹性**：仅 Standard、仅小应变、仅横观各向同性与正交；须为全部独立弹性常数指定松弛参数；各分量共享同一组 τᵢ。
- **TRS 温度效应**：reduced time ξ 经移位函数 A(θ) 引入；移位函数四种：WLF、Arrhenius（半结晶聚合物）、表格（log10 A 随温度/场变量）、用户子程序 `UTRS`/`VUTRS`。
- **瞬时 vs 长期模量**：仅定义方式差异，不影响解；长期模量定义的瞬时模量由程序换算。
- **频域黏弹性**：稳态小幅谐振；储能模量 Gₛ、损耗模量 Gₗ；相位滞后 δ，tanδ=Gₗ/Gₛ；定义方式三种：power law、表格（给 g*、k* 实虚部，ω=2πf，f 以 cycles/time）、Prony 级数经 Fourier 变换。大应变假定频率部分不受预应变影响（应变-频率分离）。
- **TNM 玻璃结构松弛**： fictive temperature θf 描述结构状态；热应变需玻璃态 αg 与液态 αl 两个膨胀系数；响应函数 M(t)=ΣCᵢe^(−t/τᵢ)，ΣCᵢ=1；移位函数含激活能 E₀ 与混合参数 χ；fictive temperature 按 Markovsky-Soules 算法递推。

## 命令与 API
- 时域参数输入四法：直接 Prony 参数 / 蠕变试验数据（经卷积积分转松弛后拟合）/ 松弛试验数据 / 频变储能损耗模量数据；剪切与体积数据可分别拟合后合并，或联合一次拟合。
- 输出变量：`CE`（等效蠕变应变=总应变−瞬时弹性应变，Standard）；`CENER`（黏性耗散）、`SENER`。
- `UTRS` / `VUTRS`：自定义移位函数（Standard/Explicit）。
- TNM 输入：glassy 态 `*EXPANSION`（αg）+ liquid 态膨胀系数选项 + 参考温度 θ₀（系数不随温度/场变量时不必给）。

## 参考表

| 分析过程 | 黏弹响应 |
| --- | --- |
| static | 始终忽略（瞬时弹性解） |
| 耦合温度-位移/热电结构/soils consolidation | 可声明该步无蠕变/黏弹（按瞬时弹性） |
| static / steady-state transport（Standard） | 可直接求 long-term 完全松弛解 |
| frequency domain procedure | 时域黏弹定义被忽略，用瞬时模量；频域定义生效 |
| TNM 结构松弛 | 仅 quasi-static、耦合温度-位移、直接积分隐式动力中计及时间效应 |

## 常见误区
- **频域分析里指望时域 Prony 定义**：被忽略；稳态动力学须用频域黏弹性定义。
- **hyperfoam 或耦合牵引-分离给不等的剪切/体积松弛系数**：报错。
- **Explicit 大应变黏弹解读 CENER**：Explicit 不算黏性耗散，CENER=0，耗散并入 SENER——解释应变能须小心。
- **Standard 非各向同性黏弹用于壳/膜/平面应力**：仅支持三维、平面应变、轴对称连续体单元。
- **黏弹性与任何塑性模型组合**：不允许。
- **稳态传输分析直接解读 SENER/ALLIE 等**：耗散按每转计，单位混杂，相关能量量无明确物理意义。

## 要点速记
1. 小应变配线弹性、大应变配 hyperelastic/hyperfoam；各向异性弹性+各向同性黏弹在 Explicit 也可用。
2. 剪切/体积松弛是否独立取决于弹性定义是否解耦——解耦则分别给，耦合则必须相同。
3. 温度效应统一用 reduced time + 移位函数；WLF 用于一般聚合物，Arrhenius 用于半结晶聚合物。
4. 标定优先用覆盖关切时间/频率范围的多种试验数据；CAE 可自动评估黏弹材料响应。
5. 玻璃退火/钢化问题用 TNM：两个热膨胀系数（glassy/liquid）+ Cᵢ、τᵢ、E₀、χ。
6. Mullins 组合时软化施加于长期行为；长期模量定义则瞬时 m 参数由换算得到。

## 关联
- **ch005**：大应变瞬时响应的 hyperelastic/hyperfoam 定义。
- **ch006**：Mullins 效应与黏弹性组合规则。
- **ch008**：非线性黏弹性（PRF、hysteresis）。
- **ch021**：Material damping（频域结构阻尼的另一途径）。
- **外部概念**：thermorheologically simple (TRS)、fictive temperature、steady-state transport。
