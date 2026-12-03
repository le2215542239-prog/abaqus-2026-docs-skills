# Chapter 007: Structural Elements / Truss Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Truss Elements、Truss Element Library

## 核心要点
桁架单元模拟细长线状结构，只承受沿单元轴线的载荷——不承受力矩，也不承受垂直于轴线的力。二/三维均可用；2 节点直线桁架两产品均有，3 节点曲线桁架（二次插值，应变沿线性变化）仅 Standard。

## 关键概念
- **轴向承载**：只有轴向自由度贡献刚度；无初始横向刚度。
- **2D 桁架用于轴对称模型**：可表示螺栓/连接件，应变仅由 r–z 面内长度变化计算；也可在 Standard 中定义接触主面（此时主面外法向方向至关重要）。
- **3 节点曲线桁架**（仅 Standard）：适合曲线加强缆索，如预应力混凝土 tendon、海洋工业长细管线。
- **Hybrid 桁架（尾 H，仅 Standard）**：轴力作为附加未知量；当桁架表示刚度远大于整体模型的极刚连杆时，可抵消数值病态，是 MPC 刚性连杆/刚体单元的替代。`T2D2H` 1 个、`T2D3H` 2 个附加轴力变量。
- **耦合温度-位移桁架（尾 T，仅 Standard）**：附加温度 DOF 11。
- **压电桁架（尾 E，仅 Standard）**：附加电势 DOF 9；命名示例 `T2D3E` = 二维 3 节点压电桁架。
- **法向**：2D 桁架正外法向 n 为节点 1→2（或 3）方向逆时针转 90°。

## 单元库
| 类别 | 单元 | Active DOF |
| --- | --- | --- |
| 2D 应力/位移 | `T2D2`（2 节点线性）、`T2D2H(S)`、`T2D3(S)`（3 节点二次）、`T2D3H(S)` | 1,2 |
| 3D 应力/位移 | `T3D2`、`T3D2H(S)`、`T3D3(S)`、`T3D3H(S)` | 1,2,3 |
| 2D 温度-位移 | `T2D2T(S)`、`T2D3T(S)`（中间节点仅 1,2；其余节点 1,2,11） | 1,2,11 |
| 3D 温度-位移 | `T3D2T(S)`、`T3D3T(S)`（中间节点仅 1,2,3；其余节点 1,2,3,11） | 1,2,3,11 |
| 2D 压电 | `T2D2E(S)`、`T2D3E(S)`（二次电势） | 1,2,9 |
| 3D 压电 | `T3D2E(S)`、`T3D3E(S)`（二次电势） | 1,2,3,9 |

## 命令与 API
- `*SOLID SECTION, ELSET=<集合>`：定义桁架截面属性（是的，桁架用 solid section）。Abaqus/CAE：Property module → Create Section → Category=Beam、Type=Truss。
- **截面积**：须在截面中给出；不给则取单位面积。
- `*SOLID SECTION` 上的 `ORIENTATION` 参数对桁架一律忽略。
- 常用载荷（`*DLOAD`）：`BX/BY/BZ`（BZ 仅 3D）、`BXNU/BYNU/BZNU`（用户子程序 DLOAD/VDLOAD）、`GRAV`、`CENT/CENTRIF(S)`、`CORIO(S)` 等。

## 大位移行为
- 大位移分析中桁架更新截面积按**不可压材料假设**计算（不管实际材料定义）：因为大应变桁架多见于屈服金属或橡胶类不可压情形。因此非无穷小轴向应变下，线弹性桁架与线性 `SPRINGA` 弹簧的力-位移响应**不同**。
- 无应力桁架链在 Standard 中受垂直轴向载荷会数值奇异、不收敛；大位移隐式分析第一次迭代后会产生横向刚度，有时可自行克服。
- 对策：先沿轴向加载或加初始拉应力克服奇异，幅值须不影响最终解。

## 常见误区
- **把桁架当杆/梁用**：桁架不能传弯矩和横向力；需要弯曲刚度时改用梁（ch008）。
- **忘给截面积**：默认单位面积，通常不是想要的。
- **线弹性桁架 ↔ `SPRINGA` 大应变互换**：不可压面积更新假设使两者响应不同，大应变下不可互换。
- **2D 接触主面法向弄反**：用 2D 桁架定义 Standard 接触主面时，外法向方向决定接触探测正确性。

## 要点速记
1. 桁架只承轴力；横向无刚度，先张拉再加横向载荷。
2. 曲线缆索/tendon 用 3 节点 `T3D3`（仅 Standard）。
3. 极刚连杆用 hybrid 桁架（`T3D2H`）代替 MPC/刚体，改善数值条件。
4. 截面属性用 `*SOLID SECTION` 给截面积；ORIENTATION 无效。
5. 大应变下桁架面积按不可压更新，与 `SPRINGA` 不等价。

## 关联
- **ch008**：梁单元（需弯曲刚度时）。
- **ch013/014**：质量/转动惯量点单元，常与桁架配合。
- **ch037**：弹簧单元（`SPRINGA` 对照）。
- **外部概念**：General Multi-Point Constraints、Rigid Elements、Fully Coupled Thermal-Stress Analysis、Piezoelectric Analysis。
