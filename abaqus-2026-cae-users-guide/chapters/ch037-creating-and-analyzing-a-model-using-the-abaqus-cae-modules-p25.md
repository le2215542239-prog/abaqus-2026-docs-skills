# Chapter 37: Creating and analyzing a model using the Abaqus/CAE modules（25/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Load 模块符号箭头含义与位置、Transferring results between analyses、Load module toolbox、Creating loads / boundary conditions / predefined fields、Editing the region、力学与热学载荷编辑器（concentrated force、moment、pressure、shell edge load、surface traction、pipe pressure、body force、line load、gravity、generalized plane strain、rotational body force、Coriolis force、connector force/moment、substructure load、inertia relief、surface heat flux）

## 核心要点
Load module 通用操作流程：如何在分析步中创建 load / boundary condition / predefined field、选择 region，以及本章覆盖的力学（Mechanical）与热学（Thermal）载荷编辑器字段。查"某载荷在 CAE 里怎么填、单位是什么、有哪些限制"时用本章。

## 关键概念
- **prescribed condition**：load、boundary condition、predefined field 的统称，在 viewport 中以符号（箭头/圆点）表示。
- **单头/双头箭头**：单头箭头表示作用于平动自由度的分量；双头箭头表示作用于转动自由度的分量（fluid 边界条件除外，其箭头表示合成方向）。某分量为零或某自由度未约束时不显示箭头。
- **箭头方向**：BC 固定自由度、正压力、Eulerian 流入时箭头指向 region 内部；其余情况指向外部。复数幅值实虚部异号、或 Eulerian 同时含流入流出的 BC，显示为双端箭头。
- **Category / Types for Selected Step**：Create Load 对话框左侧按分析类别（Mechanical、Thermal、Fluid、Electrical/Magnetic 等）过滤，右侧列出当前 step 可用的载荷类型；可选类别取决于分析步类型。
- **Distribution**：载荷空间分布——Uniform、analytical field（标 (A)）、discrete field（标 (D)）、User-defined（用户子程序）等，随载荷类型而变。
- **Amplitude**：时间/频率变化曲线，可在编辑器中选取或新建（Amplitude toolset）。
- **initial state field**：从先前 Standard/Explicit 分析导入变形网格+材料状态（成形→回弹、装配接力分析）；导入文件必须位于启动 CAE 会话的目录；CAE 不更新当前模型外形，提交 job 时才真正导入。

## 命令与 API
GUI 操作路径（三类 prescribed condition 完全一致的模式）：

1. **Load module → 主菜单 Load/BC/Predefined Field → Create**（或用 Load module toolbox 图标）。
2. Create 对话框：输入 **Name** → 选 **Step**（load 只能创建于分析步，不能创建于 initial step）→ 选 **Category** → 从 **Types for Selected Step** 选类型 → **Continue**。
3. 选 region：viewport 直接拾取（支持 angle method 批量选面/边），或点 **Sets / Surfaces** 从 Region Selection 对话框选已有集合。几何+网格混合模型时须在 prompt area 点 **Geometry** 或 **Mesh** 指定施加对象。默认会为所选对象创建 set/surface（可在 prompt area 关闭）。
4. 在编辑器填数据 → **OK**。

编辑 region：只能在创建该 prescribed condition 的 step 中编辑；若定义引用了原 region 内的子区域（如 material assignment 预定义场）则不能编辑。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表

载荷编辑器通用字段：**Distribution**（分布）、**Magnitude / 分量字段**、**Amplitude**、**CSYS**（局部坐标系，仅创建步内可改）、**Follow nodal rotation**（仅对有转动自由度的节点、Nlgeom 开启的步有效）。留空的分量字段自动取零，但至少需一个非零分量。

