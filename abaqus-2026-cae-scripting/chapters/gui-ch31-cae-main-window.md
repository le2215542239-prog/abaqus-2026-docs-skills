# Chapter gui-31: Creating a customized application / The Abaqus/CAE main window

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Main window example；Importing modules；Constructing the base class；Registering persistent toolsets；Registering modules；Icons；Colors and RGB values；Layout hints

## 核心要点
本章给出 Abaqus/CAE 主窗口的完整构造示例：派生 `AFXMainWindow`、调基类构造、注册持久 toolset（含 `registerPluginToolset()` 与 `registerHelpToolset`）、注册模块；附录部分讲图标创建（XPM/BMP/GIF/PNG）、颜色字符串与 FXRGB 值、以及 layout hints 参考表。

## 关键概念
- **CaeMainWindow 骨架**：`class CaeMainWindow(AFXMainWindow)`，构造器首句 `AFXMainWindow.__init__(self, app, windowTitle)`；除非要完全覆盖基类功能，派生类都应调基类构造。
- **持久 toolset**：注册到主窗口（而非模块）的 toolset 在应用启动时即可用，且整个会话期间不随切模块消失。
- **registerModule(displayedName, moduleImportName, kernelInitializationCommand)**：`displayedName` 为 context bar Module 下拉框显示名；`moduleImportName` 为要导入的模块名，必须等于 GUI module 文件名（不含 .py）；`kernelInitializationCommand` 为模块加载时发往内核的 Python 命令字符串。
- **registerHelpToolset**：help toolset 专用注册方法；以此注册的 toolset 总显示在菜单栏所有菜单最右侧。
- **必须注册 viewManipToolsetGui**：每个应用都必须注册 View Manipulation toolset。
- **图标格式**：支持 XPM、BMP、GIF、PNG；用 `afxCreatePNGIcon('myIcon.png')` 等函数从文件创建，或用 `FXXPMIcon(getAFXApp(), xpmData)` 从 Python 字符串列表建 XPM 图标。在 widget 的 `create()` 之后构造的图标须先调图标的 `create()` 再使用。XPM 透明色必须写 `"c None s None"`，不能只写 `"c None"`。
- **颜色**：颜色字符串（如 `'Blue'`、`'Gray50'`、`'CornflowerBlue'`）对应 `FXRGB(r,g,b)` 值；`'None'` 对应 `FXRGB(0,0,0,0)`。完整对照表见原页面。

## 命令与 API
```python
from abaqusGui import *

class CaeMainWindow(AFXMainWindow):
    def __init__(self, app, windowTitle=''):
        AFXMainWindow.__init__(self, app, windowTitle)

        # 注册持久 toolset
        self.registerToolset(FileToolsetGui(),      GUI_IN_MENUBAR|GUI_IN_TOOLBAR)
        self.registerToolset(ModelToolsetGui(),     GUI_IN_MENUBAR)
        self.registerToolset(CanvasToolsetGui(),    GUI_IN_MENUBAR)
        self.registerToolset(ViewManipToolsetGui(), GUI_IN_MENUBAR|GUI_IN_TOOLBAR)
        self.registerToolset(TreeToolsetGui(),      GUI_IN_MENUBAR)
        self.registerToolset(AnnotationToolsetGui(),GUI_IN_MENUBAR|GUI_IN_TOOLBAR)
        self.registerToolset(CustomizeToolsetGui(), GUI_IN_TOOL_PANE)
        self.registerToolset(SelectionToolsetGui(), GUI_IN_TOOLBAR)
        registerPluginToolset()
        self.registerHelpToolset(HelpToolsetGui(),  GUI_IN_MENUBAR|GUI_IN_TOOLBAR)

        # 注册模块
        self.registerModule('Part',          'Part')
        self.registerModule('Property',      'Property')
        self.registerModule('Assembly',      'Assembly')
        self.registerModule('Step',          'Step')
        self.registerModule('Interaction',   'Interaction')
        self.registerModule('Load',          'Load')
        self.registerModule('Mesh',          'Mesh')
        self.registerModule('Job',           'Job')
        self.registerModule('Visualization', 'Visualization')
        self.registerModule('Sketch',        'Sketch')
```
- **说明**：`abaqusGui` 同时提供 FileToolsetGui 等待注册类的访问；模块注册名与导入名一致（如 `'Part'`）。

