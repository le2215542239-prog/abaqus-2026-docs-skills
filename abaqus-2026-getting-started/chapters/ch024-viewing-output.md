# Chapter 024: Viewing the Output from Your Analysis

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Displaying output / Which variables are in the output database? / Reading the output database / Customizing a model plot / Displaying a deformed shape plot / Superimposing the undeformed shape / Displaying a contour plot / Selecting the variable to plot / Customizing a contour plot / Animating a contour plot / Displaying a vector symbol plot / Customizing the symbol plot / Displaying a material orientation plot / Customizing a material orientation plot / Displaying an X–Y plot / Customizing an X–Y plot / Creating stress/strain vs time data objects / Combining the data objects / Plotting and customizing the stress-strain curve / Probing an X–Y plot / Creating a node list path / Displaying results along a node list path / Summary

## 核心要点
本章是 Visualization 模块系统教程（示例 ODB：弹性泡沫块半球冲头压入，三步分析）：打开 .odb、变形/叠加/云图/符号/材料方向图、动画、X–Y 曲线（含 combine、probe、path）。查本章的场景：后处理操作路径速查。

## 关键概念
- **Field Output vs History Output**：field = 低频（如每 10 增量）、大区域、全分量，用于变形图/云图/动画；history = 高频（可每增量）、小区域、选分量，用于 X–Y 图。几何非线性分析请求应变时默认写对数应变（LE）。
- **title block / state block**：视口底部标识模型描述、ODB 名、求解器、日期 / 步、增量、步时间；`Viewport → Viewport Annotation Options` 可关。
- **deformed variable**：多数过程默认写位移 U 并以其为默认变形变量；传热等不写节点向量的过程无法显示变形图。
- **plot options 仅当前视口有效，不跨会话保存**。
- **inp 对照**：field 输出由 `*OUTPUT, FIELD` / `*NODE OUTPUT` / `*ELEMENT OUTPUT` / `*CONTACT OUTPUT` 控制；history 由 `*OUTPUT, HISTORY, FREQUENCY=1` 等控制。

## 命令与 API（CAE 操作路径）
- 打开 ODB：`abaqus fetch job=viewer_tutorial` 取文件；Start Session → Open Database，File Filter 选 Output Database (*.odb)（Abaqus/Viewer 只显示 .odb）。
- 叠加图：允许多 plot states 后加 Undeformed Shape；`Options → Superimpose` → Other → Translucency 关闭、Offset 设 Uniform 0.001。
- 云图：`Plot → Contours → On Deformed Shape`；默认 12 等间隔、逐帧重算最值；`Options → Contour` → Basic 改间隔数（16），Limits 页 Specify 固定上下限（超限区浅灰/深灰显示），Auto-compute + Show location 显示极值位置。
- 动画：deformed/contour/symbol/material orientation 均可做 time history 动画，沿用对应图型选项。
- 符号图：Field Output toolbar 选 Symbol → U → RESULTANT 画位移向量幅值。
- 材料方向图：积分点处材料方向 triad；Material Orientation Plot Options 改轴色（RGB）与 Size。
- X–Y：Results Tree 右键 History Output → Filter（如 *U2*）；Axis Options（Scale/Title/Axes 页）、Curve Options、Chart Options（网格线/区域）、Chart Legend Options（Inset 后拖动）；多视口 Viewport → Create / Tile Vertically。
- 数据派生：Create XY Data → ODB history output 建 Strain/Stress 对象 → Operate on XY data → `combine("Strain","Stress")` 消去时间得应力-应变曲线。
- Probe：`Tools → Query → Probe values`，X–Y 图上 toggle Interpolate between points，Write to File 写 abaqus.rpt。
- Path：Results Tree → Paths → Node list，节点范围语法 `1:601:40`（起:止:步长）；Create XY Data → Path → Y Values 选 U, Magnitude。

## 常见误区
- **固定云图上下限后忘恢复**：Specify 的 limits 对之后所有帧、所有变量生效，跨帧比较时有用、浏览时误导。
- **以为云图间隔数即图例条目数**：设定 N 间隔时图例显示 N+1（含越界区间）。
- **第一步没有速度/加速度**：非动态步不计算 V/A，X–Y 选不到这些变量属正常。
- **新曲线继承旧 chart 设置**：派生曲线图继承上一图的定制，必要时手动恢复默认。

## 要点速记
1. field 输出看全场分布，history 输出看时间历程——按用途选请求类型。
2. 选变量先 Field Output toolbar，复杂选项（如 Section Points）用 Result → Field Output 对话框。
3. 跨帧对比先固定 contour limits；找极值位置用 Show location。
4. 应力-应变曲线 = 两条历史曲线 combine(X,X) 消时间。
5. 沿边取数据用 Node list path（`起:止:步长`），不必逐点拾取。
6. 定制只对当前视口有效且不保存——出报告前最后做定制。

## 关联
- **ch015**：X–Y 派生（swap/differentiate/乘常数）提取刚度。
- **ch016**：X–Y 场输出按步提取（Active Steps/Frames）。
- **ch014**：Probe values 查积分点应力验证外推误差。
- **abaqus-2026-output skill**：输出请求与变量标识符的完整参考。
- **外部概念**：ODB 结构（steps/frames/instances）、abaqus.rpt 报告文件。
