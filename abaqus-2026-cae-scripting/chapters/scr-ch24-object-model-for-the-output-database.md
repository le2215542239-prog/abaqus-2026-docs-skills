# Chapter scr-24: Accessing an Output Database / Object model for the output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Model data / Results data / Executing a script that accesses an output database

## 核心要点
ODB 对象模型分两大块：**model data**（parts、rootAssembly、instances、regions、materials、sections、section categories 等）与 **results data**（steps → frames → field output / history output）。理解这一结构是读写 ODB 的前提。

## 关键概念
- **Model data 不全**：Abaqus 不把全部模型数据写入 ODB——载荷不可访问，只有部分 interaction 可用；可用的有 parts、root assembly、part instances、regions、materials、sections、section assignments、section categories。
- **ODB 无 model 名**：一个 ODB 只含一个模型，所以路径是 `odb.rootAssembly.instances['housing']`，对比 MDB 的 `mdb.models['Transmission'].rootAssembly.instances['housing']`。
- **`prettyPrint(odb, 2)`**（`from textRepr import *`）：打印 ODB 文本结构树，含 `jobData`、`diagnosticData`、`parts`、`rootAssembly`、`steps`、`userData` 等顶层成员。
- **Step / Frame**：每个 frame 对应一个写出输出的增量；频率/屈曲分析中每个特征模态一帧，稳态谐响应中每个频率一帧。
- **Field output**：低频、大范围模型的云状数据（云图/动画/变形图用）；只能请求完整的基本变量组（如全部应力分量）；用 model data 中的 region（如 element set）取子集。
- **History output**：高频、小范围；单点或区域整体量（如能量）；可请求单个变量；同一位置的所有历史请求汇集在一个 **HistoryRegion**（可为 node / integration point / region / whole model）。

## 命令与 API
| 语句 | 作用 |
| --- | --- |
| `from odbAccess import *` | 访问 ODB 必需 |
| `from abaqusConstants import *` | 用到 SymbolicConstant 时必需 |
| `from odbMaterial import *` / `from odbSection import *` | 访问/创建材料、截面或梁轮廓对象时分别必需 |
| `odb = openOdb(path='Deform.odb')` | 打开 ODB |
| `prettyPrint(odb, 2)` | 文本化查看对象模型结构 |

## 代码示例
```python
from odbAccess import *
from textRepr import *
odb = openOdb('Deform.odb')
prettyPrint(odb, 2)
# 输出示例（节选）：
# {'analysisTitle': 'Cantilever beam tutorial',
#  'jobData': {'analysisCode': ABAQUS_STANDARD, 'precision': SINGLE_PRECISION, ...},
#  'parts': {'BEAM': 'Part object'},
#  'rootAssembly': {'instances': 'Repository object',
#                   'nodeSets': 'Repository object', ...},
#  'steps': {'Beamload': 'OdbStep object'}, ...}
```
- **说明**：用 `prettyPrint` 一览 ODB 顶层结构（诊断信息 jobStatus、根装配的 sets/surfaces/elements 仓库、steps 仓库等），是探查陌生 ODB 的首选手段。

## 常见误区
- **假设 ODB 里有载荷/全部相互作用**：model data 只含上述子集，载荷不可访问。
- **照搬 MDB 路径**：ODB 没有 `models['name']` 层，别把 `mdb.models[...]` 的写法搬过来。
- **混淆 field 与 history 的请求粒度**：field 只能请求完整变量组；history 才能请求单个分量。
- **忘记导入**：只用 `odbAccess` 却在脚本里引用 `SINGLE_PRECISION` 之类的常量会 NameError——加 `abaqusConstants`。

## 要点速记
1. 用 `from odbAccess import *` 开头，需要常量再加 `abaqusConstants`。
2. 用 `prettyPrint(odb, 2)` 查看 ODB 结构再写访问路径。
3. 记住顶层两分：model data（`odb.parts`/`odb.rootAssembly`）与 results data（`odb.steps`）。
4. 场输出按帧组织在 `frame.fieldOutputs`，历史输出按点在 `HistoryRegion`。
5. ODB 无 model 层：`odb.rootAssembly.instances['...']` 直达。

## 关联
- **scr-ch23**：对象模型与命令路径的对应关系。
- **scr-ch25**：沿此对象模型读取数据的具体命令。
- **scr-ch26**：向 ODB 写入时同一模型反向构建。
- **外部概念**：组合模式（composite tree）、仓库（repository）字典。

## 提取异常说明
"Executing a script that accesses an output database" 页面在分配的区间末尾被截断，仅含必需 import 语句与"可用以下任一方法执行脚本"的引语，具体执行方式列表落在区间外，本章未展开。
