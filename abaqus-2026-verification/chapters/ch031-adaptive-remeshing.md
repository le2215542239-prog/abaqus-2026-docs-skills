# Chapter 031: Analysis Procedures and Techniques / Adaptive remeshing

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Pressurized thick-walled cylinder / Error indicators

## 核心要点

本章验证 Abaqus/Standard + Abaqus/CAE 的自适应重划分（adaptive remeshing）：迭代网格优化流程使误差均匀化，以及各单元类型的 error indicator（误差指示器）输出。用于确认自适应网格收敛行为与误差指示变量的正确性。

## 关键概念

- **Adaptive remeshing / iterative mesh optimization**：迭代式网格优化——每轮按误差指示变量重划网格，目标误差全域均匀。
- **Error indicator variables**：误差指示输出变量（如 `ENDENERI` 应变能密度误差指示），驱动重划分的尺寸场。
- **Sizing methods**：尺寸方法（如 minimum/maximum method），由误差指示换算目标单元尺寸。
- **Error measure vs. error indicator**：真实误差度量（与闭式解比较）通常比指示值收敛更快。
- **True error user subroutine**：验证算例用用户子程序在每一材料点计算真实误差。

## 命令与 API

- 厚壁圆筒算例单元：C3D10M、CPE3、CPE4R、CPE6、CPE8。
- error indicator 输出覆盖单元族：CPS3–CPS8（含 E/I/R/T/M/RT 变体）、CPE3–CPE8（含 H/I/R/T 变体）、CPEG 系、CAX/CGAX 系、DC2D/DC3D 热单元（含 E 变体）、C3D4/C3D8/C3D10/C3D20 系、壳 S3/S3R/S4/S4R/S4R5/S8R/S8R5/S8RT/STRI3/STRI65；另有 perturbation 步与 element loop 并行执行的输出测试。
- 驱动方式：Python 脚本在 Abaqus/CAE 中建模并运行 adaptivity 分析序列；文件命名反映参数设置。

## 验证结论

- **受压厚壁圆筒**（1/4 对称模型，内半径 5、外半径 20，线弹性 E=1000、ν=0.3，内壁单位压力）：应力分布与材料常数无关，有闭式解。径向/环向应力及其梯度沿厚度变化 → 均匀初始网格的应力误差沿径向变化 → 优化网格呈径向变化的密度，加密集中于内半径侧。
- 代表性收敛序列（ENDENERI + minimum/maximum sizing，平面应变四边形）：

| 迭代 | 单元数 | Error indicator | Error measure | Peak error |
|---|---|---|---|---|
| 1 | 38 | 0.479 | 0.095 | 0.055 |
| 2 | 272 | 0.174 | 0.016 | 0.033 |
| 3 | 1014 | 0.146 | 0.012 | 0.016 |

真实误差（error measure）比指示值收敛更快；更多单元类型、网格技术与 sizing 方法结果与该代表算例类似。
- error indicators 页：各单元类型的误差指示输出行为逐一验证（提取区间仅剩文件清单，详见"提取异常"）。

## 常见误区

- **把 error indicator 当真实误差**：指示值只用于驱动重划分，与真实误差量级不同、收敛速度也不同。
- **期待均匀优化网格**：应力梯度集中区（内半径）网格必然更密，均匀网格意味着误差未均匀化。

## 要点速记

1. 自适应目标：误差全域均匀，而非单元尺寸均匀。
2. 验证基准选有闭式解的问题（厚壁圆筒 Lamé 解）。
3. ENDENERI 是代表性的应变能密度误差指示变量。
4. 脚本化流程：Abaqus/CAE Python 脚本 + 真实误差用户子程序。
5. 误差指示输出按单元类型逐一验证，含热单元与壳。

## 提取异常

- `simaver-c-errorindicators.htm` 的提取区间（8849–9257）只含输入文件/脚本清单（"Tests error indicator output for … elements"），Problem description / Results and discussion 正文缺失；误差指示单元覆盖范围按文件名恢复。

## 关联

- **ch022**：adaptive mesh smoothing（ALE 型网格光滑）与 adaptive remeshing 是两种不同技术。
- **外部概念**：Lamé 厚壁圆筒解、后验误差估计、Zienkiewicz-Zhu 误差指示。
