# Chapter 003: Abaqus Basics（1/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Preprocessing, simulation, and postprocessing、Components of an Abaqus analysis model、Starting Abaqus/CAE、Components of the main window、What is a module?、What is the Model Tree?、Overhead hoist analysis、Units，及 overhead hoist 算例前半（part/material/section/assembly/step/output/BC/load/element/mesh/job/data check）与后处理入门

## 核心要点
本章是全书第一个完整算例（overhead hoist 桁架）的前半部分：讲清 Abaqus 分析的三阶段流程、模型组成、Abaqus/CAE 主窗口与模块体系、单位制约定，并完整走通"建 part → 材料/截面 → assembly → step → 载荷边界 → 网格 → 提交 data check → 运行"的建模主线。第一次用 Abaqus/CAE 建模时按本章操作。

## 关键概念
- **三阶段流程**：Preprocessing（Abaqus/CAE 建模生成 input file）→ Simulation（Abaqus/Standard 或 Abaqus/Explicit 后台求解）→ Postprocessing（Visualization module 读 .odb 显示 contour、动画、变形图、X–Y 图）。
- **mesh（网格）**：模型全部 element 与 node 的集合；节点坐标 + 单元 connectivity 构成模型几何。网格越密结果越精确但耗时越长，加密时结果收敛到唯一解。
- **element section properties**：节点坐标无法完全定义的几何数据（如壳厚度、梁截面尺寸），作为单元物理属性单独定义。
- **overhead hoist 算例**：销接桁架，左端固定、右端滚支、面外约束；250 kN 载荷；先用 Abaqus/Standard 算静力挠度与峰值应力，再用 Abaqus/Explicit 研究突加载荷的动态响应。
- **step-dependent objects**：interaction、load、boundary condition 都是 step-dependent，必须指定在哪些分析步激活。
- **data check analysis**：正式求解前先跑数据检查，验证模型定义正确且磁盘/内存足够。
- **independent vs. dependent part instance**：independent 单独划分网格；dependent 的网格跟随原 part（默认）。

## 模块体系（Module list 顺序即建模逻辑顺序）

| 模块 | 任务 |
| --- | --- |
| Part | 草绘或导入单个部件几何 |
| Property | 创建 section 与 material 定义并赋给部件区域 |
| Assembly | 创建 part instance 并在全局坐标系定位（一个模型只有一个 assembly） |
| Step | 创建分析步与输出请求 |
| Interaction | 定义接触、tie/equation/rigid body 等约束；仅在 Interaction 中定义的表面才有接触 |
| Load | 载荷、边界条件、预定义场 |
| Mesh | 生成有限元网格 |
| Optimization | 拓扑优化任务 |
| Job | 创建、提交、监控分析作业 |
| Visualization | 后处理图形显示 |
| Sketch | 创建二维 sketch 供拉伸/旋转成三维部件 |

主窗口组成：title bar、menu bar、toolbars、context bar（含 Module list）、Model Tree / Results Tree（共用左侧面板，Model/Results 标签切换）、toolbox area、canvas 与 viewport、prompt area、message area 与 command line interface（共用底部区域，内嵌 Python 解释器，`>>>`/`...` 提示符）。

