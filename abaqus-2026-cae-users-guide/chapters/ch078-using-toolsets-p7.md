# Chapter 078: Using toolsets（7/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Feature resume/delete/regenerate/性能调优/特征信息查询、Filter toolset（Butterworth/Chebyshev/Operator 滤波器与 bounding values）、Free Body Cut（创建/选择方法/显示选项）、Options 杂项（内存/视图快捷键/图标缩放）、Geometry Edit toolset 概念（边/面/整个 part 的修复方法、stitching）

## 核心要点
本章是四块内容的拼合：Feature Manipulation 的操作页收尾；Filter toolset 为 Abaqus/Explicit 输出请求定义实时滤波；Visualization 模块的 free body cut 合力/合力矩显示；以及 Geometry Edit toolset（Part 模块 Tools → Geometry Edit）修复导入几何。

## 关键概念
- **Filter（滤波器）**：作用于 Abaqus/Explicit 的 field/history output request，分析运行期间实时滤波，减小 ODB 并避免 aliasing（采样频率低于结果最高频率两倍即失真）。类型：**Butterworth**（幅值最平坦、过渡带宽）、**Type I / Type II Chebyshev**（过渡带窄但有 ripple，Ripple factor 控制允许的振荡）、**Operator**（只加 bounding values 不改数据）。参数：Cutoff frequency（CAE 不检查合理性——太低滤掉有效数据、高于采样率一半则不起作用）、Order（正偶数 ≤20，越高过渡带越窄越耗计算）、默认 Antialiasing filter 按输出间隔自动设截止频率。
- **Bounding values**：Maximum / Minimum / Absolute maximum（每个输出间隔的极值）；可设 Bounding value limit 并勾 `Stop analysis upon reaching limit`；默认对 tensor/vector 各分量分别滤波，也可直接对 invariant（First/Second）滤波。
- **Free body cut**：Visualization 模块中沿网格边界（不能任意平面）定义的截面，显示合力（单箭头，默认红）与合力矩（双箭头，默认蓝）矢量。
- **Geometry Edit toolset**：Part 模块 **Tools → Geometry Edit**，Category 选 Edge/Face/Part 后 Tool 列表切换；多数编辑操作存为特征，可用 Feature Manipulation 删除/抑制来撤销。
- **Stitching**：把相邻裁剪曲面的自由边在容差内缝合为共享边定义的 B-rep 实体；IGES/VDA-FS 导入默认 stitch；有 wire 或内部面时失败；可能把本应分离的 part 缝成一个（Copy part 时可分离不连通区域）。

## 操作要点
- **Feature**：Feature → Resume（恢复最近/全部/选定被抑制特征；resume 子连带父，父不连带子）；Feature → Delete（删父连带子，不可恢复）；Feature → Regenerate（复杂模型可先关 Regenerate on OK 批量改完再统一重生）；Feature → Options 调 self-intersection checks 与 position constraint 重生顺序；Model Tree 右键特征 → Query（名称/状态/父/子/参数，写入 abaqus.rpy 注释）或高亮 parents/children。
- **创建滤波器**：Step 模块 **Other → Filters → Create**（文档路径以提取文本为准：主菜单选择后）→ Create Filter 选 Type → Butterworth/Chebyshev 填 Cutoff frequency 与 Order，Chebyshev 另有 Ripple factor；然后可选 bounding value 类型与 limit、invariant；应用：编辑 Explicit 输出请求时勾 **Apply filter**。
- **Free body cut**：Visualization 模块 Tools → Free Body Cut → Create；截面选择方法：Surfaces→Pick from viewport（可按 feature angle）、Element/Node labels（选 part instance 后输 `1:10` 或 `1:10:2` 形式编号）、Element/Node/Surface sets、Display groups；定义后设 summation point（默认单元面面积质心，可改节点质心或任意点）与分量显示坐标系（默认内部"法向+切向"系，可换 datum CSYS）；编辑时可改组成/求和点/坐标系但**不能改选择方法**；默认仅存于会话，可存 XML/.cae/.odb。
- **Free body cut 显示**：Free Body Cut Manager 勾 Show；Results Tree 高亮；Options → Free Body → General（Show forces/moments、Use constant-length arrows、Resultant/Component 分量显示）、Color & Style（Force/Moment 分页颜色、Scaling 按 Screen size/Model size 百分比）、Labels（颜色/字体/Scientific-Fixed-Engineering 格式/小数位/Threshold 默认 1E-006 以下隐藏）。
- **Options 杂项**：Options 对话框 Memory 页设 kernel 内存上限、reduced memory mode 阈值、几何状态缓存；视图操作快捷键可切换为 CATIA V5、SOLIDWORKS、HyperView、Pro/ENGINEER Wildfire、UGS NX 风格（默认 Abaqus/CAE：pan=Ctrl+Alt+MB2、rotate=Ctrl+Alt+MB1、zoom=Ctrl+Alt+MB3；非默认配置下 magnify 改垂直拖动且 Shift 备选模式不可用；HyperView 的 Ctrl+MB1 旋转与取消选择冲突）；图标缩放默认工具栏 24×24、Model/Results Tree 16×16，重启生效。

