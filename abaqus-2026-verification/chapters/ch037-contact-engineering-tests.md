# Chapter 037: Interactions / Small engineering tests with contact

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rolling of steel plate；Beam impact on cylinder

## 核心要点
两个小型工程接触算例：钢板轧制（rolling）与悬臂梁冲击刚性圆柱（beam impact）。用于验证 kinematic/penalty 接触、analytical rigid surface、VUMAT、绝热生热等在接近真实工程场景下的行为。

## 关键概念
- **beam impact on cylinder**：Abaqus/Explicit，S4R 悬臂钢梁（500×100×2.5 mm，对称取半，20×3 网格）受瞬时施加 0.1 MPa 均布压力；第二工况在梁下方引入半径 40 mm 固定刚圆柱，梁撞击圆柱。
- **kinematic vs penalty contact**：kinematic 为默认；penalty 为可选替代，两种强制方式都验证。
- **analytical rigid surface vs rigid elements**：简单刚性几何首选 analytical rigid surface（精度与性能更好）；但 analytical 面只能作纯 main 面——main 面侵入 secondary 节点之间区域时不产生接触力（该段在提取文本中被截断）。
- **rolling of steel plate**：平面应变轧制（CPE4R 二维 / C3D8R 三维约束面外自由度），板厚 40 mm、长 100 mm，两个机架各压下 10 mm，辊半径 50 mm，半对称模型。
- **VUMAT 用户材料**：二维工况用 VUMAT（材料名 ABQTEST1 选择），仅测理想塑性并与三维标准 elastic-perfectly plastic 模型对比；硬化情况由 VUMAT 旋转圆柱算例验证。
- **绝热生热（adiabatic heat generation）**：三维轧制模型同时考核。
- **多步中新增接触面与边界条件**：轧制算例考核在第一步之后添加 contact surfaces 与 BC。

## 命令与 API
- `*CONTACT`（kinematic / penalty enforcement，Explicit）
- analytical rigid surface 定义；`*RIGID BODY`（R2D2/R3D4）
- VUMAT 用户子程序；`*PLASTIC`（elastic, perfectly plastic）
- `*ADIABATIC` 相关（绝热生热）

## 参考表

**梁冲击算例结果对比**（SGI R4600 单精度；Explicit 分 Gauss/Simpson 积分，Standard 用 Simpson；位移/速度分量符号在提取文本中缺失）：

无刚性圆柱：

| 变量 | Explicit (Gauss) | Explicit (Simpson) | Standard (Simpson) |
|---|---|---|---|
| 位移1 (mm) | −115 | −114 | −114 |
| 位移2 (mm) | −292 | −293 | −293 |
| 速度1 (m/s) | −45.4 | −45.6 | −45.5 |
| 速度2 (m/s) | −64.7 | −65.0 | −64.8 |
| ALLKE (J) | 434 | 429 | 428 |
| ALLIE (J) | 29.3 | 31.7 | 31.6 |
| ETOTAL (J) | 7.3×10⁻² | 6.95×10⁻² | −1.58 |

有刚性圆柱（接触后塑性变形，各方差异增大但仍属同量级）：

| 变量 | Explicit (Gauss) | Explicit (Simpson) | Standard (Simpson) |
|---|---|---|---|
| 位移1 (mm) | −253 | −248 | −250 |
| 位移2 (mm) | −122 | −141 | −143 |
| 速度1 (m/s) | −20.8 | −38.0 | −41.0 |
| 速度2 (m/s) | −77.2 | −56.0 | −56.9 |
| ALLKE (J) | 82.0 | 83.8 | 86.8 |
| ALLIE (J) | 114 | 112 | 112 |
| ETOTAL (J) | 0.528 | 0.380 | −0.654 |

**轧制材料参数**：E = 210 GPa，ν = 0.30，屈服应力 250 MPa，密度 7500 kg/m³（梁算例为 E = 200 GPa、屈服 250 MPa、密度 7800 kg/m³）。

## 常见误区
- **以为 analytical rigid surface 能当 secondary 面**：它只能作纯 main 面；需要双向角色时用刚体单元网格面。
- **忽视 Explicit 壳厚度积分方式差异**：Gauss 与 Simpson 积分结果有别（尤其进入塑性后），对比时须注明积分方案。
- **期望接触塑性问题中 Explicit 与 Standard 逐点一致**：冲击接触工况两求解器速度分量差异可达 40%，应看能量与整体响应量级。
- **VUMAT 只测了理想塑性就宣称硬化正确**：本章明确把硬化情形交给另一个旋转圆柱算例验证。

## 要点速记
1. 简单刚性几何优先 analytical rigid surface；记住它只能当 main 面。
2. 接触验证同时跑 kinematic 与 penalty 两种强制方式。
3. Explicit 与 Standard 对比用能量量（ALLKE/ALLIE/ETOTAL）与峰值位移，不逐点比速度。
4. 轧制类多步工艺要验证后续步新增接触面/BC 的功能。
5. VUMAT 验证策略：与内置同种本构模型对比（理想塑性对理想塑性）。

## 关联
- **ch038**：Contact properties（摩擦、热-电接触属性）
- **ch040**：Contact formulations（小滑移/有限滑移、general contact）
- **ch045**：User subroutine verification（3/3）（VUMAT 单元级验证）
- **外部概念**：plane strain rolling、adiabatic heating in plasticity
