# Chapter 002: Introduction

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the Material Library、Material Data Definition、Combining Material Behaviors、Density

## 核心要点
本章是材料建模总入口：材料库的组织、材料数据的通用规则（大应变约定、温度/场变量依赖、插值与外推）、行为组合表（互斥与依赖）、单元删除规则与密度定义。定义任何材料前先查本章。

## 关键概念
- **大应变约定**：有限应变计算中 "stress" 指真（Cauchy）应力，"strain" 指对数应变（logarithmic strain）。
- **场变量依赖**：材料数据可随温度与用户自定义场变量变化；未指定场变量依赖数时默认不依赖。
- **插值规则**：数据点按自变量升序给出，Abaqus 线性插值；强非线性时需足够密集的点。
- **外推默认**：自变量超出给定范围时默认取常数（fabric 材料除外，线性外推）；部分属性可选线性外推。
- **解相关变量**：经 USDFLD/VUSDFLD 或直接把场变量绑定到标量输出变量（如 `PE11` 而非 `PE`）实现；值为增量开始时取值（显式），精度依赖时间增量。
- **Explicit 正则化**：Abaqus/Explicit 自动把非均匀数据正则化为等间隔表（默认误差容差 0.03）；应变率数据默认按对数间隔插值，应变率过滤因子默认 ω=0.9。
- **材料失效与单元删除**：失效=材料点完全丧失承载能力；输出变量 `STATUS`（单元）与 `STATUSMP`（Explicit 材料点）标记 1=激活、0=删除。

## 命令与 API
- `*DENSITY`：密度，可随温度/场变量变化；Abaqus/Explicit 中除静水流体外所有材料必需。
- `*DEPVAR`：解相关状态变量数。
- `USDFLD` / `VUSDFLD`：Standard/Explicit 用户子程序，在每个引用它的材料点被调用。
- `VUCHARLENGTH`：Explicit 用户子程序，重定义材料点特征单元长度。
- `GETVRM` / `VGETVRM`：可绑定场变量的输出变量工具例程（Standard/Explicit）。
- 组合表关键规则：Complete mechanical 类行为互斥且排除所有 elasticity/plasticity 行为；Elasticity 类互斥；Rate-independent plasticity 类互斥；Rate-dependent plasticity 互斥（metal creep 与 volumetric swelling 除外）。

## 代码示例
```text
Yield Stress   Plastic Strain
50000          .0
75000          .001
80000          .003
85000          .010
86000          1.0
```
- **说明**：Explicit 正则化示例——最后一个点（1.0 应变）使正则化需 1000 个区间而不经济，应删除该点；用户区间 ≤50 时正则化上限为 100 倍区间数，>50 时为 5000+10×超出部分。

## 参考表

| 主题 | Abaqus/Standard | Abaqus/Explicit |
| --- | --- | --- |
| 单元删除判据 | 所有积分位置的所有截面点均失效（cohesive traction-separation 还要求无积分点受压） | 任一积分位置的全部截面点失效即删；壳单元还要求剩余激活点 z 位置相同（无法承受弯矩） |
| 密度更新 | 声学/传热/热电单元持续更新；耦合温度-位移单元仅随初始值+体积变化 | 声学单元持续更新；其余仅初始值+体积变化 |
| 特征长度 | — | 一阶单元为跨单元典型线长；二阶减半；可用 VUCHARLENGTH 重定义 |
| 分布（distribution） | 匀质实体单元可定义空间变化的 density / linear elastic / thermal expansion（不能同时带温度/场依赖；concrete damaged plasticity 材料除外不可混用） | 不支持 |

## 常见误区
- **材料定义不足**：未定义的行为视为不存在（如只给弹性不给塑性=无屈服）；与位移单元关联的材料必须含 Complete mechanical 或 Elasticity 类行为。
- **分析开始后修改材料**：不可能；import 分析中可补充（如 Standard 结果导入 Explicit 时加密度）。
- **对删除单元的孤立节点加载**：Standard 中删除单元后残留节点会因外推产生非物理位移；点载荷加到无单元连接的节点会收敛困难。
- **Explicit 数据点过稀且范围极端**：正则化区间数爆炸，程序在数据检查阶段报错。

## 要点速记
1. 有限应变材料数据一律用 Cauchy 应力 + 对数应变。
2. 表格数据按自变量升序；多变量时先固定其他变量扫第一个。
3. 用分布（distribution）空间变化密度/弹性/热膨胀时不得再带温度场依赖。
4. Explicit 中记住给密度；用 STATUSMP/STATUS 检查失效。
5. 组合行为先对照组合表确认互斥（(S)=仅 Standard，(E)=仅 Explicit）。
6. USDFLD 引入的解依赖是显式的，Standard 中需控制增量保证精度。

## 关联
- **ch013**：材料失效框架与 DAMAGE INITIATION/EVOLUTION。
- **ch003**：弹性行为总览（Elasticity 类行为）。
- **ch021**：material damping、thermal expansion。
- **外部概念**：Distribution Definition、Predefined Fields、XFEM 富集单元。