**图标**：
```python
icon = afxCreatePNGIcon('myIcon.png')
FXLabel(self, 'A label with an icon', icon)

blueIconData = ["12 12 2 1",
    ".  c None  s None", "   c blue",
    # ... 12 行像素数据 ...
]
blueIcon = FXXPMIcon(getAFXApp(), blueIconData)
```

**Layout hints 参考表**：

| hint | 适用 | 效果 |
| --- | --- | --- |
| `LAYOUT_SIDE_TOP`(默认)/`_BOTTOM`/`_LEFT`/`_RIGHT` | FXPacker、FXGroupBox、FXTopLevel | 子控件贴靠腔体某边；TOP/BOTTOM 削减腔体高度，LEFT/RIGHT 削减宽度；其它 composite 可能无效 |
| `LAYOUT_LEFT`(默认)/`LAYOUT_RIGHT` | All | 置于容器剩余空间左/右侧；FXPacker 等子控件须同时指定 SIDE_TOP/BOTTOM 才有效 |
| `LAYOUT_TOP`(默认)/`LAYOUT_BOTTOM` | All | 置于剩余空间上/下侧；FXPacker 等须配 SIDE_LEFT/RIGHT |
| `LAYOUT_CENTER_X`/`_Y` | All | 父容器中 X/Y 向居中，四周补空白；除非 FIX_WIDTH/HEIGHT，尺寸取默认 |
| `LAYOUT_FILL_X`/`_Y` | All | 拉伸/压缩控件填满可用空间；多个并排按比例分配 |
| `LAYOUT_FIX_X`/`_Y` | All | 固定在构造参数给定的 X/Y 位置（父坐标系） |
| `LAYOUT_FIX_WIDTH`/`_HEIGHT` | All | 宽/高固定为构造参数值；可用 `setWidth()/setHeight()` 改，layout 一般不改动 |
| `LAYOUT_MIN_WIDTH`/`_HEIGHT`（均默认） | All | 未指定 FIX 时用默认（最小）宽高；仅为可读性而写 |
| `LAYOUT_FILL_ROW`/`_COLUMN` | FXMatrix | 某行/列全部子控件指定时，该行/列随 matrix 拉伸 |

## 常见误区
- **漏注册 ViewManipToolsetGui**：每个应用必须注册，否则视图操作缺失。
- **moduleImportName 与文件名不符**：注册名必须等于 GUI module 文件名（去 .py），否则导入失败。
- **插件 toolset 用 registerToolset**：插件用独立的 `registerPluginToolset()`。
- **图标 create 时机**：widget 已 create 之后才构造的图标，必须先调图标自身 `create()` 再用。
- **XPM 透明色写法**：`"c None s None"` 才有效，只写 `"c None"` 不算透明。
- **help toolset 位置误解**：`registerHelpToolset` 注册的 toolset 固定排在菜单栏最右。

## 要点速记
1. 主窗口派生 `AFXMainWindow`，构造首句调基类。
2. 持久 toolset 用 `self.registerToolset(XxxGui(), GUI_IN_* 标志)`，help 用 `registerHelpToolset`，插件用 `registerPluginToolset()`。
3. 必注册 `ViewManipToolsetGui`。
4. 模块用 `registerModule(displayedName, moduleImportName[, kernelInitCmd])`，导入名=文件名。
5. 图标：`afxCreatePNGIcon(path)` 或 `FXXPMIcon(getAFXApp(), data)`；透明色 `c None s None`。
6. 颜色用名字符串或 `FXRGB(r,g,b)`；`'None'`=`FXRGB(0,0,0,0)`。
7. 布局：填充用 `LAYOUT_FILL_X|Y`，固定尺寸用 `LAYOUT_FIX_WIDTH|HEIGHT`，贴边用 `LAYOUT_SIDE_*`。

## 关联
- **gui-ch27**：startup 脚本中实例化 CaeMainWindow。
- **gui-ch24 / gui-ch25 / gui-ch26**：被注册的 module 与 toolset 的实现与定制。
- **gui-ch10**：layout manager 与 layout hints 的完整讨论。
- **外部概念**：XPM 图像格式（https://www.x.org/docs/XPM/xpm.pdf）。
