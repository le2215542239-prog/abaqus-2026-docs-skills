# Chapter gui-24: GUI modules and toolsets / Examining a GUI module example

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：GUI module example；Deriving a new module class；Tree tabs；Menu bar items；Toolbar items；Toolbox items；Registering toolsets；Kernel module initialization；Instantiating the GUI module；Registering a GUI module；Switching to a GUI module

## 核心要点
本章以完整示例讲自定义 GUI module：从 `AFXModuleGui` 派生，构造器中声明 moduleName/displayTypes、配置 tree tab、建菜单/工具栏/工具箱（各控件向 mode 发 `AFXMode.ID_ACTIVATE`）、注册 toolset，重写 `getKernelInitializationCommand` 导入内核模块，文件末尾实例化，最后在主窗口代码 `registerModule` 注册。

## 关键概念
- **AFXModuleGui**：module 基类，管理模块的菜单、工具栏、工具箱图标，切模块时自动换入换出。
- **AFXModuleGui.__init__(self, moduleName, displayTypes)**：构造器须以 self 为首参调基类；displayTypes 取值 `AFXModuleGui.PART / ASSEMBLY / ODB / XY_PLOT / SKETCH`；用 ASSEMBLY 时模块必须导入 assembly 内核模块（初始化 assembly 显示选项所需）。
- **AFXMenuPane / AFXMenuTitle / AFXMenuCommand / AFXMenuCascade**：菜单体系——menu title 控制 menu pane，pane 内含 menu command（按钮，向 mode 发 activate 消息）；AFXMenuCascade 建子菜单。
- **AFXToolbarGroup / AFXToolboxGroup**：工具栏（主窗口顶部菜单栏下）与工具箱（主窗口左缘）分组；组仅在其 module/toolset 为当前时显示。
- **AFXFlyoutButton / AFXFlyoutItem / FXPopup**：flyout 按钮——按住左键一段时间弹出按钮选单，快速点击等同普通按钮；图标右下角带三角。
- **getKernelInitializationCommand**：GUI module 首次加载时执行；基类为空，重写返回导入内核模块的命令字符串（多句用分号或 `\n` 分隔）；必须用 `import myModule` 风格而非 `from x import *`，避免命名空间冲突。
- **registerModule(displayedName=..., moduleImportName=...)**：在主窗口代码注册模块；moduleImportName 为导入名（如文件 myModuleGui.py → 'myModuleGui'）。
- **switchModule('My Module')**：脚本切模块；放 startup 文件 `app.run()` 之前。

## 命令与 API
| API | 说明 |
| --- | --- |
| `mw.appendApplicableModuleForTreeTab('Model', self.getModuleName())` | 指定某 tree tab 对本模块 applicable |
| `mw.appendVisibleModuleForTreeTab('Model', self.getModuleName())` | 指定 tab 可见（默认自定义模块中 TreeToolsetGui 的 tab 不可见） |
| `AFXMenuCommand(self, menu, '&Item 1', None, mode_1, AFXMode.ID_ACTIVATE)` | 菜单命令激活 mode |
| `AFXToolButton(group, '\tTool Tip', icon, mode_1, AFXMode.ID_ACTIVATE)` | 工具栏/工具箱按钮 |
| `FXXpmIcon(getAFXApp(), iconData)` | 从 XPM 数据建图标 |
| `self.registerToolset(MyToolsetGui(), GUI_IN_MENUBAR\|GUI_IN_TOOL_PANE)` | 注册 toolset 并声明组件位置 |
| `self.sendCommandString(cmd)` | activate/deactivate 中向内核发命令（必须用此法，否则应用可能挂起；放 try 块中） |
| `setSwitchModuleHook(func)` | 设置切模块回调，func 接收模块名 |

**Toolset 位置标志**：`GUI_IN_NONE`（无标准位置组件）、`GUI_IN_MENUBAR`（菜单栏）、`GUI_IN_TOOL_PANE`（Tools 下拉面板）、`GUI_IN_TOOLBAR`（工具栏）、`GUI_IN_TOOLBOX`（工具箱）。**某位置建了组件却未给对应标志，组件不会显示。**

