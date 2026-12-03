# Chapter gui-26: GUI modules and toolsets / Modifying and accessing Abaqus/CAE GUI modules and toolsets

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/CAE GUI modules and toolsets；Accessing Abaqus/CAE functions；The File toolset；The Tree toolset；The Selection toolset；The Help toolset；An example of customizing a toolset

## 核心要点
本章讲如何基于 Abaqus/CAE 自带模块/工具集派生定制：官方不推荐直接修改（未来版本可能破坏兼容），推荐派生新类后增删组件。涵盖自带模块/工具集类名与注册名对照、从自定义对话框调起 CAE 功能、File/Tree/Selection/Help 四个 toolset 的定制点及完整定制示例。

## 关键概念
- **派生定制**：从 CAE 模块类（均可从 `abaqusGui` 导入）派生并调用其构造器；注册时 `registerModule` 的 `displayedName` 必须用表中注册名，否则部分 GUI 基础设施工作不正常。
- **makeCustomToolsets**：派生自 CAE toolset 的自定义 toolset 必须在 `AFXMainWindow.makeCustomToolsets` 中构造，保证启动时机正确、避免与使用该模块的 CAE 模块冲突。
- **registerPluginToolset()**：注册插件 toolset 用此法，不用 `registerToolset`；注销用模块的 `unregisterToolset`（参数为表中注册名）。
- **getTargetFromFunction / getSelectorFromFunction**：主窗口方法，按功能名（如 `'Part->Create'`，合法名称见 Customize 对话框 Functions 标签页）取 target/selector，连到自己的按钮即可调起 CAE 功能。
- **switchToMdbModule / switchToOdbModule**：FileToolsetGui 的虚方法；默认打开 ODB 后进 Visualization 模块、Visualization 中打开 MDB 后进 Module 列表第一个模块；重写可改变，返回 True 表示成功。
- **Selection toolset**：在 procedure 之外提供选择能力（先选对象再调 procedure）；模块 activate 时用 `getToolset('Selection').setFilterTypes(types, defaultType)` 设置可选实体。

## 命令与 API
**自带模块类（abaqusGui 导入）**：PartGui("Part")、PropertyGui("Property")、AssemblyGui("Assembly")、StepGui("Step")、InteractionGui("Interaction")、LoadGui("Load")、MeshGui("Mesh")、OptimizationGui("Optimization")、JobGui("Job")、VisualizationGui("Visualization")、SketchGui("Sketch")。

**自带 toolset 类及位置标志**：

| 类名 | 注册名 | 位置 |
| --- | --- | --- |
| AmplitudeToolsetGui | "Amplitude" | GUI_IN_TOOL_PANE |
| AnnotationToolsetGui | "Annotation" | GUI_IN_MENUBAR\|GUI_IN_TOOLBAR |
| CanvasToolsetGui | "Canvas" | GUI_IN_MENUBAR |
| CustomizeToolsetGui | "Customize" | GUI_IN_TOOL_PANE |
| DatumToolsetGui | "Datum" | GUI_IN_TOOLBOX\|GUI_IN_TOOL_PANE |
| EditMeshToolsetGui | "Mesh Editor" | GUI_IN_TOOLBOX\|GUI_IN_TOOL_PANE |
| FileToolsetGui | "File" | GUI_IN_MENUBAR\|GUI_IN_TOOLBAR |
| HelpToolsetGui | "Help" | GUI_IN_MENUBAR\|GUI_IN_TOOLBAR |
| ModelToolsetGui | "Model" | GUI_IN_MENUBAR |
| PartitionToolsetGui | "Partition" | GUI_IN_TOOLBOX\|GUI_IN_TOOL_PANE |
| QueryToolsetGui | "Query" | GUI_IN_TOOLBAR\|GUI_IN_TOOL_PANE |
| RegionToolsetGui | "Region" | GUI_IN_TOOL_PANE |
| RepairToolsetGui | "Repair" | GUI_IN_TOOLBOX\|GUI_IN_TOOL_PANE |
| SelectionToolsetGui | "Selection" | GUI_IN_TOOLBAR |
| TreeToolsetGui | "Tree" | GUI_IN_MENUBAR |
| ViewManipToolsetGui | "View Manipulation" | GUI_IN_MENUBAR\|GUI_IN_TOOLBAR |

