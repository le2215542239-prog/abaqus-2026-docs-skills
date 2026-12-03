# Chapter 006: Customizing Abaqus/CAE and Abaqus/Viewer / Tuning graphics cards

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Why tuning、How to tune、Using the Abaqus Scripting Interface to tune、Making configuration permanent、Installation subdirectories

## 核心要点
CAE/Viewer 用 OpenGL 渲染；新显卡/新驱动可能需要用 Abaqus Scripting Interface 调图形参数（`GraphicsOptions`）并固化到环境文件。显示异常（缺线、灰云图、viewport 纯色）时按本章症状→参数表处理。

## 关键概念
- **GraphicsOptions**：当前会话图形设置对象，用 `setValues` 修改；`print(session.graphicsOptions)` 查看。
- **DefaultGraphicsOptions**：会话默认图形设置；环境文件里固化时必须改它而不是 `session.graphicsOptions`。
- **GraphicsInfo**：显卡信息对象，只读（`print session.graphicsInfo`，Python 2 语法按原文）。
- **onCaeGraphicsStartup**：环境文件钩子，CAE/Viewer 启动前执行，用于固化图形参数；官方建议只放家目录 env 文件避免冲突。
- **polygonOffsetConstant / polygonOffsetSlope**：按显卡逐台手调的两个参数，控制线与填充面的深度偏移；normal range 分别约 0.5–1.5 与 1.0–2.0，取"能正确显示的最小值"。

## 命令与 API
```python
# 查看当前/默认图形设置与显卡信息
print(session.graphicsOptions)
print(session.defaultGraphicsOptions)
print session.graphicsInfo                     # Python 2 语法，按原文
# 调参（先关 display lists 并设 dragMode=AS_IS 才能看到效果）
session.graphicsOptions.setValues(dragMode=AS_IS)
# 固化到家目录 abaqus_v6.env
def onCaeGraphicsStartup():
    session.defaultGraphicsOptions.setValues(
        polygonOffsetConstant=1.0,
        polygonOffsetSlope=1.2)
```
- **调参流程**：`abaqus fetch job=modelAExample` 取示例脚本跑出模型 → 删除多余 viewport → 底视图调 `polygonOffsetConstant`（步进 0.1，线全显为止）→ 等轴视图调 `polygonOffsetSlope`（步进 0.1/0.05）→ 多模型验证 → 恢复 display lists 与 drag mode。

## 参考表
症状 → 参数对策：

| 症状 | 对策 |
| --- | --- |
| viewport 显示纯色、不显示模型（系统支持 overlay planes） | `hardwareOverlay=OFF` |
| 云图全灰或崩溃 | `textureMapping=OFF`（软件模拟）；打印云图问题用 `printTextureMapping=OFF` |
| Sketcher 拖圆不见圆、X–Y 图轴标签缺失、网格 facet 缺失 | 先 `vertexArraysInDisplayLists=OFF`，不行再 `vertexArrays=OFF` |
| 单元正面缺失/显示不完整 | `backfaceCulling=OFF` |
| Linux 直接访问图形硬件异常 | `directRendering=OFF` |
| 打印图像想绕过 OpenGL 硬件加速、Probe 功能异常 | `accelerateOffScreen=OFF` |
| 想省内存 | `backingStore=OFF`（ON 且 accelerateOffScreen=ON 时用显存，OFF 用系统内存） |
| 视图操纵启动延迟不可接受 | 调低 `viewManipDisplayListThreshold`（默认 40）；过高会延迟大模型甚至超显存空显 |
| 半透明渲染 | `translucencyMode` 1(性能)→5(精度)，默认 4 |
| 云图越界颜色错误 | 调高 `contourRangeTexturePrecision`（默认 5.0e-6） |

其他成员：`displayLists`、`antiAlias`、`highlightMethodHint`（间接定 `highlightMethod`）、`dragMode`、`autoFitAfterRotate`、`backgroundColor/BottomColor/Style/Override`、`doubleBuffering`、`hardwareAcceleration`（仅 Windows）、`hardwareOverlayAvailable`/`shadersAvailable`（自动检测，不可直接设）。部分参数已 deprecated，经 BackwardCompatibility 对象访问。

安装目录速查：`install_dir/os/CAEresources/`（配置文件）、`code/bin/`（可执行与库）、`code/command/`（命令过程）、`code/include/`（`abaqus make` 头文件链接）、`SMA/samples/`（示例/验证/基准输入）、`SMA/site/`（`abaqus_v6.env`、`custom_v6.env`、样例 `abaqusinc.env`、`chksum.dat`、平台表）、`tools/SMApy`（Python 解释器）、`code/python2.7/lib/`（Abaqus Python 模块）。

## 常见误区
- **改 session.graphicsOptions 当永久配置**：会话级修改不持久；固化必须写 `onCaeGraphicsStartup` 里改 `session.defaultGraphicsOptions`。
- **开着 display lists 调 polygonOffset**：看不到调参效果，必须先关 Use display lists。
- **polygonOffsetConstant 设过大**：线会"浮"在模型上方；slope 过高会让被遮挡多边形边缘透出——constant 太低会迫使 slope 偏高，两者要配合调。
- **随意动 hardwareAcceleration**：它统管多个图形参数，一般不应修改。
- **全站点分发 onCaeGraphicsStartup**：官方建议只放家目录 env 文件，避免与其他图形设置冲突。

## 要点速记
1. 新显卡/驱动显示异常：先按症状表逐个参数试，大部分参数保持默认。
2. 调 polygonOffset 的标准流程：关 display lists、dragMode=AS_IS、modelAExample 模型、先 constant 后 slope。
3. 固化用 `onCaeGraphicsStartup` + `defaultGraphicsOptions`，只放家目录。
4. 用 `print(session.graphicsOptions)` 前后对照确认生效值。
5. 查 `SMA/site/abaqusinc.env` 了解 SIMULIA 官方使用的选项。

## 关联
- **ch005**：硬件加速开关与用户界面定制。
- **ch002**：`onCaeGraphicsStartup` 参数语义与环境文件层级。
- **ch004**：环境文件中 `onCaeStartup` 的图形偏好示例。
- **外部概念**：OpenGL 一致性测试、overlay planes、polygon offset 深度偏移原理。

## 提取文本缺口说明
"How can I tune the parameters?" 页的参数表表头列名、个别 `setValues` 示例命令行与 `print session.graphicsInfo` 的典型输出内容在提取文本中缺失；相应位置未硬编。