| 载荷类型 | Category | 关键字段 / 单位 | 注意事项 |
|---|---|---|---|
| Concentrated force | Mechanical | CF1/CF2/CF3 (F)；Follow nodal rotation；CSYS | 支持 analytical field |
| Moment | Mechanical | CM1/CM2/CM3 (FL)；CSYS | 不要在圆柱坐标系原点施加 moment（径向/切向不确定） |
| Pressure | Mechanical | Distribution: Uniform / Total Force / Hydrostatic（仅 Standard）/ Stagnation（仅 Explicit）/ Viscous（仅 Explicit）/ User-defined (DLOAD, VDLOAD)；Magnitude (FL⁻²) | Uniform 填单位面积力；Total Force 填总力 |
| Shell edge load | Mechanical | Distribution + Traction 类型：Normal/Transverse/Shear/Moment/General；General 需 Vector 方向 | User-defined 用 UTRACLOAD（Standard） |
| Surface traction | Mechanical | Traction 类型；Vector 或 Vector before projection；Magnitude (FL⁻²) | User-defined 用 UTRACLOAD（Standard） |
| Pipe pressure | Mechanical | Side（内/外壁）；Effective diameter；Distribution: Uniform/Hydrostatic/User-defined (DLOAD) | 有效直径在分析中保持恒定，不随管胀缩变化（即使 Nlgeom 开） |
| Body force | Mechanical | Component 1/2/3 (FL⁻³)；轴对称时 1=径向 2=轴向 | User-defined: DLOAD / VDLOAD |
| Line load | Mechanical | System: Global / Local（梁局部方向）；Component 每单位长度 (FL⁻¹) | User-defined: DLOAD / VDLOAD |
| Gravity | Mechanical | Component 1/2/3 加速度分量；轴对称仅 Component 2（轴向） | 默认施加于 whole model；不能施加于单个 point mass（须用 whole model）；Abaqus 用材料密度×加速度计算载荷 |
| Generalized plane strain | Mechanical | Axial force (F)；Moment about X / Y（作用于 reference point） | 支持 analytical field |
| Rotational body force | Mechanical | 类型：Centrifugal / Rotary acceleration / Rotordynamic load；需指定旋转轴位置和方向（2D/3D） | 创建步内可用 Edit 按钮改轴点坐标 |
| Coriolis force | Mechanical | Coriolis force 幅值；需指定旋转轴 | 同上 |
| Connector force / moment | Mechanical | F1/F2/F3 或 M1/M2/M3，按所选 wires 公共的可用相对运动分量显示 | 选 wires 须有 connector section assignment 且含足够相对运动分量；超 failure criteria 的 connector force/moment 仍会施加 |
| Substructure load | Mechanical | Select Substructure Load Cases 对话框勾选 load case；Magnitude multiplier（默认 1.0，仅实数；复数需 Keywords Editor） | 激活子结构载荷工况 |
| Inertia relief | Mechanical | 勾选自由方向自由度；某些组合需额外点坐标 (X,Y,Z) 定义刚体运动；CSYS | Method 字段在创建步不可用 |
| Surface heat flux | Thermal | Distribution: Uniform（JT⁻¹L⁻²）/ Total Flux（JT⁻¹）/ User-defined (DFLUX，仅 Standard) / 场；正值=热流入表面 | 解析场标 (A)、离散场标 (D) |

## 常见误区
- **在 initial step 建 load**：不行，load 只能在分析步创建（BC 与 predefined field 部分类型可在 initial step）。
- **对 point mass 施加 gravity**：CAE 不支持；要包含点质量须把 gravity 施加于 whole model。
- **在圆柱坐标系原点施加 moment**：径向/切向载荷不确定，应避免。
- **以为 pipe pressure 的 Effective diameter 随变形更新**：不更新，全程恒定。
- **复数 substructure load multiplier**：编辑器只接受实数，复数必须改用 Keywords Editor。
- **initial state 导入后模型外形不变**：CAE 提交 job 时才应用变形网格，新增 part instance 定位要小心。

## 要点速记
1. 创建流程统一：Name → Step → Category → Type → region → 编辑器字段。
2. 看箭头判断 BC/载荷分量：单头=平动、双头=转动、指向内=固定/正压/流入。
3. Pressure 的 Hydrostatic/Stagnation/Viscous 分布分别仅限 Standard/Explicit，选对求解器。
4. 空间变化载荷优先用 analytical field；标量逐点数据用 discrete field；复杂规律用 User-defined 子程序。
5. Follow nodal rotation 仅对转动自由度节点且 Nlgeom 开启时生效。
6. 多步接力分析用 initial state field（Other → Initial state），注意文件目录与参考构型选项。

## 关联
- **ch038**：热/电/流体/质量扩散载荷与位移/速度类边界条件的编辑器字段。
- **ch039**：其余 BC 类型与 predefined fields（初速度、硬化、初始应力等）。
- **外部概念**：amplitude 曲线、analytical/discrete field toolset、用户子程序 DLOAD/VDLOAD/DFLUX/UTRACLOAD。
