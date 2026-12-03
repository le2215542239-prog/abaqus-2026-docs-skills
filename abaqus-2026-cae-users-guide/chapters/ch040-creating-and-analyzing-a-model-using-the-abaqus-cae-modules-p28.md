# Chapter 40: Creating and analyzing a model using the Abaqus/CAE modules（28/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Defining a saturation field / an initial void ratio field / a pore pressure field / a fluid cavity pressure field / fluid & solid electric potential fields / an ion concentration field；Understanding the role of the Mesh module；Entering and exiting the Mesh module；Mesh attributes and controls；The meshing process；Mesh generation；Top-down / Bottom-up meshing；Mesh technique color coding；Mesh refinement / optimization / verification；Displaying a native mesh；Meshing independent and dependent part instances；What are mesh seeds?；Controlling the seed density；Constraining seeds；Applying curvature control；Can I seed a face or a cell?

## 核心要点

本章前半收尾 predefined fields（Load module 中 Category: Other 的各类初始场定义对话框），后半进入 Mesh module 总览：mesh 生成流程（赋属性→生成→细化→优化→验证）、top-down 与 bottom-up 两大路线、区域颜色编码、mesh seeds 的概念与曲率控制。查"如何在 CAE 里定义初始场"或"Mesh module 整体工作流"时用本章。

## 关键概念

- **Predefined field（Category: Other）**：在 Load module 通过 "Creating predefined fields" 流程创建；本组字段（saturation、void ratio、pore pressure、fluid cavity pressure、electric potential、ion concentration）多数**只能在 initial step 创建/修改**。
- **Mesh seeds**：沿区域边放置的标记，指定目标 mesh 密度；区域边界与内部密度均由边上的 seeds 决定。part/instance seeds（白色）由整体平均单元尺寸产生；edge seeds（品红）优先于 part/instance seeds。
- **Top-down meshing**：自几何向下生成节点/单元，mesh 严格贴合几何，自动化程度高，含 structured/swept/free 三技术；载荷与边界条件自动关联到 mesh。
- **Bottom-up meshing**：自二维实体（几何面、单元面、2D 单元）向上生成三维 hex 为主的 mesh；手工、增量式，mesh 不必贴合几何，仅适用于 3D 实体；仅在 top-down 失败时推荐使用。
- **Mesh technique color coding**（Mesh defaults color mapping 下）：green=structured，yellow=swept，pink=free，light tan=bottom-up，orange=当前单元形状下不可划分。
- **Curvature control**：seed 时按边曲率+目标单元尺寸自动加密小曲率特征，避免单一目标尺寸对小特征过粗。
- **Seed constraints**：edge seeds 可约束（固定单元数），part/instance seeds 不可；仅 tri/tet free mesh 一般严格匹配 seeds，其他情况 CAE 可能重分布。

## 命令与 API

- **Pretrained field 编辑器操作共性**：`Distribution` 字段选 `Uniform` 或解析场（analytical field，可现场新建）；输入初值 → `OK`。各字段要点：
  - **Saturation**：初值 0.0（无饱和）–1.0（全饱和）；创建后显示绿色方块。
  - **Initial void ratio**（Abaqus/Standard 孔隙介质节点）：`Elevation distribution` 选 `Linear`/`Constant`；`Void ratio 1` + `Vertical coordinate 1`，线性时需第二点（`Point 2`）；也可 `From output database file`（指定文件、Step/Increment 选 `Last` 或 `Specify`、勾选 `Interpolate midside nodes` 跨网格插值）或用户子程序 `VOIDRI`。创建后显示沙棕色方块。
  - **Pore pressure**（耦合孔压扩散/应力分析节点初值 uw）：同样支持 Uniform(高程线性)/ODB 文件/用户子程序 `UPOREP`；显示品红方块。
  - **Fluid cavity pressure**：选 `Fluid cavity interaction`，输入压力值；仅 initial step；参考点处显示绿色菱形。
  - **Fluid / Solid electric potential、Ion concentration**：Uniform 或解析场，输入初值；显示绿色方块。
  - 用户子程序注意：job editor 的 General tab 只能指定**一个**子程序文件，多个子程序须合并为一个文件。
