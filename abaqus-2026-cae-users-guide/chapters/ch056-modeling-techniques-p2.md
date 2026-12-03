# Chapter 056: Modeling techniques（2/6）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：continuum shell 网格、co-simulation、display bodies、Eulerian 分析与输出、fasteners 概览

## 核心要点
本章讲五类建模技术在 CAE 中的操作要点：continuum shell 网格取向、Standard–Explicit co-simulation 的搭建、display body 的用途与显示、Eulerian/CEL 模型的装配与后处理、三类 fastener 的选择。

## 关键概念
- **Co-simulation**：Abaqus/Standard 与 Abaqus/Explicit 运行时耦合，各求解模型的一个域；需 co-simulation interaction + co-execution。
- **Display body**：仅用于显示的 part instance，不参与分析、不变形，行为类似刚体，不能施加约束/载荷/边界条件。
- **Eulerian analysis**：材料在刚性格网中流动，只能用于 **Dynamic, Explicit** 步；适合超大变形/材料损伤/流体。
- **EVF**（Eulerian Volume Fraction）：单元被某材料实例填充的相对分数，1=充满，0=无；`EVF_<材料名>` 与 `EVF_VOID` 自动生成。
- **Point-based fastener**：用 positioning point（attachment point/reference point/orphan 节点）创建的网格无关紧固件，仅 3D。
- **Discrete fastener**：用 attachment line + connector + distributing coupling 连接所选面。
- **Assembled fastener**：从 template model 读入 connector/constraint 行为并在主模型多处复制；GUI 中看不到单个紧固件，只在 inp 中生成。

## 操作路径
**Continuum shell 网格（Mesh module）**：单元必须沿厚度方向一致堆叠。sweep 网格默认沿 sweep path 堆叠，可能不符——用 **Query toolset** 查各单元的 bottom/top face 取向；必要时 partition 改 sweep path 方向，或用 **Applying a mesh stack orientation** 直接指定与 sweep path 无关的取向。

**Co-simulation 流程**：
1. 在同一 model database 建两个模型。
2. （可选）link part instances：把一个模型的实例链接到另一模型对应实例（被链接实例只用于显示、不可编辑，位置跟随对方），并把被链接实例从相应分析中 exclude。
3. （可选）保证界面区节点匹配：在 Explicit 模型的界面部件上建 skin（界面为面）或 stringer（界面为边），用以在 Standard 模型中定义 tie constraint。
4. 每个模型各建一个 **co-simulation interaction**（指定界面区与耦合方案；每模型只能激活一个，且两模型设置必须相同）。
5. Job module 建 **co-execution**，指定两个 job 及各自参数，提交。
6. 结果查看：Visualization module 用 **overlay plot** 把两个 ODB 画在同一 viewport。

**Display body**：Interaction module 对 part instance 施加 **display body constraint**；可绑定 1 个或 3 个 control point 决定其刚体跟随运动，或固定不动。不必划分网格——CAE 为显示自动生成三角面片网格（写入 inp/ODB 但不参与计算）；Visualization module 的 **Display Body Options** 可定制外观（render style、edge/fill 颜色、缩放、透明度），选项为 plot state–independent。

**Eulerian/CEL 模型**：通常只建一个 Eulerian part 表示材料流动域；赋 **Eulerian section**（列出可能出现的材料）；在 Load module 建 **material assignment predefined field** 按体积分数（0–1）把材料实例填入区域（cell/单元/单元组），未赋值区为 void。CEL：在同一 assembly 里同时实例化 Eulerian 与 Lagrangian 部件；3D Lagrangian 单元不得与 Eulerian 材料实例同空间，须放在 void 区；必须建 **general contact**（可用全局 `All* with self` domain 或 Include/Exclude Pairs）；Eulerian 材料实例之间不能定义真正接触（不分离、无滑动/回弹、无接触输出）。**Eulerian mesh motion** 在 Load module 作为边界条件定义，使 Eulerian 网格随材料实例或 Lagrangian 表面缩放/平移。**Volume fraction tool**（主菜单 Tools 下）：对 Eulerian 实例与参考实例做布尔比较生成 scalar discrete field，可选 inside/outside 参考实例；Eulerian part 须先画网格且之后不要改网格。

**Eulerian 后处理**：节点位移类结果无意义（网格固定）。用 `EVF` contour plot 看材料占据区；要观察内部材料需激活 **View Cut Manager** 中按 EVF 等值面自动生成的 view cut（可 unfilled/translucent/移除）；`EVF_VOID > 0.5` 切掉空白区。建议 results averaging threshold 设 100% 或先平均再算标量使边界平滑。view cut 激活后可换 primary variable 在材料边界上画云图。同时最多视觉区分 3 种材料；color coding 对 Eulerian 无效（但可区分 Eulerian/Lagrangian 实例）。EVF 随 field output 的 Preselected defaults 输出。

**Fastener 输出**：Step module 的输出请求编辑器中 Domain 选 **Fastener**，选 assembled fastener 名，再从 template model 的 set 列表选 set。

## 参考表：fastener 选型

| 类型 | 几何载体 | 特点 |
|---|---|---|
| Point-based | positioning points | 网格无关、>1000 个时性能更好、仅 3D、CAD 坐标点友好 |
| Discrete | attachment lines | 非 Visualization 模块也可见 connector/coupling；共享面自动合并提升求解性能 |
| Assembled | template model | 定义一次、多处复制；支持 property generation script 修改属性（前缀 TM-1、TM-2…） |

Assembled fastener template 支持：beam/solid part、截面赋值、connector section assignment、tie/coupling/adjust points 约束、mass inertia。不支持：point-based/discrete fastener、attachment point、解析刚面、orphan mesh 面、其他约束类型。control point 必须是 template 中预定义的含单个 vertex/node 的 set。脚本注册：在 `abaqus_plugins` 目录放 `registerAsmbFstnrScripts_plugin.py`，内容含 `toolset.registerAsmbdFastenerScript('filename')`；脚本仅在 Edit Fasteners 对话框点击时于主模型中运行。assembled 与 point-based 的第二附着点可能不同（adjust point 法向投影），解会有差异。

## 常见误区
- **对 display body 施加约束/载荷**：不允许；它只用于显示且表现为刚体。
- **Eulerian 模型看位移云图**：位移结果无意义，应看 EVF。
- **CEL 中 Lagrangian 实体嵌入材料区**：必须放在 void 内，否则重叠错误。
- **忘记建 general contact**：CEL 接触只能用 general contact。
- **以为 assembled fastener 是通用子装配**：只支持少数特征，非通用 subassembly。

## 要点速记
1. continuum shell 网格先用 Query 查 stack 取向再画。
2. co-simulation 两个模型的 interaction 设置必须完全一致。
3. Eulerian 分析只在 Dynamic, Explicit 步可用。
4. 看 Eulerian 内部材料用 EVF 等值面 view cut，不用 color coding。
5. 大量紧固件优先 point-based；要可视化连接用 discrete；要复用模板用 assembled。

## 关联
- **ch055**：cohesive/connector 等前置建模技术
- **ch057**：fastener 创建细节与断裂力学
- **外部概念**：*EULERIAN SECTION、general contact、co-execution
