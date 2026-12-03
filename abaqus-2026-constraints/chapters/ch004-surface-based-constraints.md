# Chapter 004: Surface-Based Constraints

> 来源：Abaqus Constraints Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Mesh Tie Constraints、Coupling Constraints、Shell-to-Solid Coupling、Mesh-Independent Fasteners、Embedded Elements、Element End Release、Overconstraint Checks

## 核心要点
本章覆盖所有面基约束：tie 绑扎、kinematic/distributing/uniform coupling、shell-to-solid 耦合、网格独立紧固件（点焊）、嵌入单元、梁端释放，以及 Abaqus/Standard 的过约束自动检查与消解规则。粘接两个网格、向面上传载、建点焊或嵌入加强筋时查本章。

## 关键概念
- **tie constraint**：永久绑定两面；secondary 面节点与 main 面最近点同运动（含温度/孔压/声压/电位等自由度）；默认考虑壳厚度与偏移；尽可能消去 secondary 自由度。适用机械、热-位移/热电/电化学耦合、声学、孔压、传热分析；可用于三维网格细化。
- **tie 两种格式**：surface-to-surface（Standard 默认，应力精度最优、避免界面应力噪声；node-based 面自动退化回 node-to-surface；不允许刚/柔混合区与 main 面 T 形交叉）与 node-to-surface（Explicit 默认；Explicit 中允许部分刚性面，共享节点/面从 main 面剔除）。
- **coupling 三型**：kinematic（刚性跟随参考节点，机械自由度）；distributing（参考节点=cloud 节点加权平均运动，不限制 cloud 内相对运动；力/矩按权重分配到 cloud 节点）；uniform（非机械自由度取均匀值，可与前两者共用于同参考节点）。
- **shell-to-solid coupling**：壳边表面与实体表面间自动创建一组内部 distributing coupling（每个壳节点为参考节点），不需网格对齐；壳节点把力/矩自平衡地分配到邻近实体节点。
- **mesh-independent fastener**：用定位点坐标定义点-点连接（点焊/铆钉/螺栓），内部由 connector 单元或 BEAM MPC + 两端 distributing coupling 组成；可刚性（BEAM MPC）或可变形（connector：弹性/阻尼/塑性/损伤/摩擦）。
- **embedded element**：embedded 节点落在 host 单元内时，共同自由度（转动除外）被消去并插值约束到 host 单元；host 单元不能有转动自由度。
- **element end release**（仅 Standard）：释放梁端局部转动自由度模拟铰接；释放 1/2/3 个转动分别等价于 REVOLUTE+PIN / UNIVERSAL+PIN / PIN。
- **overconstraint**：同一自由度多重约束；一致者称 redundant（可自动消解），不一致者称 conflicting（报错）。

## 命令与 API
- tie：`*TIE, NAME=...`（secondary 面、main 面；位置容差或节点集选定 tied 节点；默认容差：element-based main 面取典型 main facet 对角线的 5%（node-to-surface）或 10%（surface-to-surface））。
- coupling：`*COUPLING` + `*KINEMATIC` / `*DISTRIBUTING`（参考节点、coupling 面、可选 influence radius、dof 范围、distributing 权重方法）。
- shell-to-solid：`*SHELL TO SOLID COUPLING`（edge-based 壳面 + element/node-based 实体面；position tolerance 默认=典型壳边 facet 长的 5%（element-based 实体面）或实体面平均节点距（node-based）；influence distance 控制实体侧节点）。
- fastener：fastener interaction（`*FASTENER` 系列；给参考节点集作定位点 + connector 单元集或自动生成 BEAM MPC；多层紧固件用 linked connector/BEAM 链，邻层共享节点）。
- embedded：`*EMBEDDED ELEMENT`（embedded 集、可选 host 集、可选 embedded 节点集、几何容差默认=全非嵌入单元平均尺寸×0.05）。
- release：`*RELEASE`（梁端局部转动自由度）。

## 代码示例
```text
** 紧固件：connector CARTESIAN 截面 + 弹性 10000，两定位点节点 1、3
*ELEMENT, TYPE=CONN3D2
100, 1, 2
200, 3, 4
*ELSET, ELSET=FASTSET
100, 200
*CONNECTOR SECTION, ELSET=FASTSET
CARTESIAN,
*CONNECTOR ELASTICITY
10000.,
```
- **说明**：直接定义单层 mesh-independent fastener：每层一个 connector 单元，首节点作定位点；fastener interaction 与 connector section 引用同一单元集；多层紧固件用共享节点的 linked connector 链。也可让 Abaqus 自动生成 connector/BEAM MPC（交互引用空单元集 + 参考节点集）。

