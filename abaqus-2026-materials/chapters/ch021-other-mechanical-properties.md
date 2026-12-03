# Chapter 021: Other Material Properties / Mechanical Properties

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Fatigue Crack Growth Laws for Linear Elastic Materials；Material Damping；Thermal Expansion；Field Expansion；Pore Fluid Pressure；Viscosity；CZone Crush Stress

## 核心要点
本章汇总七类"其他"力学材料属性：线弹性材料疲劳裂纹扩展律（Paris）、材料阻尼（Rayleigh/带限/结构阻尼）、热膨胀、场变量膨胀、孔隙流体压力、粘性模型、CZone 压溃应力。做断裂疲劳、振动阻尼、热-力耦合或非牛顿流体时查阅。

## 关键概念
- **Paris 定律**：da/dN 与相对能量释放率 ΔG（或等效应力强度因子幅 ΔK）的幂律；Paris 区间由下阈 G_th（默认 G_c/100）与上限 G_pl（默认 G_c/2）界定；混合模式等效 G 用 **BK law**、**power law**（Wu-Reuter 1965）或 **Reeder law**（仅 3D，η_II=η_III 时退化为 BK）合成。起始准则 N₀ 由 c₁、c₂ 常数给出；可自定义 `UMIXMODEFATIGUE`。XFEM 仅一阶实体与二阶四面体可作 enriched 单元；自适应重划分子域仅二阶四面体。
- **Rayleigh 阻尼**：C = αM + βK；α（1/time）阻尼低频、β（time）阻尼高频；β 实际以"阻尼应力 = βD·应变率"实现（D 为当前弹性刚度），不进应力输出。Abaqus/Explicit 稳定时间增量随最高模态阻尼比增大而锐减——刚度比例阻尼影响远大于质量比例（示例：最低模态 1% 刚度阻尼使 Δt 缩 20 倍）。**带限阻尼（band-limited）**在截止频率 ω₁–ω₂ 内近似均匀阻尼比，但显著提高动刚度与固有频率，建议低阻尼比。**结构阻尼**力 ∝ 位移且与速度反向（90° 相位差），仅适合频域；模拟摩擦型耗散。
- **热膨胀**：secant（总）形式 ε_th = α(θ)(θ−θ⁰) − α(θᴵ)(θᴵ−θ⁰)，参考温度 θ⁰ 保证初始无热应变；Abaqus/Standard 另支持 tangent（切线）形式用于固化等不可逆过程，但结果依赖历史与时间增量（一般建议 secant；Abaqus/Explicit 仅 secant）。可各向同性/横观各向同性/正交/全各向异性；孔隙流体仅各向同性；`UEXPAN`/`VUEXPAN` 自定义；tangent 形式不能用于短纤维复合材料、孔隙流体与 TNM 模型。微分数据须按参考温度积分转换为总形式。
- **场膨胀（field expansion）**：与热膨胀同构，但由预定义场变量 n 驱动（仅 Abaqus/Standard）；超弹性/泡沫仅允许各向同性；输出 `FVE`/`FVEn`/`FVEFL`（孔隙流体，上限各 50 个）。约束场膨胀会产生显著应力与应变能，边界条件须谨慎避免过约束。
- **孔隙流体压力**：顺序耦合工作流——外部软件算孔压场，应力分析中作预定义场读入；总应力 = 有效应力 + 孔压项。Abaqus/Standard 静力可考虑固体颗粒可压缩性（见 Porous Bulk Moduli）；Abaqus/Explicit 假设颗粒不可压。
- **粘性**：τ = η γ̇；牛顿流体 η=η(T)；非牛顿 η=η(T, γ̇)。Abaqus/Explicit：power law、Carreau-Yasuda、Cross、Herschel-Bulkley、Powell-Eyring、Ellis-Meter、tabular、`VUVISCOSITY`；Abaqus/Standard（流体管/管连接单元）：Newtonian、power law、Herschel-Bulkley、Bingham plastic（n=1 特例）。n<1 剪切变稀，n>1 剪切增稠。
- **CZone 压溃应力**：压溃界面接触压力上限，不影响积分点本构；可为常数、随局部 x 与接触法向夹角变化、随场变量变化、随压溃前沿速度缩放（查表，不外推）。

## 命令与 API
| 属性 | keyword / 子程序 |
|---|---|
| 疲劳裂纹扩展 | Paris 起始 + 扩展准则；`UMIXMODEFATIGUE` 自定义 |
| Rayleigh 阻尼 | 材料定义中给 α、β；均可为温度/场变量表函数 |
| 带限阻尼 | 目标阻尼比 + ω₁/ω₂ 截止频率（Explicit 及 Standard 隐式动力） |
| 热膨胀 | `*EXPANSION`（type=ISO/ORTHO/ANISO，secant/tangent）；`UEXPAN` / `VUEXPAN` |
| 场膨胀 | UEXPAN 可在同一材料中多次使用（热+多场膨胀并存） |
| 粘性 | 上表模型；`VUVISCOSITY`（Explicit） |

## 参考表
疲劳输出：XFEM 用 `CYCLEINIXFEM`/`CYCLEXFEM`/`ENRRTXFEM`；界面路径用 `CSDMG`、`BDSTAT`（1 粘合→0 脱粘）、`CYCLE`、`CRKLENGTH`、`ENRRT`。

## 常见误区
- **刚度比例阻尼过大**：β 应 ≤ 无阻尼初始稳定时间增量量级，否则 Explicit 稳定时间增量暴跌；低频阻尼优先用 α。
- **带限阻尼当作"免费"均匀阻尼**：它显著抬高固有频率（示例：阻尼比 0.1 时频率最多+1.65%），能量耗散输出含储能成分、高频下振荡——按整周差值读数。
- **tangent 热膨胀滥用**：结果历史/增量敏感，除不可逆过程外一律用 secant。
- **Reeder law 用于 2D**：仅适用三维问题。
- **无起始准则**：不指定时 Abaqus/Standard 默认起始自动满足。

## 要点速记
1. XFEM/自适应重划分/VCCT 三种疲劳裂纹途径各自有单元限制，先核对再建模。
2. Rayleigh：α 管低频、β 管高频；β 用当前弹性刚度，Explicit 下警惕稳定时间增量。
3. 热膨胀优先 secant 形式；仅温度依赖的微分数据可积分转换。
4. 场膨胀只存在于 Abaqus/Standard，且通用截面梁/壳不支持。
5. 非牛顿流体先判断求解器：Carreau-Yasuda/Cross/Powell-Eyring/Ellis-Meter 仅 Explicit；Bingham 仅 Standard 管单元。
6. 孔压顺序耦合中 Explicit 视固体颗粒不可压，Standard 静力可用 Porous Bulk Moduli 修正。

## 关联
- **ch018**：连续介质低周疲劳（direct cyclic），与本章 LEFM 裂纹扩展互补。
- **ch019**：EOS 偏量粘性行为的模型来源。
- **ch025**：孔隙介质体积模量与渗透性。
- **外部概念**：Irwin 混合模式等效应力强度因子；VCCT；Hilber-Hughes-Taylor 算子人工阻尼。