## Geometry Edit 方法速查
- **Edge**：Stitch（全局或选边、容差内缝合小缝隙，全局缝合慢）；Repair small（去小边并闭合）；Merge（连边合并删冗余顶点）；Remove redundant entities（冗余顶点/内部边）；Repair invalid（重算无效边）；Remove wire。
- **Face**：Remove（含倒角/圆角/孔；从实体删面会把 part 变壳）；Cover edges（按边环造壳面，封闭后可 solid-from-shell）；Replace（连面合成单面或延伸邻面去凸台）；Repair small；Repair sliver（选面+两点划线分割，去第二区域）；Repair normals（实体 inside-out 翻转；壳统一法向，已对齐则整体反向；非流形壳须逐面处理；Property 模块的 Element Normal 指派随之更新）；Offset（沿法向反向等距偏移，不能用于收/发散面间等距）；Extend；Blend（相切/最短路径/指定 wire 路径在边间生成过渡面）；Face from element faces（由 orphan 单元面造几何面）。
- **Part 级**：Convert to analytical（近似平面转解析面，更快、可参与拉伸等特征操作、更易 stitch）；Convert to precise——Tighten Gaps（快但非完整计算）或 Recompute Geometry（慢、增复杂度、复杂曲面多易失败，最好回 CAD 提高精度重导）。

## 常见误区
- **盲目设 cutoff frequency**：CAE 不校验；先估计结果频率内容。
- **以为 free body cut 可沿任意平面**：只能沿网格边界。
- **在非 Visualization 模块找 free body cut**：只有 Visualization 模块有。
- **全局 stitch 大缝隙**：全局 stitch 只适用于小缝隙且耗时。
- **Recompute Geometry 当万能修**：复杂曲面多时易失败且拖慢后续处理，优先回 CAD 修源文件。

## 要点速记
1. 只要 bounding values 不要滤波，用 Operator 类型。
2. Free body cut 定义方法一经创建不可换，先选对方法。
3. 保存会话对象时勾 `List of active view cuts + free bodies` 才能记住激活状态。
4. 导入 part 先 Query → Geometry diagnostics 高亮 free/invalid 边，再按边→面→整体顺序修。
5. 几何编辑操作是特征，删/抑制特征即撤销编辑。
6. 视图快捷键冲突时（如 HyperView 配置）换配置或走菜单/工具栏。

## 关联
- **ch077**：Feature Manipulation 概念（suppress/resume 规则、再生缓存）。
- **ch079**：Geometry Edit 各工具的具体操作步骤与 Partition toolset 开头。
- **ch084**：view cut 与 free body cut 的关系（view cut 上也可显示 free body）。
- **外部概念**：Abaqus/Explicit Filtering Output and Operating on Output；aliasing/Nyquist 采样定理。
