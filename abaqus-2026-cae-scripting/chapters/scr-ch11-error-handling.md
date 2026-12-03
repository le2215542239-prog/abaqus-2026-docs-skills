# Chapter scr-11: Using the Abaqus Scripting Interface / Error handling in the Abaqus Scripting Interface

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Standard Python exceptions；Standard Abaqus Scripting Interface exceptions；Additional Abaqus Scripting Interface exceptions；Exception handling

## 核心要点
梳理 ASI 脚本的异常体系：标准 Python 异常不在文档中列出，ASI 标准异常有四种（`InvalidNameError`、`RangeError`、`AbaqusError`、`AbaqusException`），并用 `try/except` 按参考文档列出的异常类型做处理。

## 关键概念
- **标准 Python 异常**：来自系统问题（磁盘/网络错误）或编程错误（数值溢出、索引越界）；本指南不描述，参考文档也不列为可能异常。
- **`InvalidNameError`**：对象名违反命名规则。
- **`RangeError`**：数值超出范围。
- **`AbaqusError` / `AbaqusException`**：上下文相关的消息。
- **命令专属异常**：参考文档每条命令列出可能抛出的标准 ASI 异常；非标准（Python 或 ASI）异常也会在描述中单独列出；异常消息文本不随命令描述给出。

## 命名规则（InvalidNameError 触发条件）
- Part、model、instance、set、surface、feature、job 名最长 80 字符；其他对象名最长 38 字符；作为模型实例实例化到其他模型的实例名仍限 38 字符。
- 导入的 sets/surfaces、parts、模型实例的名字由 CAE 内部组合 part/instance/set 名生成，组合后不得超 80 字符，否则 data check 分析失败。
- 名字可含空格和多数标点/特殊字符，但只支持 7-bit ASCII。
- 不得以数字开头；不得以下划线或空格开头/结尾；不得含句点或双引号。

## 命令与 API
- 异常捕获：`try: ... except RangeError as message: print(...)`。
- 用参考文档的异常列表决定要捕获哪些类型。

## 代码示例
```python
try:
    session.Viewport(name='tiny', width=1, height=1)
except RangeError as message:
    print('Viewport too small:', message)
print('Script continues running and prints this line')

# 输出：
# Viewport too small: width must be a Float >= 30
# Script continues running and prints this line
```
- **说明**：创建过小视口触发 `RangeError`，捕获后打印消息且脚本继续运行——展示异常处理的控制流。

## 常见误区
- **在文档里找 Python 内置异常**：标准 Python 异常（如 `IOError`、`TypeError`）不会在 ASI 命令描述中列出，需自己按 Python 经验防范。
- **以为异常会终止脚本后被吞掉**：不捕获异常脚本会中止；捕获后脚本继续执行后续语句。
- **超长的组合名**：导入模型的自动组合名超 80 字符会让 data check 失败，属于隐蔽的命名问题。

## 要点速记
1. 查参考文档每条命令的异常列表，据此写 `except` 分支。
2. 捕获异常赋给变量（`except RangeError as message`）并打印消息。
3. 对象命名遵守 80/38 字符上限与 ASCII、首字符规则。
4. 别忘标准 Python 异常也需要自己处理（文件 I/O、类型错误）。

## 关联
- **scr-ch06**：Python `try/except/raise` 基础语法。
- **scr-ch26**：ODB 读写中的异常处理。
- **外部概念**：Python 内置异常层次结构。
