# Chapter 008: Analysis Tests / Eulerian analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Eulerian analysis of a collapsing water column、Deflection of an elastic dam under water pressure

## 核心要点
本章覆盖 Abaqus/Explicit Eulerian 分析 benchmark：水柱坍塌（自由表面流动）与弹性坝-水相互作用（Eulerian-Lagrangian 耦合）。查"Eulerian 域建模、EOS 水材料、geostatic 初始应力、流固耦合接触设置"时用本章。

## 关键概念
- **Eulerian element EC3D8R**：三维八节点 Eulerian 单元；Eulerian 分析必须是三维，二维问题用单单元厚度的薄域近似；立方体单元精度与性能最好。
- **Linear Hugoniot form of Mie-Grüneisen EOS**：水（近不可压缩粘性 Newton 流体）的常用状态方程；水柱例按体积模量约 2.246 GPa 取参数。
- **Initial geostatic stress**：模拟水柱静水压力；不能直接在 Abaqus/CAE 定义，须用 Keywords Editor 添加。
- **Eulerian-Lagrangian coupling**：Lagrangian 结构（坝）浸入 Eulerian 域，用无摩擦 general contact 耦合。
- **Material assignment by partition**：Eulerian 域分区后给特定区域赋材料（初始体积分数），未赋区为 void；流出边界导致总质量减少是正常的。

## 各算例要点（考核对象 → 模型设置 → 对比结论）

### Eulerian analysis of a collapsing water column（水柱坍塌）
- **考核对象**：纯 Eulerian 自由表面流动（经典 collapsing water column 验证）。
- **模型设置**：Eulerian 域 10×5×0.05 m（厚度=单元尺寸，保证立方体单元）；所有域面施加法向零速度边界条件阻止材料进出；域分区，水赋给左缘 2.25×4.5 m 区域；水用 linear Hugoniot Mie-Grüneisen EOS（体积模量约 2.246 GPa）；重力载荷 + Keywords Editor 加 geostatic 初始应力；222×111 EC3D8R 细网格。

### Deflection of an elastic dam under water pressure（弹性坝变形）
- **考核对象**：Eulerian（水）-Lagrangian（坝）耦合。
- **模型设置**：Abaqus/CAE 两个 part：Eulerian 域（水流区）+ Lagrangian 坝；二维问题按 Y 向单 Eulerian 单元厚度建模；域右半充水、左侧预留流出区、中部含坝；地板与右侧法向零速度，左侧坝外不约束（水自由流出，总质量相应减少）；坝上半固定、下半自由挠曲；水-坝间无摩擦 general contact。
- **材料**：坝弹性 E=1.2×10⁷ N/m²、ν=0.4、ρ=1100 kg/m³；水同 Mie-Grüneisen EOS；整体重力 + geostatic 初始应力（Keywords Editor）。
- **网格**：Eulerian 域 EC3D8R 全局种子 5 mm（均匀立方体单元，显著提高 Eulerian 精度）；坝 C3D8R 75×4 网格、厚度 3 单元（宽度/厚度多单元以正确捕捉弯曲）。

## 常见误区
- **试图建二维 Eulerian 模型**：Eulerian 单元只有三维；二维问题用单单元厚度薄域 + Y 向零速度约束。
- **Eulerian 网格拉长**：非立方体单元显著降低精度；用全局种子保证均匀立方体网格。
- **忘记 geostatic 初始应力**：直接施加重力而无初始静水应力平衡会导致初始瞬态冲击；geostatic 应力须经 Keywords Editor 添加。
- **对流出边界设零速度**：自由流出边界不应约束；流出造成质量减少是预期行为。

## 要点速记
1. Eulerian 分析一律三维 EC3D8R，网格尽量立方体均匀。
2. 水用 linear Hugoniot Mie-Grüneisen EOS（体积模量约 2.246 GPa 起）。
3. 重力问题先定义 geostatic 初始应力（Keywords Editor）。
4. 结构-流体耦合用 Lagrangian part + 无摩擦 general contact。
5. 坝类弯曲构件厚度方向至少 3 个单元。

## 关联
- **ch004**：铜杆冲击的 Eulerian + adaptive mesh refinement 变体。
- **ch013**：ALE adaptive meshing（与 Eulerian 相邻的网格技术）。
- **外部概念**：Mie-Grüneisen 状态方程；CEL（Coupled Eulerian-Lagrangian）方法。
