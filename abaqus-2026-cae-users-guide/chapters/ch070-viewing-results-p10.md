# Chapter 070: Viewing results（10/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：表格报告（X–Y/field output/free body/probe）、显示定制的保存、render style/边/颜色/标签/法线/缩放等通用显示选项

## 核心要点
本章讲 Visualization module 的表格报告生成（四类报告的来源与格式控制）与通用显示定制：render style、边可见性/样式/颜色、变形与坐标缩放、标签/符号/法线、以及定制选项的持久化。

## 关键概念
- **报告四类**：X–Y data、field output、free body cut（所有 active cut 的 resultant 力/力矩，恒按全局坐标系）、probe values。
- **Report position**：integration point / centroid / element nodal（每单元贡献一值）/ unique nodal（每节点单值；节点类变量只能 unique nodal，单元类需外推+平均）。
- **abaqus_2026.gpr**：display options 文件，启动时自动加载为默认设置。
- **Render style**：Wireframe / Filled / Hidden / Shaded，plot state–independent，叠加图的未变形形状可单独设。

## 操作路径
**报告生成**（Report→XY / Field Output / Free Body Cut；probe：Report→Probe values 或 Probe Values 对话框 Write to File）：
- **File**：Name + Select 浏览；`Append to file`（关=覆盖）。
- **Output Format**：X–Y/field/probe 用 `Number of significant digits`；free body 用 `Decimal places`；Number Format 按钮选格式。field/free body 可选 annotated（易读）或 **CSV**（导出表格软件）。
- **Layout**：限制表宽（字符数）；多 X–Y 对象/多变量可各成一表或合并单表（合并 X–Y 需对齐 X 值，不匹配时插值/外推）；field output 报告按当前 display group 内每个 region（材料/截面/单元类型兼容的部分）各出一表并标注。free body 报告可选全局或各自局部坐标系（仅 free body 数据）。
- **数据选择**：X–Y 选数据对象；field output 选变量（Variables tab，勾整变量或展开分量），可当前帧或多帧；section point 选 `All` 或 `Single`（Settings 按钮开 Field Report Section Point Settings）；free body 自动含所有 active cut（Free Body Cut Manager 控制），可设 force/moment 阈值（默认 1E-006，小于阈值报 0）。
- **Sorting**：按任一列升/降序；CAE 内部单元用**负单元标签**标识，按标签排序时聚在顶部或底部。
- **汇总**：X–Y 默认只有数据值；field output 默认含数据值+列 min/max 摘要+列合计；probe 恒含数据值，可选 min/max 与合计。复数形式由 Result Options 控制。
- 位置兼容性表（行=ODB 保存位置，列=报告位置）：Integration Point 行全 Yes；Centroid 行 Centroid/Element Nodal/Unique Nodal；Element Nodal 行 Element/Unique Nodal；Unique Nodal 行仅 Unique Nodal。接触面变量（CNORMF/CSHEARF/CPRESS/COPEN/CSLIP/CSHEAR1/CSHEAR2）只能 element nodal。同位置已有数据时直接读取。

**定制选项的保存**：
- 主菜单保存 display options → 写入 `abaqus_2026.gpr`，启动自动加载。
- 另可保存到 XML/MDB/ODB（全量或按 plot state 选存）；MDB/ODB 打开时自动应用；XML 经加载成为当前会话设置。

**通用显示选项**（Options→Common / Superimpose，plot state–independent）：
- **Render Style**（Basic tab）：Wireframe（显边不显面，内外边可见）/ Hidden（遮挡边不可见）/ Filled（仅外面均色）/ Shaded（加光照）。也可用 Render Style toolbar 图标。Shaded 下 symbol/material orientation 图建议开 translucency。
- **Translucency**：除 wireframe 外所有 render style 适用。
- **Fill color**：仅 filled/shaded，contour 图不适用。
- **Edge visibility**：`All edges / Exterior edges / Feature edges / Free edges / No edges`；均质 solid 与 composite/continuum shell 边界处显示 free/feature edge。
- **Feature angle**：法向差大于该角的单元间边为 feature edge；默认 20°，越大越少；解析刚面恒画全部段边。
- **Edge style/color**：线型/粗细/颜色；个别单元/面可用 Color Code 覆盖（个别边色仅 wireframe/hidden 有效，个别填色仅 filled/shaded 有效）。
- **Scaling**：deformation scaling（大位移分析默认 1.0；小变形分析自动缩放使最大变形=模型最大尺寸的 10%）；coordinate scaling（X/Y/Z 分别缩放节点坐标）；shrink（单元绕质心均匀收缩，如 0.40）——tessellated contour 方法才支持 shrink 显示。
- **Labels**：Set Font for All Model Labels 统一字体；element/face/node labels 各自 Show+颜色；node symbols 形状+颜色。
- **Normals**（Normals tab）：Show normals + `On elements`/`On surfaces`，颜色/Length（默认 Medium）/Line Thickness/Arrowhead；箭头一般在外表面质心。
- **Entity Display**（ODB Display Options）：BC/connector/坐标系/point element 等符号显隐（当前步帧）；Visualization 中只能改符号大小；particle element 边可用 Wireframe/Hidden/Filled；默认只显示 session 坐标系与参考点；显示过多实体显著影响性能；connector 也可经 display group（每个 connector 是一个 element set）控制。
- 其他 general options：Sweep/Extrude（2D 模型 3D 显示）、Mirror/Pattern、Curved Lines & Faces（二/三次曲边显示细化）、Elements with No Results 颜色、Idealizations（beam profile/shell thickness/thermal fluid pipe）、Model Change（查看被移除单元）。

## 常见误区
- **期望 unique nodal 报告不用平均**：单元类变量必须外推+平均，averaging 选项会影响报告值。
- **filled 图里找个别单元边色**：个别边色只对 wireframe/hidden 有效。
- **以为 CSV 与 annotated 只是扩展名不同**：是两种排版，CSV 供电子表格导入。
- **在 contour 图设 fill color**：不适用。

## 要点速记
1. 出报告前先定 display group——field output 报告按 region 分表。
2. 阈值功能清理 free body 报告小数值。
3. 内部单元看负标签。
4. 常用显示风格存进 abaqus_2026.gpr。
5. 小变形分析记得检查 deformation scale 是不是自动放大。

## 关联
- **ch069**：probe 操作
- **ch071**：display body/camera/约束显示、sweep/mirror 等
- **外部概念**：region（结果平均区）、CSV
