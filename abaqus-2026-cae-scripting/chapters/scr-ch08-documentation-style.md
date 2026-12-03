# Chapter scr-08: Using the Abaqus Scripting Interface / Abaqus Scripting Interface documentation style

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：How the commands are ordered；Access；Path；Arguments；Return value

## 核心要点
解读 Abaqus Scripting Reference Guide 的编排约定：命令如何排序、Access/Path/Arguments/Return value 各节含义，学会按文档快速写出正确的访问路径与调用语句。

## 关键概念
- **排序规则**：参考指南按功能字母序分章（对应 CAE 模块/工具集，如 Amplitude、Animation、Assembly commands）；章内主要对象在前、其余字母序（如 Mesh commands 中 Assembly、Part 先于 ElemType、MeshEdge…）；不挂对象的方法（如 `evaluateMaterial()`）排在章末。
- **Access**：每个对象描述的开头，给出导入模块与对象在数据模型中的位置，如 `import material` + `mdb.models[name].materials[name]`；ODB 侧如 `session.odbs[name].steps[name].historyRegions[name]`。
- **Path**：constructor（大写开头、创建对象的方法）的路径，如 `session.Viewport`、`mdb.models[name].parts[name].DatumAxisByCylFace`；读 ODB 时对象已存在无需 constructor，写 ODB 时要用（如 `...frames[i].FieldOutput`）。
- **Arguments**：`(...)` 表示带参数，`()` 表示无参；必选参数在前、可选参数在后并给默认值。
- **Return value**：所有命令都有返回值，多数返回 `None`；constructor 总返回所建对象，可赋给变量继续使用。

## 命令与 API
- `setValues(...)` 特例：所有参数可选，省略的参数保持当前值——"as is" 行为；`setValuesInStep` 同理。例：`session.defaultViewportAnnotationOptions.setValues(triad=OFF)` 只改 triad 成员。
- 无 constructor 的对象（如 `defaultViewportAnnotationOptions`）：由 Abaqus 自动创建，文档给的是成员的**初始值**而非默认值。
- 参数风格：`session.Viewport(name='myViewport', origin=(10,10), width=100, height=50)`；位置参数必须按文档顺序且不能出现在关键字参数之后；允许 `'myViewport', (10,10), width=100` 这种先位置后关键字的混合。
- 返回值用法：`if newViewport.titleBar: ...`（`titleBar` 成员为 ON/OFF 布尔）。

## 代码示例
```python
# Access 描述: import odbAccess
#              session.odbs[name].steps[name].frames[i].fieldOutputs[name]
sideLoadStep = session.odbs['Forming loads'].steps['Side load']
lastFrame = sideLoadStep.frames[-1]
stressData = lastFrame.fieldOutputs['S']
integrationPointData = stressData.getSubset(position=INTEGRATION_POINT)
invariantsData = stressData.validInvariants

# 写 ODB 时用 Path 中的 constructor
myFieldOutput = session.odbs[name].steps['Side load'].frames[-1].\
    FieldOutput(name='S', description='stress', type=TENSOR_3D_FULL)
```
- **说明**：演示如何按 Access 描述逐级取 ODB 对象、按 Path 描述调用 constructor 创建 `FieldOutput`。

## 常见误区
- **自己再写 import 模块语句**：Abaqus/CAE 启动时已导入全部模块，脚本里不必写 `import material` 等；但 `from abaqusConstants import *` 必须自己写。
- **把 setValues 当全量重置**：省略的参数保留当前值而非恢复默认——这是 "as is" 行为。
- **关键字参数后接位置参数**：`Viewport(name='x', (10,10), 100, 50)` 非法；位置参数只能在前。

## 要点速记
1. 查文档先看 Access 行拿访问路径，再按 Path 调 constructor。
2. 调用一律用关键字参数，顺序自由且可读。
3. constructor 大写开头并返回新对象；操作方法小写开头多返回 `None`。
4. 用 `setValues` 只改指定成员，其余保持现状。
5. 把 constructor 返回值存入变量，后续语句直接用其成员（如 `titleBar`）。

## 关联
- **scr-ch06**：关键字/位置参数的机制来源（Creating functions）。
- **scr-ch09**：参数中出现的 SymbolicConstants、仓库等数据类型。
- **scr-ch05**：`None` 对象的含义。
- **外部概念**：API 文档的 signature 约定（required vs optional）。
