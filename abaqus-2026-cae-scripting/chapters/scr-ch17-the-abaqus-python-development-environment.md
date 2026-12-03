# Chapter scr-17: The Abaqus Python Development Environment

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the Abaqus Python development environment

## 核心要点
Abaqus PDE 是独立的 Python 脚本开发应用，可从 Abaqus/CAE 内打开或独立启动，面向使用 CAE GUI/内核命令的脚本（含插件），也支持断点调试。

## 关键概念
- **Abaqus PDE**：独立应用程序，可在 Abaqus/CAE 内访问或独立启动，用于开发 Python 脚本。
- **适用对象**：主要面向使用 Abaqus/CAE GUI 或内核命令的脚本（包括 plug-ins），也可用于与 Abaqus 无关的纯 Python 脚本。
- **断点调试**：可在任何 Python 脚本（含 Abaqus 插件）的特定行设断点，暂停脚本执行。
- **.guiLog 文件**：PDE 可直接处理 `.guiLog` 文件——CAE 界面操作录制出的脚本日志（示例：录制创建拉伸实体零件 box1 的操作生成脚本）。

## 命令与 API
本章为概念性介绍，无具体 API；PDE 的详细功能（启动、文件管理、编辑、设置、运行、调试器、断点）见 scr-ch18 与 scr-ch19。

## 常见误区
- **以为 PDE 只能写 Abaqus 脚本**：它同样可用于与 Abaqus 无关的 Python 开发。
- **忽略录制日志的价值**：`.guiLog` 录制文件可直接在 PDE 中打开编辑，是从 GUI 操作过渡到脚本开发的捷径。

## 要点速记
1. 开发 CAE 插件或内核脚本时优先用 PDE 而不是外部编辑器——可断点调试。
2. 把 CAE 操作录成 `.guiLog`，在 PDE 中打开改写成脚本。
3. 在任意 Python 脚本行上设断点暂停执行查状态。

## 关联
- **scr-ch18**：PDE 的启动、文件管理、编辑与设置。
- **scr-ch19**：在 PDE 中运行脚本与使用调试器/断点。
- **scr-ch01**：脚本的其他运行入口。
- **外部概念**：IDE、调试器断点。