**Tree toolset**：`appendTreeTab(text, name)` 在 tab 区新建 tab 并返回可放控件的 vertical frame；新 tab 默认对所有模块可见且 applicable；用 `setApplicabilityForTreeTab`/`setVisibilityForTreeTab(name, 'Part, Property')` 限制；仅想追加 tab 可直接调，想改 tab 顺序或删标准 tab 须派生 TreeToolsetGui 并重写 `makeTabs()`（`makeModelTab()/makeResultsTab()` 等逐 tab 构造）。

**Help toolset**：`setCustomCopyrightStrings(release, info)`、`setCustomLogoIcon(icon)` 自定义 About 对话框顶部版权与 logo；版本信息取 `getAFXApp().getProductName()/getVersionNumbers()/getPrerelease()`；注册用 `registerHelpToolset(helpToolset, GUI_IN_MENUBAR)`。定制应用必须保留标准版权信息。另可用 `uti.webBrowser.displayURL(url)`（复用已开窗口）/`openWithURL(url)`（总开新窗口）提供帮助，不抛异常、可检查返回状态。

## 代码示例
```python
from sessionGui import FileToolsetGui
from myIcons import boltToolboxIconData
from myForm import MyForm

class MyFileToolsetGui(FileToolsetGui):
    def __init__(self):
        FileToolsetGui.__init__(self)
        # 隐藏 File 菜单项与第二个分隔条
        menubar = getAFXApp().getAFXMainWindow().getMenubar()
        menu = getWidgetFromText(menubar, 'File').getMenu()
        getWidgetFromText(menu, 'New').hide()
        getWidgetFromText(menu, 'Save As...').hide()
        getSeparator(menu, 2).hide()
        # 隐藏工具栏按钮
        toolbar = self.getToolbarGroup('File')
        getWidgetFromText(toolbar, 'New Model\nDatabase').hide()
        # 在 Exit 上方插入自定义菜单项
        btn = AFXMenuCommand(self, menu, 'Custom Button...',
            None, MyForm(self), AFXMode.ID_ACTIVATE)
        btn.linkBefore(getSeparator(menu, 6))
        # 重命名菜单、替换按钮图标
        getWidgetFromText(menubar, 'File').setText('MyFile')
        btn = getWidgetFromText(toolbar, 'Open')
        btn.setIcon(FXXPMIcon(getAFXApp(), boltToolboxIconData))
```
- **说明**：定制 File toolset：用 `getWidgetFromText(parent, text)` 按文字定位控件并 hide/setText/setIcon，`getSeparator(menu, n)` 定位第 n 个分隔条，`linkBefore` 控制插入位置。

## 常见误区
- **直接改 CAE 模块源码**：官方不推荐，未来 Abaqus/CAE 变更会破坏你的应用；一律派生新类。
- **displayedName 自取别名**：派生自 CAE 模块注册时必须用对照表中的名字。
- **自定义 toolset 在错误时机构造**：派生自 CAE toolset 的类必须放 `makeCustomToolsets` 中实例化。
- **注册位置标志缺失**：`registerToolset` 漏掉某位置标志，该位置的 toolset GUI 不出现。
- **插件 toolset 用错注册方法**：插件 toolset 用 `registerPluginToolset()`，不是 `registerToolset`。

## 要点速记
1. 定制 CAE 模块/工具集：派生对应类、构造器调基类、注册时用官方注册名。
2. 派生的 CAE toolset 在主窗口 `makeCustomToolsets` 中构造，并存为主窗口成员供模块注册。
3. 从自己按钮调起 CAE 功能：`getTargetFromFunction('Part->Create')` + `getSelectorFromFunction`。
4. 改打开数据库后的跳转：重写 `switchToMdbModule`/`switchToOdbModule`。
5. 加 tree tab 用 `appendTreeTab`；改顺序/删标准 tab 派生 `TreeToolsetGui.makeTabs`。
6. 模块 activate 时用 `setFilterTypes` 配置 Selection toolset 的可选实体。
7. About 对话框用 `setCustomCopyrightStrings`/`setCustomLogoIcon`，且必须保留标准版权。

## 关联
- **gui-ch24 / gui-ch25**：自定义 module/toolset 的基础写法。
- **gui-ch31**：主窗口注册模块/持久 toolset 的完整示例。
- **外部概念**：继承式扩展（模板方法 + 注册表）。
