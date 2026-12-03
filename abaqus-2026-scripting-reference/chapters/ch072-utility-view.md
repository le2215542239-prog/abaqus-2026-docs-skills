# Chapter 072: Python commands / Utility and View commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SymbolicConstant、AbaqusBoolean、Repository、BackwardCompatibility、User input commands、Status commands、Callback commands、Method callback、Delete object callback、Upgrade script、Customization commands、View object

## 核心要点
本章覆盖脚本基础设施与视图操作：SymbolicConstant/AbaqusBoolean/Repository 等基础类型，backwardCompatibility 弃用命令检测，getInput/milestone 用户交互，三类回调（import/method/deleteObject），upgradeScript 脚本升级，journalMethodCall 日志记录，以及 View 对象的相机/视图操作。写可维护脚本与插件时必查。

## 关键概念
- **SymbolicConstant**：`SymbolicConstant(text)`，text 只能含大写字母/数字/下划线且不以数字开头；Abaqus 脚本中所有 ON/OFF、STEP、MODEL 等都是其实例。
- **AbaqusBoolean**：`AbaqusBoolean(value)`，value 取 0（OFF）/1（ON）；布尔上下文表现与 Python 布尔一致但可序列化进 journal。
- **Repository.changeKey(fromName, toName)**：改 repository 键名并同步改值对象的 name 成员。
- **BackwardCompatibility**：`abaqus` 与 `odbAccess` 模块各有成员 `backwardCompatibility`；`includeDeprecated` 默认 ON（弃用命令静默执行）；提供 reset/getDeprecated{Methods,Members,Args}Used() 六方法审计脚本。
- **View**：`session.views[name]` / `session.viewports[name].view`；预定义名 'Front','Back','Top','Bottom','Left','Right','Iso','User-1'–'User-4'（成员值 FRONT…USER4）。

## 命令与 API
- `getInput(prompt, default=None)` → String 或 None（用户点 Cancel）：模态对话框单行输入；label 中用 `\t` 分隔可出 tooltip；**不能**用于命令行 `-start/-script/-replay/-noGUI` 运行的脚本。
- `milestone(message, ...)`：三种形式——纯消息、百分比完成、"operation: object nn out of nn"，显示在提示区。
- `addImportCallback(moduleName, callback, userData=None)`：模块导入时触发；回调签名 `functionName(moduleName, userData)`；不能指定自定义模块。
- `methodCallback.addCallback(caller, methodName, callback, userData=None, callAfter=False)`：caller 为对象/类型或 ALL_TYPES，methodName 为方法名或 ALL_METHODS；回调签名 `functionName(callingMethod, args, keywordArgs, userData)`；callAfter=True 时在方法执行后调用，且回调内可用全局函数 `getMethodReturnValue()` 取返回值。
- `deleteObjectCallback.addCallback(callback, path, userData=None, includeChildren=False)`：仅在用 Python `del object` 删除时触发（deleteFeature() 等接口命令不触发）；path 支持通配符如 `'mdb.models[*].materials[*]'` 或 ANY；includeChildren=True 时子对象删除也触发。
- `upgradeScript.upgradeScript(fileNames, searchSubdirectories=True, backup=True, preview=True, diffExecutable='', logFileName='asiUpgrade.log', fromVersion=EARLIEST, toVersion=LATEST, scriptType=BOTH)`：升级 .py/.guiLog 脚本；返回（或将做的）改动数；preview 默认在浏览器显示差异，可指定 winmerge/diff；scriptType 取 KERNEL/GUI/BOTH。
- `journalMethodCall(objectPath, methodName, args, kargs)`：用户自定义命令自我记录进 journal 文件；若命令已用内置接口改 mdb（内置命令自动记录）则不应调用；典型用于修改 mdb customData 的命令。
- `View(name, nearPlane, farPlane, width, height, projection, cameraPosition, cameraUpVector=(0,0,0), cameraTarget, viewOffsetX, viewOffsetY, autoFit, movieMode=OFF)` → View 对象；projection 取 PERSPECTIVE/PARALLEL；注意：不能用于创建 Layer 的 View。
- View 方法：`fitView(drawImmediately=False)`、`pan(xFraction=0.0, yFraction=0.0, asMovie=OFF, drawImmediately=False)`（绝对模式）、`rotate(xAngle=0.0, yAngle=0.0, zAngle=0.0, mode=MODEL, ...)`（mode 取 TOTAL/SCREEN/MODEL）、`zoom(zoomFactor, mode=ABSOLUTE, ...)`（1e-6–1e6）、`zoomRectangle(point1, point2)`（视口分数坐标）、`setViewpoint(viewVector, cameraUpVector=(0,0,0), ...)`、`setProjection(projection, ...)`、`setRotationCenter(rotationCenter)`（(实例名, 节点号) 仅 ODB 显示对象，否则 TypeError；或 3 Floats 点）、`next()/previous()`（每视口存 8 个视图；Layer View 不可用）、`setLayerTransform(...)`、`setValues(..., options=None, fieldOfViewAngle=..., farPlaneMode=AUTOCOMPUTE|SPECIFY)`。
- View 额外成员：`displayedObjectScreenWidth/Height`（视口 mm）、`layerTransform`。