## 参考表
**tie 格式对比（Table 1 要点）：**

| 特性 | surface-to-surface（Standard/Explicit） | node-to-surface（Standard） | node-to-surface（Explicit） |
| --- | --- | --- | --- |
| 应力精度优化 | 是 | 否 | 否 |
| 允许 node-based 面 | 退化为 node-to-surface | 是 | 是 |
| 刚/柔混合子区域 | 否 | 否 | 是 |
| 共享节点/面处理 | 从 secondary 面剔除 | 从 secondary 面剔除 | 从 main 面剔除（可用于多个 secondary 面绑同一全域 main 面） |

**embedded 组合**：二维——beam/solid/truss/fluid pipe-in-solid；轴对称——membrane(S)/shell/solid/surface(S)-in-solid；三维——beam/membrane/shell/solid/surface/truss/fluid pipe-in-solid。嵌入节点与 host 单元平动自由度数须一致；FP2D2/FP3D2/FPC2D2/FPC3D2（纯孔压）嵌入有平动+孔压的 host 时只约束孔压。

**Standard 预处理器自动消解的典型过约束**：相交 tie（去掉多余约束）；tie 在刚体内（删 tie）；两刚体间 tie（替换为参考节点间 BEAM connector）；变形体-刚体 tie（交换 main/secondary）；相交刚体（节点只执行一次刚体约束，参考节点间加 BEAM connector）；tie+边界条件（转移到 independent 节点，冲突则报错）；刚体+边界条件（合并到参考节点，补零转动约束）；connector+刚体（删冗余 connector）。

## 常见误区
- **把单元面约束当成也约束了边**：edge 须单独定义 edge-based 约束。
- **网格过渡区 main/secondary 共享节点**：Explicit node-to-surface 会剔除共享节点相连的 main facet，导致邻近 secondary 节点漏绑或 tie 调整引起畸变；应为重合位置定义重复节点，或给很小的 position tolerance。
- **distributing coupling 的 cloud 节点共线**：参考节点绕共线轴的转动无法仅由平动耦合（发出警告，该轴力矩不传递）；2025 FD01 起默认纳入 cloud 节点转动（若存在）解决，但非共线时强制纳入会增加计算量。
- **Explicit 中释放 distributing coupling 的转动分量**：严重性能下降（触发隐式算子），cloud 限制 1000 节点；改法：全部转动约束 + 参考节点上接 REVOLUTE/HINGE/CARDAN/BUSHING connector（还能给弹性/塑性/损伤顺从）。
- **node-based cloud 面用默认面积 1.0**：导致单位依赖的耦合行为；优先用 element-based 面（自动按 tributary area 计权）。
- **embedded 节点靠近裂纹/接触对**：须显式给 host 单元集限定搜索范围，否则可能跨间断错误约束。
- **释放某节点所有共享单元的同一转动自由度**：该节点该自由度无刚度，Standard 报 zero pivot 警告。
- **embedded 共享节点**：embedded 单元与 host 共享的节点不被视为 embedded 节点。
- **在含 Standard surface-to-surface tie 的 main 面上留 T 形交叉**：不允许。

## 要点速记
1. tie 默认只绑位置容差内的节点；要无视距离就指定 secondary 节点集。
2. 两面粘接优先 surface-to-surface（Standard 默认）；Explicit 与 node-based 面退回 node-to-surface。
3. 传载到面用 distributing coupling（加权平均、可给 influence radius 与递减权重）；要刚性平面用 kinematic coupling；温度等非机械自由度均匀化用 uniform coupling。
4. 壳-实体拼接用 shell-to-solid coupling，勿手工逐节点建 MPC。
5. 点焊/铆接用 mesh-independent fastener：刚性用 BEAM MPC，要失效/塑性行为用 connector。
6. 加强筋/钢筋用 embedded element；转动自由度不会被约束，需要时另加。
7. Standard 过约束分三级处理：预处理器自动消解一致过约束（警告）、分析中消解接触状态引起的过约束、求解器检出报详细消息；不一致过约束直接终止。

## 关联
- **ch002**：约束执行机制与 Explicit 中重叠约束的性能/罚弹簧行为。
- **ch003**：MPC 与 kinematic coupling 的节点级定义（release 的等价 MPC）。
- **外部概念**：About Connectors（connector 截面与行为）；Rigid Body Definition；Abaqus/CAE point-based/assembled fasteners。
