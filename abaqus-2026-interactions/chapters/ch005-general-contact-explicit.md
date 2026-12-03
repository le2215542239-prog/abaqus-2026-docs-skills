# Chapter 005: Defining Contact Interactions / Defining General Contact in Abaqus/Explicit

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About General Contact in Abaqus/Explicit、Assigning Surface Properties for General Contact in Abaqus/Explicit、Assigning Contact Properties for General Contact in Abaqus/Explicit

## 核心要点
本章是 Abaqus/Explicit general contact 的完整参考：node-to-face / node-to-analytical-rigid / edge-to-edge 三种约束机制、接触域定义与跨步修改、surface erosion（单元失效侵蚀）、Eulerian-Lagrangian 与 DEM/SPH 粒子接触、surface/contact 属性指派（厚度、offset、特征边准则、几何平滑、各向异性摩擦方向）与输出变量。碰撞、冲击、大装配、含失效分析时查本章。

## 关键概念
- **约束机制**：node-into-face（主机制，contact pair 也只用它）、node-into-analytical-rigid surface、edge-to-edge（仅 3D；捕捉节点穿面检测不到的穿透）。仅机械 finite-sliding；**不支持 kinematic 约束执行，一律 penalty**。
- **默认全包面**：含所有外部 element faces、analytical rigid 面、beam/truss 接触边及附属节点、Eulerian 材料面；**不含**仅属 point mass/connector 的节点与 cohesive 单元面。
- **跨步演化**：步中无 general contact 定义则继承上一步；可作为 model data（"Step 0"）再修改。修改（modify）追加信息但不能把 exclusion 转回 inclusion；移除后重建（remove）才能重新引入曾被排除的相互作用；接触状态（如双面法向）跨步传递。
- **Surface erosion**：基于底层单元失效状态动态增删接触面/边；失效单元面移出域、暴露的内部面激活；不产生新接触边。实体侵蚀需建 `ELERODE` 单元集 + eroding surface 并显式 inclusion（全包面不含内部面）；内部面自动有非零接触厚度且不可改。默认失效单元节点残留为自由质点，可选 nodal erosion。
- **Eulerian-Lagrangian 接触**：仅 Lagrangian solid/shell 面有效，beam 边与 analytical rigid 面被忽略；Eulerian 材料间/自接触由 Eulerian 公式天然处理，无需定义。

## 命令与 API
- `*CONTACT` + `*CONTACT INCLUSIONS, ALL EXTERIOR` / `*CONTACT EXCLUSIONS`：exclusion 优先；每步只允许一个 inclusions 与一个 exclusions 定义。
- `*CONTACT PROPERTY ASSIGNMENT` / `*SURFACE PROPERTY ASSIGNMENT`：面名或材料名标识区域，重叠时最后指派优先，域外忽略；指派随 general contact 激活而传播到所有步。
- Surface 属性：厚度（original 默认 / current / decreasing / 指定值 / 比例因子；接触厚度被自动限为 facet 边长的 20–60%，超限自动回缩并写入 .sta）、offset（−0.5~0.5 厚度；仅 shell 类元素）、特征边准则、几何平滑、局部坐标系与各向异性摩擦方向偏好、surface-based 摩擦系数、摩擦功分配比例（默认 0.5，归一化）。
- 输出：field 用 CSTRESS（→CPRESS、CSHEARMAG）与 CFORCE（→CNORMF、CSHEARF）；CDISP→COPEN/CSLIPEQ/CSLIP1/2，CSLIPR→滑移率，CTANDIR→切向；CEDGEACTIVE 标识边的主/次/失活状态；history 有 CFN/CFS/CFT、CMN/CMS/CMT、XN/XS/XT、CAREA。内部面名 `General_Contact_Faces_Stepk` 等仅用于后处理。

## 代码示例
```
*SURFACE INTERACTION, NAME=contProp1
*FRICTION
0.1
*STEP
Step1
*DYNAMIC, EXPLICIT
...
*CONTACT
*CONTACT INCLUSIONS, ALL EXTERIOR
*CONTACT PROPERTY ASSIGNMENT
 , , contProp1 
surf1, surf1, contProp2 
surf2, surf3,
 , surf4, contProp3
```
- **说明**：全域指派 contProp1、surf1 自接触 contProp2、surf2–surf3 默认属性、全域–surf4 contProp3；与 Standard 不同，Explicit 接触属性在步内（history data）定义。

## 参考表
| 项目 | 默认/规则 |
|---|---|
| 特征边准则 | 动态应用：primary 40°、secondary 30°；primary×primary 与 primary×secondary 间强制接触，secondary×secondary 不强制 |
| 接触厚度上限 | facet 边长/对角线长的 20–60%（随单元几何），超限自动回缩 |
| 节点厚度（shell 类） | 相邻单元原始厚度最小值；solid 面默认零厚度 |
| bull-nose 效应 | general contact 默认避免（厚度不越过 perimeter）；可用 contact controls 关闭检查 |
| 几何平滑 | circumferential / spherical / toroidal 三法；默认排除被平滑面上的接触边；小变形最受益，大变形+失效可能降精度 |
| CPRESS | = 净法向力幅值/面积（无符号），与 contact pair 约定不同；方向看 CNORMF |
| CAREA | 通常略大于真实接触面积，勿用它反算应力 |

## 常见误区
- **想用 kinematic 执行或 Standard 式 Lagrange**：Explicit general contact 只有 penalty。
- **壳面 SPOS/SNEG 单侧排除**：不支持，排除该面会排除整个单元的所有面。
- **忽略 cohesive 面不在全包面内**：同 Standard。
- **用 modify 试图恢复已排除的相互作用**：必须 remove 重建。
- **侵蚀分析忘了显式 inclusion**：`ALL EXTERIOR` 不含内部面，无法激活侵蚀面。
- **Eulerian-Lagrangian 接触配 beam/analytical rigid 面**：被忽略。

## 要点速记
1. 碰撞/冲击默认 `ALL EXTERIOR` 自接触即可；不必为"不会接触"的区域写排除（性能影响极小），排除主要用于避免物理不合理接触。
2. 含失效模型：建 ELERODE + eroding surface + 显式 inclusion，并请求 STATUS 输出以过滤已失效单元。
3. 厚度突变的壳分析考虑 current/decreasing 厚度选项；涂层等给 solid 面直接赋厚度值。
4. 曲面噪声大时用几何平滑（提供回转轴/球心/环心参数）。
5. 各向异性摩擦通过 surface 属性的局部坐标系 + directional preference 定义。
6. 需要接触面积/压力精确值时直接请求 CPRESS/CNORMF，不要用 CAREA 反推。

## 关联
- **ch003**：Standard general contact 对照（formulation、stabilization 差异）。
- **ch006**：Explicit contact pairs。
- **ch010**：Explicit contact formulation 与 controls（nodal erosion、bull-nose 检查等开关）。
- **ch008**：Explicit 接触初始化。
- **外部概念**：element deletion/failure models、CEL（coupled Eulerian-Lagrangian）、DEM/SPH。
