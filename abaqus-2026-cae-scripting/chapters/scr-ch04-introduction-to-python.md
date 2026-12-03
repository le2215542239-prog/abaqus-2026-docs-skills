# Chapter scr-04: Using the Abaqus Scripting Interface / Introduction to Python

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Python and Abaqus；Python resources；Using the Python interpreter；Object-oriented basics

## 核心要点
说明 Python 在 Abaqus 各处（环境文件、参数化研究、rpy 回放文件、脚本执行、ODB 访问）的角色，介绍如何用 `abaqus python` 进入解释器，并铺垫理解本指南所需的面向对象基本概念。

## 关键概念
- **Python 在 Abaqus 中的渗透**：环境文件用 Python 语句；输入文件 `*PARAMETER` 数据行的参数定义是 Python 语句；参数化研究要求编写执行 `.psf`（Python scripting）文件；Abaqus/CAE 把命令记录为 `.rpy` 回放文件中的 Python 脚本；可用脚本直接执行 CAE 任务；可用脚本访问 `.odb`。
- **`abaqus python`**：系统提示符下启动 Abaqus 自带 Python 解释器，进入 `>>>` 交互模式；`abaqus python scriptname.py` 直接跑脚本后返回系统提示符。
- **退出解释器**：Linux 用 Ctrl+D，Windows 用 Ctrl+Z 再回车。
- **对象、成员、方法**：对象封装数据（members）与操作数据的函数（methods），区别于 Fortran/C 式的过程式编程。
- **类与实例**：class 由程序员定义成员和方法；对象是类的实例，继承其类的成员和方法（另涉及抽象基类概念，需读 Python 教材深入）。

## 命令与 API
- `abaqus python` — 进入 Python 解释器交互模式（`>>>` 提示符）。
- `abaqus python scriptname.py` — 用 Abaqus 的 Python 直接执行脚本。
- 在 `>>>` 提示符下输入变量名或表达式即显示其值。

## 代码示例
```bash
# 交互模式
abaqus python
>>> x = 10
>>> x * 2
20
>>> ^D          # Linux 退出（Windows: Ctrl+Z + Enter）

# 直接执行脚本
abaqus python myscript.py
```
- **说明**：演示如何脱离 Abaqus/CAE GUI 使用 Abaqus 自带的 Python 解释器做试验或跑纯 Python 脚本。

## 参考表
| Python 学习资源 | 说明 |
| --- | --- |
| www.python.org | 官方站点：语言描述、入门教程、函数参考库 |
| Python Essential Reference (Beazley) | 官方推荐读物 |
| Learning Python (Lutz & Ascher) | 官方推荐读物 |

## 常见误区
- **把面向对象当过程式写**：ASI 围绕对象组织（成员+方法），沿用 Fortran/C 的子程序思维会难以理解对象模型与术语。
- **忽略 .rpy 文件的价值**：CAE 的回放文件就是现成 Python 脚本，可直接学习对应命令。

## 要点速记
1. 用 `abaqus python` 随时进入 Abaqus 自带解释器试验语句。
2. 查 `.rpy` 回放文件学习 GUI 操作对应的 Python 命令。
3. 记住对象=成员（数据）+方法（函数）；对象是类的实例。
4. 以 Python Essential Reference 或 Learning Python 作常备参考书。

## 关联
- **scr-ch05 / scr-ch06**：Python 语法基础与编程技巧。
- **scr-ch10**：面向对象概念在 ASI 中的具体映射。
- **外部概念**：OOP 三要素、解释器 REPL。
