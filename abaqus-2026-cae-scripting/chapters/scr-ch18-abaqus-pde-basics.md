# Chapter scr-18: The Abaqus Python Development Environment / Abaqus PDE basics

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Starting the Abaqus Python development environment；Managing files in the Abaqus PDE；Editing files in the Abaqus PDE；Selecting the settings for use with a file；The message area and GUI command line interface

## 核心要点
PDE 基础操作：启动方式、File/Edit/Settings 菜单功能（主文件、依赖文件、重载模块、运行进程选择、行动画等），以及消息区与 GUI 命令行。

## 关键概念
- **启动方式**：三种——从 CAE 会话内启动、启动 CAE 时从命令行启动（这两种把 PDE 链接到对应 CAE 会话，开发 GUI 脚本应如此）、独立启动（省内存、不占 Abaqus license）。独立启动的 PDE 若用 GUI/Kernel 进程跑脚本会自动启动 CAE。
- **main file**：测试运行的主脚本；新建文件默认名 `_abaqus#_.guiLog`（# 从 1 递增）并自动成为 main file；第一个打开的文件自动成为 main file，之后打开的仅是当前查看文件。
- **文件类型**：默认扩展名 `.py`（标准 Python/ASI 脚本）与 `.guiLog`（录制 CAE GUI 操作的专用 Python 脚本）。
- **依赖追踪**：运行 main file 时 PDE 自动打开 `sys.path` 上被调用函数所在的文件；最近文件/依赖列表存于当前目录 `abaqus_pde.deps`，换启动目录则列表独立。
- **Reload Modules**：重载用户界面模块以捕获改动；CAE GUI 与内核两个进程都会重载，除非 `Run Script In` 设为 local（则只在 PDE 本地进程重载）。
- **Run Script In**：选 main file 运行在 GUI / kernel / 本地；默认 `.guiLog` 走 GUI，`.py` 走 kernel（由 `.py Default to Kernel` 控制，取消勾选则 `.py` 本地运行）。
- **Line Animation**：高亮当前执行行——No animation / Animate main file（默认）/ Animate main file functions / Animate all files。
- **消息区与 GUI CLI**：共享主窗口底部空间，点左下角图标切换；CLI 用 CAE GUI 进程内建 Python 解释器（GUI 与 kernel 是独立进程、各自解释器），有 `>>>`/`...` 提示符；有新消息时图标背景变红。

## 命令与 API（菜单项）
- **File**：New、Open、Select Main File、Make Current Main、Save、Save As、Reload Modules、Close File、Recent Main Files / Recent Traced Files / Recent Files。
- **Edit**：Undo、Redo、Copy、Cut、Paste、Find、Replace 及脚本编辑工具（均有快捷键）。
- **Settings**：Recording Options（triad/state block/title block/图例背景，影响 ODB 录制命令）、Allow Editing of Files、Show File Line Numbers（默认开）、Ignore Breakpoints During Play（默认不跳过）、Allow Pause in Play（默认允许；允许暂停会让 main file 在调试器中运行）、Set Last Main File on Startup、Run Script In、.py Default to Kernel、Line Animation、Python Code（Syntax Coloring / Python Editing / Choose Syntax Colors）、CAE Command Line Extra Args、Auto Trace in CAE（默认开，追踪到起始 frame 返回为止）。

## 常见误区
- **改了插件模块却没 Reload Modules**：已加载模块不会自动更新，必须 Reload Modules 才能看到改动。
- **脚本跑错进程**：`.guiLog` 与 `.py` 默认运行进程不同（GUI vs kernel），用错进程会缺对象；用主窗口上方的 GUI/Kernel/Local 单选钮切换。
- **以为依赖列表全局共享**：`abaqus_pde.deps` 按启动目录保存，换目录后历史列表为空属正常。

## 要点速记
1. 开发 GUI 脚本时从 CAE 内启动 PDE 以建立会话链接；纯脚本可独立启动省 license。
2. 用 Select Main File / Make Current Main 明确测试入口。
3. 改完模块点 Reload Modules 再测试。
4. 用 Run Script In 选对进程：guiLog→GUI、py→kernel。
5. 用 Ignore Breakpoints During Play 连续跑，用 Allow Pause in Play 进入调试暂停。
6. 用 Line Animation 的 Animate all files 跟踪跨文件执行流。

## 关联
- **scr-ch17**：PDE 定位与断点能力概览。
- **scr-ch19**：运行脚本、调试器与断点细节。
- **外部概念**：IDE 的 main/entry 文件概念、多进程调试。
