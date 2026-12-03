# Chapter 062: Viewing results（2/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：field output toolbar、五种变量选择、section points、复数结果、averaging、坐标变换、field output 运算

## 核心要点
本章讲 Visualization module 中如何选择与加工 field output：五种变量角色、section point 数据选择、复数结果显示形式、结果平均与区域边界控制、坐标系变换，以及用表达式/帧组合创建新 field output。

## 关键概念
- **Field Output toolbar**：快速选择 Primary/Deformed/Symbol 变量及不变量/分量；Status 与 Stream 变量只能在 Field Output 对话框选。同步开关（plot state synchronization）开时自动切换图状态。
- **Complex results**：稳态动力学步中变量为复数（实部+虚部成对保存），列表中描述前带星号 `*`。
- **Result regions**：结果平均的区域，默认=截面赋值区域（ODB regions），也可自定义为 element sets 或 display groups。
- **Averaging threshold**：节点处各单元贡献的相对差异超过阈值则不平均（结果在该节点不连续）。
- **变量 tag**：`s{步}f{帧}_变量名`，如 `s1f2_S`，用于在表达式中引用不同步/帧的场输出。

## 操作路径
**五种变量（Field Output 对话框各 tab）**：
- **Primary Variable**：contour/probe/等值面 view cut/路径结果；ODB 列出当前步帧全部变量（带 `*` 为复数）；MDB 列出 (L)载荷/(P)预定义场/(B)边界条件/(I)相互作用，复数只显示实部。可选 invariant 或 component。
- **Deformed Variable**：只列 nodal vector 量（如 U）；viewport 即时更新变形形状与 state block。
- **Symbol Variable**：矢量/张量变量；矢量显示 resultant，张量显示全部主分量，可选具体分量。
- **Status Variable**：按结果准则判定单元失效并移除；ODB 含 `STATUS` 变量时默认启用（≤0.5 移除；STATUS=1 激活/0 失效）；默认不作用于 undeformed 图，可开启。不列 surface-based 变量。
- **Stream Variable**：只列节点处矢量变量（通常选 V 速度）；仅 node-centered 矢量可用于流线。

**Section points（Result→Section Points）**：Selection method=`Categories`（按 section 类型/材料/截面点数/梁截面几何分组）。Active locations 选 `Bottom`/`Top`；3D shell 或 composite solid 的积分点变量 contour 图可选 `Top and bottom` 同时显示（其他情形只显示 Bottom）。默认底=SNEG、顶=SPOS。在 Category 表选类别与位置，再从 **Available Section Points in Cross-Section** 选具体截面点，Apply。影响后续 contour/symbol/material orientation 图、表格报告、probe、路径 X–Y。也可 `by ply` 选择铺层及层内位置（conventional shell 双面壳显示；continuum shell/solid 为分离的 2D contour front）。

**复数结果形式（Result→Options 相应项）**：可选 magnitude、phase angle、real、imaginary、value at angle、complex envelope。magnitude 等在不变量之后计算（实虚不变量平方和开根），real/imaginary 与 complex envelope 在不变量之前算。harmonic animation 恒用 value at angle（0°–180° 半周期或 −180°–180° 全周期）。

**结果计算与平均**：
- node-based 变量（如 U）直接读节点值，默认全局坐标系显示，可应用 nodal transformation 或用户坐标系。
- element-based 变量（如 S）先按单元类型/形状外推到节点（积分点/质心数据；节点保存的数据不外推），再条件平均；外推值不如积分点值准确，关注区网格要细。
- **averaging 控制**（Result→Options→Computation tab）：显示 `Field output values`（默认）或 `Discontinuities`（相邻单元差，此时 threshold 不适用）；threshold 在"先算不变量/分量再平均"时可用，调高更平滑。
- **Region boundaries**：toggle `Use region boundaries`（开=不跨区平均，突出边界不连续）；区域来源 `ODB regions`（默认）/`Element sets`/`Display groups`（选择时的定义快照，之后改 display group 不影响）；未包含在区域内的单元用 no results 颜色；默认 feature edges 作为附加边界（角度在 ODB Display Options 的 Feature Angle 设；按未变形模型算），toggle off `Include shell/membrane feature edge boundaries` 可跨 feature edge 平均。
- **Caching**：结果缓存提速但占内存；换变量/换 ODB 自动清缓存；远程 ODB 可降低或禁用更新监控频率。

**坐标变换（Result→Transform 或 Field Output 选项）**：默认 element-based 结果用预处理定义的坐标系、node-based 用全局系。可选应用 nodal transformations、变换到 user-specified 坐标系、或对节点矢量做角度变换。用户坐标系变换默认包含变形效应（scale factor 恒为 1.0），可关闭只看未变形状态；可调整显示以计入坐标系刚体运动（观察相对运动坐标系的位移）。矢量量（U/V/A）用最终矢量投影变换，不是坐标差分。

**创建新 field output**：
- **From fields（Create Field Output 对话框）**：表达式=tag+运算符+变换+标量，按 Python 求值（语法错误抛非特定异常）。规则：只允许同类型/子类型；复数运算只用实部；两矢量或两张量间不支持乘除；张量运算作用于分量数据（如 abs(S) 后压力不变量仍可能为负；sin(S) 外推后可能超出 [−1,1]）；不同区域的场不能混合运算。示例：`s1f2_S - s1f1_S`（两增量应力差）；`20.0 * log10(s1f1_POR/Pref)`（声压分贝）；变换示例选 Transformation 后生成 `s1f10_S.getTransformedField(datumCsys=o_CSYS_1)`。
- **From frames（Create Field Output From Frames 对话框）**：选帧后可 sum（线性组合，常用于组合 load case 并命名新"load case"）、min、max。Abaqus 不做物理一致性检查（不同 BC 的 load case 也能叠加）；张量运算在局部系（可得时）进行，并假定非一元运算的局部系一致。
- 新变量存于 **session step**；保存到 ODB 需以写权限打开。复数创建的场只含实部。提取不变量（如 Mises）再画 contour 可能与原不变量云图不同（计算顺序不同）。PEEQ/PEMAG 类恒正变量外推可能出负值，CAE 内部 clamp 到 0。

**接触输出选择**：CPRESS/COPEN/CSLIP/CSHEAR1/CSHEAR2 等非运动标量从所有 continuum 单元面合并为单一数据集，重叠面合并；膜/壳的 SPOS/SNEG 分开；双面或 node-based 面按接触对单独成集，命名形如 `CPRESS SECONDARY NAME/MAIN NAME`、`CPRESS SPOS`、`CPRESS SNEG`；单接触对数据（不求和）可用 Create Field Output 或脚本访问。CPRESS/CSHEAR 只能在节点 probe，且相应面须在当前 display group 内。

## 常见误区
- **把外推节点值当积分点精度**：外推降低精度，重点区域加密网格。
- **在表达式里对复数求虚部**：场运算只用实部。
- **以为 frame 叠加有物理校验**：没有，自行判断叠加合理性。
- **改 display group 后指望区域边界自动更新**：边界按选择时的快照。

## 要点速记
1. 快速换变量用 Field Output toolbar；status/stream 进对话框。
2. 壳/复材结果先选 section point 再下结论。
3. 云图不连续先查 averaging threshold 与 region boundaries。
4. 用 `sNfM_VAR` tag 在表达式中跨步/帧运算。
5. 新建场输出默认只在 session step，要保留就写回 ODB。

## 关联
- **ch061**：变量五角色与诊断
- **ch063**：后处理坐标系创建、contour 选项
- **外部概念**：CPRESS/COPEN/CSLIP、harmonic animation、session step
