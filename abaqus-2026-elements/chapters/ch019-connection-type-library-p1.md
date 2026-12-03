# Chapter 019: Connector Elements / Connection-Type Library（1/2）

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ACCELEROMETER 至 SLIDE-PLANE 共 25 个连接类型说明页

## 核心要点
连接类型库逐条说明每个连接类型施加的运动学约束、可用相对运动分量、orientation 需求与预定义摩擦。本块覆盖 ACCELEROMETER～SLIDE-PLANE；其余见 ch020。建模机构时按"需要的约束/自由度"在参考表中检索。

## 关键概念与逐条说明
- **ACCELEROMETER**（基本平移，仅 Explicit）：无约束、无可用分量；测量 b 相对 a 的相对位置/速度/加速度，量测如 a 为惯性系，结果在随 b 转动的坐标系报告。Standard 中自动转为 CARTESIAN。不可用于 2D/轴对称。
- **ALIGN**（基本转动）：约束 b 的局部方向与 a 对齐；初始不对齐时固定其间 Cardan 角。无可用分量。
- **AXIAL**（基本平移）：无约束；唯一可用分量 u1 沿两节点连线（距离变化量）。模拟轴向弹簧/阻尼/节点间隙接触。节点重合时可在某节点给 orientation 指定力方向；不激活转动自由度；支持 stops 与参考长度。
- **BEAM**（组合）：JOIN + ALIGN，两节点刚性梁式全约束。
- **BUSHING**（复杂）：无约束，局部系等价 PROJECTION CARTESIAN + PROJECTION FLEXION-TORSION；衬套式 6 分量本构行为。限制：Explicit 中总弯曲角为零时不能对弯曲分量施加 connector motion。
- **CARDAN**（基本转动）：无约束，用 Cardan/Bryant 角（1-2-3，yaw-pitch-roll）参数化；3 个可用分量 θ4/θ5/θ6。中间角 θ5 须适度（|θ5|<90°）；有连接行为时把转动阻力最大的轴放到分量 5 以避免 gimbal lock。不可用于 2D/轴对称。orientation：a 必需、b 可选。
- **CARTESIAN**（基本平移）：无约束，沿 a 点局部三轴测量 b 的位置变化，3 个可用分量；orientation b 被忽略。
- **CONSTANT VELOCITY**（基本转动）：约束等效于 FLEXION-TORSION 中扭转角恒定；使两错位轴的自转角速度相等。无可用分量；不可用于 2D/轴对称。
- **CVJOINT**（组合）：JOIN + CONSTANT VELOCITY；不可用于 2D/轴对称。
- **CYLINDRICAL**（组合）：SLOT + REVOLUTE，节点 b 沿槽线平移 + 绕槽线转动 2 个可用分量；不可用于 2D/轴对称。预定义摩擦（销-套筒 Coulomb 型）：必需参数 R（轴半径），可选 L、内接触力。约束在 b 点施加，输出力矩以 b 位于装置中心时最易解释。
- **EULER**（基本转动）：无约束，Euler 角（3-1-3，precession-nutation-spin）参数化；中间角为 π 偶/奇数倍时另两角非唯一（奇异），分析中应避免两轴对齐。不可用于 2D/轴对称。
- **FLEXION-TORSION**（基本转动）：无约束，用 flexion（总弯曲角，恒正）/torsion（扭转）/sweep 三角描述圆柱联轴器弯曲与扭转。flexion=0 时 sweep 角奇异可跳变，可能导致不收敛；定义弯曲力矩-弯曲角行为时强烈建议零弯曲角处力矩为零；一般不直接在 sweep 分量上定义行为（作为弯曲弹性各向异性的独立变量）。不可用于 2D/轴对称。常与 RADIAL-THRUST 联用。
- **FLOW-CONVERTER**（特殊转动基本）：把节点 b 的材料流（自由度 10）按比例因子 β（默认 1）约束为绕局部 3 轴的相对转动；无可用分量，不可定义行为。用于安全带卷收器/绞盘。最多 2 个 FLOW-CONVERTER 共享同一第二节点。orientation a 必需、b 忽略。
- **HINGE**（组合）：JOIN + REVOLUTE，位置重合 + 绕局部 1 轴自由转动（1 个可用分量）；不可用于 2D/轴对称。预定义摩擦给出绕铰轴的摩擦力矩 CSM1，必需参数与可选几何常数见原页。
- **JOIN**（基本平移）：b 位置固定于 a（初始不重合则固定相对笛卡尔坐标）；无可用分量；不激活转动自由度；单独使用时无预定义摩擦（与 REVOLUTE/UNIVERSAL 组合时分别按 HINGE/UJOINT）。
- **LINK**（基本平移）：保持两节点距离恒定的销接刚性连杆；忽略所有 orientation；无可用分量。
- **PLANAR**（组合）：SLIDE-PLANE + REVOLUTE，在 3D 分析中提供局部二维系统；可用分量为平面内 2 个平移 + 绕 1 轴转动；摩擦含平面滑移力 CSFC 与绕 1 轴力矩 CSM1（可选参数 R、内接触力/矩）。
- **PROJECTION CARTESIAN**（基本平移）：无约束，局部系跟随两端节点（居中投影系），3 个可用分量；适合衬套/点焊类各向异性位移响应，与 PROJECTION FLEXION-TORSION 配套。
- **PROJECTION FLEXION-TORSION**（基本转动）：无约束，用两个分量弯曲角 + 扭转角参数化，避免 FLEXION-TORSION 在零弯曲角的奇异；适合弯曲响应随方向变化的衬套行为。不可用于 2D/轴对称。
- **RADIAL-THRUST**（基本平移）：无约束，2 个可用分量——径向位移（到圆柱轴距离变化）与轴向推力位移；模拟圆柱轴承内点。注意：径向仅提供沿径向单位矢量的刚度，垂直该方向的载荷无阻力，静力分析可能出现零主元/数值奇异，可叠加一个极小刚度的 CARTESIAN 连接器。orientation a 必需、b 忽略；不可用于 2D/轴对称。
- **RETRACTOR**（组合）：JOIN + FLOW-CONVERTER；安全带卷收/预紧器、绞盘卷筒。
- **REVOLUTE**（基本转动）：约束绕局部 2、3 方向转动（θ2=θ3=0），绕共享局部 1 轴自由（1 个可用分量 θ4，可累计多圈）。初始轴不对齐则固定初始 Cardan 角。不可用于 2D/轴对称。
- **ROTATION**（基本转动）：无约束，用旋转矢量参数化；3D 中定义连接行为不如 CARDAN/EULER 合适。接地于首节点时其转动分量符合 Abaqus 有限转动边界约定，可配合 connector motion 施加局部系有限转动边界。2D/轴对称中退化为单个标量转角。
- **ROTATION-ACCELEROMETER**（基本转动，仅 Explicit）：无约束无可用分量；测量相对角位置/角速度/角加速度（旋转矢量参数化，结果在 b 系报告）。Standard 中转 CARDAN。
- **SLIDE-PLANE**（基本平移）：约束 b 停留在由 a 的局部法向 e1 定义的平面上（法向距离恒定），平面内 2 个可用平移分量；预定义 Coulomb 摩擦（可选内接触力参数）。orientation a 必需、b 忽略；不可用于 2D/轴对称。

