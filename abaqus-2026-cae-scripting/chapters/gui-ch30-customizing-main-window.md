# Chapter gui-30: Creating a customized application / Customizing the main window

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Modules and toolsets

## 核心要点
本章（概念页）阐明定制主窗口的组织原则：module 把功能分成逻辑单元（如建 part、划分网格），交互式 Abaqus 应用同一时刻只向用户呈现一个 module，切模块时换入新模块 GUI、换出旧模块 GUI；toolset 也是功能分组但更聚焦单一任务（如 partition），且可被多个 module 复用。

## 关键概念
- **module（模块）**：交互式 Abaqus 应用的基本概念之一，将功能组织成逻辑单元；单模块呈现让界面控件更少、用户聚焦单一主要任务。
- **toolset（工具集）**：与 module 类似的功能分组，但功能量通常更小、聚焦某一特定任务；**可跨多个 module 使用**。
- **换入换出机制**：Abaqus 被设计为按用户请求 swap——换入当前模块的 GUI、换出前一模块的 GUI。

## 命令与 API
本章为概念页，无新 API；注册机制见 gui-ch24（`registerModule`/`registerToolset`）、gui-ch31（主窗口示例）。

## 常见误区
- **把功能全堆进一个模块**：违背单模块聚焦原则；应按任务拆 module，把跨模块共用的任务型功能做成 toolset。
- **toolset 当 module 用**：toolset 面向单一任务、可复用于多模块；大型独立功能单元才做成 module。

## 要点速记
1. 用 module 组织大型功能单元，同一时刻只呈现一个。
2. 用 toolset 封装单一任务，并注册到需要它的多个模块。
3. 依赖框架的换入换出机制管理模块 GUI，不手动显隐。

## 关联
- **gui-ch24 / gui-ch25**：module 与 toolset 的实现写法。
- **gui-ch29**：主窗口各组件随模块换入换出的机制。
- **gui-ch31**：注册模块与持久 toolset 的完整主窗口示例。
- **外部概念**：关注点分离 / 单任务聚焦的 IA（信息架构）设计。
