# Chapter 002: Introduction（单元库总览、维度选择、按分析类型选单元、Section Controls）

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the Element Library、Choosing the Element's Dimensionality、Choosing the Appropriate Element for an Analysis Type、Section Controls

## 核心要点
本章是单元选型总纲：单元的五方面特征、按维度（一/二/三维、轴对称、圆柱）选单元、按分析类型（应力、孔压、热、热电等）选单元，以及 Section Controls（hourglass 控制、失真控制、弯曲稳定化、单元删除等）。选单元前必查。

## 关键概念
- **五方面特征**：Family（族）、Degrees of freedom（自由度）、Number of nodes（节点数）、Formulation（公式）、Integration（积分）。单元名编码全部五方面。
- **族前缀**：名字首字母标识族。如 `S4R` 为 shell，`CINPE4` 为 infinite，`C3D8I` 为 continuum。
- **插值阶次**：仅角节点=线性（一阶）；Abaqus/Standard 中带边中节点=二次（二阶）；带边中节点的修正三角/四面体（如 10 节点四面体）=修正二阶。梁族例外：名字标识阶次（`B31` 一阶、`B32` 二阶）。
- **Formulation**：Lagrangian（材料描述，绝大多数应力单元）vs Eulerian（空间描述，流体/对流换热/Explicit 多材料）。混合（hybrid）公式处理不可压/不可伸长，名字尾加 `H`（`C3D8H`、`B31H`）。
- **Integration**：多为 Gaussian quadrature。减缩积分名字尾加 `R`（`CAX4R`）。
- **Hourglass（沙漏）**：减缩积分单元只取增量位移场的线性变化部分，剩余为 hourglass 模态，无应力抵抗，需 hourglass 控制。

## 命令与 API
- `*SECTION CONTROLS`：截面控制 keyword，Abaqus/CAE 中称 element controls（在指定单元类型时设置）。
- Section controls 可控制（Standard）：hourglass 公式、`C3D10HS` 失真控制、全积分线性单元弯曲稳定化激活与缩放因子、减缩积分 hourglass 缩放因子、损伤演化单元的删除/最大退化。
- Section controls 可控制（Explicit）：hourglass 公式/缩放因子、实体失真控制、壳 drill 刚度缩放（小应变壳 `S3RS`/`S4RS` 可关闭）、初始应力 ramping、六面体运动学公式、实体/壳精度阶次、线性/二次 bulk viscosity 缩放、DEM/SPH 粒子跟踪箱、SPH 公式参数、损伤删除、"improved" 单元时间估计、壳按积分点删除、失真删除、`C3D8` 弯曲稳定化。

## 单元命名规则速查
| 后缀/位置 | 含义 | 例 |
| --- | --- | --- |
| 尾 `R` | 减缩积分 | `CAX4R`、`S4R`、`C3D8R` |
| 尾 `H` | hybrid（不可压/不可伸长） | `C3D8H`、`B31H` |
| 尾 `I` | 非协调模式 | `C3D8I` |
| 名中 `T` | 耦合温度-位移 | `C3D8T`、`C3D8IT` |
| 名中 `P` | 孔压单元 | （Standard） |
| 名中 `T`+`P` | 温度-孔压耦合 | （Standard） |
| 首 `Q` | 热电-结构耦合 | （Standard） |
| 首 `D` | 扩散（传热/质量扩散） | `DC3D10` |
| 首 `DCC` | 强制对流传热 | （Standard） |
| 首 `FP`/`FPC` | 流体管/流体管连接 | （Standard） |

