# Chapter gui-01: Introduction

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：What can I do with the Abaqus GUI Toolkit? · Prerequisites for using the Abaqus GUI Toolkit · Abaqus GUI Toolkit basics · Organization of the Abaqus GUI Toolkit User's Guide

## 核心要点
本章说明 Abaqus GUI Toolkit 的定位：它是对 FOX GUI Toolkit 的扩展，用于在 Abaqus/CAE 内创建 GUI 模块、toolset 和对话框；并给出使用该工具包所需的前置知识。

## 关键概念
- **Abaqus GUI Toolkit**：一组编程例程，用于创建或修改 Abaqus GUI 组件；是 FOX GUI Toolkit 的扩展（正如 Abaqus Scripting Interface 是 Python 的扩展）。
- **FOX GUI Toolkit**：Free Objects for X，现代、面向对象、跨平台的 GUI 工具包；Linux 上底层调用 Xt 库，Windows 上调用 Win32 库，差异对开发者透明。
- **FX 前缀类**：标准 FOX 库类，如 `FXButton`。
- **AFX 前缀类**：Abaqus 对 FOX 的扩展类，如 `AFXDialog`。同名类同时存在时（如 `FXTable` 与 `AFXTable`），应使用 AFX 版本，功能更强。
- **GUI module**：功能分组单元，如 Part module；**GUI toolset**：比 module 更细、可被一个或多个 module 使用的功能组，如 Datum tools。
- **平台无关**：一次编写，所有支持平台直接运行，无需改源码。

## 命令与 API
本章为概念性章节，无具体 API；关键是命名约定：

| 前缀 | 来源 | 示例 |
|---|---|---|
| `FX` | 标准 FOX 库 | `FXButton`, `FXTable` |
| `AFX` | Abaqus 扩展 | `AFXDialog`, `AFXTable` |

## 代码示例
本章无代码示例。

## 参考表
**Abaqus 定制方式对照**：

| 方式 | 作用 | 参考文档 |
|---|---|---|
| User subroutines | 改变 Abaqus/Standard、Abaqus/Explicit 的求解行为 | Abaqus User Subroutines Guide |
| Environment files | 改变各类默认设置 | Abaqus Execution Guide |
| Kernel scripts | 新建建模/后处理函数 | Abaqus Scripting User's Guide |
| GUI scripts | 新建图形用户界面 | 本指南（GUI Toolkit） |

**GUI Toolkit 能做的事**：新建 GUI module / toolset；用 widget 库新建对话框；移除 Abaqus/CAE 的 module、toolset、顶级菜单或菜单项；对 Abaqus/CAE module/toolset 做有限修改。

## 常见误区
- **试图修改现有 Abaqus/CAE 对话框**：GUI Toolkit 不支持修改既有对话框，只能新建。
- **脱离 Abaqus/CAE 运行**：GUI Toolkit 不能在 Abaqus/CAE 之外独立运行，基础设施必须依附 CAE。

## 要点速记
1. 同名类优先用 `AFX` 前缀版本而非 `FX` 版本。
2. 先掌握 Python、kernel 命令与面向对象编程，再写 GUI。
3. 用 GUI Toolkit 新建 module/toolset/对话框，而不是改造 CAE 现有对话框。
4. 记住 GUI 的终极目标是把命令发给 kernel 执行。
5. 查阅 FOX 细节时去 fox-toolkit.org，本指南不覆盖全部 FOX 内容。

## 关联
- **gui-ch02**：Getting Started——kernel 与 GUI 的关系、应用组件构成。
- **gui-ch16**：Commands——GUI 如何向 kernel 发出命令。
- **外部概念**：面向对象编程（类派生扩展 FOX）、跨平台 GUI 库抽象（Xt/Win32）。
