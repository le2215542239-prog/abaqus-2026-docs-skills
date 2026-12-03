# Chapter 009: Inelastic Mechanical Properties

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Inelastic Behavior

## 核心要点
非弹性行为总入口：全部塑性/蠕变/混凝土模型的选型指南、弹塑性通用框架（屈服面+流动法则+硬化演化）、应力应变度量约定与硬化数据输入规则。决定"该用哪个非弹性模型"时查阅本章。

## 关键概念
- **经典三要素**：屈服面（yield surface，随温度等变化的弹性区边界）、流动法则（flow rule）、硬化演化律（evolution laws）。
- **应力应变度量**：延性材料屈服应力远低于弹性模量，所有塑性模型数据必须用真（Cauchy）应力与对数应变；名义数据按 σ_true=σ_nom(1+ε_nom)、ε^pl_ln=ln(1+ε_nom)−σ_true/E 换算。
- **弹性搭档**：塑性模型必须配线弹性（部分模型可用多孔弹性；Explicit 中 Mises/Johnson-Cook 可用 EOS+偏量行为）；有限应变弹塑性分析假设塑性应变占主导、弹性应变小。
- **硬化表输入规则**：用塑性应变（非总应变）；第一对数据必须对应屈服起点（塑性应变=0）。
- **初始等效塑性应变**：可通过初始条件给 PEEQ 初值；PEEQ 含初值而 PE 张量只含本次分析塑性应变。

## 命令与 API
本章为选型总览，涉及模型详见对应章节：

| 模型 | 求解器 | 适用 |
| --- | --- | --- |
| Classical metal plasticity（Mises/Hill，关联流动） | 两者 | 单调加载金属成形、碰撞、坍塌 |
| Linear kinematic / nonlinear isotropic-kinematic hardening | 两者 | 循环加载、Bauschinger 效应、shakedown；ratcheting 与平均应力松弛仅非线性组合模型 |
| Rate-dependent yield | 两者 | 屈服强度随应变率提高（金属、扩展 D-P、crushable foam） |
| Creep and swelling（蠕变纯偏量无体积变化） | Standard | 高温慢速非弹性流动 |
| Annealing or melting | 两者 | 超过退火温度硬化记忆丧失（Mises/Hill；Explicit 另支持 Johnson-Cook） |
| Hill anisotropic yield/creep | 两者 | 初始各向异性屈服（Explicit 无蠕变；变形中各向异性显著变化时不够用） |
| Nonquadratic yield（Tresca/Hosford/Barlat） | Explicit | 更复杂各向异性屈服 |
| Johnson-Cook | Explicit | 高应变率金属，绝热瞬态动力 |
| Dynamic failure（shear/tensile failure） | Explicit | 真正动态失效、层裂 |
| Porous metal plasticity（Gurson） | 两者 | 相对密度>0.9 的空洞形核长大损伤 |
| Cast iron plasticity | 两者 | 灰铸铁拉压不对称 |
| Two-layer viscoplasticity | Standard | 高温金属热机械加载 |
| ORNL | Standard | 304/316 不锈钢低周+蠕变疲劳寿命估计（NEF 9-5T） |
| Deformation plasticity（Ramberg-Osgood 全量理论） | Standard | 延性断裂力学全塑解 |
| Extended Drucker-Prager（linear/hyperbolic/exponent 三屈服面） | 两者 | 压力相关屈服的颗粒材料/聚合物（Standard 可配蠕变） |
| Modified Drucker-Prager/Cap | 两者 | 地质材料，cap 控制剪胀与压实 |
| Mohr-Coulomb（光滑 Menétrey-Willam 流动势） | 两者 | 岩土设计 |
| Critical state (clay) | 两者 | 饱和黏土，三不变量屈服+关联流动+体应变硬化 |
| Crushable foam | 两者 | 吸能泡沫/轻木，单调加载 |
| Jointed material | Standard | 多组节理岩体，压应力为主+节理张开 |
| Concrete（smeared crack / brittle cracking / damaged plasticity） | S / E / 两者 | 低围压混凝土（见 ch012） |

## 常见误区
- **用总应变给硬化表**：必须塑性应变且首点为 0。
- **名义应力应变直接输入**：必须先转真应力/对数塑性应变。
- **Explicit 弹性应变能出现负值即认为出错**：几乎全部塑性的增量中弹性应变能由差值近似计算，率相关塑性时偶见负值；绝对值远小于总应变能时不构成问题。
- **变形中各向异性显著演化仍用 Hill/Barlat**：两模型只刻画初始各向异性。

## 要点速记
1. 先按加载特征选型：单调→经典塑性；循环→随动/组合硬化；高率→Johnson-Cook 或 rate-dependent yield。
2. 岩土/压力相关材料按 Drucker-Prager 系、Mohr-Coulomb、Cam-clay 选择。
3. 泡沫压溃吸能用 crushable foam；灰铸铁用 cast iron plasticity。
4. 蠕变只在 Standard；玻璃/金属高温慢变形用 creep+swelling。
5. 数据一律真应力-对数应变，硬化表首点塑性应变为 0。

## 关联
- **ch010**：金属塑性各模型细节。
- **ch011**：Drucker-Prager 系、Mohr-Coulomb、clay、crushable foam、jointed。
- **ch012**：混凝土三模型。
- **ch013–015**：渐进损伤与失效（准静态+动态通用，优于 dynamic failure 模型）。
- **外部概念**：Initial Conditions（初始硬化）、EOS+偏量弹性。
