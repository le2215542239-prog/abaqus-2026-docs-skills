# Chapter 077: C++ commands / Filter commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Filter object、ButterworthFilter object、Chebyshev1Filter object、Chebyshev2Filter object、OperatorFilter object

## 核心要点
本章是 ODB C++ 接口（`filterApi`）中的滤波器命令集，用于在 X–Y 数据上定义 Butterworth / Chebyshev 滤波或算子滤波。需要按名称、截止频率、阶数等读取或构造滤波器定义时查阅。

## 关键概念
- **Filter**：基类，成员 `name()`、`cutoffFrequency()`、`order()`、`operation()`、`halt()`、`limit()`、`invariant()`。
- **ButterworthFilter**：巴特沃斯滤波器（无波纹参数）。
- **Chebyshev1Filter / Chebyshev2Filter**：切比雪夫 I/II 型滤波器，多一个 `rippleFactor`（波纹系数），两者默认值与取值范围不同。
- **OperatorFilter**：算子滤波器；`order` 不可用。
- **operation**：滤波算子，"NONE"/"MIN"/"MAX"/"ABS"。
- **halt / limit**：达到阈值时是否终止分析；limit 是 `"NONE"` 或 Double 阈值。
- **invariant**：滤波作用的不变量，"NONE"/"FIRST"/"SECOND"。
- **ANTIALIASING**：保留名，程序内部生成的抗混叠滤波器专用，用户不可用。

## 命令与 API
构造函数 Path 均为 `filterApi.<Type>`，返回 `odb_*Filter&`，异常为 `InvalidNameError` 与 `RangeError`。

公共参数：

| 参数 | 类型 | 取值/默认 |
| --- | --- | --- |
| name | odb_String | 仓库键；"ANTIALIASING" 保留 |
| cutoffFrequency | double | ≥0，滤波器衰减点 |
| order | int | 0–20，默认 2；OperatorFilter 不可用 |
| operation | odb_String | "NONE"（默认）/"MIN"/"MAX"/"ABS" |
| halt | bool | 达 limit 时停止分析，默认 false |
| limit | odb_Union | "NONE"（默认）或 Double 阈值 |
| invariant | odb_String | "NONE"（默认）/"FIRST"/"SECOND" |

各类型差异：

| 类型 | 原型（C++） | 特有参数 |
| --- | --- | --- |
| ButterworthFilter | `ButterworthFilter(name, double cutoffFrequency, int order, operation, halt, limit, invariant)` | 无 |
| Chebyshev1Filter | `Chebyshev1Filter(name, cutoffFrequency, double rippleFactor, order, operation, halt, limit, invariant)` | rippleFactor ≥ 0，默认 0.225 |
| Chebyshev2Filter | `Chebyshev2Filter(name, cutoffFrequency, double rippleFactor, order, operation, halt, limit, invariant)` | rippleFactor < 1，默认 0.025 |
| OperatorFilter | `OperatorFilter(name, cutoffFrequency, order, operation, halt, limit, invariant)` | order 不适用 |

## 代码示例
```cpp
// 4 阶 Butterworth 低通，截止 200 Hz，输出取绝对值，超 1e6 时停止
odb_ButterworthFilter& f = filterApi.ButterworthFilter(
        "lowpass200",   // name
        200.0,          // cutoffFrequency
        4,              // order
        "ABS",          // operation
        true,           // halt
        1.0e6,          // limit
        "NONE");        // invariant
```
- **说明**：演示滤波器构造的参数顺序；Chebyshev 型需在 cutoffFrequency 后插入 rippleFactor。

## 常见误区
- **用户滤波器取名 ANTIALIASING**：该名为程序内部保留，使用会导致冲突/InvalidNameError。
- **给 OperatorFilter 设 order**：该类型不支持 order。
- **混淆两类 Chebyshev 的 rippleFactor 范围**：Chebyshev1 允许 ≥0（默认 0.225），Chebyshev2 必须 < 1（默认 0.025）。
- **order 超界**：阶数上限 20，超出抛 RangeError。

## 要点速记
1. 滤波器命名避开保留名 ANTIALIASING。
2. 先定 operation 再配 limit——limit 的上下界语义随 operation 变化。
3. halt=true 与 limit 配套使用才构成"达标停算"逻辑。
4. Chebyshev 选型时核对 rippleFactor 默认值与合法域。
5. order ≤ 20，且 OperatorFilter 无阶数概念。

## 关联
- **ch073（XY commands）**：滤波器作用于 X–Y 数据对象，配合 XYData 使用。
- **ch087（Infrastructure commands）**：`odb_String`、`odb_Union` 基础类型。
- **外部概念**：Abaqus *FILTER 关键字、信号处理中的 Butterworth/Chebyshev 滤波器。