## 关键操作（overhead hoist 建模主线）
1. 启动：`abaqus cae` → Start Session 对话框选 **Create Model Database: With Standard/Explicit Model**。其他选项：With Electromagnetic Model、Open Database、Run Script、Start Tutorial、Recent Files（最近 5 个文件）。
2. 建 part：Model Tree 双击 **Parts** 容器 → Create Part 对话框命名 `Frame`，选 two-dimensional planar deformable body + wire base feature，Approximate size 填 `4.0`（用于确定 Sketcher 图纸与网格间距，取部件最大尺寸量级）。自动进入 Sketcher：先画粗略矩形，删自动约束，用 Add Constraint（Parallel、Equal length）与 Add Dimension 精确化（顶边 1 m、底边 2 m、左右边 oblique 1 m），Create Lines: Connected 画内部杆，Split 工具分割底边。**File→Save 存 .cae；Abaqus/CAE 不会自动保存，切换模块时应保存。**
3. 材料：双击 **Materials** → 命名 `Steel` → Mechanical→Elasticity→Elastic → Young's modulus `200.0E9`、Poisson's ratio `0.3`。
4. 截面：双击 **Sections** → 命名 `FrameSection`，Category=Beam、Type=Truss → Cross-sectional area 可直接输入表达式 `pi*0.025**2/4.0`。再到 part 分支双击 **Section Assignments**，框选整个 part 赋截面（可同时创建名为 `all` 的 set）。
5. Assembly：创建单一 dependent instance；二维模型必须位于全局 1–2 平面内。
6. Step：双击 **Steps** → 命名 `Apply load`，Procedure type 选 **Linear perturbation** → **Static, Linear perturbation**。
7. 输出请求：默认写入 .odb。**Field Output Requests**＝低频、大范围变量；**History Output Requests**＝高频、小范围（如单节点位移）。本例接受默认。
8. 边界与载荷：左下角全约束、右下角仅约束竖向（自由度 dof 按 1/2/3 方向标注）；非全局方向约束需定义局部坐标系；施加 250 kN 集中载荷。
9. 单元类型：二维 truss element（只承受轴向拉压，适合销接框架）。
10. 网格：两阶段——先 seed 边（按单元尺寸或数量），再 mesh part instance；本例每杆一个单元。
11. Job：双击 **Jobs** → 命名 `Frame`。右键 job 选 **Data Check** 做数据检查；状态依次显示 Check Submitted / Check Running / Check Completed / Submitted / Running / Completed / Aborted。data check 无错后右键选 **Continue** 正式求解；也可直接 Submit 合并两步；Run Mode 选 Queue 可走批处理队列。同名 job 文件存在时会提示覆盖。

## 参考表：一致单位制（Table 1. Consistent units）

| 量 | SI | SI (mm) | US (ft) | US (inch) |
| --- | --- | --- | --- | --- |
| Length | m | mm | ft | in |
| Force | N | N | lbf | lbf |
| Mass | kg | tonne (10³ kg) | slug | lbf s²/in |
| Time | s | s | s | s |
| Stress | Pa (N/m²) | MPa (N/mm²) | lbf/ft² | psi |
| Energy | J | mJ (10⁻³ J) | ft lbf | in lbf |
| Density | kg/m³ | tonne/mm³ | slug/ft³ | lbf s²/in⁴ |

本书通篇用 SI。Abaqus 本身不带单位，**全模型单位必须一致**。US 单位用户注意密度单位（手册值常已乘重力加速度）。

静力分析必须施加足够边界条件防止刚体运动，否则刚度矩阵奇异（"numerical singularity" / "zero pivot" 警告）。各维度可能的刚体运动：三维——1/2/3 向平移 + 绕 1/2/3 轴转动；轴对称——2 向平移 + 绕 3 轴转动（仅轴对称刚体）；平面应力/应变——1/2 向平移 + 绕 3 轴转动。动态分析中惯性力可抑制无限瞬时运动，求解器警告通常指示其他建模问题（如过度塑性）。

## 常见误区
- **未约束刚体自由度**：静力分析出现 numerical singularity / zero pivot 警告时，先检查是否缺少平移/转动约束。
- **单位混用**：Abaqus 不检查单位，SI(mm) 与 SI 混用是最常见错误来源。
- **指望几何贴近即产生接触**：装配中两表面物理接近不等于有相互作用，必须在 Interaction module 显式定义。
- **忘记保存**：Abaqus/CAE 不自动保存模型数据库。

## 要点速记
1. 建模顺序遵循 Module list：Part → Property → Assembly → Step → Interaction → Load → Mesh → Job。
2. 提交正式分析前必做 Data Check，确认无 error 后再 Continue。
3. 二维模型必须放在全局 1–2 平面。
4. Field output 低频大范围、History output 高频小范围，按需请求以控制 .odb 体积。
5. 网格密度权衡精度与成本；结果随加密收敛到唯一解。

## 关联
- **ch004**：hoist 算例后半——变形图、表格报告、改用动态分析步重算。
- **ch005**：truss/beam/shell/continuum 各单元族的系统介绍。
- **ch016**：step-dependent 对象与多步分析的完整讨论。
- **外部概念**：有限元离散化、刚度矩阵奇异性、单位一致性。
