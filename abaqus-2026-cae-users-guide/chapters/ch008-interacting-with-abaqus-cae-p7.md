# Chapter 008: Interacting with Abaqus/CAE（7/7）—— 打印图像的颜色、目的地与各格式定制

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Choosing image color；Choosing destination；Customizing for Windows printer / PostScript printer or file / EPS file / TIFF, PNG, SVG files

## 核心要点
本章是打印输出（File→Print）的格式定制细节：颜色模式、目的地选择，以及 Windows 打印机、PostScript、EPS、TIFF/PNG/SVG 各自的 Options 对话框参数；正式出图前对照本章逐项设置。

## 关键概念
- **Rendition（颜色模式）**：Print 对话框 Settings 中选择 Black&White（白底黑图）、Greyscale（灰度近似）、Color（屏幕颜色近似）。
- **Destination**：直发 Windows 打印机（可选打印机、份数、纸张、方向、边距、质量、日期与 SIMULIA logo）；无 Windows 驱动或其他平台时选 PostScript 格式并指定 print command；或存文件：PNG/SVG（适合 HTML/网页）、TIFF（适合嵌入文字处理文档）、PS（与直发 PostScript 打印机一致）、EPS（嵌入大文档的单幅图）。
- 所有 Print 对话框设置仅会话内保存。

## 各格式 Options 参数

### Windows 打印机
| 参数 | 说明 |
| --- | --- |
| Orientation | Portrait / Landscape |
| Units | Inch / Millimeter（决定 Image Size 与 Margins 的单位） |
| Quality | Coarse≤2 MB / Medium≤10 MB / Fine≤50 MB（限制发往打印机的文件大小，与图像尺寸和打印机设置共同决定分辨率） |
| Date and logo | 默认图像顶部带日期时间与 Abaqus/CAE logo，可分别去除 |
| Image Size | Fit to page（默认）/ Use size on screen（超出页面部分被裁掉）/ Use settings below（给宽或高，按比例算另一边） |
| Margins | Top/Bottom/Left/Right；可为 0 但打印机通常至少 0.25 英寸（6 mm） |

纸张大小在 Printer Properties（驱动 Document Properties）中设置；边距不随方向变化而重排——Portrait 的 Top 值在 Landscape 下成为 Left，Right 值成为 Top。

### PostScript（打印机或文件）
Paper Size（标准页尺寸列表）、Orientation、Margins（规则同上）、Text Rendering（PostScript fonts 或文字输出为小位图）、Resolution（标准分辨率列表，默认 150 dpi；raster 有效分辨率受输出设备限制，选可接受的最低值省空间）、Image Format（Vector 默认 / Raster）、Shading Quality（仅 vector：曲面着色精细度，不影响分辨率与文件大小）。

### EPS
Image Size（Use size on screen 或按英寸/毫米指定宽或高，保纵横比）、Text Rendering、Resolution（默认 150 dpi）、Image Format（Vector 默认 / Raster；raster 缩放会失真）、Shading Quality。

### TIFF / PNG / SVG
- Image Size：Use size on screen（默认，显示实际像素值）或 Use settings below（像素指定宽或高，保纵横比；**最大边长 4096 像素**）。
- 彩色 PNG/TIFF：默认 8-bit（256 色）；关掉 Reduce to 256 colors 后，Windows 用 24-bit（167 万色）、Linux 同显示设置——文件更大但更贴近屏幕显示。
- 入口：File→Print（或 File toolbar 打印图标）→ 输入 File name → Format 选 TIFF/PNG/SVG → 点对应 Format Options。

## 常见误区
- **存 TIFF 颜色发灰**：默认 Reduce to 256 colors，真彩色需手动关闭。
- **想无边距打印**：硬件限制，通常至少 0.25 英寸。
- **raster EPS 放大后模糊**：raster 分辨率相关，需缩放请选 Vector。
- **Use size on screen 直打被裁**：该方法不做缩放，超出页面即裁掉。

## 要点速记
1. 印刷用 Vector EPS/PS，网页用 PNG/SVG，文档嵌入用 TIFF。
2. 大图像先确认 4096 像素上限（TIFF/PNG/SVG）。
3. 批量打印前用 Quality 控制发往打印机的数据量。
4. 去 logo/日期在 Windows 打印机 Options 中设置。
5. 出图前在 canvas 摆好 viewport 形状——纵横比以此为准。

## 关联
- **ch007**：打印格式概念、布局/分辨率原则与 Graphics Options。
- **ch005**：背景图/影片——Print viewport backgrounds 控制其输出。
- **外部概念**：viewport decorations、PostScript vector vs raster。
