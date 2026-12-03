# Chapter 017: Contact Elements in Abaqus/Standard / Rigid Surface Contact Elements

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rigid Surface Contact Elements、Axisymmetric Rigid Surface Contact Element Library、Cavity Radiation in Abaqus/Standard

## 核心要点
本章两部分：① IRS 刚面接触单元（轴对称刚面-变形体接触，子结构/CAXA/SAXA 专用）；② Cavity radiation（封闭/开放腔体辐射传热，Standard）。橡胶密封-刚体接触或腔体辐射换热时查本章。

## 关键概念（IRS 元素）
- **IRS 元素**：构成 secondary 面，刚面为 main；刚面运动由其 rigid body reference node 控制。仅用于特殊场景：子结构接触刚面、CAXA/SAXA 参与接触；其余一律用 surface-based 接触。几何线性/非线性均可用。
- **连通性约定**：IRS 元素把刚体参考节点号放在连通性**最后一个节点**，变形体节点在前。part instance 装配中刚面定义与参考节点必须与 IRS 元素在同一 part 内。
- **局部基**：n=刚面法向（定义刚面时确定）；轴对称问题 t1 在模型平面内、t2 正交于平面。
- **单元库**：IRS21A（配一阶轴对称）、IRS22A（配二阶）；节点自由度 1,2，末节点（参考节点）1,2,6；每节点 2 个附加求解变量。默认 hard、无摩擦；可选非默认机械表面相互作用模型（清单在提取文本中缺失）。

## 关键概念（Cavity Radiation）
- **能力**：2D/3D/轴对称腔体辐射；闭合腔（默认）或开放腔（给外界环境温度）；计及对称、surface blocking 与面运动。方程非对称→自动启用非对称矩阵存储与求解。
- **限制**：仅 heat transfer 与 coupled thermal-electrical 步（热-应力只能 sequentially coupled）；不开并行分解时腔体≤16000 节点/facet；单分析最多 100 个 cavity；刚面不能用于 cavity radiation；一面只能属于一个 cavity、面不能重叠；3D 四边形 facet 应尽量接近平面。
- **Surface 属性**：emissivity ε（0=全反射，1=黑体；可依赖温度/场变量；温度相关时按增量初值取值，Δεmax 默认 0.1 控制时间增量）；必须给 Stefan-Boltzmann 常数与绝对零（无默认）。
- **Symmetries**：reflection（2D 线/3D 面/轴对称常 z 线）、periodic（n 次双向重复，默认 n=2；不自动对热分析施加周期条件）、cyclic（360°/n）；可按表组合（如 2D 允许 refl=2、3D 允许 refl=3 等，详见 Table 1）。Abaqus 不检查对称模型物理真实性。
- **Prescribed motion**：平移按总值（可用局部坐标）、转动按步增量（3D 两点定轴、2D 一点）；同时平移+转动时先平移、转动轴随动；>π 或复合转动用速度定义或 UMOTION（该节点集该步只能有一个 prescribed motion）。motion 只影响 view factor，不影响传导/储能/分布通量。
- **View factor 控制**：渐进积分（lumped area：d²≥γ₁，γ₁ 默认 5.0；infinitesimal-to-finite：面积比≥γ₂，γ₂ 默认 64.0；否则等高线积分）；闭合腔每 facet 视角因子行和应为 1，容差默认 0.05（超差终止，提示需细化）；开放腔行和偏差超容差才对外辐射（近闭腔可能需减小容差）；blocking 检查可 full（默认）/部分/关闭，可设距离截止；面运动触发重算可用 max 位移阈值控制频率；radiation 可跨步 ON/OFF。
- **并行分解**：大腔（数千 facet）用 MPI Krylov 迭代解辐射方程、多 CPU 算 view factor；可能需更多迭代（低发射率面与稳态分析更易受影响）；运动学约束只能加在 cavity 面的独立（main）节点/面上。
- **内存**：视角因子矩阵为 facet 数平方的满非对称阵；可用单自由度 heat transfer shell 覆盖层定义 cavity（经 tied coupling 的 main 面）降内存。
- **空间振荡**：facet 辐射通量按节点平均温度算再按面积分配，高温梯度区网格不细会产生空间振荡解——细化高梯度区。

## 命令与 API（cavity radiation 模板要点）
```
*PHYSICAL CONSTANTS, ABSOLUTE ZERO=θZ, STEFAN BOLTZMANN=σ
*SURFACE, NAME=surf1, PROPERTY=surfp
*SURFACE PROPERTY, NAME=surfp
*EMISSIVITY
*CAVITY DEFINITION, NAME=topcav
surf1, surf2
*STEP
*HEAT TRANSFER, MXDEM=, DELTMX=
*RADIATION VIEW FACTOR, CAVITY=topcav, VTOL=tol, SYMMETRY=outer, NSET=nset, MDISP=max
*RADIATION SYMMETRY, NAME=outer
*REFLECTION, TYPE=LINE
*MOTION, TRANSLATION, TYPE=DISPLACEMENT, AMPLITUDE=motion
...
*RADIATION PRINT / *RADIATION FILE
*END STEP
** 后续步：*RADIATION VIEW FACTOR, OFF 关闭辐射
```
- **说明**：闭合 2D 对称腔瞬态分析模板；首步必须给每腔一个 `*RADIATION VIEW FACTOR` 定义（未给腔名则作用于全部腔；不重定义则沿用前步）；第二步关辐射、去多余载荷做稳态。
- 输出变量：RADFL（单位面积辐射通量，含开放腔对外）、RADFLA、RADTL、RADTLA、VFTOT（facet 总视角因子）、FTEMP（facet 温度）；可写视角因子矩阵到 .fil（未开并行分解时）；输出频率默认 1，0=关闭，步末恒写。

## 常见误区
- **IRS 用于普通刚面接触**：大多数刚面-变形体接触应用 surface-based 定义，IRS 只保留给子结构/CAXA/SAXA。
- **cavity 中用刚面**：不允许。
- **忘给 σ/θZ**：两个物理常数无默认，必须定义。
- **多开口腔用 ambient 温度**：单开口单温度才适用；多开口或变环境温度改用元素封口+指定温度（封口元素与腔元素不共享节点、emissivity=1）。
- **粗网格+b blocking 检查**：视角因子对网格敏感，行和不为 1 时先细化再调容差。

## 要点速记
1. IRS 连通性末节点=刚体参考节点，建模时核对。
2. 腔体分析首步必有 `*RADIATION VIEW FACTOR`；σ 与绝对零必须定义。
3. 大腔先考虑并行分解或覆盖层粗网格降内存。
4. 对称定义后用 VFTOT 检查闭合度；周期/循环对称不自动约束温度场。
5. 腔体辐射近似等温、无遮挡需求时改用平均温度辐射条件（Thermal Loads）更省。
6. 高温梯度区局部细化，消除辐射通量空间振荡。

## 关联
- **ch013 / ch016**：接触单元选型与 ISL（IRS 的可变形体侧近亲）。
- **ch004**：非对称轴对称接触限制；面接触替代。
- **ch007**：gap radiation（近距面辐射，cavity radiation 的近距替代）、thermal contact properties。
- **外部概念**：view factor 理论、sequentially coupled thermal-stress、tied coupling 覆盖层网格。
