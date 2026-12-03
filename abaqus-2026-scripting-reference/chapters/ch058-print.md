# Chapter 058: Python commands / Print commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：PrintOptions、EpsOptions、PageSetupOptions、PngOptions、PsOptions、SvgOptions、TiffOptions object

## 核心要点
本章覆盖打印与图像输出的选项对象：`session.printOptions`（渲染与打印机行为）、`session.pageSetupOptions`（页边距/纸张方向）、以及各图像格式选项 `session.pngOptions/svgOptions/tiffOptions/epsOptions/psOptions`。配合 `session.printToFile(...)` / `printToPrinter(...)` 使用（命令本体见 Session commands 章）。

## 关键概念
- **PrintOptions**：控制渲染色彩、是否含视口装饰/背景/罗盘、打印命令与临时文件清理。
- **PageSetupOptions**：页面设置——图像大小、单位、质量、四边边距、方向、logo/日期。
- **PsOptions/EpsOptions**：PostScript 输出——纸张、分辨率、字体替换规则、矢量/光栅格式、着色质量。
- **PngOptions/SvgOptions/TiffOptions**：仅含 `imageSize`（SIZE_ON_SCREEN 或 (宽,高) 像素对）。
- **minWidth/minHeight**：矢量类为 10 mm（约 0.4 in）；光栅类为当前屏幕分辨率下 10 mm 对应像素数（约 50 px）。
- **imageFormat**：VECTOR 或 RASTER；DPI_1200 仅在 VECTOR 时可用。

## 命令与 API
所有对象均只有 `setValues(...)`（无返回值）：

- `PrintOptions.setValues(rendition=COLOR, vpDecorations=ON, vpBackground=OFF, compass=OFF, printCommand='lpr', deleteTemporaryFiles=ON, reduceColors=OFF)`
  - `rendition`：BLACK_AND_WHITE / GREYSCALE / COLOR。
  - `deleteTemporaryFiles`：打印机不支持 print spooling 时应设 False。
  - `reduceColors`：真彩降为 256 色以减小文件，会损失质量。
- `PageSetupOptions.setValues(imageSize=FIT_TO_PAGE, units=INCHES, quality=MEDIUM, topMargin=0.5, bottomMargin=0.5, leftMargin=0.5, rightMargin=0.5, orientation=PORTRAIT, logo=ON, date=ON)`
  - `imageSize`：FIT_TO_PAGE / SIZE_ON_SCREEN / (宽,高) Floats；`quality`：COARSE/MEDIUM/FINE；`orientation`：PORTRAIT/LANDSCAPE；边距 ≥ 0。
  - 异常：leftMargin+rightMargin 使图像宽 < minWidth，或 topMargin+bottomMargin 使图像高 < minHeight → RangeError。
- `PsOptions.setValues(paperSize=LETTER, topMargin=0.5, ..., orientation=PORTRAIT, logo=ON, date=ON, resolution=DPI_150, fontType=PS_IF_AVAILABLE, imageFormat=VECTOR, shadingQuality=MEDIUM)`
  - `paperSize`：LETTER/LEGAL/LEDGER/A0–A5；`fontType`：PS_ALWAYS/PS_IF_AVAILABLE/AS_DISPLAYED；`resolution`：DPI_75/150/300/450/600/1200；`shadingQuality`：EXTRA COARSE/COARSE/MEDIUM/FINE/EXTRA FINE；边距单位为英寸；同样可能抛 RangeError。
- `EpsOptions.setValues(imageSize=SIZE_ON_SCREEN, units=INCHES, resolution=DPI_150, fontType=PS_IF_AVAILABLE, imageFormat=VECTOR, shadingQuality=MEDIUM)`：`imageSize` 为 (宽,高) Floats（单位由 units 定）或 SIZE_ON_SCREEN；越界 RangeError。
- `PngOptions.setValues(imageSize=SIZE_ON_SCREEN)` / `SvgOptions.setValues(imageSize=SIZE_ON_SCREEN)` / `TiffOptions.setValues(imageSize=SIZE_ON_SCREEN)`：imageSize 为 SIZE_ON_SCREEN 或 (宽,高) Ints，范围 (minWidth,minHeight) ≤ (w,h) ≤ (maxWidth,maxHeight)，越界 RangeError。

## 代码示例
```python
# 高清 PNG 截图
session.pngOptions.setValues(imageSize=(1920, 1080))
session.printOptions.setValues(rendition=COLOR, vpDecorations=OFF,
                               vpBackground=ON)
session.printToFile(fileName='contour', format=PNG, canvasObjects=(vp,))
# 矢量 EPS，1200 dpi
session.epsOptions.setValues(imageFormat=VECTOR, resolution=DPI_1200,
                             shadingQuality=FINE)
session.printToFile(fileName='fig1', format=EPS, canvasObjects=(vp,))
# 打印到默认打印机
session.printToPrinter(printCommand='lpr -P hp1')
```
- **说明**：演示"先 setValues 配置选项对象，再 printToFile/printToPrinter"的两步流程；printToFile 的 format 取 PNG/EPS/PS/SVG/TIFF 等。

## 参考表
| 选项对象 | 挂载位置 | 核心参数 |
| --- | --- | --- |
| PrintOptions | session.printOptions | rendition、vpDecorations、printCommand |
| PageSetupOptions | session.pageSetupOptions | imageSize、margins、orientation |
| PngOptions | session.pngOptions | imageSize（像素） |
| SvgOptions | session.svgOptions | imageSize（像素） |
| TiffOptions | session.tiffOptions | imageSize（像素） |
| EpsOptions | session.epsOptions | imageSize、resolution、imageFormat |
| PsOptions | session.psOptions | paperSize、resolution、imageFormat |

## 常见误区
- **DPI_1200 配 RASTER**：文档注明 DPI_1200 仅 imageFormat=VECTOR 时可用。
- **忘记 reduceColors 的质量代价**：256 色会明显牺牲图像质量。
- **边距吃掉图像区**：左右/上下边距之和过大导致图像尺寸小于最小值，直接 RangeError。
- **不支持 spooling 的打印机未关临时文件清理**：deleteTemporaryFiles 应保持 ON，除非打印机不支持 spooling。

## 要点速记
1. 输出图像前先 `session.<格式>Options.setValues(...)`，再 `printToFile/printToPrinter`。
2. 矢量输出（EPS/PS）用 imageFormat=VECTOR + 高 DPI，出版质量选 shadingQuality=FINE。
3. 光栅图像尺寸给像素 Ints，最小约 50 px，最大受系统图形限制。
4. 页边距默认 0.5（PageSetup 按 units，PsOptions 固定英寸）。
5. 需要干净图（无边框标题）设 vpDecorations=OFF。

## 关联
- **ch063**：Session commands（printToFile/printToPrinter 命令本体及 pngOptions 等成员挂载）。
- **ch005**：Animation commands（Movie/AVI/MP4 等动画输出选项，与静态打印互补）。
- **外部概念**：PostScript 矢量/光栅输出、打印假脱机（spooling）。
