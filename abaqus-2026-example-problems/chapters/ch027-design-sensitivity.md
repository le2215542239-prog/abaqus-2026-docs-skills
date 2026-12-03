# Chapter 27: Design Sensitivity Analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Using Abaqus/CAE to compute shape variations；Design sensitivity analysis of a composite centrifuge；Design sensitivities for tire inflation, footprint, and natural frequency analysis；Design sensitivity analysis of a windshield wiper；Design sensitivity analysis of a rubber bushing

## 核心要点

本章演示 Abaqus/Design 的设计灵敏度分析（DSA）：用 CAE 计算形状变量，以及复合材料离心机、轮胎、雨刮、橡胶衬套四个 DSA 应用。DSA 输出响应对设计参数的一阶导数，用于梯度优化与参数影响评估，且支持黏弹性、接触、rebar 等高度非线性分析。

## 关键概念

- **DSA（design sensitivity analysis）**：直接法计算响应对设计参数的导数；Abaqus 用 semi-analytic 法（单元级有限差分 + 解析），扰动大小默认由启发式算法自动确定（可用 DSA controls 手工指定）。
- **形状变量（shape variation）**：用 Abaqus/CAE 双模型法：复制模型→改草图设计参数→`rootAssembly._computeShapeVariations(originalInstance, modifiedInstance, fileName)` 写出 shape 数据行（自动加 .inp 后缀）；几何改动宜 ~1% 以保证网格映射成功。
- **incremental DSA vs total DSA**：incremental 逐步计算精度高；只关心末增量时 total DSA 更省，但忽略非对称项会显著劣化接触压力类灵敏度。
- **归一化灵敏度**：灵敏度 × 设计参数值 ÷ 响应参考值（如 max CPRESS、一阶频率），便于跨参数横向比较。
- **收敛容差收紧**：DSA 精度依赖切线刚度精度，轮胎例题显式收紧残差容差。
- **扰动大小复用技巧**：先在小型轴对称模型跑默认扰动算法，把 .msg 中报告的扰动大小读出来填进大模型的 DSA controls。

## 命令与 API

| 用途 | 命令 / keyword |
| --- | --- |
| CAE 形状变量计算 | `ra._computeShapeVariations(originalInstance=i1, modifiedInstance=i2, fileName='shape_h')` |
| 复制模型 | Job 模块菜单复制模型后修改草图参数 |
| DSA 控制 | `*DSA CONTROLS`（指定有限差分扰动大小等） |
| 设计参数 | 厚度（t0、TT800、THM400）、铺层角（THETA）、形状参数（ALPHA、圆角 r）、材料参数（Ebelt、Ecarc、ρ）、摩擦系数 |
| 设计响应 | CPRESS、EIGFREQ、von Mises、位移、截面力 |

## 代码示例

```python
ra1 = mdb.models['Model-1'].rootAssembly
ra2 = mdb.models['Model-2'].rootAssembly
i1 = ra1.instances['Part-1-1']
i2 = ra2.instances['Part-1-1']
ra1._computeShapeVariations(originalInstance=i1,
                            modifiedInstance=i2,
                            fileName='shape_h')
```
- **说明**：计算形状变量并写入 `shape_h.inp`（数据行拷入分析 inp 即可用）；Model-1 的网格被映射到 Model-2 的改动几何并平滑，形状变量=两节点坐标之差。映射后务必检查 Model-2 网格质量。

## 参考表

| 例题 | 问题类型 | 设计参数 | 关键结果 |
| --- | --- | --- | --- |
| 复合材料离心机 | 10000 rpm 离心载荷 | 铺层角 THETA、轴向层厚 TT800、螺旋层厚 THM400、形状 ALPHA | 形状缺陷灵敏度比其他参数高近两个量级→制造公差要严；THM400 增厚因质量离心载荷反而增加径向位移 |
| 轮胎 | 充气+接地+频率，含黏弹/接触/rebar | 侧壁厚 t0、带束层 Ebelt、胎体 Ecarc、橡胶密度 ρ | Ebelt +5% 使接地中心压力升 3.20%（一阶预测 2.32%）；特征频率对 Ebelt 基本不敏感（预测与重算一致到 5 位有效数字） |
| 雨刮 | 橡胶刮片接触 | 颈部形状参数、法兰宽、摩擦系数 | 减颈厚 20%+另一参数 10% 预测应力降 6.76%，实算降 9%；代价是刮拭接触压力下降 |
| 橡胶衬套 | 轴对称超弹性 | 橡胶厚度 t、端部圆角 r | 钢 `CAX4H` 不适用于橡胶（橡胶用 `CAX4H`，钢用 `CAX4`），轴用 `RAX2` 刚元 |

## 常见误区

- **一阶灵敏度外推大改动**：DSA 是一阶导数，叠加多参数或大改动（如三参数同时 ±5%）会显著失真（轮胎例：预测 2.42% vs 实际 4.35%）。
- **total DSA + 忽略非对称项**：对摩擦系数灵敏度与接触压力灵敏度误差大；主导形状参数的最大应力灵敏度尚可用。
- **几何改动过大**：`_computeShapeVariations` 网格映射要求几何变化约 1% 量级，过大会映射失败。
- **对称建模用于 DSA**：symmetric model generation/results transfer 在 DSA 中不可用，需建全三维模型。

## 要点速记

1. 形状变量用 CAE 双模型 + `_computeShapeVariations` 生成，改动控制在 ~1%。
2. 灵敏度先归一化再跨参数比较。
3. 大模型 DSA 的扰动大小用小模型预跑获取，再经 `*DSA CONTROLS` 指定。
4. 只用灵敏度做小改动预测与参数排序；大改动必须重算验证。
5. 关心非主导参数或接触类响应时，选 incremental DSA 且保留非对称项。

## 关联

- **ch025/ch026**：DSA 梯度正是 Tosca 优化的底层信息。
- **ch011**：轮胎基础分析（对称结果传递）是轮胎 DSA 的基准模型。
- **外部概念**：semi-analytic 灵敏度、OFD（overall finite difference）基准法、一阶 Taylor 预测。