## 按分析类型选单元（DOF 与插值要点）
- **Stress/Displacement**：仅位移 DOF；温度历史可由 diffusive 单元传热分析获得再输入。
- **Pore pressure**（Standard）：位移+孔压 DOF；名含 `P`；二阶单元孔压仅在角节点激活、线性插值；不能与 hydrostatic fluid 单元混用；避免曲边。
- **Coupled temperature-displacement**：位移+温度；名含 `T`；温度线性插值（例外：Explicit 的 `C3D10T` 为抛物线且每节点激活）。
- **Coupled thermal-electrical-structural**：名以 `Q` 开头。
- **Diffusive heat transfer**（Standard）：名以 `D` 开头；传热时仅温度 DOF，质量扩散时为归一化浓度。
- **Piezoelectric**（Standard）：位移+电势。
- **Electromagnetic**（Standard）：磁矢势，零阶 edge-based 插值。
- **Acoustic**：声压 DOF；耦合声-结构单元另有位移 DOF。
- **Poroelastic acoustic**：位移+声压；仅直接稳态动力线性摄动；仅一阶。

## 维度选择要点
- **一维**：传热/热电耦合/声学仅 Standard；结构 link（truss）两产品均有，可在二/三维空间传载。
- **平面应力**：厚度远小于面内尺寸；面外法向/切应力为零；必须定义在 X–Y 平面；各向异性材料 Z 须为主方向。Standard 中平面应力实体单元输出体积恒为初始体积；线弹性时强制运动不可压、用初始体积；可压超弹性时用当前体积。Explicit 一律考虑可压性、用当前体积。
- **平面应变**：面外法向/切应变为零；用于很厚的体（坝、墙、轴、隧道切片）；各向异性材料 Z 须为主方向；各向同性热膨胀可能在厚度方向产生大应力。
- **广义平面应变**（Standard）：结构沿"轴向"曲率恒定；每单元 3/4/6/8 个常规节点 + 1 个参考节点（DOF 3,4,5：轴向伸长 u3、两界平面相对转角分量 r_x、r_y）；参考节点不得作常规节点；其坐标全部分析固定。
- **三维**：全局 X,Y,Z；几何/载荷太复杂时用。
- **圆柱单元**（仅 Standard）：轴对称几何受非轴对称载荷；解在大角度内近轴对称时粗网格即可（轮胎接地/稳态滚动）；非轴对称分量显著时改用常规连续体更经济。
- **轴对称**：旋转体受轴对称载荷；Abaqus 不自动对对称轴上节点加边界条件——通常应直接加径向约束防节点穿越对称轴（穿透分析除外）；节点载荷/反力值为整环总值。
- **带扭转的广义轴对称**（仅 Standard）：可受环向载荷与一般各向异性；节点运动由 u_r、u_z、绕 z 扭转角描述；不能用于 contour integral 与动态分析；不与三维单元混用；刚体内慎用（大转动会错）；扭转主导时不要用 stabilization。
- **非线性非对称变形轴对称**（仅 Standard，`CAXA8RN`/`SAXA1N`）：r–z 面等参 + 环向 Fourier 插值，最多 4 个 Fourier 模态；N=1,2,3,4 对应节点面数 2,3,4,5。

## Hourglass 控制方法
| 方法 | 产品 | 适用/备注 |
| --- | --- | --- |
| Integral viscoelastic | Explicit 默认 | 所有减缩积分；计算最昂贵；不支持 `EC3D8R` |
| Kelvin viscoelastic | Explicit | 刚度+粘性组合；纯刚度（推荐准静态/瞬态）、纯粘性（`EC3D8R` 默认，不适合低频/准静态）、组合（权重 ω 默认 0.5） |
| Total stiffness | Standard 默认 | 一阶减缩积分（除 hyperelastic/hyperfoam/hysteresis）；`S8R5`/`S9R5`/`M3D9R` 及 `C3D4H` 唯一方法 |
| Enhanced | Standard+Explicit | 基于增强假定应变，无需缩放因子；hyperelastic/hyperfoam/low-density foam 默认；粗网格更准；弯曲屈服问题可能过刚 |

