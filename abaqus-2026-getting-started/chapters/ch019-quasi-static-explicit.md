# Chapter 019: Quasi-Static Analysis with Abaqus/Explicit

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Analogy for explicit dynamics / Smooth amplitude curves / Structural problems / Metal forming problems / Mass scaling / Energy balance / Determining an appropriate step time / Abaqus/Explicit forming analysis / Strategy for evaluating the results / Evaluating the results / Forming analysis—attempt 2 / Discussion of the two forming attempts / Methods of speeding up the analysis / Springback analysis in Abaqus/Standard / Summary

## 核心要点
本章讲用 Abaqus/Explicit 做准静态分析：加载速率与质量缩放加速、smooth step 幅值、能量平衡判据，以及成形→回弹（Explicit→Standard 传递）工作流。查本章的场景：金属成形/低速冲击类问题用显式求解时如何加速又不失真。

## 关键概念
- **准静态判据**：惯性力可忽略；加载速率可适度提高，但解一旦"局部化"（变形集中）就偏离准静态解。
- **加载时间下限**：以结构最低阶模态周期为准——用 Standard 频率分析求基频，step time ≥ 最低模态周期（更稳妥取 10 倍）。例：blank 基频 140 Hz → 周期 0.00714 s → 成形步最短 0.00714 s。
- **smooth step amplitude**：内置平滑幅值曲线，一阶二阶导数均光滑且在数据点处为零；只需给首末两个数据点即可获得光滑位移加载，避免因加载率不连续激发应力波。
- **load rate scaling**：人为提高冲头速度缩短步时；金属成形经验上限：冲头速度 < 板材波速的 1%（钢波速约 5000 m/s，典型工艺 1 m/s → 加速因子上限约 50）。
- **mass scaling**：人为提高密度使波速下降、稳定时间增量增大（密度乘 f² → 时间增量乘 f）。mass scaling 因子 100 ≡ 加载速率因子 10。率相关材料/阻尼（如 dashpot）只能用 mass scaling——提高加载率会同倍率改变应变率从而改变材料性质。可 fixed 或 variable，逐步可变。
- **能量平衡**：准静态时外力功 ≈ 内能；动能应 < 内能的 5–10%；比较时须从 ALLKE 中减去带质量刚体的动能。ETOTAL 应近似恒定（误差一般 <1%）。

## 命令与 API
- Mass scaling：Edit Step → Mass scaling tab → Use scaling definitions below → Create → 默认 semi-automatic，选区域集合并给 scale factor（例：5、10、25 对应加速 √5、√10、5）。
- 幅值：tabular amplitude（例 Ramp1：0→0.0001 s 到 1.0；Ramp2：0→0.007 s 到 1.0）或同名数据的 smooth step amplitude（Smooth1/Smooth2）。
- 能量评估：绘制 ALLKE 与 ALLIE 历史；动能比例小不够，还要看 ALLKE 本身是否光滑振荡（振荡大说明局部塑性显著）。
- Springback：复制 Explicit 模型为 Import 模型 → 删工具特征 → 新建 general static step（initial increment 0.1、Nlgeom 开、automatic stabilization 用默认耗散能分数、关 adaptive stabilization）→ 以成形末态为 initial state → 重定义 BC（XSYMM + 单节点零速度 BC 去除刚体运动）。

## 代码示例
```text
加速实验序列（成形算例）：
  Forming-1: tabular ramp（默认平滑参数）→ 动能 <1% 但振荡明显 → 不合格
  Forming-2: smooth step 幅值          → 动能光滑，准静态响应满意
  Forming-3--sqrt5 : mass scaling 5   → 结果基本不受影响
  Forming-4--sqrt10: mass scaling 10  → 动能比偏高但结果尚可（接近上限）
  Forming-5--5     : mass scaling 25  → 强动态效应，变形形状明显失真
```
- **说明**：加速只能降低不能提高结果质量；从快到慢做系列分析，比较 PEEQ 云图与能量历史，找到质量可接受的最大缩放。

## 常见误区
- **恒定冲头速度从头加载**：起步瞬间产生冲击载荷与应力波；应用 smooth step 从零 ramp 上去。
- **只看动能/内能比值**：比值小仍可能动能振荡剧烈（意味着显著塑性）；能量历史本身必须光滑合理，必要时看节点速度历史定位振荡区域。
- **率相关材料用加载速率加速**：会人为改变材料响应；改用 mass scaling。
- **回弹留在 Explicit 里做**：回弹是无外载静态问题，Standard 几个增量即可收敛，Explicit 需长时间到稳态；用 import 传递结果回 Standard。
- **要求精确回弹应力时放松能量判据**：回弹应力高度依赖塑性结果精度，动能占比要压得更低。

## 要点速记
1. 先跑频率分析定 step time 下限（≥ 最低模态周期，稳妥取 10×）。
2. 位移控制一律用 smooth step amplitude。
3. 能量判据：ALLKE < 5–10% ALLIE，且 ALLKE 历史光滑。
4. mass scaling 加速比 = 缩放因子的平方根。
5. 从快到慢做参数系列，比较变形形状/PEEQ/能量收敛到准静态解。
6. 成形在 Explicit、回弹在 Standard，利用双向 import。

## 关联
- **ch012 / ch013**：稳定极限、质量缩放与能量输出变量的基础。
- **ch017 / ch018**：成形接触定义与刚体工具建模。
- **ch016**：多步与结果传递（restart/import）机制。
- **外部概念**：应力波速、 Rayleigh 商频率估计、弹簧回弹（springback）。
