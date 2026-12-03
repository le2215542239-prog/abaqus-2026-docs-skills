# Chapter scr-23: Accessing an Output Database / Using the Abaqus Scripting Interface to access an output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：What do you need to access the output database? / How the object model for the output database relates to commands

## 核心要点
访问 ODB 前的准备知识：要理解 Abaqus 分析如何把数据写入输出数据库（field/history/model 三类数据的区别）、会 Python 编程，并理解 ODB 对象模型——对象层级与命令路径一一对应。

## 关键概念
- **Field data（场输出）**：整个模型（或选定区域）在一帧上的分布量，如位移 `U`、应力 `S`。
- **History data（历史输出）**：单个点/集合随时间（增量）演化的量，如反力时程。
- **Model data（模型数据）**：ODB 中保存的部件、装配、网格、集合等定义。
- **ODB 对象模型**：`Odb → OdbStep → Frame → FieldOutput → (fieldValue, fieldLocation)` 的成员包含层级；打开或新建 ODB 时创建顶层 `Odb` 对象。
- **命令路径 = 对象层级**：逐层用属性/仓库键访问，如 `odb.steps['10 hz vibration'].frames[3].fieldOutputs['U'].values[47]`。
- **`__members__`**：在命令行对任意对象执行 `objectname.__members__` 查看其成员，用于探查不熟悉的 ODB 结构。

## 命令与 API
| 命令 | 含义 |
| --- | --- |
| `odb.steps['10 hz vibration']` | 按名称取 OdbStep |
| `.frames[3]` | 该步第 4 帧（0 基索引） |
| `.fieldOutputs['U']` | 帧上的场输出对象 |
| `.values[47]` | 场值序列中第 48 个 FieldValue |
| `objectname.__members__` | 列出对象成员，探查结构 |

## 代码示例
```python
# 对象模型逐级对应命令路径
step = odb.steps['10 hz vibration']
frame = step.frames[3]
field = frame.fieldOutputs['U']
value = field.values[47]
# 一行写法：
odb.steps['10 hz vibration'].frames[3].fieldOutputs['U'].values[47]
# 不确定结构时：
print(odb.__members__)
```
- **说明**：展示"对象模型层级 ↔ 脚本路径"的直接映射，以及用 `__members__` 做结构探查。

## 常见误区
- **把仓库键当索引混用**：`steps`/`fieldOutputs` 是按名称的 repository（用 `['name']`），`frames`/`values` 是序列（用 `[i]`）。
- **不懂三类数据就硬写脚本**：field 与 history 的容器完全不同（`fieldOutputs` vs `historyOutputs`），先弄清分析输出了什么。
- **猜测对象结构**：不确定时用 `__members__` 探查，不要凭记忆编路径。

## 要点速记
1. 先分清 field / history / model 三类数据再写访问脚本。
2. 把命令路径当对象树来走：`odb.steps[...].frames[...].fieldOutputs[...].values[...]`。
3. 用 `__members__` 查看任何对象的成员。
4. 名称仓库用字符串键，序列用整数索引。

## 关联
- **scr-ch24**：ODB 对象模型的完整展开（model data 与 results data）。
- **scr-ch25 / scr-ch26**：读/写 ODB 的具体命令。
- **外部概念**：对象组合层级（composite）、repository 字典访问模式。
