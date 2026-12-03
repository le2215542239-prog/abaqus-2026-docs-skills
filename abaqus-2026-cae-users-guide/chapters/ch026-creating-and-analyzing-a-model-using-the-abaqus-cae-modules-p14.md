# Chapter 026: Creating and analyzing a model using the Abaqus/CAE modules（14/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Property 模块 Special 菜单与 Query 指派查询、Assembly 模块角色、dependent/independent 实例、实例链接与排除、model instance、定位工具与位置约束、Translate To、Replace、pattern、Merge/Cut、datum、特征操作、装配剖分与查询、参考点

## 核心要点
本章从 Property 模块收尾（Special 菜单、Query 验证指派）进入 **Assembly 模块**：创建 part/model instance、在全局坐标系中定位、约束与布尔合并。查本章的场景：装配建模、选 dependent 还是 independent 实例、合并/切割实例、用 model instance 复用子装配。

## 关键概念
- **Special 菜单（Property 模块）**：**Skin**（skin reinforcement）、**Inertia**（点质量/转动惯量/热容、阻尼）、**Springs/Dashpots**（两点间或接地弹簧阻尼器）。
- **Property 模块 Query**：Section assignments、Regions missing sections（可存成 set）、Beam orientations、Material orientations、Rebar orientations、Ply stack plot、Disjoint ply regions。
- **Dependent instance**（默认）：仅是指向原 part 的指针，共享几何与网格；不能单独划分网格/剖分/虚拟拓扑，但可建 set、加载荷边界、定义 connector 指派；省内存、inp 文件小。**Independent instance**：几何副本，可独立网格化与剖分，费内存。
- **Model instance**：整个模型作子装配实例化；**总是 dependent**；不支持 pattern、Replace、Exclude、Merge/Cut、Link、Partition、Virtual Topology；只带入初始步的面-面/自接触；Explicit 模型实例不能拷入任何主模型类型。
- **位置约束 vs Interaction 约束**：Assembly 的位置约束只管初始位置（装配特征），Interaction 模块约束分析自由度。
- **Auto-offset**：新建实例默认坐标系对齐全局原点，可给 X 向（轴对称为 Y 向）偏移避免重叠。

## 命令与 API（界面操作路径）

- **切换依赖属性**：Model Tree 右键实例→**Make Dependent / Make Independent**。dependent→independent 保留网格；反向转换会**删除**实例上的网格、剖分与虚拟拓扑。同一部件的实例必须全为同一类型（变通：复制部件再实例化）。
- **Link Instances**：Model Tree 选子实例右键→Link Instances，指定父模型实例；全选某部件实例时部件也被链接；部分链接会创建 `—LinkedCopy` 新部件；链接对象不可编辑，位置由父实例决定，视口显灰色。
- **Exclude from Simulation**：右键实例→Exclude/Include；排除后约束保留，显深灰色。
- **定位**：Instance→Translate / Rotate（向量起止点 + 转角）；**Translate To**（沿向量平移直到所选面/边与固定实例相距指定距离；轴对称实例平移向量须平行于旋转轴；接触不等于定义了相互作用，须在 Interaction 模块定义）。
- **位置约束**（Instance→Constraint）：Parallel Face、Face to Face、Parallel Edge、Edge to Edge、Coaxial、Coincident Point、Parallel CSYS；三维通常需 3 个、二维 2 个约束；CAE 不阻止过约束与重叠。
- **Replace**：用另一 part/model 的实例替换；新实例原点对齐原实例原点，可选继承约束；依赖属性不变。
- **Pattern**：linear/radial 阵列（Instance→Pattern）；相触实例须 Merge 成单实例否则有重复面/节点；pattern 不支持 model instance。
- **Merge/Cut**：**Instance→Merge/Cut**；merge 选项 **Geometry / Mesh / Both**；节点合并 **Boundary only（默认）/ All / None** + Node merging tolerance；默认删重复单元；cut 用几何"die"切"blank"，须接触或重叠，**不能用壳实例切割**；含虚拟拓扑的实例不能 merge/cut；merge 后**梁截面指派、rebar 方向、composite layup、材料方向不映射**，须重建。混合 merge independent+dependent → 结果为 dependent。
- **Datum**：Part 模块创建的 datum 随实例移动；Assembly 模块创建的 datum 只跟随其参考点——与部件关联的 datum 应在 Part 模块创建。
- 其他：Instance→Partition 剖分装配；Query toolset 查询装配（顶点坐标、间距）；Reference Point 工具创建参考点。

## 常见误区
- **对 dependent 实例剖分/划网格**：不允许；改原部件或转 independent（会丢网格）。
- **相交部件 merge 时删除相交边界**：Abaqus 只能映射单一截面到相交区，结果可能不符合意图——应**保留相交边界**。
- **Translate To 接触当作接触定义**：几何贴近不定义相互作用，须在 Interaction 模块建接触。
- **model instance 上做 Merge/Replace/Exclude**：不支持；抑制子实例须回原模型操作。
- **Assembly 模块建部件级 datum**：平移旋转实例时不跟随，设计意图丢失。

## 要点速记
1. 默认用 dependent 实例：省内存、一次网格化、inp 小；螺栓阵列配 dependent + pattern。
2. 合并相触实例可避免昂贵的 tie constraint，得到相容网格。
3. merge 后立刻重建梁截面指派、rebar 方向与 composite layup。
4. 用 Query 的 Mesh gaps/intersections 检查合并网格的小缝隙与不相容面。
5. 装配定位是"约束 + 平移/旋转"迭代过程，用 prompt 区 Previous 回退。
6. 子装配复用优先 model instance；Explicit 实例不能混入 Standard 主模型。

## 关联
- **ch025**：截面与方向指派（merge 后需重做）。
- **ch027**：Instance 菜单、Model Tree 操作与约束菜单的逐步操作。
- **外部概念**：tie constraint、orphan mesh part、输入文件实例化（*INSTANCE）。
