# Chapter gui-02: Getting Started with the Abaqus GUI Toolkit

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The kernel and GUI · What are the components of an Abaqus GUI application? · Plug-ins and customized applications · Running the prototype application

## 核心要点
本章建立 Abaqus GUI 应用的整体图景：kernel 与 GUI 两个独立进程如何分工、GUI 应用由哪些层级组件构成、以及两种定制路线（plug-in vs. 自定义应用）的选择；并介绍用于快速试验对话框设计的 prototype application。

## 关键概念
- **kernel**：负责访问 Abaqus 数据库及创建/修改数据库的命令；整个模型可以完全不用 GUI、仅用 kernel 脚本完成建模、分析、后处理。
- **GUI**：收集用户输入，打包成命令字符串发给 kernel 执行。Abaqus/CAE 以 kernel 和 GUI 两个独立进程运行。
- **组件层级**（从低到高）：widgets → layout managers → dialog boxes → modes → modules/toolsets → application。
- **Mode**：控制某个用户界面显示并负责发出相关命令的 GUI 机制（如选择菜单项弹出 Print 对话框并在点 OK 时发出 print 命令）。
- **Plug-in 架构**：在已构建的 Abaqus/CAE 之上叠加，Plug-in toolset 搜索特定目录，把功能挂进顶级 Plug-ins 菜单。
- **自定义应用（customized application）**：从头构建整个应用，可修改 CAE 标准特性，灵活性最高但工作量更大。

## 命令与 API
- 启动 prototype 应用：`abaqus cae -custom prototypeApp -noStartup`
  - `-custom`：执行 Abaqus/CAE 的定制版本
  - `-noStartup`：不显示启动画面
- prototype 应用文件：`testDB.py`（对话框代码）、`testForm.py`（表单代码）；工具箱中两个图标分别重载这两个文件，改代码后无需重启 CAE。
- prototype 中点对话框按钮时，kernel 命令写入 message area 而非真正执行——便于先发命令调试。

## 代码示例
本章无 Python 代码示例；开发流程示例见"要点速记"。

## 参考表
**两条定制路线对比**：

| 维度 | Plug-in toolset | 自定义应用 |
|---|---|---|
| 基础 | 叠加在标准 Abaqus/CAE 上 | 从头构建 |
| 入口 | 主菜单栏 Plug-ins 菜单 | 完全自控 |
| 能否修改 CAE 标准特性 | 否 | 能 |
| 工作量 | 小 | 大 |

## 常见误区
- **先写 GUI 再写 kernel**：推荐顺序相反——先实现 kernel 命令，在 CLI 里调试通过后再设计 GUI 收集输入。
- **改对话框代码后重启 CAE**：用 prototype 应用的重载图标即可即时生效，无需退出重启。

## 要点速记
1. 先用 kernel 命令实现功能并在 CLI 调通，再设计 GUI。
2. 记住组件层级：widget → layout manager → dialog → mode → module/toolset → application。
3. 只做加法选 plug-in；要改 CAE 标准行为才写自定义应用。
4. 用 `abaqus cae -custom prototypeApp -noStartup` 启动原型应用试验对话框。
5. 调试阶段让对话框把命令写到 message area，确认无误后再接 kernel 执行。

## 关联
- **gui-ch01**：Introduction——GUI Toolkit 的能力边界。
- **gui-ch16**：Commands——kernel 命令与 GUI 命令的执行机制。
- **gui-ch19**：Modes——mode 的详细机制。
- **gui-ch27**：Creating a customized application——自定义应用的实现。
- **外部概念**：进程间通信（kernel/GUI 两进程）、插件架构。
