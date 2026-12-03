# Chapter 005: Customizing Abaqus/CAE and Abaqus/Viewer / Customizing the user interface

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Hardware acceleration、Common customizations on Windows、Linux settings、GUI 操作录制、Configuring printers

## 核心要点
CAE/Viewer 界面层定制：硬件加速开关、Windows 常用设置（启动目录/颜色字体/中文化）、Linux 注意事项（标题栏/边框/日文）、GUI 操作录制到 `abaqus.guiLog`、PostScript 打印定制。多为站点级用户体验调优。

## 关键概念
- **硬件加速**：某些显卡开启硬件加速会导致 CAE/Viewer 失败，可关闭但官方不推荐（图形性能严重下降）；提取文本中具体关闭方法列表缺失。
- **ABQ_CAE_GUIRECORD**：置 1/ON 时录制全部 GUI 操作；与命令行 `-guiRecord`/`-guiNoRecord` 等效（命令行优先）。
- **hks_font_path**：环境文件参数，覆盖 viewport 字体目录，可逗号分隔多个目录。
- **ABAQUS_USE_LOCALIZATION=1**：启用 CAE/Viewer 中文界面（菜单、对话框、Model/Results Trees、消息区中文化；viewport 文本不本地化）。
- **deleteTemporaryFiles**：打印选项；打印机不支持 spooling 时设为 `False` 防临时 PostScript 文件被提前删除。

## 命令与 API
```text
abaqus cae -guiRecord        # 录制 GUI 操作到 abaqus.guiLog
abaqus cae -guiNoRecord      # 环境变量开启时临时关闭录制
set ABQ_CAE_GUIRECORD=1      # Windows 单会话开启（须同窗口启动）
set ABAQUS_USE_LOCALIZATION=1
```
```python
# abaqus_v6.env 中的打印定制
def onCaeStartup():
    session.printOptions.setValues(printCommand='lpr -P hp3')
    session.printOptions.setValues(deleteTemporaryFiles=False)
```

## 代码示例
- **说明**：打印流程：CAE 生成临时 PostScript 文件 → 取打印对话框命令（命令最后参数为文件路径）→ 拼接文件名执行 → 删除临时文件；`printCommand` 改默认命令，`deleteTemporaryFiles=False` 保留临时文件。

## 参考表
Windows 常用定制（步骤摘要）：

| 目标 | 方法 |
| --- | --- |
| 改快捷方式 Start in 目录 | 资源管理器→快捷方式右键 Properties→Shortcut→Start in（影响所有用户，需权限） |
| 拖动对话框时窗口被擦除 | Performance Options→关闭 "Show window contents while dragging"（Win7） |
| 改颜色/字体 | 换 Windows color scheme（影响所有应用，非仅 Abaqus） |
| 自定义 viewport 字体 | env 文件 `hks_font_path=目录1,目录2` |
| 中文界面 | 装中文显示语言 + `ABAQUS_USE_LOCALIZATION=1` |

Linux 注意：去掉窗口标题栏时对话框只能按 Esc 关闭；去掉窗口边框则无法拖边框改大小（改用滚动条）；日文显示需把日文 TrueType 字体装入 `/usr/lib/X11/fonts`。

## 常见误区
- **轻易关闭硬件加速**：是最后的排查手段，会严重降低图形性能。
- **在别的命令窗口设环境变量**：`set ABQ_CAE_GUIRECORD=1` / `set ABAQUS_USE_LOCALIZATION=1` 必须在随后启动 CAE 的同一命令提示符下执行。
- **指望中文界面全覆盖**：viewport 内文本不随本地化切换。
- **打印丢作业**：无 spooling 的打印机必须配 `deleteTemporaryFiles=False`。

## 要点速记
1. GUI 自动化取证/回放：`-guiRecord` 或 `ABQ_CAE_GUIRECORD=1` 生成 `abaqus.guiLog`。
2. 打印问题先查 `printCommand` 与 `deleteTemporaryFiles` 两个 printOptions。
3. 中文界面用 `ABAQUS_USE_LOCALIZATION=1`，记住 viewport 不翻译。
4. Linux 桌面定制（去标题栏/边框）会限制对话框操作，排障时先还原。

## 关联
- **ch002**：`onCaeStartup` 钩子与 `browser_*` 系统参数。
- **ch006**：显卡调优（tuning graphics cards）是显示问题的另一条路径。
- **外部概念**：Windows color scheme、PostScript spooling、X11 字体目录。
