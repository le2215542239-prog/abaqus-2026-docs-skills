# Chapter scr-19: The Abaqus Python Development Environment / Using the Abaqus PDE

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Running a script；Using the debugger；Using breakpoints

## 核心要点
在 PDE 中实际运行与调试脚本：Play/单步控制、三进程选择、基于 pdb 的调试器（调用栈、调试 CLI、Watch List）与断点管理。

## 关键概念
- **运行进程**：三选一——GUI、kernel、local；默认 `.guiLog` 在 CAE GUI 进程、`.py` 等在 kernel 进程（PDE 从 CAE 内打开时）或 local 进程（PDE 独立打开时）；local 进程不经 CAE、用 PDE 本地 Python；独立 PDE 选 GUI/Kernel 运行时会自动启动 CAE。
- **运行控制按钮**：Play（跑到完成/出错/断点）、Next Line（单步）、Stop、Go to Start、Go to End；当前行按 Line Animation 设置高亮。
- **调试器**：`atxPdb` 模块（基于 Python `pdb`）；组成=调用栈区 + 操作按钮 + 调试器 CLI；调试 CLI 可输 Pdb 命令也可输任意 Python 语句（在当前运行脚本的同一进程中执行）；无暂停脚本时打开调试器会自动开始运行 main file 并停在开头。
- **Watch List**：右键变量名 → Add Watch；显示命名空间、变量名、数据类型、当前值、所在文件行号；单步时自动更新；可在调试器按钮或菜单中激活。
- **断点**：任意行可设，也可暂停插件与自定义应用以追踪执行；右键 Add/Remove Breakpoint、工具按钮或 F9；行号右侧以星号标示（语法着色时用断点颜色）；Breakpoints 对话框列出所有打开文件的断点路径与行号，双击可跳转。

## 命令与 API
- 调试器 CLI：Pdb 命令 + 任意 Python 语句。
- F9：添加/移除断点快捷键。
- Settings→Ignore Breakpoints During Play：连续运行跳过断点。

## 常见误区
- **调试 CLI 命令"无效"**：输入的命令可能与 Pdb 命令冲突，换写法或加括号区分。
- **以为断点只调脚本**：断点同样能暂停 plug-ins 与自定义应用。
- **进程选错导致对象缺失**：GUI 对象只在 GUI 进程可见、内核对象在 kernel 进程；运行前确认 Run Script In 设置。

## 要点速记
1. 点 Play 跑到断点或出错，用 Next Line 单步排查。
2. 用调试器 CLI 在暂停处直接执行 Python 语句查现场。
3. 右键变量 Add Watch 跟踪关键变量值变化。
4. 用 F9 快速切换断点，用 Breakpoints 对话框总览所有断点。
5. 调插件时也在插件代码里设断点追踪执行。

## 关联
- **scr-ch18**：Run Script In、Line Animation、Allow Pause in Play 等设置项。
- **scr-ch17**：PDE 总体定位。
- **外部概念**：Python pdb 调试器、调用栈、watch 表达式。