## 代码示例
```python
from abaqus import *
# 自定义 SymbolicConstant 与布尔
MYMODE = SymbolicConstant('MYMODE')
flag = AbaqusBoolean(1)
# 审计脚本弃用命令
backwardCompatibility.resetDeprecatedMethodsUsed()
backwardCompatibility.resetDeprecatedMembersUsed()
backwardCompatibility.resetDeprecatedArgsUsed()
execfile('old_script.py')
print(backwardCompatibility.getDeprecatedMethodsUsed())
# 交互与状态
ans = getInput('Enter thickness:\tShell thickness in mm', '2.0')
milestone('Meshing part', 50)
# 方法回调：所有 Step 创建前记录
def log(callingMethod, args, keywordArgs, userData):
    print('creating:', callingMethod, keywordArgs)
methodCallback.addCallback(mdb.Model, ALL_METHODS, log)
# 视图操作
v = session.viewports['Viewport: 1'].view
v.setViewpoint(viewVector=(1, 1, 1), cameraUpVector=(0, 0, 1))
v.rotate(xAngle=30.0, mode=SCREEN)
v.fitView()
```
- **说明**：演示常量/布尔、弃用审计（旧例 Python 2 execfile 语法按原文保留）、getInput/milestone、方法回调、视图相机操作。

## 常见误区
- **命令行批跑用 getInput**：-script/-noGUI 等模式下 getInput 不可用，会失败。
- **指望 deleteObjectCallback 捕获 deleteFeature**：只有 Python `del` 语句触发。
- **rotate 模式混淆**：TOTAL 是绝对旋转（先复位到 (0,0,1)），SCREEN/MODEL 是增量旋转。
- **journalMethodCall 重复记录**：已用内置命令改 mdb 时再调它会重复记录。
- **用 View() 构造 Layer 视图**：Layer 的 View 不能用该方法创建。

## 要点速记
1. SymbolicConstant 文本规则：大写+数字+下划线，不以数字开头。
2. 升级旧脚本先跑 backwardCompatibility 审计，再用 upgradeScript（先 preview）。
3. 交互输入 getInput、进度提示 milestone，仅限交互式运行。
4. 回调三种：addImportCallback（模块导入）、methodCallback.addCallback（命令前后）、deleteObjectCallback.addCallback（del 删除）。
5. 视图操作走 session.viewports[name].view；预定义视图名 Front/Back/Iso 等。
6. 脚本调视图加 drawImmediately=True 可看到中间过程。

## 关联
- **ch063**：Session/views repository。
- **ch016**：CustomKernel（RepositorySupport 与自定义 repository）。
- **ch071**：textRepr（对象文本化调试）。
- **外部概念**：Abaqus 脚本向后兼容策略、观察者模式回调。