## 代码示例
```python
from abaqusGui import *
from myModes import mode_1, mode_2, mode_3
from myIcons import *
from myToolsetGui import MyToolsetGui

class MyModuleGui(AFXModuleGui):
    def __init__(self):
        mw = getAFXApp().getAFXMainWindow()
        AFXModuleGui.__init__(self, moduleName='My Module',
            displayTypes=AFXModuleGui.PART)
        mw.appendApplicableModuleForTreeTab('Model', self.getModuleName())
        mw.appendVisibleModuleForTreeTab('Model', self.getModuleName())

        # Menu
        menu = AFXMenuPane(self)
        AFXMenuTitle(self, '&Menu1', None, menu)
        AFXMenuCommand(self, menu, '&Item 1', None, mode_1,
            AFXMode.ID_ACTIVATE)
        subMenu = AFXMenuPane(self)
        AFXMenuCascade(self, menu, '&Submenu', None, subMenu)
        AFXMenuCommand(self, subMenu, '&Subitem 1', None, mode_2,
            AFXMode.ID_ACTIVATE)

        # Toolbar / Toolbox
        group = AFXToolbarGroup(self)
        icon = FXXpmIcon(getAFXApp(), iconData1)
        AFXToolButton(group, '\tTool Tip', icon, mode_1,
            AFXMode.ID_ACTIVATE)

        # Register toolsets
        self.registerToolset(MyToolsetGui(),
            GUI_IN_MENUBAR|GUI_IN_TOOL_PANE)

    def getKernelInitializationCommand(self):
        return 'import myModule'

MyModuleGui()   # 文件末尾实例化

# 主窗口代码中注册：
# self.registerModule(displayedName='My Module',
#     moduleImportName='myModuleGui')
```
- **说明**：完整 module GUI 骨架：基类构造、tree tab 配置、菜单（含级联子菜单）、工具栏组、toolset 注册、内核初始化命令、实例化与注册。

## 常见误区
- **内核导入用 from x import \***：会与 Abaqus 已加载模块冲突；必须 `import moduleName` 风格。
- **activate/deactivate 中直接发内核命令**：必须走 `sendCommandString` 并包 try，否则应用可能挂起。
- **registerToolset 漏位置标志**：组件建在某区域却没给对应 GUI_IN_* 标志时组件不显示。
- **tree tab 默认可见的假设**：自定义模块中 tree tab 默认不可见，须显式 appendApplicable/appendVisible（切换模块时隐藏的 tab 若当前会隐藏，applicable+visible 的 tab 会被置为当前）。
- **忘记实例化/注册**：只定义类不 `MyModuleGui()`、不在主窗口 `registerModule`，模块不会出现在 Module 列表。

## 要点速记
1. 派生 `AFXModuleGui`，基类构造传 `moduleName` 与 `displayTypes`；ASSEMBLY 模块须导入 assembly 内核模块。
2. 菜单/工具栏/工具箱按钮一律以 `(target=mode, selector=AFXMode.ID_ACTIVATE)` 激活 mode。
3. 用 `AFXToolbarGroup`/`AFXToolboxGroup` 分组，组随模块当前性自动显隐。
4. 重写 `getKernelInitializationCommand` 返回 `'import myModule'`。
5. 文件末尾调 `MyModuleGui()` 实例化；主窗口 `registerModule(displayedName=..., moduleImportName=...)`。
6. 模块内 toolset 用 `registerToolset(ts, GUI_IN_* 标志)` 注册。
7. 启动切模块：startup 文件 `app.run()` 前加 `switchModule('My Module')`；全程监听用 `setSwitchModuleHook`。

## 关联
- **gui-ch25**：MyToolsetGui 的写法。
- **gui-ch26**：修改/访问 Abaqus/CAE 自带模块与 toolset。
- **gui-ch30 / gui-ch31**：主窗口中注册模块的完整上下文。
- **gui-ch19–23**：菜单命令激活的 mode 体系。
- **外部概念**：插件注册表模式（registerModule/registerToolset）。
