# Chapter scr-05: Using the Abaqus Scripting Interface / The basics of Python

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Variable names and assignment；Python data types；Determining the type of a variable；Sequences；Sequence operations；Python None；Continuation lines and comments；Printing variables using formatted output；Control blocks

## 核心要点
覆盖写 ASI 脚本所需的 Python 核心语法：变量赋值与命名、内置数据类型、四种序列、序列操作、`None`、续行与注释、格式化输出与控制结构。

## 关键概念
- **变量是引用而非对象**：赋值即创建变量；变量可改指其他对象（一行指向实数、下一行指向整数），但对象本身类型不可变；无需先声明类型。
- **多重赋值**：`a, b = 'x', 'y'` 或 `a = b = 'x'`。
- **对象与仓库**：`mdb.Model(name='Model A')` 创建的对象是 `mdb.models['Model A']`，变量 `myModel` 只是引用；ASI 中"Model 对象"兼指类型与实例。
- **类型查看**：`type(a)` 返回变量所指对象的类型。
- **`None`**：无返回值的方法/函数返回的特殊空对象，打印为 `None`（如 `print(a.sort())`）。
- **续行**：在 `()`、`{}`、`[]` 定界符内可直接换行；其他位置需行尾 `\`；解释器用 `. . .` 提示续行/缩进块。
- **注释**：`#` 至行尾。

## 命令与 API
- 类型转换：`int(n)`、`long(n)`、`float(n)`、`str(obj)`、`list(seq)`、`tuple(seq)`。
- 列表方法：`append()`、`remove()`、`count(v)`、`index(v)`、`insert(i, v)`、`reverse()`、`sort()`。
- 序列操作：切片 `seq[m:n]`（m 默认 0，n 默认长度，返回到 n−1 的副本）、重复 `seq*2`、连接 `a + b`、长度 `len(seq)`。
- `range(start, end, step)`：生成整数序列（start 默认 0、step 默认 1，参数须为整数）；`list(range(1,8,2))` → `[1,3,5,7]`。
- 复数：`2+4j`，成员 `.real`/`.imag`，方法 `.conjugate()`；复数数学函数在 `cmath` 模块。
- 数组：`from numpy import array`；numpy 数组可变、同质、可逐元素相乘。
- 格式化输出：`%s`（字符串）、`%6.2f`（定点，总宽 6 小数 2）、`%.6E`（科学计数）、`%+.6E`（带符号）。
- 控制块：`if/elif/else`、`while`（`break` 跳出、`continue` 跳到下一轮）、`for i in range(5)`。

## 代码示例
```python
myList = [0, 1, 2, 1, 2, 3]
myList.append(33); myList.sort()
print(myList[1:4])            # 切片

distance = mdb.models['Model-1'].parts['housing'].\
    getDistance(entity1=node1, entity2=node2)   # 反斜杠续行

load = 10
while load < 1E4:
    load = load * 3
    if load < 0:
        continue
    print load                # 原文为 Python 2 print 语句

print('Vibration frequency = %+.6E\nDisplacement = %+.2E' % (freq, x))
```
- **说明**：组合演示列表操作、切片、续行、循环控制与 `%` 格式化输出。

## 参考表
| 序列 | 可变 | 同质 | 有方法 | 语法 |
| --- | --- | --- | --- | --- |
| list | 是 | 否 | 是 | `[9.0,'b']` |
| tuple | 否 | 否 | 否 | `('a',45)` |
| string | 否 | 是 | 是 | `'stress'` |
| array (numpy) | 是 | 是 | 是 | `array((1.2,2.3),(2.5,5.8))` |

## 常见误区
- **修改 tuple 元素**：tuple 不可变，`myTuple[2]=3` 会抛 `AttributeError: __setitem__`。
- **以为无返回值方法返回结果**：`list.sort()`、`sys.path.append('.')` 都返回 `None`，别再打印或赋值其"结果"。
- **忘记单元素 tuple 的逗号**：`(5.675,)` 才是 tuple；空 tuple 为 `()`。
- **缩进不一致**：`if/while/for` 块由缩进界定，混用空格与 Tab 是脚本出错常见原因。

## 要点速记
1. 用 `type(a)` 随时确认变量所指对象类型。
2. 可变序列用 list，固定配置用 tuple，数值批量运算用 numpy array。
3. 用 `seq[m:n]` 切片、负索引从尾部取元素。
4. 用 `range()` 控制 for 循环迭代。
5. 用 `%s/%f/%E` 格式化 print 输出。
6. 长语句在括号内换行，否则行尾加 `\`。

## 关联
- **scr-ch04**：Python 解释器与 OOP 概念入门。
- **scr-ch06**：函数、字典、文件 I/O、异常等进阶技巧。
- **scr-ch09**：ASI 特有数据类型（SymbolicConstants、Repositories）。
- **外部概念**：Python 2 语法（文档示例为 `print` 语句、`long`、`raw_input`）。
