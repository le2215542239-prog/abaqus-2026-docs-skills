# Chapter scr-06: Using the Abaqus Scripting Interface / Programming techniques

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating functions；Using dictionaries；Reading and writing from files；Error handling；Functions and modules；Writing your own modules；Further reading

## 核心要点
讲写实用 ASI 脚本必备的 Python 进阶技术：函数定义与关键字参数、字典、文件读写、异常处理、模块的导入与自制，以及用 `__doc__` 查 ASI 方法签名。

## 关键概念
- **函数**：`def distance(x, y):` 起定义；支持位置参数、关键字参数（任意顺序、可读性好）与默认值；ASI 方法可多达 50 个参数，关键字参数是标配。
- **文档字符串**：函数顶部三引号 `"""..."""`；运行时用 `obj.__doc__` 读取，如 `mdb.Model.__doc__` 返回 `'Mdb.Model(name <, description, stefanBoltzmann, absoluteZero>) -> ...'`，尖括号内为可选参数。
- **字典**：键值映射、无序、可含任意类型；键可为字符串/整数等不可变对象；`myPart['size'] = 3.0` 随时加键。
- **命令行参数**：`sys.argv` 列表；`sys.argv[0]` 是脚本名，参数是字符串需 `float()` 转换。
- **异常**：`try/except` 捕获；`raise ValueError('msg')` 主动抛出。
- **模块**：功能分组（类似 Fortran 子程序库）；`from math import *` 与 `import math`（需 `math.sin` 限定名）两种方式；一次导入全程有效，无法卸载。
- **pychecker**：Abaqus 附带的模块查错工具，导入时打印源码警告（未用导入、未用局部变量等）。

## 命令与 API
- 字典方法：`keys()`、`values()`、`items()`、`get()`、`update()`；成员测试 `'color' in myPart`；删除 `del myPart['color']`。
- 遍历：`for property, setting in myPart.items():`。
- 文件：`open(path, 'r'|'w'|'w+')`（默认只读）、`readline()`、`readlines()`、`write(str)`、`close()`。
- 内省：`dir(__builtins__)` 列内置函数；`obj.__methods__` 列方法名（如文件对象的 `['close','read','readline','readlines','write',...]`）。
- 模块重载：改过的模块需 `import importlib; importlib.reload(myModule)` 后才生效（CLI 交互会话中）。
- pychecker：`from pychecker import checker` 后再 `import myUtilities` 触发检查。

## 代码示例
```python
def calculateCylinderVolume(radius=0.5, height=1.0):
    """
    Calculates the volume of a cylinder.
    Takes two optional arguments, radius (default=0.5)
    and height (default=1.0).
    """
    from math import *
    return pi * radius**2 * height

volume = calculateCylinderVolume(height=27.5)     # 用默认 radius

try:
    outputFile = open('foam.txt')
except IOError as error:
    print('Exception trapped: ', error)

def myFunction(x, y):
    if y == 0:
        raise ValueError('y argument cannot be zero')
    return x / y
```
- **说明**：演示带默认值/文档字符串的函数、关键字调用、文件异常捕获与主动 `raise`。

## 常见误区
- **`from x import *` 名称冲突**：两模块含同名对象时 Python 用最近导入者；用 `import module` 加限定名可避免。
- **改了模块却不 reload**：交互会话中修改已导入模块不会被识别，必须 `importlib.reload()`。
- **字典键无序**：不要依赖 `keys()` 返回顺序。
- **忘转 argv 类型**：`sys.argv` 元素是字符串，数值运算前必须 `float()`/`int()`。

## 要点速记
1. 调 ASI 方法一律用关键字参数（`radius=3.2`），可读且可省略可选参数。
2. 用 `method.__doc__` 现场查 ASI 方法签名与参数可选性。
3. 用字典按名字组织零件属性，用 `items()` 遍历。
4. 文件操作完记得 `close()`；写模式要显式 `'w'`/`'w+'`。
5. 用 `try/except IOError` 包住文件打开，用 `raise ValueError(...)` 校验参数。
6. 把通用函数收进自己的模块（文件名即模块名），导入复用。
7. 提交前跑 `pychecker` 抓未用变量等问题。

## 关联
- **scr-ch05**：Python 基础语法。
- **scr-ch11**：ASI 专属异常类型与处理。
- **scr-ch13**：`__doc__` 内省与对象模型探索。
- **外部概念**：Python 模块系统、命名空间污染、REPL 重载机制。
