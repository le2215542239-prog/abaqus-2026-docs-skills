# Chapter 086: Using plug-ins（1/2）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：plug-in 概念与来源、About Plug-ins、kernel/GUI plug-in 写法与注册命令（registerKernelMenuButton/registerKernelToolButton/registerGuiMenuButton）、执行机制（sys.path）、覆盖规则、隐藏源码、ABQ_PLUGIN_DEBUG、applicableModules、helpUrl/author/version、内置示例（Getting Started、GUI/kernel 示例、RSG Dialog Builder、upgrade script、MCF 准备与计算）

## 核心要点
Plug-in 是扩展 Abaqus/CAE 的软件：kernel plug-in 用 Abaqus Scripting Interface 写函数，GUI plug-in 用 Abaqus GUI Toolkit 写界面再发命令给 kernel。两者都经 Plug-in toolset 注册后出现在 **Plug-ins** 菜单或 plug-ins toolbox。

## 关键概念
- **Kernel plug-in**：Python 模块 + 函数；执行时 kernel 收到 `moduleName.functionName()`。从 `abaqus.rpy` 提取命令做 plug-in 时必须先包成函数定义。
- **GUI plug-in**：注册命令引用一个 GUI 对象（通常 AFXForm/AFXProcedure），消息 ID 默认 `ID_ACTIVATE`，与 SEL_COMMAND 合成 selector；form 收集输入后发命令给 kernel。kernel plug-in 的注册必须在单独文件；GUI plug-in 的注册可与代码同文件。
- **存储位置**：启动时搜索 Abaqus/CAE 安装目录、home 目录 `abaqus_plugins`、当前目录、环境参数 `plugin_central_dir` 指定目录；文件名须匹配 `*_plugin.py` 且含注册命令。外部 plug-in 不要放进安装目录。
- **覆盖规则**：多目录出现同名（区分大小写）plug-in 时，搜索顺序靠后的覆盖靠前者——可用于在 home/当前目录放定制版，但一般应避免命名冲突。
- **sys.path 机制**：首次调用 plug-in 时 CAE 把其目录加入 kernel 的 `sys.path`；非同目录的模块须自行用 `os.path.abspath(__file__)` 动态拼路径追加（不要硬编码）；GUI plug-in 用注册命令的 `kernelInitString` 参数传 kernel 端初始化语句。
- **隐藏源码**：删除 `.py` 源码只留编译版 `.pyc` 仍可导入执行；只有编译版的 plug-in 建议放 `abaqus_plugins` 下的子目录。
- **调试**：启动前设环境变量 `ABQ_PLUGIN_DEBUG=1` 可在启动时显示 plug-in 导入异常的 traceback。
- **About Plug-ins**：Plug-ins → About Plug-ins 列出已装 plug-in 的作者/版本/描述（来自注册命令的可选参数，作者未提供则无）；可看帮助文档（`helpUrl`，可为 HTML/文本/网址，路径用 `os.path` 动态构造）。

## 代码示例
```python
# myUtils.py —— kernel plug-in 模块
def printCurrentVp():
    from abaqus import session, getInputs
    from abaqusConstants import PNG
    name = getInputs((('File name:', ''),),
        'Print current viewport to PNG file')[0]
    vp = session.viewports[session.currentViewportName]
    session.printToFile(fileName=name, format=PNG, canvasObjects=(vp,))

# myUtils_plugin.py —— 注册文件（kernel 必须分开）
from abaqusGui import getAFXApp
toolset = getAFXApp().getAFXMainWindow().getPluginToolset()
toolset.registerKernelMenuButton(
    buttonText='My Utils|Print Current Viewport',   # 竖线分隔子菜单
    moduleName='myUtils', functionName='printCurrentVp()',
    author='SIMULIA', version='1.0',
    description='Print current viewport to a PNG file',
    helpUrl=helpUrl)                                 # os.path.join 构造

# toolbox 注册：registerKernelToolButton 多一个 toolboxName；
# buttonText 以 \t 开头则只作 tooltip，配 icon=FXXPMIcon(...)
# 限定模块：applicableModules=('Part','Assembly')

# GUI plug-in（注册可与代码同文件）
from abaqusGui import AFXForm, getAFXApp
class MyForm(AFXForm):
    pass  # form code goes here
toolset = getAFXApp().getAFXMainWindow().getPluginToolset()
toolset.registerGuiMenuButton(buttonText='My Utility',
    object=MyForm(toolset), kernelInitString=initString)
```
- **说明**：演示 kernel/GUI 两类 plug-in 的模块写法与注册命令；`buttonText` 的 `|` 产生级联子菜单。

## 内置示例 plug-in
- **Getting Started with Abaqus examples**：重建 Getting Started 指南各例的模型并建 job（不提交），相关文件放到当前目录。
- **Creating a kernel plug-in**：切换当前视口 view triad 显隐；**Creating a GUI plug-in**：对话框输入 part 名称/尺寸并创建。
- **RSG Dialog Builder**：不写代码拼对话框并连 kernel 命令；可存为 RSG plug-in（只能 RSG 编辑）或 standard plug-in（文本编辑器扩展）；GUI 页左上角有 Five minute tour。
- **Upgrade script**：把旧版本脚本升级到当前版本——选 Files/Directory（递归子目录）、Create backups、Kernel/GUI/Both、log 文件、原始与目标版本（不确定选最早；默认原始=当前前三个版本）、Preview Changes 用浏览器或 windiff 预览，确认后 Upgrade Scripts。
- **MCF（NVH）**：Visualization 模块两个 plug-in——计算 modal contribution factors 并写回 ODB（须写权限；frequency step 后须跟 modal steady-state dynamic 步（非 direct/subspace）；frequency step 场输出须含 U（结构声学耦合还须 POR）；SSD 步历史输出须含至少一个模态的 GU 与 GPU；响应变量可选 POR/U/V/A，U 还须分量 U1/U2/U3），另一个查看 MCF。

## 常见误区
- **两个 plug-in 目录各有一个同名模块**：Python 按 `sys.path` 顺序命中先到者，另一个被遮蔽——用 package 结构（外层 `xxx_plugin.py`，内层同名包目录 + `__init__.py`，导入写 `from xxx.xxxUtils import ...`）避免。
- **硬编码 plug-in 路径**：迁移即失效；一律用 `__file__` 动态定位。
- **把外部 plug-in 装进安装目录**：升级安装时会丢，放 home 的 `abaqus_plugins` 或 `plugin_central_dir`。
- **kernel plug-in 注册写进模块文件**：kernel 注册必须在独立 `*_plugin.py` 文件。

## 要点速记
1. 命名约定 `*_plugin.py`，放对目录才被发现。
2. 默认 plug-in 全模块可见，用 `applicableModules` 限定。
3. 启动看不到导入错误就设 `ABQ_PLUGIN_DEBUG=1` 重启。
4. 分发不想给源码就删 `.py` 留 `.pyc`。
5. Plug-ins 菜单中 Toolboxes 项恒在最前、About Plug-ins 恒在最后，其余按字母序。

## 关联
- **ch087**：MCF 查看/排序、adaptivity plotter、报告、Excel 交互及更多示例 plug-in。
- **外部概念**：Abaqus Scripting User's Guide；Abaqus GUI Toolkit User's Guide（AFXForm/AFXProcedure、Modes and Dialog boxes）；`abaqus.rpy` replay 文件。
