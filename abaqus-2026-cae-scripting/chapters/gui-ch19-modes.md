# Chapter gui-19: Issuing Commands / Modes

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About modes

## 核心要点
本章给出 mode 的总览：Abaqus GUI Toolkit 提供两类 mode——Form mode（对接独立对话框）与 Procedure mode（通过提示区引导用户按步骤从对话框或视口拾取收集输入）。选择依据：凡是需要在视口中绘制/高亮/拾取的交互必须用 procedure mode。

## 关键概念
- **Form mode**：为独立对话框提供接口的 mode；通过一个或多个对话框收集用户输入。
- **Procedure mode**：通过应用提示区（prompt area）引导用户走完一系列步骤的 mode；步骤输入可来自对话框或视口拾取。
- **视口独占原则**：procedure mode 保证同一时刻只有一个 procedure 控制当前视口的场景，避免两个过程各自高亮模型不同部分造成混乱。

## 命令与 API
本章为概念页，无新 API；相关类见后续章节（form mode 见 gui-ch21，procedure mode 及 `AFXProcedure`/`AFXDialogStep`/`AFXPickStep` 见 gui-ch22、gui-ch23）。

## 常见误区
- **用 form mode 做拾取交互**：任何需要在当前视口中绘制、高亮或让用户拾取对象的 mode 都必须是 procedure mode；form mode 不承担视口交互。
- **并发高亮**：若两个 procedure 同时高亮模型不同部分，显示会混乱且含义不明——toolkit 用 procedure mode 的互斥机制避免此问题。

## 要点速记
1. 只做对话框收集输入 → 用 form mode。
2. 需要视口绘制/高亮/拾取 → 必须用 procedure mode。
3. 同一时刻只允许一个 procedure 控制当前视口场景。

## 关联
- **gui-ch20**：mode 的激活与命令处理流程。
- **gui-ch21 / gui-ch22**：form mode 与 procedure mode 的具体实现。
- **gui-ch23**：procedure mode 中的拾取细化。
- **外部概念**：状态机/向导式交互（procedure mode 即步骤状态机）。
