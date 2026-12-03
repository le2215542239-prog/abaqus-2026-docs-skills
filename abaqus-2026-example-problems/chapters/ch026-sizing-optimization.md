# Chapter 26: Structural Optimization Analyses / Sizing optimization analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Sizing optimization of a gear shift control holder；Sizing optimization of a car door

## 核心要点

本章两个例题演示尺寸优化（sizing optimization）——修改设计区壳单元厚度实现最优：变速箱换挡支架（自由 vs 聚类厚度优化）与车门总成（重量最小化，频率与下垂位移约束）。做钣金件厚度优化、轻量化设计时查阅。

## 关键概念

- **尺寸优化（sizing optimization）**：以壳单元厚度为设计变量，几何外形不变，最适合冲压钣金件。
- **自由优化（free optimization）**：逐单元独立变厚度——重量更轻但逐单元厚度分布无法生产。
- **聚类优化（clustered optimization）**：选定区域内单元强制同厚度，生成加强肋/环，可用等厚板料叠层实现，是可制造的关键设置。
- **min-max compliance 目标**：换挡支架例题最小化两个线性摄动步中较大的 compliance（=应变能，刚度倒数），即最大化全局刚度。
- **多工况设计响应**：车门例题含重量响应（全总成）、Lanczos 特征频率响应、门锁位移响应三类。
- **厚度上下限**：以几何限制给出（支架 0.1–3.0 mm；车门钣金 0.5–2.5 mm）。
- **冻结区（frozen area）**：车窗、铰链及支架、门外板（造型已定）强制不变。

## 命令与 API（Optimization 模块配置）

| 概念 | 换挡支架 | 车门 |
| --- | --- | --- |
| 网格 | 通用壳（主 S4），初厚 1.0 mm | NCAC orphan mesh，点焊（mesh-independent fasteners）、hinge connector、kinematic coupling |
| 载荷 | 步1：孔 −2500 N(x)；步2：扭矩 80000 N·mm(x) | Lanczos 频率步（前 5 阶）+ 门锁 500 N(z) 静载下垂步 |
| 设计响应 | 两步 compliance + 总体积 | 重量 + 特征频率 + 门锁位移 |
| 目标 | 最小化两步骤最大 compliance | 最小化重量 |
| 约束 | 厚度 0.1–3.0；体积 ≤ 原体积 | 一阶频率 ≥35 Hz（避怠速共振）；门锁 z 位移 ≤1.42 mm |
| 聚类 | 同心环同厚度 | 各钣金件单元集分别聚类等厚 |

## 代码示例（配置骨架）

```text
Sizing task:
  design area  = 支架设计区
  response A/B = compliance(step1), compliance(step2)
  response C   = volume
  objective    = minimize max(compliance_step1, compliance_step2)
  constraints  = 0.1 ≤ thickness ≤ 3.0 ; volume ≤ initial
  clustering   = ring clusters (等厚环带)
```
- **说明**：自由优化与聚类优化用同一模型对比：自由优化重量更轻，但厚度逐单元变化无法冲压；聚类优化牺牲少量重量换可制造性。

## 参考表

| 对比项 | 换挡支架 | 车门 |
| --- | --- | --- |
| 材料 | 钢 E=206 GPa, ν=0.3, ρ=7840 kg/m³ | 玻璃/塑料/钢三材料，弹性足够（下垂载荷小） |
| 连接 | — | 点焊 mesh-independent fastener；铰链 hinge connector + kinematic coupling；门锁 kinematic coupling |
| 边界 | 4 安装孔全固定 | 频率步铰链与门锁 6 自由度固定；静载步门锁 y 向防开约束 |
| 优化结论 | 聚类环生成加强肋 | 聚类结果稍重于自由优化但可生产 |

## 常见误区

- **只做自由优化就交付**：逐单元厚度分布在产线上无法实现，必须聚类或后处理归并厚度档位。
- **忘记厚度上下限**：不设下限会得到 0 厚度（局部"镂空"），不设上限浪费材料。
- **遗漏工况**：多载荷步要分别建 compliance/位移响应，目标取 min-max 防止单工况优化。
- **频率约束方向写反**：车门一阶频率须 ≥35 Hz（高于怠速激励），写成上限约束就完全错了。

## 要点速记

1. 钣金厚度问题用 sizing 优化；外形微调用 shape，材料分布用 topology。
2. 可制造性三件套：厚度上下限 + 聚类等厚区 + frozen area。
3. 多工况响应配 min-max 目标，防止偏科。
4. 频率类约束要明确方向（避共振通常是下限约束）。
5. 重量目标与刚度/频率/位移约束组合是轻量化标准配方。

## 关联

- **ch025**：拓扑/形状/加强筋优化，与 sizing 互补（先拓扑定型、再 sizing 定厚）。
- **ch027**：设计灵敏度分析提供响应对设计变量的梯度。
- **外部概念**：钣金冲压工艺、mesh-independent fastener、Lanczos 特征值求解。
