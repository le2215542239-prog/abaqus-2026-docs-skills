# Chapter 026: Other Material Properties / User Materials

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：User-Defined Mechanical Material Behavior；User-Defined Thermal Material Behavior；User-Defined Material Properties

## 核心要点
本章介绍用户自定义材料：力学行为用 `UMAT`（Abaqus/Standard）/ `VUMAT`（Abaqus/Explicit），热行为用 `UMATHT`/`VUMATHT`，材料属性表用 `*PROPERTY TABLE`/`*PARAMETER TABLE`。内置模型不满足需求（自定义本构、单元删除、特殊热行为）时查阅本章。

## 关键概念
- **应力/应变约定**：UMAT/VUMAT 接口用 Cauchy（真）应力；岩土问题中"应力"指有效应力；应变增量为位移增量梯度的对称部分。VUMAT 中所有张量在随体（corotational）坐标系中——应力与状态变量直接更新，无需用户旋转（UMAT 中有时需要）。
- **客观应力率差异**：VUMAT 用 Green-Naghdi 率，而 Abaqus/Explicit 实体单元内置模型多用 Jaumann 率——仅在材料点有限旋转伴随有限剪切时结果差异显著。
- **材料常数**：全部常数通过用户材料定义传入；同一材料定义中的其他力学行为（除热膨胀与 Explicit 中的密度）被忽略。Explicit 中用户材料必须给密度。
- **状态变量（SDV）**：数量不限；UMAT 每材料点每次迭代调用，给增量初状态+应变/温度/时间增量，须返回末应力、末状态变量与 **Jacobian 矩阵 ∂Δσ/∂Δε**（收敛速度的关键）；频域粘弹还须给阻尼（损耗模量）贡献。VUMAT 按材料点块调用（可向量化），给增量始末的拉伸与旋转；温度只读。
- **单元删除**：指定状态变量号作删除标志（1=活跃，0=删除，应力置零）；Explicit 中已删点留在块内、传零应力/应变增量，不可复活；输出 `STATUSMP`/`STATUS` 查询。壳横向剪切损伤变量同理（0–1 缩放）。
- **属性表**：材料定义中写 property/parameter 表，Abaqus 建内部 table collection，任何材料类用户子程序可用访问工具例程读取。

## 命令与 API
| 子程序 | 求解器 | 用途 |
|---|---|---|
| `UMAT` | Standard | 力学本构 + Jacobian |
| `VUMAT` | Explicit | 力学本构（块接口） |
| `UMATHT` / `VUMATHT` | Standard / Explicit | 热本构（内能、热流通量等）；与 UMAT/VUMAT 共享 SDV |
| `FRIC`, `GAPCON`, `GAPELECTR` | Standard | 面间机械/热/电交互 |
| `VFRIC`, `VFRICTION`, `VUINTER`, `VUINTERACTION` | Explicit | 界面本构 |
| `*PROPERTY TABLE` / `*PARAMETER TABLE` | Standard | 用户属性表 |

配套子程序：Explicit 绝热塑性功转热须同时给非弹性热分数与比热，并把温度存为用户状态变量自行积分；耦合温-位移分析中给非弹性热分数+比热+导热即可自动计算热流。

## 参考表
| 事项 | 要求 |
|---|---|
| 非对称 Jacobian | 启用 Abaqus/Standard 非对称求解器 |
| 杂交单元（hybrid） | 默认增量公式适合金属塑性类；近不可压超弹性类改用 **total formulation**；完全不可压材料用 fully incompressible formulation（UMAT 只写偏量部分，压应力由 Lagrange 乘子自动处理） |
| Hourglass 控制 | UMAT/VUMAT 材料前处理无剪切模量，须手动给 hourglass 刚度参数 |
| 梁/壳横向剪切 | 须显式给横向剪切模量或截面横向剪切刚度 |
| Explicit 稳定时间增量 | 默认由数值计算有效体积/剪切模量定波速；高度非线性时可能不稳定——可在 VUMAT 内直接给有效模量 |
| 阻尼 | 质量比例阻尼可单独加；刚度比例阻尼须由子程序 Jacobian/应力实现，且直接稳态动力中不可用 |

## 常见误区
- **在用户材料旁再加内置力学行为**：会被忽略（热膨胀、密度除外），所有力学计算必须自己在子程序中实现。
- **UMAT 中热膨胀与内置不一致**：UMAT 用积分点插值温度；一阶耦合温-位移单元内置行为用单元常温度场，两者可能不同——热膨胀交给内置定义更一致。
- **Jacobian 近似过粗**：Jacobian 精度直接决定收敛率，非平凡模型须仔细推导一致切线。
- **期望删除点复活**：一旦标记删除即永久失效。

## 要点速记
1. UMAT 必须返回一致 Jacobian ∂Δσ/∂Δε——这是收敛性的最大决定因素。
2. VUMAT 在 corotational 系中工作，不做有限旋转修正；但与 Jaumann 率内置模型在有限旋转+有限剪切时结果不同。
3. SDV 存储在材料定义中分配，用 `SDV`/`SDVn` 输出。
4. 单元删除、壳横向剪切损伤都通过指定 SDV 编号驱动。
5. 近不可压超弹性用户材料配杂交单元时切换 total formulation，避免收敛问题。
6. 需要属性查表时用 `*PROPERTY TABLE` + 表集合访问例程，而非硬编码常数。

## 关联
- **ch021**：刚度比例阻尼、热膨胀的内置实现（与用户材料的分工）。
- **ch019**：VUEOS（用户 EOS）为同类机制。
- **外部概念**：一致切线模量、客观应力率（Jaumann/Green-Naghdi）、向量化块接口。
