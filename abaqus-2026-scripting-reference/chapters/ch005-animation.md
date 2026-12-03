# Chapter 005: Python commands / Animation commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：AnimationController、AnimationOptions、AVIOptions、GIFOptions、ImageAnimationOptions、ImageAnimation、QuickTimeOptions、MP4Options、Movie、Session object

## 核心要点
本章控制视口中的对象动画播放（AnimationController/AnimationOptions），并把动画保存为 MP4/AVI/QuickTime/GIF 文件（各类 *Options + `session.writeImageAnimation`），或用外部影片文件创建 Movie 对象。批量导出结果动画时查阅。

## 关键概念
- **AnimationController**：`session.animationController`，Session 创建时自动生成，无构造器；控制播放。成员：`animationType`（SCALE_FACTOR / HARMONIC / TIME_HISTORY / NONE，默认 NONE）、`state`（STOP / PLAY）。
- **AnimationOptions**：播放方式设置（循环模式、帧率、时间轴、XY 时间追踪线样式）。
- **ImageAnimation**：`session.ImageAnimation(fileName, format)`，format ∈ MP4/AVI/QUICKTIME/GIF；与各格式 Options 对象配合写出动画文件。
- **Movie**：从已有影片文件创建的可视化对象，可映射到全局时间线。
- **ImageAnimationOptions**：录制时的帧率、时间缩放与视口装饰捕获设置。

## 命令与 API

### AnimationController 方法
- `play(duration=UNLIMITED)`：播放；duration 为秒数 Int 或 SymbolicConstant UNLIMITED。animationType=NONE 时抛 AnimationError。
- `stop()`、`incrementFrame()`、`decrementFrame()`、`showFirstFrame()`、`showLastFrame()`
- `showFrame(frame=…)` 或 `showFrame(value=…)`：value 按 animationType 匹配——TIME_HISTORY 最近时间帧、HARMONIC 最近角度帧、SCALE_FACTOR 最近比例帧。
- `setValues(animationType=…)`。

### AnimationOptions.setValues(...)（关键参数）
- `mode`：PLAY_ONCE / LOOP（默认）/ LOOP_BACKWARD / SWING；`frameRate` 1–100（默认 50）帧/秒；`frameCounter` ON
- `relativeScaling`：FULL_CYCLE / HALF_CYCLE（默认）；`numScaleFactorFrames`（默认 7，用于 SCALE_FACTOR/HARMONIC）
- `timeHistoryMode`：FRAME_BASED（默认）/ TIME_BASED；TIME_BASED 时配 `maxTime`/`minTime`（各有 AutoCompute 开关，默认 ON）与 `timeIncrement`
- XY 时间追踪线：`xyUseHighlightMethod`(ON)、`xyShowLine`(ON)、`xyLineStyle`(SOLID/DASHED/DOTTED/DOT_DASH)、`xyLineThickness`(VERY_THIN/THIN/MEDIUM/THICK)、`xyLineColor`、`xyShowSymbol`、`xySymbolMarker`(FILLED_CIRCLE…DEFAULT)、`xySymbolSize`、`xySymbolColor`

### 各格式 Options.setValues(...)
| Options | 特有参数 | 公共参数 |
|---|---|---|
| MP4Options | `compressionQuality`(Int 百分比，默认 75)、`codecOptions`("mpeg4"；有支持 H.264 的 FFmpeg 时可用 "libx264" 并为默认) | sizeDefinition、imageSize |
| AVIOptions | `compressionMethod`(RAW8/RAW32/RLE8 默认/CODEC)、`compressionQuality`、`codecOptions`（系统相关） | 同上 |
| QuickTimeOptions | `compressionMethod`(RAW24/RLE24 默认) | 同上 |
| GIFOptions | —（仅公共参数） | 同上 |

公共参数：`sizeDefinition`=SIZE_ON_SCREEN（默认）/USER_DEFINED；USER_DEFINED 时 `imageSize`=(宽, 高) 像素对，范围 (minWidth,minHeight)–(maxWidth,maxHeight)，最小值通常 <50 像素，取决于视口字体、装饰与分辨率。

### ImageAnimationOptions.setValues(...)
`frameRate`（保存文件记录的帧率，实际帧率 = frameRate/timeScale）、`timeScale`、`vpDecorations`(ON，视口边框标题)、`vpBackground`(OFF)、`compass`(OFF)。

### Movie(name, fileName, startFrame=0, endFrame=-1, timelineStartFrame=0, timelineEndFrame=-1, timelineStartTime=0.0, timelineEndTime=END_FRAME_TIME)
fileName 扩展名决定格式；负数帧号为倒序编号（-1 = 最后一帧）。异常 ValueError：文件不存在/无法读取、格式不支持、内容损坏。

### session.writeImageAnimation(fileName, format, canvasObjects=…)
format ∈ MP4/AVI/QUICKTIME/GIF/VRML/COMPRESSED_VRML；默认捕获全部 canvas 对象。

## 代码示例
```python
session.animationController.setValues(animationType=TIME_HISTORY)
session.animationController.play(duration=UNLIMITED)
session.animationController.showFrame(value=0.5)  # 最近的 time 帧

session.mp4Options.setValues(compressionQuality=80,
    sizeDefinition=USER_DEFINED, imageSize=(1280, 720))
session.writeImageAnimation(fileName='result.mp4', format=MP4)
```
- **说明**：设置时间历程动画播放控制，并用自定义分辨率把动画导出为 MP4。

## 常见误区
- **未设 animationType 直接 play**：animationType=NONE 时 `play` 抛 AnimationError，先 setValues。
- **imageSize 超出允许范围**：USER_DEFINED 尺寸受字体/装饰/分辨率与显卡能力约束，极端值会失败。
- **依赖 "libx264" 而无 FFmpeg**：无支持 H.264 的 FFmpeg 安装时自动退回 "mpeg4"，脚本不应硬断言编码器。

## 要点速记
1. 播放控制走 `session.animationController`；样式走 AnimationOptions。
2. 导出动画 = 格式 Options.setValues + `session.writeImageAnimation`（或 ImageAnimation）。
3. showFrame 用 frame 整数或 value 浮点，二选一。
4. TIME_BASED 时间历程动画记得设 timeIncrement 或打开 AutoCompute。
5. Movie 的帧号支持负数倒序（-1 = 末帧）。

## 关联
- **ch001**：MP4Options/GIFOptions 为 2025 FD01 新增。
- **ch013**：canvasObjects 对应 Canvas 命令中的 Layer/Viewport。
- **外部概念**：FFmpeg/H.264 编码、VRML 导出。
