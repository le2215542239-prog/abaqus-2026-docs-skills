# Chapter 002: Introduction and Basic Equations

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Introduction: general、Notation、Rotation variables、Deformation、Strain measures、Rate of deformation and strain increment、The additive strain rate decomposition、Equilibrium and virtual work、Stress measures、Stress rates、State storage、Energy balance

## 核心要点
本章建立全册的数学基础：direct matrix 记号、有限旋转的存储与合成、变形梯度与应变/应力度量、虚功原理、客观应力率、材料状态张量存储与能量平衡。理解本构（ch008/009）与单元公式（ch006/007）前必须掌握本章约定。注：提取文本中绝大多数公式符号丢失，本章只保留结构性陈述。

## 关键概念
- **Direct matrix notation（直接矩阵记号）**：全册默认记号；向量/矩阵视为空间对象，不依赖具体基系。协变（covariant）/逆变（contravariant）基向量与分量、metric tensor 及其逆用于任意曲线基；Abaqus 内部计算一律投影到逐点局部正交单位基，因此实际存储的分量无需区分协变/逆变。
- **当前/参考构形**：小写 x 表当前位置、大写 X 表初始位置（Lagrange 观点）；轴对称模型只存 (r, z) 分量，Abaqus 轴对称分量顺序恒为 radial–axial–circumferential。
- **Rotation vector 与 quaternion**：节点自由度 4、5、6 存旋转向量 φ = θ·e（绕轴 e 转 θ 弧度）。旋转矩阵由反对称矩阵的指数映射给出（Rodrigues 闭式公式）。内部计算用 quaternion (q0, q) 参数化：复合旋转 = quaternion 乘积，无奇点；几何线性问题中旋转可线性叠加，非线性情形的复合旋转不可加、不可交换（同轴例外，退化为相加）。输出时从 quaternion 反解旋转向量，Abaqus 总取 θ≤π 的分支。
- **Deformation gradient F 与 polar decomposition**：F 将参考构形线元映到当前构形；F = V·R（左伸长 V、刚体转动 R）。主伸长（principal stretches）与主方向由 FᵀF 的特征问题给出；应变度量全部建立在伸长比 λ 上。
- **Strain measures**：一维应变定义为伸长比的函数 f(λ)，要求 f(1)=0、f′(1)=1、单调。常用：nominal（Biot）应变、logarithmic 应变（金属塑性常用，true stress 对 log strain 时拉/压/扭试验曲线重合）、Green 应变（便于由 F 直接计算，适合小应变大转动）。
- **Rate of deformation D 与 spin W**：速度梯度 L = ∂v/∂x = D + W（对称/反对称分解）。一维下 D 即对数应变率；一般情形该解释只在主方向随刚体转动时成立。
- **Additive strain rate decomposition**：几乎所有 Abaqus 非弹性本构采用经典加性分解 D = D^el + D^pl（速度梯度对称部分；在各向同性、弹性应变总远小于 1 的假设下成立，参见 Aravas 1991）。
- **Virtual work principle**：平衡方程的弱形式。Cauchy 应力 σ 对称（动量矩平衡 ⇒ 仅 6 个独立分量；Abaqus 模型均不含点偶）；虚功方程以外力虚功率 = σ 与虚变形率之内积表述，是有限元离散的基本平衡陈述。
- **Stress measures 与 work conjugacy**：应力度量由其功共轭应变度量定义。Cauchy（true）stress 是 Abaqus 唯一输出的应力；Kirchhoff stress τ = Jσ 是大应变本构采用的度量（与 rate of deformation 共轭）；second Piola-Kirchhoff stress 与 Green 应变共轭，小应变大转动时其分量即"随体/材料"应力（如梁无论转多少，S₁₁ 恒为轴向应力）。
- **Objective stress rates**：空间张量的总率 = corotational 率 + 刚体旋转引起的率。Jaumann 率基于 W（spin），Green-Naghdi 率基于 ṘRᵀ。本构章中的"stress rate"指 Kirchhoff 应力的 corotational 率。
- **State storage**：材料状态张量以逐点局部正交基分量存储。各向同性：连续体用全局空间基，壳/膜用标准局部系（随时间转动），梁/桁 1 向沿轴线。各向异性：材料基由用户定义并随平均刚体转动更新，须在单元基与材料基之间旋转应变增量、应力增量与材料刚度矩阵。
- **Energy balance**：动能+内能的时间率 = 面力与体力功率。Abaqus 将能量细分为：外功、无限元辐射耗散、接触摩擦耗散、黏性耗散（bulk viscosity/材料阻尼/dashpot）、塑性耗散、蠕变/膨胀/黏弹性耗散；含损伤时可恢复弹性应变能与损伤耗散分离（损伤参数 d: 0→1，卸载时冻结）。

