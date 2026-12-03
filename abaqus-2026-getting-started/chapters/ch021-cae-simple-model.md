# Chapter 021: Creating and Analyzing a Simple Model in Abaqus/CAE

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Understanding Abaqus/CAE modules / Understanding the Model Tree / Creating a part / Creating a material / Defining a homogeneous solid section / Assigning the section to the cantilever beam / Assembling the model / Creating an analysis step / Requesting data output / Applying a boundary condition / Applying a load / Assigning mesh controls / Assigning an Abaqus element type / Creating the mesh / Creating and submitting an analysis job / Viewing the results of your analysis / Summary

## 核心要点
本章是 Abaqus/CAE 的完整入门教程：用悬臂梁模型走完 Part → Property → Assembly → Step → Load → Mesh → Job → Visualization 全流程。查本章的场景：第一次用 CAE 建模，或需要回顾每个模块的标准操作路径。

## 关键概念
- **module（模块）**：每个模块定义建模的一个方面（Property 定义材料/截面、Step 选分析过程、Visualization 即后处理器，单独许可名为 Abaqus/Viewer）；模块顺序即建模逻辑顺序，但可来回切换（有明显先后约束）。
- **model database（.cae）**：CAE 存储模型的数据库；完整模型包含生成 inp 文件并提交分析所需的一切。
- **Model Tree**：模型条目层级的可视化；容器带括号数字；排列顺序固定反映建模顺序；双击容器即创建条目，覆盖主菜单/管理器的大部分功能。
- **instance（实例）**：dependent 实例的网格挂在原 part 上，independent 实例单独划分网格；一个模型只有一个 assembly。
- **homogeneous solid section**：最简单截面类型 = 材料引用 + 可选平面应力/应变厚度；赋给区域后该区域获得截面关联的材料属性。

## 命令与 API（CAE 操作路径）
| 步骤 | 操作 |
| --- | --- |
| 部件 | Model Tree 双击 Parts；进入 Sketcher 画二维轮廓；命名、选类型/建模空间/基准特征/approximate size |
| 材料 | 双击 Materials → Mechanical → Elasticity → Elastic，输入 E=209.E3 MPa、ν=0.3（Tab 换格） |
| 截面/赋值 | 双击 Sections 建 homogeneous solid section；双击 Section Assignments 赋给部件区域 |
| 装配 | 双击 Assembly → Instances；实例草图原点对齐装配坐标系原点 |
| 分析步 | 双击 Steps → Static, General，命名 BeamLoad；Basic/Incrementation/Other 页签 |
| 输出 | 右键 Field Output Requests → Manager；表格显示各请求在各步状态（Created）；Edit 打开编辑器，Preselected defaults 可恢复默认；复选框：黑勾=全部输出，灰勾=部分输出 |
| 边界 | 双击 BCs → Initial 步 → Mechanical → Symmetry/Antisymmetry/Encastre → ENCASTRE（全自由度固支）；单箭头=平动约束，双箭头=转动约束 |
| 载荷 | 双击 Loads → BeamLoad 步 → Pressure，幅值 0.5 MPa，默认均匀分布 + ramp 幅值 |
| 网格控制 | Mesh 模块仅菜单/工具栏操作；Mesh Controls：Hex + Structured（绿色区域=结构化网格） |
| 单元类型 | Element Type：Standard / Linear / 3D Stress，Hex 页选 Incompatible modes → C3D8I |
| 划分 | Seed → Part（全局种子 10.0）→ Mesh → Part |
| 作业 | 双击 Jobs 建 Deform；右键 Submit；状态：Submitted/Running/Completed/Aborted；右键 Results 进 Visualization |

## 常见误区
- **顺序倒置**：不能给尚未创建的几何赋截面属性——模块虽有弹性，依赖关系是硬约束。
- **Aborted 后不读信息区**：输入文件问题或异常终止都在 message area 报告。
- **误以为默认输出不足**：每步自动生成默认输出请求，写默认 section point、每增量写出，入门算例直接够用。

## 要点速记
1. 建模动线 = Model Tree 自上而下：Parts → Assembly → Steps → Loads（BC 在 Initial 步创建，自动 Propagated 到后续步）。
2. 视口中用鼠标中键（button 2）确认选择完成。
3. 云图默认变量取决于分析过程（本例为 von Mises stress）；用 Result → Field Output 或 Field Output toolbar 切换。
4. 默认画最后一步最后一帧；prompt 区按钮切换帧。
5. 保存习惯：提交作业前 `File → Save` 存 .cae。

## 关联
- **ch003**：同一流程的更早版本（overhead hoist），含单位制讨论。
- **ch022 / ch023**：进阶 CAE 技术（铰链装配、特征修改、分区、显示组）。
- **ch024**：Visualization 模块的完整后处理能力。
- **外部概念**：Abaqus keyword browser table（模块 → keyword 对照）。
