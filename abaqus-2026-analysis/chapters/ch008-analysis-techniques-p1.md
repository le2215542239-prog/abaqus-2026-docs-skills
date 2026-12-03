# Chapter 008: Analysis Techniques（1/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Analysis Techniques、Restarting、Transferring Results（overview/Explicit↔Standard/Standard↔Standard/Explicit↔Explicit）、Using/Generating Substructures（含 Frequency-Based）、About/General/Node-Based/Surface-Based Submodeling、Using/Generating Matrices、Symmetric Model Generation、Cyclic Symmetry、Periodic Media、Meshed Beam Cross-Sections、XFEM（enrichment/cohesive/LEFM-VCCT/cracked-surface contact）

## 核心要点
本章覆盖分析延续（restart、结果传递/import）与模型抽象技术（子结构、子模型、矩阵输入、对称建模、XFEM 裂纹）。需要复用已有结果、缩减模型规模或建模裂纹不连续时查阅。

## 关键概念
- **Restart**：在原始分析中请求 restart 输出（`.res`、`.mdl/.stt`、`.prt`、`.odb`、`.sim`；Explicit 另有 `.abq/.pac/.sel`），后续可续跑、追加 step 或从中途改载荷历史。Abaqus/Standard 默认不写 restart；Explicit 默认仅写每步首末状态。
- **Import（结果传递）**：支持 Standard↔Explicit、Standard→Standard、Explicit→Explicit，以及多分析 → 新 Explicit；原始结果的 restart 文件提供状态；仅允许从 general step（static、dynamic、steady-state transport）导入，线性扰动结果不可传递。
- **Substructure（superelement）**：内部自由度凝聚，仅保留 retained nodes/dofs；线性响应但允许大平移大转动；可重复使用（齿轮齿）、可平移/旋转/镜像。
- **Submodeling**：全局粗模型结果插值驱动局部细模型的 cut 边界；基于 Saint-Venant 原理，cut 要离关注区足够远；不能用频率域结果驱动时域分析。
- **XFEM**：partition of unity 富集自由度，网格不需贴合裂纹；支持 traction-separation cohesive 与 LEFM（含 VCCT 疲劳）；仅限一阶实体/孔压/温度单元与二阶四面体应力单元。

## 命令与 API
**Substructure 生成**：
- 生成与使用必须在不同分析；不能用于含 assembly（part instances）的模型。
- 命名：默认 `jobname_Zn`（n=step 号），或 prefix + `Zn`（n ≤ 9999）。
- 数据库：`.sim .prt .mdl .stt .odb`；嵌套子结构须先生成内层。
- **Frequency-based substructure**：用 direct steady-state dynamic + substructure generation 生成每个频率点的复数凝聚算子；与常规子结构共存于 merged 数据库；仅用于 direct SSD。

**Submodeling 三种技术**：

| 技术 | 驱动量 | 支持 |
|---|---|---|
| General（梁/壳→面） | 全局梁/壳单元的位移转角 | 仅 Standard；子模型用 solid/shell；不支持 2D/轴对称 |
| Node-based（`*SUBMODEL`） | 节点位移 | Standard/Explicit 互驱；solid-to-solid、shell-to-shell、shell-to-solid、membrane、acoustic-to-structure |
| Surface-based | 应力 | 仅 Standard 静态；solid-to-solid；不支持圆柱/连续壳/复合截面 |

全局 step 含 multiple load cases 时不能驱动子模型；ODB/SIM 输出需保存驱动变量。

**矩阵（`*MATRIX INPUT`）**：可表示 stiffness/mass/viscous damping/structural damping/load；文本（lower/upper/square）或 `.sim` 二进制；大平移可、大转动不可；非 SIM 架构的模态分析不可用。

**对称建模**：
- **Symmetric model generation**：由 restart 文件旋转轴对称模型、旋转 3D 扇区或镜像组合生成全 3D；不支持 assembly、general contact；运动约束需重定义（tie/embedded 自动生成）。
- **Cyclic symmetry**：单扇区分析 360° 结构；对称面网格不需匹配；Standard 中 block Lanczos 可提取全部频率模态；支持 static/quasi-static/explicit/heat transfer。
- **Periodic media（Explicit）**：topologically identical meshed blocks 链式建模传送带/连续成形，Lagrangian 技术提供 Eulerian 视角。

**Meshed beam cross-section**：2D warping 单元（1-DOF：面外翘曲；3-DOF：面内+面外）生成 Timoshenko 梁截面属性；open-section 梁不可用生成属性。

## 代码示例
```text
*RESTART, WRITE, FREQUENCY=2    ! 原始分析：每2增量写restart
...
*RESTART, READ, STEP=2, INC=10  ! 重启分析：从第2步第10增量续跑
...
*IMPORT, STEP=1, INCREMENT=0    ! 导入分析（新job）
```
- **说明**：restart 写入频率控制文件大小；import 分析继承 import 时刻的几何非线性设置，一旦大变形公式启用后续 step 不可关闭。导入时 nodal transformations 不传递，需在导入分析中重新定义。

## 参考表
**Import 时可指定的初始条件（取决于是否导入材料状态）**：

| 初始条件 | 材料状态导入？ |
|---|---|
| Hardening / Relative density / SDV / Stress / Void ratio | No（未导入状态时才可给） |
| Velocity / Rotational velocity | Yes or No |

## 常见误区
- **在含 assembly 的模型中生成子结构/对称模型**：两种技术都不支持 part instances 装配模型。
- **restart 写得太频繁（按精确时间间隔）**：Standard 会在每个写出点求解，显著增加增量数与成本。
- **子模型 cut 离关注区太近**：违背 Saint-Venant 前提，边界驱动误差污染结果。
- **XFEM 用于不支持单元**：仅一阶 continuum（及二阶四面体应力）单元；other 元素类型被忽略。
- **导入分析中遗漏 nodal transformations**：局部位移/速度连续性依赖变换一致，未重定义会出错。

## 要点速记
1. 长分析前开 restart 写请求，Standard 默认不写。
2. 成形-回弹流程：Standard 预载 → Explicit 成形 → Standard 回弹，用 import 传递。
3. 重复部件用子结构凝聚；接口自由度宁少勿多，动态需要时保留 eigenmodes。
4. 局部细节用子模型，优先 node-based，surface-based 仅当应力驱动必要时。
5. 脆性裂纹路径未知用 XFEM-LEFM；韧性/分层用 XFEM-cohesive 或 surface-based cohesive。
6. 360° 周期结构用 cyclic symmetry，扇区网格无需匹配。

## 关联
- **ch009**：裂纹面流体本构、裂纹扩展分析（VCCT）、轮廓积分。
- **ch012**：自适应重网格与疲劳裂纹扩展重网格，与 XFEM 互补。
- **ch013**：co-simulation 与场导入（field import 子模型接口）。
- **外部概念**：Guyan 缩减、Craig-Bampton 法、partition of unity。
