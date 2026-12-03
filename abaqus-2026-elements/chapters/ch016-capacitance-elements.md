# Chapter 016: Inertial, Rigid, and Capacitance Elements / Capacitance Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Point Capacitance、Capacitance Element Library

## 核心要点
点热容单元用于在单个节点上集中施加热容（lumped heat capacitance），模拟未划分网格区域的热惯性。查本章确认 HEATCAP 的自由度与电容值定义方式。

## 关键概念
- **HEATCAP**：点热容单元（point heat capacitance），单节点，Abaqus/Standard 与 Abaqus/Explicit 均可用。
- **自由度 11**：温度自由度，热容与该节点的温度自由度关联。
- **电容值定义**：输入的是热容量本身（密度 × 比热 × 体积），**不是比热**；必须把该热容关联到模型的某个区域。

## 命令与 API
- 单元类型：`HEATCAP`
- 激活自由度：11（温度）
- 节点数：1
- 节点坐标：X, Y, Z
- 单元属性：热容量值（capacitance magnitude）
- 单元载荷：无
- 单元输出：无
- 输入文件关键字：`*HEATCAP`

## 参考表

| 属性 | 值 |
| --- | --- |
| 单元类型 | HEATCAP |
| 节点数 | 1 |
| 激活自由度 | 11（温度） |
| 坐标 | X, Y, Z |
| 载荷 / 输出 | 均无 |
| 适用求解器 | Standard、Explicit、CAE |

## 常见误区
- **输入比热而非热容**：HEATCAP 需要的是 ρ·cp·V 的乘积总量，直接给比热会严重低估热惯性。
- **忘记关联区域**：热容必须与模型的某个区域关联，否则不起作用。

## 要点速记
1. 单节点集中热容用 HEATCAP，自由度 11。
2. 输入热容量（密度×比热×体积），不是比热。
3. 无单元载荷与单元输出，结果通过节点温度观察。

## 关联
- **ch013**：点质量单元——热容与点质量同为单节点集中属性（一为热、一为机械）。
- **外部概念**：热传导分析中的集中热容建模、`*HEATCAP` keyword。
