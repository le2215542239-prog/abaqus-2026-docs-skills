# Chapter 022: Using Additional Techniques to Create and Analyze a Model in Abaqus/CAE（1/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating an assembly composed of a hinge held together by a pin / Creating the cube / Adding the flange to the base feature / Modifying a feature / Creating the sketch plane / Sketching the lubrication hole / Creating a material / Defining a section / Assigning the section / Copying the hinge / Modifying the copy of the hinge / Creating the pin / Assigning the rigid body reference point / Creating an instance of the first hinge / Creating an instance of the second hinge / Positioning the solid hinge piece / Creating and positioning an instance of the pin / Creating the analysis steps / Requesting output / Selecting a degree of freedom to monitor / Creating surfaces to use in contact interactions / Creating an interaction property / Defining a general contact interaction / Application of boundary conditions and load / Constraining the hinge piece with the lubrication hole

## 核心要点
本章是进阶 CAE 教程上半：铰链+销钉装配体建模——参数化特征（拉伸、润滑孔）、部件复制与特征删除、解析刚体销钉、实例定位、双分析步（建立接触→加载）、DOF 监视、general contact 定义。查本章的场景：特征级参数化建模、刚体部件、分步接触建立。

## 关键概念
- **feature（特征）**：部件 = 特征序列，每个特征由参数定义（草图 + 拉伸深度）；改部件 = 改特征参数（如孔半径 0.01 → 0.012 m）。
- **parent/children 特征依赖**：删除父特征会级联删除依赖子特征（删 datum 点连带 datum 轴/面/润滑孔）；删除不可恢复，但可 suppress（抑制）临时移除。
- **Keep internal boundaries**：拉伸时保留与已有实体间的内部面 → 新特征保持为独立 cell，划分网格时无需再分区。
- **preselection**：光标停留时高亮将选中的实体，帮助精确拾取。
- **analytical rigid part**：销钉用 Revolved shell 基准特征 + 旋转轴（绿虚线，草图不可跨越）；刚体参考点位置任意（不赋质量/转动惯量时），对参考点施加的约束/运动作用于整个刚性面。
- **DOF Monitor**：`Output → DOF Monitor` 对某集合某自由度全程监视，结果在 Job 模块以持续更新的 X–Y 图呈现。

## 命令与 API（CAE 操作路径）
- 拉伸加特征：`Shape → Solid → Extrude`，选草图面与定向边；Edit Extrusion 中 Type=Blind 给深度，可反向，toggle Keep internal boundaries。
- Sketcher 要点：connected lines、3-points circle（弧）、center-perimeter circle；约束（horizontal/vertical/tangent/concentric/equal length）；网格质量提示——圆周顶点位置决定节点位置，把顶点放到与圆心同水平面。
- 润滑孔：建 datum plane（三步：点→轴→面），在面上画圆，法向拉伸切除。
- 部件复制：Model Tree 右键部件 → Copy（副本含截面赋值）；改副本前双击使其成为 current（看视口标题栏确认当前部件）。
- 实例定位：Assembly 模块平移/约束定位各实例（两个铰链 + 销钉）。
- 分析步：两个 Static, General 步——Contact（Establish contact）与 Load（Apply load），初始增量均 0.1。
- 输出调整：Contact 步场输出改为只在最后增量写一次；Load 步删除不需要的 CDISP 请求。field output = 低频大区域全分量；history output = 高频小区域选分量。
- General contact：仅解析刚体面需显式定义（销钉外表面 Pin，按颜色选 Brown/Purple 外侧）；Interaction Properties 建 NoFric（Frictionless）；Interactions → Initial 步 → General contact (Standard) → Global property assignment 选 NoFric。

## 参考表
边界条件与载荷方案：

| 名称 | 作用对象 | 第一步（Contact） | 第二步（Load） |
| --- | --- | --- | --- |
| Fixed | 带润滑孔铰链端面 | 全自由度固支 | 保持 |
| NoSlip | 销钉参考点 | 全自由度约束 | 放开自由度 1、5 |
| Constrain | 实体铰链上一点 | 全自由度约束 | 放开自由度 1 |
| Pressure | 实体铰链端面 | — | 施加压力载荷 |

## 常见误区
- **误删父特征**：删除不可恢复；想临时去掉用 suppress。
- **忘记反向拉伸方向**：实体默认向外拉伸，叠加特征时注意 Edit Extrusion 中的方向箭头。
- **接触前不先约束**：接触分析分两步走——第一步先建立接触（所有运动部件约束住），第二步再放开自由度加载。
- **刚体面选错侧**：中空圆柱内外侧颜色不同，按颜色选外侧（接触铰链的一侧）。

## 要点速记
1. 参数化建模 = 改特征参数，不是重画。
2. 拉伸新特征时开 Keep internal boundaries，省去后续 partition。
3. 一个模型一个 assembly；改部件前先确认它是 current。
4. 分步策略：先 Establish contact，再 Apply load。
5. general contact 下只有解析刚体表面要显式定义。

## 关联
- **ch021**：简单悬臂梁教程，本章的基础。
- **ch023**：本章下半——销钉/实体铰链约束修改、分区、网格、作业与后处理。
- **ch017**：general contact 概念背景。
- **外部概念**：特征树（feature tree）、datum 几何、刚体参考点。
