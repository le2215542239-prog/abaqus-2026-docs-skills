# Chapter 002: Kinematic Constraints

> 来源：Abaqus Constraints Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Kinematic Constraints、Constraint Enforcement and Overlapping Constraints、Initial Conditions at Constrained Nodes

## 核心要点
本章讲运动约束的体系分类、Abaqus/Standard 与 Abaqus/Explicit 各自的约束执行机制（消除法/Lagrange 乘子/罚弹簧/隐式修正）、重叠约束的处理差异，以及受约束节点上初始条件的"质量加权重分配"规则。遇到约束冲突诊断、Explicit 性能下降或初始速度异常时查本章。

## 关键概念
- **约束类型九类**：equation（线性约束方程）、MPC（内建或 Standard 用户子程序）、kinematic coupling（仅 Standard）、surface-based tie、surface-based coupling（kinematic/distributing）、shell-to-solid coupling、mesh-independent fasteners（点焊）、embedded elements、element end release（仅 Standard 梁端转动释放）。应力/位移分析中的边界条件也是一种运动约束。
- **消除法（elimination method）**：默认方法——消去 secondary 节点自由度代之以 main 节点自由度；Explicit 中在中心差分时间积分的隐式修正阶段执行。
- **distributing coupling 例外**：Standard 用 Lagrange 乘子法（参考节点常参与其他约束，不宜消除）；Explicit 用专门隐式修正方程。
- **冲突约束→罚弹簧**：Explicit 对冲突约束引入 stiff penalty springs（不影响稳定时间增量）；大型冲突约束系统显著降低性能。
- **质量加权初始条件重分配**：受约束节点上的初始条件经"mass"加权平均重新分配后再回算各节点值——你指定的值常被改变。

## 命令与 API
本章以机制为主；诊断输出：
- **Explicit 隐式算子系统节点集**：中等规模隐式约束系统在 status file 输出信息消息；相关节点写入 ODB 节点集 `InfoNsetSystNodesN`（N 为系统序号）与 `InfoNsetSystNodesN_Trigger`（最可能触发隐式解的节点）；status file 附操作数与变量数估计表。
- Standard 自动排序的 MPC 类型：`BEAM`、`CYCLSYM`、`LINK`、`PIN`、`REVOLUTE`、`TIE`、`UNIVERSAL`。

## 代码示例
```text
** 不良做法：同一节点先作 secondary 再作 main（Standard 要求 main 先行）
** 推荐：把多个节点通过一个 MPC/耦合一次性关联到单个节点
*MPC
 BEAM, 101, 201
```
- **说明**：Standard 中变量一旦被消去就不能再出现在后续约束或边界条件中；排序只能解决依赖顺序，无法解决循环依赖与多重 secondary 过约束。尽量用一个约束把节点集关联到单节点，避免长链。

## 参考表
**Standard vs Explicit 约束处理对比：**

| 方面 | Abaqus/Standard | Abaqus/Explicit |
| --- | --- | --- |
| 默认方法 | 消除法（distributing coupling 用 Lagrange 乘子） | 消除法（隐式修正）；冲突时自动切罚弹簧 |
| 约束顺序 | 有要求：main 变量约束须先于其作 secondary 的约束；部分 MPC 类型自动排序 | 任意顺序；自动重排序算法更宽泛 |
| 多重约束 | 过约束即错误（部分自动消解，见 ch004 Overconstraint Checks） | 冗余/闭环约束可接受，联立求解但费性能 |
| 与接触共存 | — | 参与运动约束的节点建议用 penalty contact；kinematic contact pair 多数情况覆盖运动约束；刚体上有运动约束时其全部 contact pair 必须用 penalty |
| 几何公式 | 按 step 设置 | 永远几何非线性执行（即使 step 声明线性） |
| 精度建议 | — | 边界+运动约束节点的反力/力矩精确输出可能需双精度运行（同时改善外功与能量估计） |

**Explicit 中触发隐式算子的情形**：有行为的 connector 单元；secondary 节点约束冲突（如 tie 的 secondary 同时是另一约束的 secondary）；约束的 secondary 节点上有边界条件；面基约束中释放部分自由度。链式组合会形成大算子。

## 常见误区
- **Standard 中 constraint 链过长**：预处理性能退化；用单约束关联节点集。
- **Explicit 中 tie 的 secondary 节点再参与其他约束**：切到罚方法近似满足，缺 compliance 不跨 step 传递——step 边界可能出现噪声加速度与能量不平衡；可尝试交换 main/secondary 面。
- **低密度单元面上的重叠 distributing coupling/tie**：缺 compliance 导致解不准；给底层单元合理密度。
- **在受约束节点只给部分节点初始条件**：Abaqus 按质量加权平均重算——两等质量节点 BEAM 连接，只给一端初速 10，结果两端都变 5。正确做法：所有约束节点给一致初值。
- **忽略权重的物理对应**：转动初速用 rotary inertia 加权，温度用 thermal capacitance 加权，等等。
- **Explicit 线性几何 step 中解读大变形约束结果**：约束恒按几何非线性执行，结果可能难以解释。

## 要点速记
1. 默认消除法消去 secondary 自由度；distributing coupling 是两个求解器的共同例外。
2. Standard 手写约束注意 main-before-secondary 顺序；BEAM/PIN/LINK 等七种 MPC 自动排序。
3. Explicit 过约束自动转罚弹簧——能跑但可能慢且不准，step 边界留意能量平衡。
4. 运动约束节点上的接触一律用 penalty 算法。
5. 初始条件必须与约束一致：给齐所有约束节点的相同初值。
6. 查 Explicit 约束性能问题看 status file 的 `InfoNsetSystNodesN` 节点集。
7. 精确反力输出（边界+约束叠加节点）用双精度跑 Explicit。

## 关联
- **ch003**：equation、MPC、kinematic coupling 的定义细节。
- **ch004**：tie/coupling/shell-to-solid/fastener/embedded/release 与 overconstraint 自动检查。
- **外部概念**：中心差分隐式修正；penalty contact algorithm；Lagrange multiplier 方法。