- **Mesh module 主菜单**：Seed、Mesh、（进入后出现）等菜单；context bar 的 `Object` 字段切换 Part/Assembly。
- **seed 菜单**：主菜单 Seed → Part / Edge By Number / Edge By Size / Edge Biased 等；`Visible Objects` 工具栏可持久显示 seeds。
- **Show native mesh**：`Visible Objects` 工具栏图标，在几何与 mesh 表示间切换；Job module 提交前可用来确认整个 assembly 已划分；orphan 单元显示不受其影响。

## 代码示例

本章为 GUI 操作指南，无代码示例。

## 参考表

| 颜色（Mesh defaults） | 含义 |
|---|---|
| green | structured meshing |
| yellow | swept meshing |
| pink | free meshing |
| light tan | bottom-up meshing（须手工在 Mesh Controls 指定，CAE 不自动指派） |
| orange | 当前 element shape 下不可划分 |
| 蓝色（Assembly）/白色（Part） | dependent instance |

| 对比项 | Top-down | Bottom-up |
|---|---|---|
| 方向 | 几何→节点/单元 | 2D 实体→3D mesh |
| 几何贴合 | 严格贴合 | 不必贴合，须自查关联性 |
| 单元 | 任意可用类型 | 全 hex 或 hex 为主 |
| 适用 | 1/2/3D | 仅 3D 实体 |
| 过程 | 基本自动化 | 手工、增量式 |
| 载荷/BC 传递 | 自动关联 | 须检查 mesh-geometry 关联 |

## 常见误区

- **大面积 fully constraining seeds**：过度约束会使 mesh generator 无法重分布 seeds 导致失败；尽量保持 unconstrained，只约束少数边。
- **忽略 bottom-up mesh 的几何关联**：载荷/边界条件施加在几何上，bottom-up mesh 可能未关联几何，施载区域必须检查关联，否则载荷传递失败。
- **用 bottom-up 作为首选**：其手工成本高，仅当 top-down 无法生成合格 mesh 时才用。
- **以为 dependent instance 可直接划分**：dependent instance 须切到 Part 上下文划分原 part，mesh 自动套用到所有实例；independent instance 在 Assembly 上下文直接划分，且原 part 不可再划分。
- **在非 initial step 修改这些初始场**：本组 predefined fields 只允许在 initial step 创建/修改。

## 要点速记

1. Mesh 流程五步：赋属性/设控制 → 生成 → 细化（seeds/Partition/Virtual Topology/Edit Mesh）→ 优化（remeshing rules，adaptive remeshing）→ 验证。
2. seeds 只是"目标密度"；只有 tri/tet free mesh 通常严格匹配，hex/quad 常被重分布。
3. edge seeds（品红）覆盖 part/instance seeds（白色）；partition 产生的新边默认获得 part/instance seeds。
4. swept/revolve 区域的边 seeds 会自动沿扫掠路径传播到匹配边。
5. 进入 Mesh module 先看颜色：绿/黄/粉/棕/橙直接告诉你每个区域的划分技术与可划分性。
6. 提交 job 前用 Show native mesh 检查装配网格完整性。
7. 初始场（saturation、void ratio、pore pressure 等）统一走 Load module → Predefined Field → Category: Other，且仅限 initial step。

## 关联

- **ch041**：单元类型指派、mesh 失败处理、medial axis vs advancing front、virtual topology 等 Mesh module 深入概念。
- **ch042**：structured/mapped/swept/free/bottom-up 各技术的几何条件与参数。
- **外部概念**：Abaqus/Standard 耦合孔压扩散-应力分析（initial void ratio/pore pressure 的分析背景）；用户子程序 VOIDRI、UPOREP。