- 默认 hourglass 刚度基于材料初始剪切模量（`C3D4H` 用体积模量）；温度/场变量相关时取表中第一个值。
- UMAT 等未给初始剪切模量时须自定义 hourglass 刚度；大孔压场的耦合孔压分析建议用 total stiffness 并按预期孔压变化缩放。
- Import 分析推荐在原分析即指定 enhanced hourglass 控制；之后不可改。

## Explicit 关键控制
- **失真控制（distortion control）**：约束节点不内陷过非凸点，penalty 强制；仅实体单元、不能在 adaptive mesh 域；默认对 hyperelastic/hyperfoam/crushable foam/low-density foam 激活；失真长度比默认 r=0.1（`C3D10` 用失真体积比，默认 0.1）。
- **运动学公式（`C3D8R`）**：average strain（默认，二阶精度，大转动>5 圈推荐）、orthogonal（更快，patch test 仅平行六面体通过；不适合高约束/粗网格/畸变单元）、centroid（最快，但大刚体转动会产生 hourglass 应变）。
- **精度阶次**：Standard 仅二阶；Explicit 一阶（默认，绝大多数够用）/二阶（>5 圈大转动需用）。
- **初始应力 ramping**：幅值从 0 到 1 渐变引入初始应力（气囊/假人定位）；能量计入 `ALLVD`；适用实体、膜、梁、壳（`S4R`/`S4RS`）。
- **Bulk viscosity**：线性+二次两种，可按单元集设缩放因子；高可压材料建议置零抑制。
- **线性运动学转换**：大压缩负体积时把单元转为线性运动学避免致命错误；通常须与失真控制同用（`C3D10` 例外）。
- **失真删除 / 壳按积分点删除 / 损伤删除**：可定义最大刚度退化 D_max 与删除判据（稳定时间增量、体积/面积、特征长度之比或绝对值）；面向有经验用户，慎用。

## 常见误区
- **同一网格换单元类型复用**：如 `C3D10` 应力分析通过，换 `DC3D10` 传热可能因积分点位置不同报"过度畸变/负体积"；须保证网格不过度畸变。
- **减缩积分不加 hourglass 控制**：会无阻力畸变；但 enhanced hourglass 不能用于 adaptive mesh 域内的 hyperelastic/hyperfoam。
- **纯粘性 hourglass 控制用于低频/准静态**：无名义刚度，静态载荷下 hourglass 变形过大。
- **在 hyperelastic/hyperfoam 域用 adaptive meshing**：不推荐；应关 adaptive meshing、用 enhanced hourglass + 失真控制。
- **耦合孔压分析用 enhanced hourglass**：大孔压场下默认刚度不够且 enhanced 不允许改刚度，应改用 total stiffness 并缩放。

## 要点速记
1. 看单元名即知规格：族前缀 + 节点数 + 后缀 R/H/I/T/P。
2. 减缩积分必配 hourglass 控制；Standard 默认 total stiffness，Explicit 默认 integral viscoelastic，hyperelastic 默认 enhanced。
3. 平面应力/应变单元必须建在 X–Y 平面；各向异性材料 Z 轴须为主方向。
4. 轴对称模型对称轴节点默认无边界条件，需手动加径向约束。
5. Explicit 大转动（>5 圈）用二阶精度 + average strain 运动学公式。
6. Import 分析在原分析就定 enhanced hourglass，后续不可改。
7. 电池仿真用热电化学耦合系列（thermal-electrochemical(-structural)(-pore pressure)），仅 Standard。

## 关联
- **ch003**：连续体单元库（`C3D8R`、`C3D10`、轴对称 `CAX*`、`CAXA*`、圆柱单元）。
- **ch011**：壳单元（`S4R`、`S3RS`、`S4RS`、`S8R5`）与 drill 约束。
- **ch025**：cohesive 单元删除/粘性正则化。
- **外部概念**：Element Definition、Conventions（DOF 汇总）、ALE Adaptive Meshing、Finite Element Conversion to SPH Particles、Bulk Viscosity、Time Incrementation。
