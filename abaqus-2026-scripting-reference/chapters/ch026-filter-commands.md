# Chapter 026: Python commands / Filter commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Filter / ButterworthFilter / Chebyshev1Filter / Chebyshev2Filter / OperatorFilter

## 核心要点
本章覆盖 XY 数据/输出滤波器对象：Butterworth、Chebyshev I/II 型与算子滤波器。可在模型（`mdb.models[name]`）或 ODB（`session.odbs[name]`）仓库下创建，用于历史输出滤波或 XY 数据处理。

## 关键概念
- **Filter**：滤波器基类；成员含 `name`、`cutoffFrequency` 等。
- **cutoffFrequency**：衰减点（截止频率），非负 Float。
- **order**：传递函数最高次幂，0–20，默认 2；OperatorFilter 无 order。
- **operation**：滤波算子 NONE / MIN / MAX / ABS。
- **halt / limit**：达限停算与阈值。
- **invariant**：对哪个不变量施加滤波，NONE / FIRST / SECOND。
- **保留名**：`ANTIALIASING` 为程序内部滤波器保留名，用户不能用。

## 命令与 API

### 构造器（Path 均为 `mdb.models[name].XxxFilter` 与 `session.odbs[name].XxxFilter`）

| 构造器 | 特有参数 | 其余参数（共有） |
|---|---|---|
| `ButterworthFilter(name, cutoffFrequency, order=2, operation=NONE, halt=OFF, limit=None, invariant=NONE)` | — | 见共有列 |
| `Chebyshev1Filter(name, cutoffFrequency, rippleFactor=0.225, ...)` | rippleFactor：非负，允许纹波 | 同上 |
| `Chebyshev2Filter(name, cutoffFrequency, rippleFactor=0.025, ...)` | rippleFactor：非负且 <1 | 同上 |
| `OperatorFilter(name, cutoffFrequency, ...)` | 无 order | 同上（不含 order） |

共有可选参数：
- `order`：Int，0–20，默认 2（OperatorFilter 不可用）。
- `operation`：NONE（默认）/ MIN / MAX / ABS。
- `halt`：Boolean，达限停止分析，默认 OFF。
- `limit`：None 或 Float 阈值；配合 operation 作上下界，或配合 halt 作停算界。
- `invariant`：NONE（默认）/ FIRST / SECOND。

异常：InvalidNameError（如使用保留名）、RangeError。

## 代码示例
```python
m = mdb.models['Model-1']
# 二阶 Butterworth 低通，截止 50 Hz
m.ButterworthFilter(name='BW-50', cutoffFrequency=50.0, order=2)
# Chebyshev I 型，自定义纹波
m.Chebyshev1Filter(name='CH1', cutoffFrequency=100.0,
                   rippleFactor=0.1, order=4)
# 算子滤波：输出超过限值停算
m.OperatorFilter(name='OP', cutoffFrequency=10.0,
                 operation=MAX, halt=ON, limit=1.0e6)
```
- **说明**：演示在模型仓库创建三类滤波器；同样签名可用于 `session.odbs[name]` 对 ODB 侧 XY 数据滤波。

## 常见误区
- **使用保留名 ANTIALIASING**：抛 InvalidNameError。
- **给 OperatorFilter 传 order**：该滤波器不支持 order 参数。
- **Chebyshev2 rippleFactor ≥ 1**：II 型纹波因子必须小于 1（I 型只要求非负）。
- **halt=ON 但不给 limit**：停算需要 limit 阈值，否则行为无依据。

## 要点速记
1. 滤波器可建在 model 或 odb 仓库，签名相同。
2. Butterworth 无纹波参数；Chebyshev I/II 用 rippleFactor 区分。
3. order 上限 20，默认 2。
4. operation 与 limit 配合做输出钳制；halt 配合 limit 做停算。
5. 名称避开保留字 ANTIALIASING。

## 关联
- **ch004**：Amplitude（时间历程定义，可与滤波器配合）。
- **ch032**：Job（分析级 halt 行为）。
- **外部概念**：Butterworth/Chebyshev 滤波器设计、XY 数据抗混叠。
