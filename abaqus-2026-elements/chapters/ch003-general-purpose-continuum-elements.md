# Chapter 003: Continuum Elements / General-Purpose Continuum Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Solid (Continuum) Elements、One-Dimensional Solid (Link) Element Library、Two-Dimensional Solid Element Library、Three-Dimensional Solid Element Library、Cylindrical Solid Element Library、Axisymmetric Solid Element Library、Axisymmetric Solid Elements with Nonlinear, Asymmetric Deformation

## 核心要点
实体（连续体）单元是本册核心：不含梁/壳/膜/桁架等结构单元。本章给出 Standard 与 Explicit 实体单元库全貌、一阶/二阶、全/减缩积分、hybrid、非协调模式、修正四面体、圆柱与轴对称单元的选型规则。选型（选 C3D8R 还是 C3D10M 还是 C3D8I）必查本章。

## 关键概念
- **一阶 vs 二阶**：二阶单元对"光滑"问题更准、能更好捕捉应力集中与弯曲；一阶三角/四面体过硬、收敛慢，应力分析中应尽量避免（一阶四面体尤甚）。
- **全积分 vs 减缩积分**：减缩积分省时（`C3D20` 27 积分点 vs `C3D20R` 8 点，组装代价约 3.5 倍差）；Standard 二阶减缩积分一般比全积分更准。
- **Hourglassing**：一阶减缩积分（`CPS4R`/`CAX4R`/`C3D8R`）单积分点，可能零应变畸变；需 hourglass 控制+合理细网格。
- **Shear locking**：一阶全积分单元（`CPS4`/`CPE4`/`C3D8`）弯曲时产生寄生剪应变而过硬。
- **Volumetric locking**：全积分单元在（近）不可压材料下产生虚假压应力；判定法：积分点压应力呈棋盘格式。一阶全积分四边形/六面体用选择性减缩积分避免。
- **Hybrid（尾 H）**：压力独立插值，用于（近）不可压材料；仅 Standard。完全不可压必须用 hybrid（平面应力除外）。
- **Incompatible modes（尾 I）**：一阶单元加内部非协调模式消除寄生剪应力，弯曲精度接近二阶；`C3D8I` 两产品均有。
- **Modified 三角/四面体（尾 M）**：接触表现好、剪/体积锁死极小、有限变形稳健；动态用 lumped 矩阵。

## 单元选型建议（官方推荐汇总）
1. 单元尽量"well shaped"；畸变降低精度（四边形/六面体对畸变更敏感）。
2. 自动四面体网格：Standard 用 `C3D10`（大量塑性变形用 `C3D10M`）；Explicit 用 `C3D10` 和 `C3D10M`（Explicit 中 `C3D10` 精度与性能优于 `C3D10M`）。
3. 三维尽量用六面体——同等精度代价最小。
4. Standard：线性/光滑非线性问题优先二阶减缩积分；应力集中区用二阶全积分（但近不可压+有限应变区避免）；大畸变用一阶四边形/六面体或修正三角/四面体，畸变严重用一阶减缩积分；弯曲+大畸变用细密一阶减缩积分网格。
5. 弯曲主导问题：incompatible mode 单元（`C3D8I` 等）很准，但须近似矩形；平行四边形性能大降，梯形接近普通一阶单元。
6. `C3D4`（常应力四面体）与 `C3D6` 只作网格填充、远离关心区域；四面体网格用 `C3D10`/`C3D10M`。
7. 完全不可压必须用 hybrid；近不可压超弹性推荐 hybrid；近不可压弹塑性与可压材料不要 hybrid。
8. 全积分非 hybrid 四边形/砖（`CPE8`、`CPEG8`、`CAX8`、`CGAX8`、`C3D20`）在 Mises/Hill 塑性占主导时会"锁死"。
9. 网格锁死排查流程：全积分→换减缩积分→加密→仍不行→hybrid。

