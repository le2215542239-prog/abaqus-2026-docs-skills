# Chapter gui-25: GUI modules and toolsets / Creating a GUI toolset

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：GUI Toolset example；Creating toolset components；Registering toolsets

## 核心要点
本章讲自定义 GUI toolset：从 `AFXToolsetGui` 派生（或从功能相近的现有 module/toolset 类派生再修改），构造器调基类并传 `toolsetName`；菜单/工具栏/工具箱组件的创建方式与 module 相同，但父对象必须是 toolset；注册可挂在主窗口（全程持久）或模块（随模块换入换出）。

## 关键概念
- **AFXToolsetGui**：toolset 基类，跟踪 toolset 的菜单与工具栏/工具箱按钮，使其随模块切换自动换入换出。
- **AFXToolsetGui.__init__(self, toolsetName)**：派生类构造器中调用基类构造，传入 toolset 名称。
- **父对象规则**：module 中创建组件以 module 为 parent；toolset 中创建组件以 **toolset 为 parent**——因为组件须由 toolset 管理才能随其换入换出。
- **两种注册位置**：
  - **注册到主窗口** → toolset 在整个会话中持久存在（如 File toolset 始终可用）。
  - **注册到模块** → toolset 随该模块的菜单/图标换入换出（如 Datum toolset 只在选定模块中可用）。
- **派生捷径**：若现有 module GUI 类已提供所需大部分功能，可从该类派生再修改（见"Customizing an existing module or toolset"）。

## 命令与 API
| API | 说明 |
| --- | --- |
| `class MyToolsetGui(AFXToolsetGui)` | 派生新 toolset 类 |
| `AFXToolsetGui.__init__(self, toolsetName)` | 基类构造，唯一参数为 toolset 名称 |
| `mainWindow.registerToolset(...)` | 注册到主窗口，会话级持久 |
| `module.registerToolset(toolset, GUI_IN_* 标志)` | 注册到模块，随模块显隐（见 gui-ch24 的位置标志表） |

## 代码示例
```python
from abaqusGui import *

class MyToolsetGui(AFXToolsetGui):
    def __init__(self):
        AFXToolsetGui.__init__(self, toolsetName)
        # 在此创建菜单/工具栏/工具箱组件，
        # 父对象一律用 self（toolset 本身）
```
- **说明**：toolset 类骨架；组件创建语法与 module 完全相同，区别仅在 parent 指向 toolset。

## 常见误区
- **组件挂错父对象**：toolset 组件若以 module 为 parent，toolset 换出时组件无法被正确管理；必须以 toolset 为 parent。
- **注册位置选错**：要全程可用（如 File 类工具）却注册到模块，会导致切换模块后 toolset 消失；反之注册到主窗口则所有模块都出现。
- **重复造轮子**：需求接近现有 module/toolset 时，优先从该类派生修改而非从零写。

## 要点速记
1. 从 `AFXToolsetGui` 派生，构造器调 `AFXToolsetGui.__init__(self, toolsetName)`。
2. toolset 组件的 parent 用 toolset 自己，不用 module。
3. 全程持久 → 注册到主窗口；随模块显隐 → 注册到模块（配合 `GUI_IN_*` 标志）。
4. 功能接近现有类时直接派生该类再改。

## 关联
- **gui-ch24**：module 中 `registerToolset` 的调用方式与位置标志。
- **gui-ch26**：定制 Abaqus/CAE 现有 toolset（File、Tree 等）。
- **gui-ch31**：主窗口代码中注册 persistent toolset 的完整示例。
- **外部概念**：组合模式（module 组合多个 toolset）。
