# Chapter 036: Constraints / Miscellaneous

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Reset overconstraint checking controls；Thermal expansion of constraints

## 核心要点
本章验证两件事：Abaqus 对过约束（overconstraint）的自动检测与消除机制，以及约束的热膨胀行为。调试模型出现 overconstraint 警告、或需要确认约束在温度变化下的响应时查阅。

## 关键概念
- **overconstraint checking**：默认开启。某些特征组合会过约束模型——Abaqus 自动检测并消除一部分（consistent overconstraint），其余仅发出 warning/error。验证判据：.dat 文件中的警告/错误信息确认所有过约束被移除或识别。
- **consistent overconstraint**：多余但不矛盾的约束（如多个 tie 覆盖同一 secondary 节点），Abaqus 可安全移除。
- **约束热膨胀**：带中心圆孔的圆板自由膨胀模型；孔内表面通过各类约束耦合到板中心参考节点；所有节点（含约束参考节点）施加均匀温升，验证约束随温度正确膨胀。

## 命令与 API
- overconstraint 检测涉及的选项：`*TIE`、`*RIGID BODY`、`*BOUNDARY`、connector elements、`*COUPLING`、接触（hard contact / Lagrange friction）
- `*CONSTRAINT CONTROLS`（reset overconstraint checking controls 对应的控制选项）

## 参考表

**验证的过约束组合与处理方式**：

| 过约束组合 | 考核功能 | 验证结论 |
|---|---|---|
| 相交的 surface-based tie（同一 secondary 节点被多对 tie 覆盖，如 S8R/B32 三路 TIE 交叉） | tie 交集检测 | 每个 secondary 节点只保留一个 tie，多余移除 |
| tie 约束 + 刚体（刚体内两表面互 tie、刚体间 tie、secondary 在刚体上） | tie 与刚体冲突 | tie 被忽略；可能时反转 main/secondary 对 |
| 相交刚体约束（由多个刚体合成一个刚体、刚体包含另一刚体的一部分） | 刚体嵌套 | 公共节点的 consistent overconstraint 被移除 |
| tie + secondary 节点上的边界条件 | tie 与 BC 冲突 | overconstraint 移除，.dat 警告确认 |
| 刚体 + 被消除节点上的边界条件 | 刚体与 BC 冲突 | 同上 |
| 刚体内部 connector；两刚体间多个 connector（超出 3 平动+3 转动（3D）或 2 平动+1 转动（2D）的部分） | connector 过约束 | 刚体内 connector 移除；刚体间过约束时移除全部 connector 并在两参考节点间加 BEAM connector |
| coupling + 刚体约束 | coupling 与刚体冲突 | Abaqus/Standard 自动消除多余 coupling |
| tie 与接触相交（hard contact 或 Lagrange friction） | tie 与接触冲突 | secondary 节点处接触判定为过约束并移除 |
| hard contact / Lagrange friction + contact secondary 节点上的 BC | 接触与 BC 冲突 | overconstraint 移除 |

## 常见误区
- **对 tie 的 secondary 节点再施加边界条件**：这是典型过约束，Abaqus 移除其一但不保证是你想要的那个——建模时避免。
- **在刚体内部放置 connector 或 tie**：全部被忽略/移除，等于白建。
- **把 secondary 面放在刚体上**：构成过约束；应让刚体面当 main（Abaqus 可能自动反转，但不应依赖）。
- **过约束警告不代表都会自动修复**：只有 consistent overconstraint 被移除；其余仅报错，须自查模型。

## 要点速记
1. overconstraint checking 默认开启；验证以 .dat 警告/错误为判据。
2. 一个 secondary 节点只允许一个 tie 约束生效。
3. 刚体已消除节点全部自由度——任何叠加在其上的 BC/tie/coupling/connector 都是过约束。
4. 两刚体间 kinematic 约束上限：3D 为 3 平动+3 转动，2D 为 2 平动+1 转动。
5. 约束热膨胀验证要点：参考节点也要给温升，否则约束本身不随温度膨胀。

## 关联
- **ch034**：Constraints（tie、MPC 本体验证）
- **ch035**：Rigid bodies（刚体与 coupling 约束）
- **ch038/ch040**：Interactions（接触公式与过约束来源）
- **外部概念**：Lagrange multiplier contact、constraint elimination order
