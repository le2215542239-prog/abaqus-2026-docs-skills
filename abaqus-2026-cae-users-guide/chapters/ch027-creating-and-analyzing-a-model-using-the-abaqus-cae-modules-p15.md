# Chapter 027: Creating and analyzing a model using the Abaqus/CAE modules（15/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Assembly 模块 sets/surfaces 与 toolbox、Instance 菜单、Model Tree 实例操作与 context 切换、Create Instance、linear/radial pattern、translate/rotate/Translate To、Replace、Convert Constraints、Merge/Cut 逐步操作、Constraint 菜单七种约束、装配 Query；Step 模块入门

## 核心要点
本章是 Assembly 模块的"操作手册"部分：Instance/Constraint 菜单每条命令的具体步骤，以及 Model Tree 实例管理。末尾切入 **Step 模块**的角色。查本章的场景：照着步骤创建实例、阵列、定位、约束、合并切割。

## 关键概念
- **Assembly set vs part set**：assembly set 由装配几何创建、可跨实例，用于载荷/边界/输出区域；part set 在装配模块只读，不进 Set Manager，只能在过程中经 Region Selection 对话框选用。
- **Instance 菜单**：Create、Linear Pattern、Radial Pattern、Translate、Translate To、Rotate、Replace、Convert Constraints、Merge/Cut——与 Assembly toolbox 图标一一对应。
- **Switch to part/model context**：Model Tree 右键实例，跳到该实例源 part（Part/Mesh 模块）或源 model 的上下文。
- **Convert Constraints**：把实例上的位置约束"固化"为当前绝对位置；实例不动，但**原始约束不可恢复**。
- **平移/旋转不是特征**：不能事后编辑或删除，只能再施加新变换；用 Query 查看累计变换。

## 命令与 API（界面操作路径）

- **Create Instance**：Instance→Create → Create Instance 对话框选 part 或 model；默认 dependent；不能混合不同 modeling space（3D/2D/axisymmetric）的实例。
- **Linear Pattern**：选实例→鼠标中键结束→对话框设 Direction-1（默认 X）的 Number（≥1，含原件；1 即关闭该方向复制）与 Spacing；可改方向向量。
- **Radial Pattern**：Number ≥2、Total angle（−360°~+360°，正=逆时针）；默认绕 Z 轴，可另选旋转轴线。
- **Translate**：沿任意向量；轴对称实例只能沿旋转轴；与既有约束冲突时仅沿未约束自由度移动，全约束则报错失败。
- **Translate To**：选 movable 与 fixed 实例的面（3D）/边（2D），沿向量移到指定间距；接触按模型尺寸容差计算，非平面间可能不精确；永不接触则不施加平移。
- **Rotate**：3D 选两点定轴，2D 选一个点；**轴对称实例不能旋转**；与约束冲突时报错失败。
- **Replace**：Instance→Replace；只能 part↔part、model↔model；原点对齐，可选继承约束，依赖属性不变。
- **Merge/Cut 对话框**：输新 part 名→选 **Merge: Geometry / Mesh / Both** 或 **Cut geometry**→原实例 **Suppress / Delete**；merge 网格时选节点合并 **Boundary only / All / None** 与 Node merging tolerance；待合并节点以 magenta 高亮确认；容差过大检测到同单元重复节点时会警告（同单元节点永不合并）；cut 时先选被切实例（一个），再选切割实例（须接触/重叠），被切实例的 orphan mesh 保留。
- **Constraint 菜单**（需装配中 ≥2 个实例）：**Parallel Face / Face to Face（带间距）/ Parallel Edge / Edge to Edge（带间距）/ Coaxial（旋转面轴重合）/ Coincident Point / Parallel CSYS**；施加时选 movable 与 fixed 实例上的几何，按箭头方向定 movable 朝向。
- **Model Tree 实例操作**：右键实例——Make Dependent/Independent、**Link Instances**（对话框内逐行指定父 Model/Instance；可勾 Also exclude child instances from simulation）、Unlink、Exclude from Simulation、Switch to part/model context。
- **Query 装配**：查顶点坐标、实例累计平移旋转、顶点间距。

## 常见误区
- **把平移/旋转当特征去编辑**：它们不是装配特征，不可编辑；要改只能加新变换或用 Convert Constraints 固化后重定位。
- **Merge/Cut 用于 model instance**：不支持，命令只接受 part instance。
- **Delete 原实例想找回**：Delete 不可恢复，犹豫时选 Suppress。
- **Radial pattern Number=1**：最小为 2；linear 方向 Number=1 只是关闭该方向。
- **混合 modeling space 实例**：三维/二维/轴对称不能装在同一装配。

## 要点速记
1. 装配约束从 Constraint 菜单施加，至少两个实例才可用。
2. 阵列前先想清是否要 merge 相触实例，避免重复面/节点。
3. 大型装配用 Model Tree 右键菜单管理实例比菜单栏更快。
4. 链接实例可勾同时排除仿真，inp 中不出现子实例。
5. 检查定位结果用 Query 的累计变换与距离，不靠目测。
6. 本章末尾进入 Step 模块：分析步在 Step 模块创建与管理（详见 ch028）。

## 关联
- **ch026**：dependent/independent、merge/cut 的概念与限制。
- **ch028**：Step 模块与分析步概念。
- **外部概念**：Region Selection 对话框、datum 显示选项。
