# Chapter 003: Multi-Point Constraints

> 来源：Abaqus Constraints Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Linear Constraint Equations、General Multi-Point Constraints、Kinematic Coupling Constraints

## 核心要点
本章覆盖三类节点级多点约束：线性约束方程（`*EQUATION`）、通用 MPC（`*MPC`，含内建类型库与用户子程序）、运动耦合（`*KINEMATIC COUPLING`，仅 Standard）。需要把若干节点的自由度按刚性/铰接/方程关系关联时查本章。

## 关键概念
- **线性约束方程**：A₁uᵢᴾ + A₂uⱼQ + … + A_N u_kᴿ = 0；须给项数 N、各节点 P 与自由度 i、系数 A_n。Standard 中**第一个变量被消去**（不可再用于边界条件或其他约束），且 A₁ 不得为零；Explicit 无此限制但只能约束机械自由度。
- **非齐次约束技巧**：引入不连任何单元的"哑节点" Z，把方程写为 … − u_m^Z = 0，再用边界条件（必要时加幅值）给 Z 的自由度 m 赋值，即可实现随时间变化的右端项。
- **MPC**：节点间线性或非线性约束；选 MPC type + 给节点数据即可；Standard 可用用户子程序 MPC 自定义（需指定 degree of freedom mode 或 nodal mode）。
- **Kinematic coupling**：大量 coupling 节点跟随单个参考节点的刚体运动，受约束自由度逐节点、可在局部坐标系中选择；通过消去 coupling 节点自由度实现。
- **约束自由度组合等价 MPC**：kinematic coupling 选 3 平动+3 转动 ≡ BEAM；选 2 转动 ≡ REVOLUTE；选 1 转动 ≡ UNIVERSAL（内部创建附加节点）。

## 命令与 API
```text
*EQUATION
N
P, i, A1
Q, j, A2
...
```
```text
*MPC
 type, 节点或节点集列表
```
```text
*KINEMATIC COUPLING, REF NODE=node
coupling 节点号或节点集, first dof, last dof
（非连续自由度列表：重复数据行）
```

**主要内建 MPC 类型（(S) = 仅 Abaqus/Standard）：**

| 类型 | 作用 |
| --- | --- |
| BEAM | 两节点间刚性梁（位移+转动全约束） |
| PIN | 铰接：位移相等、转动独立 |
| TIE | 两节点全部共同激活自由度相等（"拉链"网格） |
| LINK | 销接刚性连杆：保持两点距离不变（非线性） |
| SLIDER | 节点保持在另两点定义的直线上，可沿线滑动、线可变长 |
| REVOLUTE (S) | 旋转铰 |
| UNIVERSAL (S) | 万向节 |
| CYCLSYM (S) | 循环对称结构径向面约束 |
| V LOCAL (S) | 局部速度约束（如汽车转向动态仿真） |
| LINEAR / QUADRATIC (S) / BILINEAR (S) / C BIQUAD (S) | 网格细化：一阶/二阶、二维/三维实体插值约束 |
| P LINEAR / T LINEAR / P BILINEAR / T BILINEAR (S) | 配合 QUADRATIC/C BIQUAD 约束孔压/温度自由度 |
| SS LINEAR / SS BILINEAR (S) / SSF BILINEAR (S) | 壳角节点约束到实体边节点线（shell-to-solid 过渡） |

## 代码示例
```text
** 施加方程 u3(5) = u1(6) − u3(1000)，即 u3(5)−u1(6)+u3(1000)=0
*EQUATION
3
5, 3, 1.0
6, 1, -1.0
1000, 3, 1.0
** 非齐次：节点 1000 为哑节点，用边界条件赋 -12.5 得 u3(5)−u1(6)=12.5
*BOUNDARY
1000, 3, 3, -12.5
```
```text
** 节点 10 的自由度 1,2,3,6 耦合到参考节点 5
*KINEMATIC COUPLING, REF NODE=5
10, 1, 3
10, 6, 6
```
- **说明**：第一段为标准形式的线性方程约束及其非齐次化技巧；第二段为运动耦合——非连续自由度须分行写。

## 参考表
- **输入节点/节点集规则**：首项为单节点则后续必须单节点；首项为节点集则后续可混用；集合按对应项配对；sorted 集须自行保证排序后对应正确；unsorted 集按定义顺序。
- **局部坐标系**：方程/MPC 中节点若定义了局部坐标系，其变量以局部系进入约束；part 级定义的方程约束按 instance 定位数据变换（CAE 不支持 part 级方程约束）。
- **Standard 自动排序的 MPC**：BEAM、CYCLSYM、LINK、PIN、REVOLUTE、TIE、UNIVERSAL——组内可任意顺序，但一个节点只能作一次 dependent 节点。
- **约束反力输出**：方程约束产生的约束力视为外力但**不含在反力输出中**（全局力矩平衡可能无法从反力表验证）；MPC 约束力无输出——要测约束力改用等效 connector 单元（connector 不消自由度且力/矩/运动输出齐全）。

## 常见误区
- **Standard 中拿方程首变量再施加边界或其他约束**：该变量已被消去，会冲突。
- **Standard 中用 MPC 连接两刚体的非参考节点**：刚体普通节点无独立自由度，不行；Explicit 允许。
- **隐式动态中指望 MPC 加速度严格满足**：位移严格、速度近似（线性 MPC+线性几何才精确）、加速度仅近似——非线性 MPC（BEAM/LINK/SLIDER）在几何非线性下速度/加速度都近似，可能出现高频振荡。
- **几何线性 Standard 分析中用非线性 MPC**：约束被线性化（如 LINK 只保持原连线方向投影距离不变），大转动时误差明显。
- **S4R5/S8R5/S9R5/STRI65 壳或 B31/B32 梁加强筋处用 LINEAR/QUADRATIC 细化 MPC**：这些壳用罚方法施加横向剪切约束，叠加细化 MPC 会过约束/"shear locking"；B31/B32 沿细化线作加强筋也会锁死；改用三角形过渡渐变网格。
- **Explicit 壳网格细化用 LINEAR MPC**：转动自由度不受约束，沿约束线形成铰链；Explicit 网格细化优先用 surface-based tie。
- **用户子程序 MPC 使用模型中不存在的自由度**：只允许用某单元上存在的自由度；可通过加入不影响响应的"哑"单元引入自由度 4–6。
- **CAE 中建 set-to-set 或 unsorted 集 MPC**：不支持（CAE 用 connector 定义点对点 MPC）。

## 要点速记
1. 方程约束先化为标准形式 ΣA·u=0；非齐次项用哑节点+边界条件实现。
2. Standard 方程首项变量被消去且 A₁≠0；Explicit 仅机械自由度。
3. 要约束反力输出，用 connector 单元替代 MPC。
4. kinematic coupling 按行给 dof 范围；几何非线性时约束方向随参考节点转动——径向自由在大转动下仍指向随体轴。
5. Standard 中 kinematic coupling 可热膨胀：节点沿与参考节点连线膨胀，温差取节点与参考节点平均值。
6. 网格细化按单元阶数选 LINEAR/QUADRATIC/BILINEAR/C BIQUAD；孔压/温度耦合场另配 P_/T_ 变体。
7. Explicit 中许多 MPC 用刚体定义更有效。

## 关联
- **ch002**：多重约束共存与执行机制（消除顺序、Explicit 罚弹簧）。
- **ch004**：tie、coupling、shell-to-solid 等面基约束（网格细化在 Explicit 中的替代方案）。
- **外部概念**：Connector Elements（connector 库）；Transformed Coordinate Systems；子程序 MPC 文档。
