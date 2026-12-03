# Chapter 019: Hydrodynamic Properties

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Hydrodynamic Behavior；Equation of State

## 核心要点
本章介绍 Abaqus/Explicit 的状态方程（Equation of State, EOS）流体动力材料模型：以密度 ρ 与比内能 Eₘ 定义压力 p（压缩为正），用于高压冲击、爆炸、多孔材料压实与气体动力学。做高速冲击、爆轰或流体类仿真时查阅本章。

## 关键概念
- **EOS 通用形式**：p = f(ρ, Eₘ)；消去内能即得材料的 Hugoniot 曲线（冲击后方可达 p–V 状态轨迹）。
- **能量线性 EOS**：可写为 p = A(ρ) + B(ρ)·Eₘ 的形式，A、B 仅为密度函数。
- **绝热假设**：除非使用 fully coupled temperature-displacement 分析，否则一律假设绝热，温升由机械功在积分点直接计算；预定义温度场对该模型无效。
- **体积-偏量解耦**：EOS 只管体积响应；偏量行为可单独指定（无剪切强度、弹性、粘性或非线性粘弹性）。

## 命令与 API（六种 EOS）
| EOS | 用途 | 关键参数 |
|---|---|---|
| **Mie-Grüneisen** | 高压材料；假设冲击速度 U_s 与粒子速度 U_p 线性关系 | 体积声速 c₀、线性 Hugoniot 斜率 s、Grüneisen 比 Γ₀（Γ = Γ₀ρ₀/ρ）；小应变下 c₀²ρ₀ 等效弹性体积模量；存在极限压缩（分母为零后出现负声速） |
| **Tabulated** | 压力-密度关系有尖锐转变（如相变） | 直接以表格给 g(ε_v)、h(ε_v)（对数体积应变函数，ε_v=ln(ρ/ρ₀)）；数据须按体积应变降序（从最拉到最压）；点间分段线性，范围外按末段斜率外推 |
| **P–alpha** | 韧性多孔材料压实（Herrmann 1968；Carroll & Holt 1972） | distension α = ρ_s/ρ（同温同压下固相密度/多孔密度）；孔隙率 n=1−1/α；弹性极限 p_e、压实压力 p_s；α(ᾱ) 含塑性支与多条弹性卸载支；须与 Mie-Grüneisen 或 tabulated EOS 联用描述固相 |
| **JWL（炸药）** |  programmed burn 形式模拟炸药化学能释放 | 常数 A、B、R₁、R₂、ω；爆轰波速 D̂；起爆点坐标+延迟时间；燃烧分数 F 将燃烧波铺开若干单元（宽度常数 2.5）；可给起爆前体积模量 K₁ |
| **Ignition and Growth** | 固体炸药冲击起爆与爆轰传播 | 未反应固体与反应气体两相各一套 JWL；质量分数 F；压力驱动三项反应速率（热点点火、颗粒燃烧增长、快速转爆轰），常数 I、G₁、G₂ 等 |
| **Ideal Gas** | 低压高温气体近似 | p + p_A = ρR(θ−θᶻ)；气体常数 R、环境压力 p_A、定容比热 c_v；γ = 1+R/c_v（单原子 5/3、双原子 7/5、多原子 4/3）；非绝对温标须给绝对零度值 |

另支持用户自定义 EOS：`VUEOS` 子程序，须提供压力及其对内能、密度的偏导（后者用于稳定时间增量的有效体积模量）。

## 参考表
**初始状态规则**：初始密度由 EOS 从初始比能与初始压力自动反算；不给初始条件则取参考状态。P–alpha 由初始孔隙率 n₀、比能、压力确定；初始状态落在允许区域外会报错。JWL 初始相对密度取 1，初始比能等于用户给定爆轰能。

**输出变量**：
| 标识 | 含义 |
|---|---|
| `PALPH` | 多孔材料 distension α；当前孔隙率 = 1 − 1/α |
| `PALPHMIN` | 塑性压实历史中 α 的最小值 |
| `PEEQ` | 等效塑性应变（仅与塑性模型联用时） |

## 常见误区
- **给 EOS 材料加热膨胀**：任何 EOS 模型都不支持热膨胀（thermal expansion cannot be introduced）。
- **对 ignition and growth 用二维单元**：该模型不能用于平面应变、平面应力和轴对称单元；其余 EOS 除平面应力外可用于实体单元。
- **EOS + Drucker-Prager 给非零剪胀角**：剪胀被忽略并给出警告（不考塑料体积膨胀效应）。
- **拉压失效模型滥用**：tensile failure（动态层裂/压力截止）仅适用高应变率惯性主导问题；理想气体 EOS 不支持该模型。
- **无粘性流体网格缠绕**：模拟水等不可压无粘流体时应给小的剪切刚度/粘性作罚参数抑制剪切模式，并将 hourglass 缩放因子调高；剪切模量应比体积模量低若干数量级。
- **曲面上起爆点视线问题**：爆轰到达时间按直线视线计算，曲面体内视线可能穿出体外，须检查到达时间合理性。

## 要点速记
1. EOS 定义 p(ρ, Eₘ)，与能量方程在每个材料点联立求解（Abaqus/Explicit）。
2. 高压冲击用 Mie-Grüneisen（c₀、s、Γ₀ 三参数起步）；相变型转变用 tabulated。
3. 多孔压实用 P–alpha，固相再配 Mie-Grüneisen 或 tabulated。
4. 炸药 programmed burn 用 JWL；冲击起爆用 ignition and growth。
5. 需要偏量强度时叠加弹性剪切 + Mises/Johnson-Cook/扩展 Drucker-Prager；弹性+粘性组合即 Maxwell 型非线性粘弹性，但不能再加塑性剪切。
6. 高约束三维问题建议默认运动公式 + 减缩积分实体单元。
7. 需要温度场反馈时用 fully coupled temperature-displacement，否则全程绝热。

## 关联
- **ch010**：Mises、Johnson-Cook、扩展 Drucker-Prager 塑性模型，与 EOS 联用构成弹塑性流体动力材料。
- **ch021**：粘性（Viscosity）模型细节；动态失效模型（tensile failure）。
- **ch026**：VUEOS 等用户子程序入口。
- **外部概念**：Hugoniot 曲线、Grüneisen 参数、表面基流体腔（hydrostatic fluid model，气体惯性不重要时的廉价替代）。
