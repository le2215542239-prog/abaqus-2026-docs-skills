# Chapter 007: Interacting with Abaqus/CAE（6/7）—— 选择过滤器、graphics display options、打印输出

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：cycling selections；groups while selecting；interior surfaces；selection options（type/position/preselection/drag shape/drag net）；select before procedure；graphics display options；display lists/antialiasing/highlight/translucency/drag mode/background colors；printed image formats/layout/size/resolution/import to other software；print 任务页

## 核心要点
本章讲 Selection toolbar 的过滤器体系、Graphics Options 的性能调优，以及 viewport 图像打印/导出为 PNG/SVG/TIFF/PS/EPS 的格式与尺寸规则；出报告图片或显卡显示异常时查本章。

## 关键概念
- **Selection toolbar 过滤器**：类型过滤（cells/faces/edges/vertices、nodes/elements，及 Instances、Skins、Stringers 等；默认全选但排除 skins/stringers，需选对应过滤器才能选中它们）+ 位置过滤 + drag 形状 + drag 网络；过滤器列表随模块与 procedure 更新，无效工具灰显。
- **位置过滤**（仅 procedure 内可用）：Objects closest to the screen（默认开；关掉后可用 prompt area Next/Previous 在穿透线上的全部候选间循环）；Interior/exterior：内外都可 / 仅外部（多数默认）/ 仅内部（Select From Interior Entities，默认隐藏于工具组，用于创建 surface 或 solid offset mesh 选内表面）。
- **Preselection**：光标停下时高亮将选对象；歧义时光标带省略号并高亮全部候选；大模型下预选举高亮有延迟，关闭可提高显示速度。
- **选择歧义判定**：光标周围小方块内的同类对象 +（3D 中）垂直屏幕穿过光标的直线上的同类对象都算候选；方块大小不随缩放变化——放大模型可减小歧义。

## 操作要点
- **Ctrl+A**：按当前过滤器选中 viewport 内全部对象（视图自动 fit；快捷键不可定制）。
- **Drag-select 形状**：Rectangle（默认，两点对角）、Circle（圆心+圆周点）、Polygon（逐点点击，button 2 结束，顶点数不限）。
- **Drag-select 网络（选中规则）**：inside only / inside or crossing（默认）/ crossing only / outside or crossing / outside only。
- **先选后启动 procedure**：Selection 工具（toolbar 首项，仅无活动 procedure 时可用）默认开启；启动 procedure 时按类型过滤预选——只保留第一个合法对象并直接进入第二步；无法判断先后则全部取消；多步选择的后续步骤必须现场重选或用 selection group；procedure 前的选择不能存组。
- **选择中用 group**：viewport 右键可把 display group 或 selection group 追加进当前选择。

## Graphics Options（View→Graphics Options，全部 viewport、仅会话内保存；固化须改 abaqus_v6.env）
- 启动时自动检测显卡并设置；不支持的显卡需手动调（新显卡推荐设置见 www.3ds.com/simulia Support 页）。
- **Use display lists**：首次绘制稍慢（构建列表），后续更快；Visualization module 无效。
- **Antialiasing**：改善曲线/斜线显示；部分系统可关闭提速。
- **Highlight method**：Hardware Overlay 性能最好但非所有显卡支持。
- **Translucency mode**：Fast（性能优先）/ Accurate（渲染优先）。
- **Drag mode**：Fast (wireframe) / As is（旋转/平移/缩放过程中的显示方式）；另有 Auto-fit after rotations 选项。
- **Background colors**：单色或双色渐变，作用于所有 viewport。

## 打印与图像导出（File→Print）
- **格式**：Windows 打印机直打；print command 直发 PostScript 打印机；或存 PNG（默认 8-bit 256 色，可选 24-bit/系统色深）、SVG（XML 矢量）、TIFF（默认 8-bit）、PS、EPS。
- **打印内容选择**：Print 字段选 All Viewports（含绘图区外的）或 Current Viewport；Print viewport decorations（标题/边框，去边框须关掉）；Print viewport backgrounds（关闭时 PS/EPS/Windows 打印=白底，TIFF/PNG/SVG=透明底）；Print viewport compass。打印复现 canvas 上层叠关系——被遮挡部分不输出。
- **布局**：页面可用尺寸=纸张大小的总页尺寸−边距；Windows 打印机在 Printer Properties 改纸张，PostScript 在 Postscript Format Options 改；portrait/landscape；始终**保持 viewport 纵横比**（打印前在 canvas 上摆好 viewport 形状）。
- **尺寸方法**：Windows 打印机：Fit to page（默认）/ Use size on screen / Use settings（给定宽或高，另一边按比例算）；EPS/TIFF/PNG/SVG：Use size on screen（默认）或设定宽/高（EPS 用英寸或毫米，TIFF/PNG/SVG 用像素）。
- **质量**：PS/EPS 可选 vector（分辨率无关；低分辨率放大可能有孔洞，可用 Resolution 字段定 dpi；Shading Quality 控制曲面光照质量，不影响文件大小）或 raster（缩放/旋转会失真，先摆好 viewport 再输出；分辨率以打印机为上限，选"可接受的最低分辨率"）。
- **导入其他软件**：Windows 上 Ctrl+C 复制当前 viewport 到剪贴板（.bmp、屏幕分辨率）可 Ctrl+V 粘贴——线上查看够用，打印质量不行；要打印就用 PS/EPS。

## 常见误区
- **选不中 skin/stringer**：默认被排除，先在过滤器中选 Skins/Stringers。
- **选内部面选不到**：确认 interior/exterior 过滤器和 Select From Interior Entities（隐藏图标需展开）。
- **贴剪贴板的图打印模糊**：剪贴板只有屏幕分辨率 .bmp，正式图片用 PS/EPS 或高像素 TIFF/PNG。
- **改了 Graphics Options 重启失效**：会话级设置，固化要写 abaqus_v6.env。
- **抱怨打印图像比例变形**：Abaqus/CAE 恒保纵横比，变形来自事后外部软件缩放。

## 要点速记
1. 选不中先查类型过滤器与 closest to screen 开关。
2. 大模型卡顿：关 preselection、开 display lists、drag mode 用 Fast。
3. 出报告图：摆好 viewport 形状 → File→Print → TIFF/PNG（透明底）或 EPS（印刷）。
4. 框选默认 inside or crossing，只要全包对象就切 inside only。
5. Ctrl+A 快速全选当前过滤类型。

## 关联
- **ch006**：选择方法（angle/topology 等）与视图操纵。
- **ch008**：打印图像的颜色/目的地/各格式定制细节。
- **外部概念**：abaqus_v6.env、display group。
