# Chapter scr-09: Using the Abaqus Scripting Interface / Abaqus Scripting Interface data types

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SymbolicConstants；Booleans；Repositories

## 核心要点
介绍 ASI 在 Python 内置类型之外的三类核心数据类型：全大写的 SymbolicConstants、布尔值的正确用法，以及存储同名对象的仓库（repository）机制。

## 关键概念
- **SymbolicConstants**：ASI 定义、全大写书写的常量，用作命令参数或数据成员；参考文档会列出全部可选值（如打印格式 `BLACK_AND_WHITE`/`GREYSCALE`/`COLOR`；`Elastic` 对象的 `type` 成员可为 `ISOTROPIC`、`ORTHOTROPIC`、`ANISOTROPIC`、`ENGINEERING_CONSTANTS`、`LAMINA`、`TRACTION`、`COUPLED_TRACTION`）。使用前必须 `from abaqusConstants import *`；不够用时可经 `SymbolicConstant` constructor 自建。
- **Booleans**：Python 布尔值 `True`/`False`，类型 `<type 'bool'>`；官方推荐脚本使用 Python Boolean 并改造旧脚本。
- **Repositories**：存储同类型对象的容器，类似字典但只有 constructor 能往里加对象；键通常是创建时给的 `name` 字符串（用户创建的对象），Abaqus/CAE 自创建的对象键可为字符串、整数或 SymbolicConstant。例：`mdb.models`、`session.viewports`、`...steps`。

## 命令与 API
- `session.viewports['Side view']` — 按键访问仓库对象。
- `session.viewports.keys()` — 列出全部键；可 `for key in session.viewports.keys(): print(key)` 遍历。
- `repo.changeKey(fromName='housing', toName='form')` — 改仓库中对象的键名。
- `SymbolicConstant(...)` constructor — 自定义符号常量（详见 SymbolicConstant object）。

## 代码示例
```python
from abaqusConstants import *

session.Viewport(name='Side view', origin=(10,10), width=50, height=50)
myViewport = session.viewports['Side view']          # 用变量提高可读性
myViewport.viewportAnnotationOptions.setValues(legend=OFF, title=OFF)

mdb.models['Model-1'].parts.changeKey(fromName='housing', toName='form')

newModel = mdb.ModelFromInputFile(name='beamTutorial', inputFileName='Deform')
newModel.setValues(noPartsInputFile=False)
print(newModel.noPartsInputFile)      # 输出 OFF —— 值看起来有歧义

# 正确做法：按真/假测试，而不是与 0、OFF、False 比较
if (newModel.noPartsInputFile):
    print('Input file will be written without parts and assemblies.')
else:
    print('Input file will be written with parts and assemblies.')
```
- **说明**：演示仓库访问、键改名，以及布尔成员的歧义与推荐测试方式。

## 常见误区
- **布尔成员与具体值比较**：赋了 `False` 的成员打印出来是 `OFF`，存在歧义；必须用 `if (member):` 的正/负测试，而不是 `== OFF`、`== 0`。
- **用 `keys()[i]` 按下标取键**：多数仓库无序，不推荐这种写法。
- **忘导入 abaqusConstants**：脚本用到 `THREE_D`、`OFF` 等常量前必须 `from abaqusConstants import *`。

## 要点速记
1. 写全大写参数前确认它属于 SymbolicConstants，并先导入 `abaqusConstants`。
2. 用 `if (obj.boolMember):` 测试布尔，不与 `OFF`/`0` 比较。
3. 用 `repo['name']` 取对象，用变量引用长路径。
4. 用 `repo.keys()` 遍历、`repo.changeKey(fromName=, toName=)` 改名。
5. 记住只有 constructor 能向仓库添加对象。

## 关联
- **scr-ch08**：文档中参数/成员类型的表示约定。
- **scr-ch12**：扩展 ASI 时自建仓库（RepositorySupport）。
- **scr-ch14**：对象的复制、删除、改名操作。
- **外部概念**：Python 字典、枚举类型。