## 特殊单元
- **`C3D10HS`**（仅 Standard）：10 节点通用二次四面体，hybrid 线性压力+改进表面应力可视化；材料接近不可压（有效泊松比 > .45）时自动激活内部压力 DOF；11 点积分；适合金属塑性。
- **`C3D8S`/`C3D8HS`**（仅 Standard）：8 节点砖，27 点积分（8 节点+12 边+6 面+1 内部），无积分点→节点外推误差，表面应力可视化优。
- **变节点单元**（仅 Standard）：`C3D15V`（15–18 节点三棱柱，仅矩形面可加 midface 节点）、`C3D27`（21–27 节点砖）；常用于裂纹前沿环。`C3D27R`/`C3D27RH` 满 27 节点时有 3 个不受约束的传播 hourglass 模态，除非边界充分约束否则不要满节点用。
- **Modified 单元注意**：与常规二阶实体单元不兼容，不可同网格相连；薄弯曲+有限变形或高频弯曲模态问题需比常规二阶更密（≥1.5×）网格；需精确表面应力时可用低刚度膜单元涂层输出；若全部节点位移被约束，内部节点也受约束且其反力不报告。
- **Explicit 的 `C3D6`/`C3D6T`**：输出 .odb 中显示为 `C3D6R`/`C3D6RT`（.dat 中亦称 `C3D6R`），但输入不能写 `C3D6R`。

## 单元库速查（三维应力/位移，(S)=仅 Standard，(E)=Explicit 减缩积分）
| 类别 | 单元 |
| --- | --- |
| 一阶四面体 | `C3D4`、`C3D4H(S)`（线性压力 hybrid） |
| 一阶棱锥 | `C3D5`、`C3D5H(S)` |
| 一阶三棱柱 | `C3D6(S)`、`C3D6(E)`、`C3D6H(S)` |
| 一阶砖 | `C3D8`、`C3D8H(S)`、`C3D8I`、`C3D8IH(S)`、`C3D8R`、`C3D8RH(S)`、`C3D8S(S)`、`C3D8HS(S)` |
| 二阶四面体 | `C3D10`、`C3D10H(S)`、`C3D10HS(S)`、`C3D10M`、`C3D10MH(S)` |
| 二阶三棱柱 | `C3D15(S)`、`C3D15H(S)` |
| 二阶砖 | `C3D20(S)`、`C3D20H(S)`、`C3D20R(S)`、`C3D20RH(S)` |
| 实体壳 | `CSS8(S)`（非协调+假定应变，7 个附加变量） |
| 变节点 | `C3D15V(S)`、`C3D15VH(S)`、`C3D27(S)`、`C3D27H(S)`、`C3D27R(S)`、`C3D27RH(S)` |

- 附加变量：`C3D8I` 13 个（`C3D8IH` 9 个）非协调模式；`C3D10M`/`C3D10MH` 3 个位移；hybrid 定压 1 个/线性压 4 个压力变量。
- **耦合温度-位移**：`C3D4T`、`C3D6T(S/E)`、`C3D8T` 系列、`C3D8IT`（新，非协调+温度）、`C3D8IHT(S)`、`C3D10T(S/E)`、`C3D10MT` 等。Standard 二阶单元温度 DOF 仅角节点、线性插值；Explicit `C3D10T` 每节点有温度 DOF、抛物线插值。
- **其它物理场**：热电结构 `Q3D*`（DOF 1,2,3,9,11）；扩散传热 `DC3D*`（DOF 11）；强制对流 `DCC3D8`/`DCC3D8D`；热电 `DC3D*E`（DOF 9,11）；孔压 `C3D*P*`（DOF 8）；温度-孔压 `C3D*PT*`；热电化学(结构/孔压) `QEC3D*`（DOF 9,11,32,33,34，电池）；声学 `AC3D4/5/6/8(S)/8R(E)`。

## 二维库要点
- 平面应变 `CPE3/CPE4(I/R/H)/CPE6(M/H)/CPE8(R/H)`；平面应力 `CPS3/CPS4(I/R)/CPS6(M)/CPS8(R)`；广义平面应变 `CPEG*`；DOF 1,2（广义平面应变参考节点 3,4,5）。
- 非广义平面应变单元须提供厚度（默认单位厚度）；广义平面应变须提供参考节点轴向纤维初始长度与初始角度、并定义参考点。
- 耦合类：`CPE*T/CPS*T/CPEG*T`、`DC2D*`、`DCC2D4(D)`、`DC2D*E`、`CPE*P*`、`CPE*PT*`、声学 `AC2D3/AC2D4(S)/AC2D4R(E)`。