## 命令与 API
本章无 keyword 级语法。相关实现接口：user subroutine **MPC**（精确非线性旋转约束须用 quaternion 合成更新总旋转向量；线性化形式只定义 A 矩阵与 JDOF）。

## 代码示例
```fortran
C  MPC 用户子程序：等速万向节（constant velocity joint）的精确旋转约束
C  用 quaternion 参数由增量旋转向量恢复从动节点总旋转
      CPHIB = COS(0.5*U(6,2))
      SPHIB = SIN(0.5*U(6,2))
      CPHIC = COS(0.5*U(4,3))
      SPHIC = SIN(0.5*U(4,3))
      QA0 = CPHIB*CPHIC
      QAX = CPHIB*SPHIC
      QAY = SPHIB*SPHIC
      QAZ = CPHIB*SPHIC
      QAMAG = SQRT(QAX*QAX + QAY*QAY + QAZ*QAZ)
      IF (QAMAG .GT. SMALL) THEN
        PHIA = 2.*ATAN2(QAMAG, QA0)   ! 旋转角 = 2·atan2(|q|, q0)
        UE(1) = PHIA*QAX/QAMAG        ! 旋转向量分量
        ...
```
- **说明**：演示 quaternion → 旋转向量的提取（θ = 2·atan2(|q|, q₀)）。线性化约束只需填 A 与 JDOF，精确约束须自行合成 quaternion。

## 参考表
Table 1（Objective stress rates，客观应力率选用）：

| Solver | 单元类型 | 本构 | 客观率 |
| --- | --- | --- | --- |
| Abaqus/Standard | 实体（continuum） | 全部内置与用户材料 | Jaumann |
| Abaqus/Standard | 结构（shell/membrane/beam/truss） | 全部 | Green-Naghdi |
| Abaqus/Explicit | 实体 | 除 hyperelastic、viscoelastic、brittle cracking、VUMAT 外 | Jaumann |
| Abaqus/Explicit | 实体 | hyperelastic、viscoelastic、brittle cracking、VUMAT | （提取文本此处被截断，缺失对应率名） |

注：hyperelastic 用总量公式，客观率与本构律无关，但定义了材料方向时客观率支配方向演化、影响输出。

## 常见误区
- **混淆应力度量**：Abaqus 输出的应力恒为 Cauchy stress；小应变下各度量数值不可区分，一旦不同度量画出的应力-应变曲线出现可感知差别，小应变近似即不再适用。
- **认为 σ̇ 的材料时间率可直接进本构**：纯刚体转动下 Cauchy 应力分量仍随时间变化；必须用客观（corotational）率。
- **把复合旋转当成可交换/可加**：非线性分析中旋转合成顺序敏感，只有同轴旋转可相加。
- **各向异性材料忘记基系转换**：材料基≠单元基，应变/应力增量与刚度阵都须旋转换基，否则结果错误。

## 要点速记
1. 全部理论用 direct matrix 记号推导；计算时投影到逐点正交基。
2. 节点旋转自由度 4/5/6 存旋转向量；内部更新用 quaternion，永不直接乘旋转矩阵。
3. 应变的选取看问题：金属塑性用 log strain，小应变大转动用 Green strain。
4. 平衡弱形式（虚功原理）是所有位移有限元离散的出发点。
5. 查本构前先确认该求解器/单元类型用的客观应力率（Jaumann 或 Green-Naghdi）。
6. 能量输出量可细分到塑性、黏性、摩擦、损伤等各类耗散，用于校核求解质量。

## 关联
- **ch008/ch009**：本构模型全部建立在本章的 Kirchhoff stress、corotational rate、additive decomposition 之上。
- **ch006/ch007**：壳/梁单元的局部基系与旋转场更新直接用本章 quaternion 机制。
- **ch011**：MPC 约束（revolute/universal 等）的线性化来自本章旋转场变分。
- **外部概念**：连续介质力学（polar decomposition、objective rates）、Simo (1992) 的 Hessian 协变导数。
