# Chapter 079: Using toolsets（8/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：几何修复策略、由 orphan 单元建 part、Geometry Edit 各工具操作（stitch/repair small/merge/remove redundant/repair invalid/remove wire/remove faces/cover edges/replace/repair small faces/sliver/normals/offset/extend/blend/face from element faces/convert analytical/precise）、Partition toolset 引入（作用/特征属性/为何 partition/边分割方法）

## 核心要点
本章是 Geometry Edit toolset（Part 模块 **Tools → Geometry Edit**，Category=Edge/Face/Part）的操作细节与修复策略，末尾引入 Partition toolset。所有修复操作都存为 part 的特征——可用 Model Tree 删除/抑制来撤销。

## 修复策略（官方推荐顺序）
1. **先用 Query 的 geometry diagnostic tools** 查 invalid/imprecise 实体、free edges、short edges、small faces、尖角。
2. 用鼠标右键建临时 **selection groups**：诊断高亮区域→复制到 selection group→粘贴进 Geometry Edit 的选区。
3. 用 **display groups** 隐藏面/cell 看清复杂 part 内部。
4. **增量修复**：小批面/边逐步修，每步确认结果。
5. **尽量保持实体完整**：用 Replace（面）和 Repair small（边/面），避免 Remove faces 把实体变壳。
6. **避免产生 wire**：实体/壳上产生 wire 后很难重建面。
7. **去圆角/倒角**：Replace + Extend neighboring faces。
8. **相切面**：小面用 Repair small（直接延伸剩余面，结果可能不精确）；大面用 Replace（按底层点逼近）。
9. **修完再查有效性**：Model Tree 右键 part → **Update validity**（耗时，全部修完再做；已 valid 的 part 不会被修成 invalid）。
10. **修复完成后再做 partition**：修复操作可能删掉已有 partition。

## 各工具操作要点（Tools → Geometry Edit → Category/Method）
- **Edge/Stitch**：缝合 free edge 缝隙（全局或选边、容差控制），可补回先前删掉的小面/圆角/倒角位置；manifold 与 non-manifold 均可。
- **Edge/Repair small**：删小边并修邻边闭合；完成提示 Update validity（应选 Yes）。
- **Edge/Merge**：选一边即自动沿连接边扩展到分支，合并为单边并删冗余顶点。
- **Edge/Remove redundant**：删冗余顶点（边上多余点）与冗余边（内部边）。
- **Edge/Repair invalid**：重算边定义数据；Query 显示只剩 invalid 边时用。
- **Edge/Remove wire**：删 wire edges。
- **Face/Remove**：删面（含倒角/圆角/孔）；可只删选面或整个特征；实体删面后 cell 全部转壳。
- **Face/Cover edges**：选封闭边环生成壳面；多环生成多面；不适合很凸的面（按所选边所在平面投影生成）；封闭后可 solid-from-shell。
- **Face/Replace**：连通面合成单一更光顺的面，或延伸邻面去凸台/小细节；结果面很凸时不要用（依赖底层几何）。
- **Face/Repair sliver**：选含 sliver 的面+面上两点，连线分割面，删较小区域；小区域相对较大时操作失败。
- **Face/Repair normals**：实体体积为负（inside-out）时翻转；壳统一法向（已对齐则整体反向）；**不翻转 Property 模块 Element Normal 手动指派过的法向**；non-manifold 壳须逐面操作；先 Query → Shell element normals 评估。
- **Face/Offset**：沿源面法向反向等距偏移造壳面（中面建模用）；可用 target faces 计算厚度/偏移（逐节点算厚度，划网格后用 Part Display Options 的 Render shell thickness=1 查看，或用 Assign thickness and Offset 复核）；恒定偏移，不能用于收敛/发散面之间等距。
- **Face/Extend**：Specify edges（沿所选边延）或 Specify faces（沿全部自由边延）；距离方式：Distance（可量测）/ Up to target faces（黄色高亮，`Trim to extended underlying target surfaces` 控制是否按延伸后的目标面裁剪）/ Up to reference representation；目标面未完全包围时提示只对相交边子集延伸；延伸面替换原面。
- **Face/Blend**：两组连边间生成过渡面——tangent（光滑相切）、shortest path（平面）、指定 wire 路径；边与面混合时新面垂直于已有面并自动伸缩自由边。
- **Face from element faces**：由 orphan 单元面节点位置生成几何面，自动 stitch 邻面，默认与网格关联（可改），Model Tree 显示为 `Face from mesh` 特征；选面应在尖角处终止以形成合理特征边（跨尖角选的面可能无法 top-down 划分）；实体单元同一单元两侧面不可合为单面；默认缝合小缝隙（可调容差或关掉边缝合，推迟 stitch 更高效；解析面拟合不能推迟）。
- **Part/Convert to analytical**：近似平面等转解析表达，确认警告后执行；修完查 Update validity。
- **Part/Convert to precise**：Tighten Gaps（快，非完整计算）或 Recompute Geometry（精确但慢、增复杂度、可能产生 invalid 实体；imprecise 数量变多时考虑 suppress/delete 该操作；最好回 CAD 提高精度重导）。

## 由 orphan mesh 建几何 part 的流程
1. **Face from element faces** 逐面覆盖全部外表面（自动 stitch 邻面）。
2. 其他 Geometry Edit 工具去多余边/小面；必要时 convert to precise。
3. 实体 part 用 **Create solid from shell** 填充。
4. suppress/delete orphan mesh，重新划分网格。

## Partition toolset 引入
- 入口：**Tools → Partition**（或模块 toolbox）；Create Partition 对话框顶部 Type 选 Edge/Face/Cell，Method 列表随之切换；多数工具一次可分割多个对象（drag select、Shift、Ctrl、angle 法）。
- 用途：定义材料边界、载荷/约束区域、输出请求区域、加内部边做种子细化、把复杂 3D 区域切成自动划分器能处理的简单区域。
- 作用域：Part/Property 模块的 partition 属于 part（出现在所有实例中，不能在实例上改）；assembly 相关模块的 partition 只属于 assembly。
- Partition 是特征：可编辑/删除/抑制/恢复，随重生更新；改法受限的 partition 只能删了重建。
- **边分割方法**：Specify parameter by location（边上拾点）、Enter parameter（0–1，箭头指示方向）、Select midpoint/datum point、Use datum plane（与一组边相交处分割，便于对齐一组 partition）。

## 常见误区
- **先 partition 后修几何**：修复可能删 partition，顺序反过来。
- **对很凸的面用 Cover edges/Replace**：两者都依赖平面投影或底层几何，凸面会失败或失真。
- **修完立即提交不查有效性**：修边/删线后应 Update validity。
- **以为 Repair normals 会统一所有法向**：Element Normal 手动指派的不会被翻转。

## 要点速记
1. 修复顺序：诊断 → selection group → 小步修 → 最后 Update validity。
2. 保持实体完整优先：Replace/Repair small 优于 Remove faces。
3. 每个修复都是特征，错了在 Model Tree 删/抑制即可回退。
4. 由 orphan mesh 重建几何时面选择止于尖角。
5. Convert to precise 后 imprecise 变多就回退该特征。
6. Partition 按作用域建：要跨实例就在 Part/Property 模块建。

## 关联
- **ch078**：Geometry Edit 方法总览（边/面/part 方法清单）。
- **ch080**：Partition 的面/cell 分割方法及操作页。
- **ch081**：Query toolset 的几何诊断。
- **ch010/ch011**：导入 part 的精度/有效性概念（valid、precise、tolerance）。
- **外部概念**：midsurface modeling；B-rep 实体表达。