## 参考表（选用索引）

| 需要的效果 | 连接类型 |
| --- | --- |
| 轴向弹簧/间隙 | AXIAL |
| 定距刚性连杆 | LINK |
| 位置重合 | JOIN |
| 滑槽线约束 | SLOT |
| 平面内滑动 | SLIDE-PLANE |
| 局部三轴位移测量 | CARTESIAN / PROJECTION CARTESIAN |
| 径向/轴向差异响应 | RADIAL-THRUST |
| 铰链转动 | REVOLUTE（或 HINGE） |
| 万向节 | UNIVERSAL（或 UJOINT） |
| 等速传动 | CONSTANT VELOCITY（或 CVJOINT） |
| 衬套 6 分量 | BUSHING |
| 有限转角参数化 | CARDAN / EULER / ROTATION / FLEXION-TORSION |
| 加速度和角加速度量测 | ACCELEROMETER / ROTATION-ACCELEROMETER |
| 材料流转转动 | FLOW-CONVERTER / RETRACTOR |

## 常见误区
- **在 2D/轴对称中用纯 3D 类型**：CARDAN、EULER、REVOLUTE、CYLINDRICAL、HINGE、PLANAR、RADIAL-THRUST、SLIDE-PLANE 等均不可用。
- **忽视 CARDAN/EULER 参数化奇异**：gimbal lock 会使结果失真。
- **FLEXION-TORSION 在零弯曲角附近工作**：sweep 角跳变导致不收敛；改用 PROJECTION FLEXION-TORSION。
- **RADIAL-THRUST 单独承受横向载荷**：垂直径向方向无刚度，需叠加小刚度 CARTESIAN。

## 要点速记
1. 先按上表反查所需运动学，再核对"约束/可用分量/orientation 需求"。
2. 组合类型（BEAM、CVJOINT、CYLINDRICAL、HINGE、PLANAR、RETRACTOR、TRANSLATOR、UJOINT、WELD）的约束在节点 b 施加，输出解释以 b 在装置中心为准。
3. 带预定义摩擦的类型需给几何参数（半径 R 等）。
4. ACCELEROMETER 类仅 Explicit；Standard 自动转换。
5. 连接行为只能定义在可用分量上。

## 关联
- **ch017 / ch018**：连接单元与类型组合规则。
- **ch020**：SLIPRING～WELD 及其余类型。
- **ch021**：连接器行为定义。
