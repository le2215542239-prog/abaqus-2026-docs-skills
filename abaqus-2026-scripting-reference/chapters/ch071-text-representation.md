# Chapter 071: Python commands / Text Representation commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：redentABQ module、textRepr module、TextReprOptions object

## 核心要点
本章覆盖三个文本化工具：`textRepr` 模块（把 Abaqus 对象格式化为可读文本/路径/类型清单）、`TextReprOptions`（控制 `print(obj)` 输出的全局选项）、`redentABQ` 模块（Python 脚本重缩进工具）。调试脚本、检视对象结构时常用。

## 关键概念
- **textRepr 模块**：提供 get*/print* 三组函数——getIndentedRepr（缩进文本）、getPaths/printPaths（子对象路径）、getTypes/printTypes（'TypeName Path' 类型清单）、prettyPrint（格式化打印，不占全量内存）。
- **TextReprOptions**：`session.textReprOptions`，控制对象 print 的风格与截断。
- **redentABQ.indentFile**：重排 Python 文件缩进，可选备份与语义一致性测试。
- **截断参数**：`maxRecursionDepth`（Int≥0/UNLIMITED/None，None 用当前设置）、`maxElementsInSequence`（初始 100，超出以 '...' 表示）、`significantDigits`（0–15，默认 6）。

## 命令与 API
- `textRepr.getIndentedRepr(object, maxRecursionDepth=None, maxElementsInSequence=100, significantDigits=6)` → 带缩进的 String；object 可为 Abaqus 对象或其 str()；非 Abaqus 对象时 maxRecursionDepth 无效。
- `textRepr.prettyPrint(object, maxRecursionDepth=None, maxElementsInSequence=100, significantDigits=6)`：直接打印；内部用 getIndentedRepr 但不保存全文本，适合大对象避免内存耗尽。
- `textRepr.getPaths(object, maxRecursionDepth=None, maxElementsInSequence=100, pathRoot=None)` / `printPaths(...)` → 子对象路径清单；pathRoot 为路径前缀（默认用 object 自身路径，object 为 String 时除外）。
- `textRepr.getTypes(object, maxRecursionDepth=None, maxElementsInSequence=100, pathRoot=None)` / `printTypes(...)` → 'TypeName Path' 清单；object 须为 Abaqus 对象。
- `session.textReprOptions.setValues(style=RECURSIVE, maxRecursionDepth=None, maxRecursionString='%s object', maxElementsInSequence=100)`：style 取 RECURSIVE（递归表示）或 SIMPLE（'interface object'/'dictionary object'/'sequence object'）；maxRecursionString 为到达最大深度时的替代串，可含 %s（替换为对象类型）。
- `redentABQ.indentFile(path, indent='    ', backup=False, runTest=False)` → Boolean（成功 True）：indent 自定义缩进串需带引号；backup 备份原文件；runTest 校验重排后语义不变。

## 代码示例
```python
import textRepr
# 打印模型对象结构（截断到 3 层、每序列 20 项）
textRepr.prettyPrint(mdb.models['Model-1'], maxRecursionDepth=3,
                     maxElementsInSequence=20)
# 列出全部子对象路径
textRepr.printPaths(mdb.models['Model-1'].rootAssembly,
                    maxRecursionDepth=2)
# 全局改成简单风格
session.textReprOptions.setValues(style=SIMPLE)
# 重排脚本缩进并备份
import redentABQ
redentABQ.indentFile(r'C:\work\myscript.py', backup=True, runTest=True)
```
- **说明**：演示 prettyPrint/printPaths 调试对象结构、TextReprOptions 风格切换、indentFile 重缩进。

## 常见误区
- **UNLIMITED 直接打大模型**：输出可能极大；先用小 maxElementsInSequence 限制。
- **对普通 Python 对象设 maxRecursionDepth**：非 Abaqus 对象时该参数无效。
- **getIndentedRepr 打超大对象**：可能内存耗尽，改用 prettyPrint。
- **indent 字符串不带引号**：自定义缩进串两端必须有引号。

## 要点速记
1. 调试对象结构首选 `textRepr.prettyPrint(obj, maxRecursionDepth=n)`。
2. 找子对象访问路径用 printPaths，找类型用 printTypes。
3. print(mdb) 输出风格由 session.textReprOptions 控制。
4. 序列默认只显示前 100 项，其余 '...'。
5. redentABQ.indentFile 是整理旧 Python 2 脚本缩进的官方工具。

## 关联
- **ch063**：Session（textReprOptions 挂载点）。
- **ch072**：Utility commands（getInput 等脚本交互工具）。
- **外部概念**：Python repr/str 协议、递归对象打印。
