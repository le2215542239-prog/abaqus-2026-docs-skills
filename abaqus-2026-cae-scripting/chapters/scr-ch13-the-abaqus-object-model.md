# Chapter scr-13: Using the Abaqus Scripting Interface / The Abaqus object model

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the Abaqus object model；Using tab completion to explore the object model；The Model object model；Using the object model；Abstract base type；Importing modules to extend the object model

## 核心要点
讲清 ASI 对象模型的骨架：Session/Mdb/Odb 三大根对象、ownership 层级与 association 关系、container 与 singular object、抽象基类型，以及模块导入与 Tab 补全探索法。

## 关键概念
- **三大根对象**：`session`（Session，会话间不保存：视口、远程队列、自定义视图）、`mdb`（Mdb，存入模型数据库可跨会话恢复：Model、Job 等）、`odb`（Odb，输出数据库中的模型+结果数据）；多数 ASI 命令以三者之一开头。
- **ownership 层级**：决定访问路径，如 `mdb.models['block'].parts['crankcase'].cells[4]`；复制对象连带其所有下级，删除对象连带删除全部子对象（类似 CAE 的父子关系）。
- **association**：对象间引用关系；引用方通常有成员记录被引用者名字（如 section 的 `material` 成员、interaction 的 `createStepName` 成员）。
- **container vs singular**：container（仓库或序列）容纳同类对象，如 `steps`；singular object 不含同类子对象，Session、Mdb 全局各只有一个。
- **抽象基类型**：is-a 关系（Pressure is a Load）；模型中不存在类型为 Load 或 Step 的对象；抽象基类型名作仓库名——`StaticStep`、`BuckleStep`、`FrequencyStep` 都进 `steps` 仓库；其他抽象基类型：Amplitude、BoundaryCondition、Datum、Field、Interaction、Section。`Feature` 是基类型但非抽象（确有 Feature 对象）。
- **Job 独立**：Job 不拥有其他对象，引用 Model 但不被 Model 拥有。
- **规模**：Abaqus 扩展 Python 约 500 个对象，完整对象模型无法一图展示；图中 `...` 表示省略。

## 命令与 API
- `from abaqus import *` — 导入 `session` 与 `mdb`。
- `from odbAccess import *` — 访问输出结果（Odb）。
- 模块导入扩展对象模型：`import part`、`import section`（CAE 启动时已导入全部模块，脚本只需为常量/类型/函数显式导入）。
- Tab 补全（CLI 中）：`mdb.models['Model-1'].parts[` + Tab 循环列出 parts，Shift+Tab 反向；constructor/方法加左括号后 Tab 逐个提示关键字参数；也可补全文件路径；`abaqus python` 下访问 ODB 同样可用。

## 代码示例
```python
from abaqus import *
from odbAccess import *

# ownership 层级镜像访问路径
cell4 = mdb.models['block'].parts['crankcase'].cells[4]

# 抽象基类型：不同 step constructor 都存入 steps 仓库
s1 = mdb.models['Model-1'].StaticStep(name='Load', previous='Initial')
print(mdb.models['Model-1'].steps.keys())
```
- **说明**：展示按 ownership 路径取几何对象，以及抽象基类型仓库（steps）收纳多种 step 子类型。

## 参考表
| 模块 | 对应 Abaqus/CAE 功能 |
| --- | --- |
| assembly / part / mesh | Assembly / Part / Mesh 模块 |
| datum / partition / xyPlot | Datum / Partition / X–Y 工具集 |
| interaction / job / load / step | Interaction / Job / Load / Step 模块 |
| material / section | Property 模块中的材料 / 截面 |
| sketch / visualization | Sketch / Visualization 模块 |

## 常见误区
- **以为仓库里对象同 concrete 类型**：`steps` 仓库按键收多种子类型对象，仓库名来自抽象基类型。
- **删对象忘了级联**：删 Part 会连带删其几何、基准、区域等全部子对象。
- **重复 import 模块**：CAE 启动时已导入所有模块，脚本里再写 `import part` 只在你需要其常量时才必要。

## 要点速记
1. 记住命令起点只有三个：`session`、`mdb`、`odb`。
2. 按 ownership 层级写访问路径：`mdb.models[m].parts[p].cells[i]`。
3. 用 CLI 的 Tab/Shift+Tab 补全探索对象模型与参数名。
4. 用抽象基类型名定位仓库（steps、loads、sections…）。
5. 会话数据放 session，模型数据放 mdb，结果数据读 odb。

## 关联
- **scr-ch09**：仓库与容器类型。
- **scr-ch08**：Access/Path 如何表达对象模型关系。
- **scr-ch14**：复制/删除时的级联语义。
- **外部概念**：对象模型、组合模式、is-a/has-a 关系。
