# Chapter 004: Abaqus Basics（2/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Displaying and customizing a deformed shape plot、Checking the model with Abaqus/CAE、Generating/Reviewing tabular data reports、Replacing the analysis step、Modifying the output requests、Modifying the material definition、Changing the element library、Postprocessing the dynamic analysis results、Choosing between implicit and explicit analysis、Cost of mesh refinement、Summary

## 核心要点
本章完成 overhead hoist 算例后半：后处理（变形图、表格报告）、把静力分析替换为 Abaqus/Explicit 动态分析并重跑，最后系统对比 implicit 与 explicit 的选型原则与网格加密成本。需要决定用 Standard 还是 Explicit、或学习基本后处理操作时查阅。

## 关键概念
- **Deformation Scale Factor**：变形图放大系数，Options→Common→Basic 标签中设 Uniform + 数值（如 `10.0`），或 Auto-compute 自动缩放；state block 会显示当前系数。
- **Field Output Report**：Report→Field Output 生成表格报告（.rpt 文件），可按 Integration Point / Unique Nodal 位置输出 S、U、RF 等变量，含 min/max 及所在单元/节点。
- **Replace Step**：右键 step 选 Replace 可将分析步整体替换为另一 procedure（如 Static, Linear perturbation → Dynamic, Explicit）；能转换的模型属性（BC、载荷、接触）保留，不能转换的被删除。
- **动态分析附加要求**：Abaqus/Explicit 需要材料密度（本例钢 `7800` kg/m³，General→Density）；单元库需切到 **Explicit**（Mesh→Element Type）。
- **time-history animation**：Animate→Time History 播放变形时程动画；Options→Animation 可改 Play Once 与 Frame Rate。

## 关键操作
1. 显示/定制变形图：Plot→Deformed Shape；Options→Common 设置 Uniform 放大系数（如 10.0）或 Auto-compute。
2. 用 Visualization module 检查模型：画 undeformed/deformed 形状、显示节点与单元编号、核对边界条件——在提交前确认网格与 BC 正确。
3. 生成表格报告：Report→Field Output，Variable 页选位置（Integration Point 输出 S11；Unique Nodal 输出 U1、U2、RF1、RF2），Setup 页命名报告 `Frame.rpt`，按需开关 Column totals，逐次 Apply 追加写入同一文件。
4. 改造为动态分析：
   - 材料加密度 7800 kg/m³；
   - Assembly 下建几何 set `center`（geometry-based set 在改网格后自动更新；mesh-based set 需重建）；
   - 右键 step `Apply load` → Replace → **Dynamic, Explicit**，time period 设 `0.01` s；
   - Mesh module 中把 set `all` 的 Element Library 改为 Explicit；
   - 重新提交 job。
5. 动态结果后处理：Animate→Time History 看变形时程；动画控制按钮依次是 play/pause、first、previous、next、last。

## 参考表：Abaqus/Standard 与 Abaqus/Explicit 关键差异

| 项目 | Abaqus/Standard | Abaqus/Explicit |
| --- | --- | --- |
| Element library | 完整单元库 | 适合显式分析的单元，为 Standard 子集 |
| Analysis procedures | General + Linear perturbation | 仅 General |
| Material models | 广泛 | 与 Standard 类似，另允许 failure material models |
| Contact formulation | 健壮的接触求解能力 | 能解最复杂接触问题 |
| Solution technique | 基于刚度的解法，无条件稳定 | 显式积分，条件稳定 |
| 磁盘/内存 | 迭代多，占用大 | 同规模下明显更小 |

## 网格加密成本（重要经验法则）
- **Explicit**：成本 ∝ 单元数 ×（1/最小单元尺寸）。三维均匀网格各向加密 2 倍：单元数 ×8、最小尺寸减半再 ×2，总成本 ×16；磁盘/内存只随单元数 ×8。
- **Implicit**：成本与自由度（dof）的关系依赖于问题（单元 connectivity 影响），经验上约 ∝ dof²。同例加密 2 倍：dof ×8，成本约 ×64。网格较均匀时，模型越大 Explicit 的成本优势越明显。
- **选型原则**：平滑非线性问题 Standard 更高效；波传播问题必选 Explicit；接触/材料复杂导致 Standard 迭代难收敛的静力/准静态问题，用 Explicit 可能更划算。

## 表格报告解读（Frame.odb 示例）
- 应力报告：S.S11 在积分点输出，min −294.116E+06（单元 5）、max 294.116E+06（单元 7）。
- 位移报告：U.U1/U.U2 在节点输出，最大竖向位移 −4.66972E-03（节点 3）。
- 反力报告：RF.RF2 在节点 4、5 各 5.E+03，Total = 10.E+03——**与外载平衡是必做的 sanity check**。

## 常见误区
- **Explicit 模型忘加密度**：动态分析没有密度的材料定义不完整。
- **忘切 Element Library**：从 Standard 转 Explicit 时必须在 Mesh module 改单元库，否则单元类型不匹配。
- **跳过结果合理性检查**：Summary 明确要求"always check that the results satisfy basic engineering principles, such as equilibrium"——反力与外载求和应为零。
- **以为加密网格对两种求解器成本一样**：implicit 成本约按 dof² 增长，远高于 explicit 的线性×尺寸反比增长。

## 要点速记
1. 提交前用 Visualization module 图形检查几何、网格与边界条件。
2. 变形图默认自动放大；写报告时用 Uniform 系数控制可比性。
3. 表格报告（Report→Field Output）是验证平衡与峰值的最快途径。
4. Replace Step 可复用 BC/载荷，但转换后务必检查被删属性。
5. Standard↔Explicit 选型看问题性质：平滑非线性用 Standard，波传播/难收敛接触用 Explicit。

## 关联
- **ch003**：hoist 算例前半（建模与提交）。
- **ch012 / ch013**：Explicit 时间积分与稳定性的深入讨论。
- **ch007**：implicit/explicit 选型在 continuum 算例中再次演练。
- **外部概念**：条件稳定 vs. 无条件稳定、自由度规模与求解成本。