## 轴对称 / 圆柱 / 非对称变形轴对称
- **轴对称**：坐标 1=r（≥0）、2=z；θ=0 面 r→全局 x，z→全局 y；DOF 1=u_r、2=u_z（带扭转另有 DOF 5 扭转角）。无扭转 `CAX3/4(I/R/H)/6(M/H)/8(R/H)`；带扭转 `CGAX*`（仅 Standard）；热 `DCAX*`、`DCCAX2/4(D)`、`DCAX*E`、耦合 `CAX*T`。节点载荷按整环总值输入；对称轴节点边界条件须手动施加。
- **非线性非对称变形轴对称**（仅 Standard）：`CAXA4N/4HN/4RN/4RHN/8N/8HN/8RN/8RHN` 及孔压 `CAXA8PN/8RPN`；N=1–4 Fourier 模态；用于管道/压力容器等空心体；实体心部零半径处可能有虚假应力。
- **圆柱单元**（仅 Standard）：`CCL9(H)/CCL12(H)/CCL18(H)/CCL24(H/R/RH)`；环向三角函数插值、截面内等参插值；环向 3 节点、跨 0–180°；材料点输出默认在固定局部柱坐标系（1=径向、2=轴向、3=环向）；一阶截面插值单元偏量全积分+体积减缩积分，无 hourglass、不可压不锁死；可与常规实体直接共节点（如 `C3D8` 面接 `CCL12` 截面 1/2 面），沿圆边用 tie 连接但大跨角时近 tie 面可能有虚假振荡。

## 截面与载荷
- `*SOLID SECTION` 定义实体截面；Standard 可定义层合复合材料（composite solid section），仅限位移 DOF 的三维砖、楔形体、实体壳单元；层厚以厚度/堆叠方向单元长度之比给出，每层截面点数须为奇数，面内 Gauss、堆叠方向 Simpson 积分。后处理 .odb 中单元类型后缀 C1/C2/C3 表示堆叠方向。
- 复合实体层多时用 Abaqus/CAE composite layup 管理。
- 压力载荷约定：正压力指向单元内部（压向单元）。
- 刚体内实体单元：除密度外材料属性忽略，无单元输出，仍须定义截面以计入质量/惯量。

## 常见误区
- **用一阶三角/四面体（`C3D4`、`CPE3`）做应力分析主网格**：过硬、收敛极慢，只能作填充。
- **可压/弹塑性材料误用 hybrid**：无优势且 Drucker-Prager 类体积塑性+二阶 hybrid 会收敛困难，应改用常规二阶。
- **hybrid 用于各向异性材料（非近不可压）**：常压假设不产生常弹性应变，不推荐。
- **非协调模式单元大压缩应变/超弹性卸载**：可能收敛慢、累积误差、出现虚假残余应力；须谨慎。
- **二阶全积分单元用于近不可压有限应变区**：会体积锁死，改用减缩积分或加密。
- **`C3D10` 在 Explicit**：不支持 selective subcycling；偏离边中点的 midedge 节点会被自动调整。

## 要点速记
1. 默认工作马：Standard 弯曲/光滑问题用 `C3D8I`（矩形网格）或二阶减缩 `C3D20R`；Explicit 用 `C3D8R`+hourglass 控制。
2. 四面体网格只用 `C3D10`/`C3D10M`，别用 `C3D4` 作主单元。
3. 近不可压（ν>0.48 或超弹性）→ hybrid（尾 H）；完全不可压（非平面应力）→ 必须 hybrid。
4. 判体积锁死：看积分点压应力是否棋盘格式。
5. 轴对称模型记得手动约束对称轴节点的径向位移（穿透类除外）。
6. 圆柱结构受一般载荷（轮胎）优先试 `CCL*` 圆柱单元，近轴对称时粗网格即可。
7. 复合厚板横向剪切/层间应力重要时用三维砖分层或实体壳 `CSS8`，否则用复合壳。

## 关联
- **ch002**：维度/分析类型选择、Section Controls、hourglass 控制。
- **ch004**：无限单元（`CIN*`）与实体单元外域截断配合。
- **ch011**：连续体壳 `SC6R/SC8R`（与 `CSS8` 对照）与复合壳。
- **ch006**：膜单元涂层用于修正单元表面应力输出。
- **外部概念**：Hybrid incompressible solid element formulation、Composite layups、Rigid Body Definition。
