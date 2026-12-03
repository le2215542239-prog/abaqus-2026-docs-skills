# Chapter 47: Creating and analyzing a model using the Abaqus/CAE modules（35/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating a demold / overhang control / milling control / rib design restriction（topology），member size / planar / rotational / point symmetry / stamp control / turn control / demold control / drill control / penetration check / fixed region / growth / design direction / slide region control（shape），filter / fixed region / growth / penetration check / planar / point / rotational symmetry（bead），Creating local stop conditions

## 核心要点
本章继续讲 Optimization module 的 geometric restrictions：拓扑优化的制造约束（demold、overhang、milling、rib design），形状优化的全部限制类型，bead 优化的限制类型，以及 local stop conditions。设置优化可制造性约束时查阅。

## 关键概念
- **Demold restriction（topology）**：强制优化结果满足脱模要求，防止倒扣与内腔。可选 collision check region（默认与 demold 区域相同；为避免空腔应包含 demold 区域及相邻 cells）。
- **Main node / secondary node**：形状优化对称/制造类限制的机制——优化移动 main node，条件把等值位移施加给其余 secondary nodes，使模型保持对称/可制造。默认 main node 取"增长最多或收缩最少"的节点；优化接触面时改为"增长最少或收缩最多"。
- **Ignore in first design cycle**（默认开）：优化开始时假定模型已满足限制；不满足则警告并继续。关闭后不满足则报错停止。
- **Local stop condition**：可选的局部收敛判据（如目标函数相邻迭代变化量低于阈值）；可选比较变量（位移、等效应力等）、比较运算符，变化量可相对上一次迭代（默认）或首次迭代计算。**仅 shape optimization 支持**，多数问题只用 global stop condition（Job module 中 optimization process 的最大循环数）。

## 命令与 API（GUI 操作路径）
统一流程：Optimization module 主菜单 **Geometric Restriction → Create**（或 Geometric Restriction Manager 点 Create / 工具箱图标）→ 命名 → 在 **Create Geometric Restriction** 对话框选类型（类型名后缀标注适用优化，如 Point symmetry (Shape)、Fixed Region (Bead)）→ Continue → 视口选区域或点 **Sets** 从集合列表选 → Done → **Edit Geometric Restriction** 对话框设参数 → OK。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表

### 拓扑优化 restrictions（本章部分）
| 类型 | 关键参数 / 要点 |
|---|---|
| Demold | 5 种技术：Demolding with a central plane（Determine automatically 自动定位中面，可开 Prevent hole formation；或 Specify 选中面上一点，材料沿两个 pull direction 增减）；Forging（中面在模型背面、仅沿 pull direction 变形）；Stamping（删除单元时连同其前/后单元一起删）；Demolding at the region surface（仅从受限区域表面增减材料）。用两点指定 pull direction 向量；Draft angle 通常 0°–10° |
| Overhang control | 增材制造约束：防止超过临界角的悬垂特征（一般 >45° 难打印需支撑）。base plane 定义打印床，仅床上方部分需支撑；默认试图去除所有悬垂；可设无 base plane（边界特征始终可打印）或自定义平面上一点（应位于必须保留的悬垂之上、应去除的悬垂之下） |
| Milling control | 指定铣削方向向量（两点），多轴铣可重复添加多个方向；Radius 用于去除单元时的内部碰撞检查；可改 CSYS；可选 milling check region |
| Rib design | 选区域施加筋设计限制（提取文本在编辑器细节处截断，参数细节缺失） |

### 形状优化 restrictions
| 类型 | 关键参数 / 要点 |
|---|---|
| Member size | 最小/最大构件厚度（输入值为半径，实际限制为 2 倍直径，沿表面法向度量）；小于最小值时只许增长，大于最大值时只许收缩 |
| Planar symmetry | 网格须在优化前关于对称面近似对称；选坐标轴为法向；X/Y/Z 向 tolerance 用于配对对称节点；可开 Allow nonsymmetric mesh（默认开）；支持 Ignore in first design cycle |
| Rotational symmetry | 绕坐标轴对称；同一法向面内一组节点中选 main node；也可指定单一固定 main node，其余节点随动 |
| Point symmetry | 关于坐标系原点对称；机制同 planar（main/secondary node + tolerance + Ignore in first design cycle） |
| Stamp control / Turn control / Demold control / Drill control | 都要求优化前网格已是可冲压/可车削/可脱模/可钻孔形状，否则首轮迭代网格可能畸变；main node 机制同上。Drill control 用起止坐标向量定义刀具轴，孔关于刀轴对称且刀具可退出 |
| Penetration check (Shape) | 选优化面不得侵入的区域（选 faces，可用 face curvature 方法多选）；支持 Ignore in first design cycle |
| Fixed region | 在所选坐标系的 1/2/3 方向上约束区域自由度（勾选要约束的 DOF）；支持 Ignore in first design cycle |
| Growth | 限制面相对初始设计的最大增长/收缩量，如控制铸件最大/最小壁厚 |
| Design Direction | 保持所选节点在平面或圆柱面上运动；client node 跟随 main node 的位移方向、幅值或两者（选两者时勾选作用的坐标轴，可用直角/圆柱/球坐标系）；也可选 Region 指定一个顶点代表 main node；支持 Ignore in first design cycle |
| Slide region control | 使优化面与指定表面保持接触并跟随其轮廓；指定表面可选模型中的面，或由所选面绕指定轴旋转生成的回转面（回转面时 main node 取面上增长最多/收缩最少的节点） |

### Bead 优化 restrictions
| 类型 | 要点 |
|---|---|
| Filter (Bead) | 选 faces 施加过滤；可选 filter check region；输入 filter 参数（提取文本在参数细节处截断） |
| Fixed Region (Bead) | 同形状版：坐标系 + 勾选约束的 1/2/3 方向 DOF |
| Growth | general bead 优化**必须**创建 growth restriction 限制筋高——它是节点位移的唯一限制 |
| Penetration check (Bead) | 选不得被优化面侵入的区域 |
| Planar / Point symmetry | condition-based bead；关于坐标轴法向面/坐标系原点对称；planar 可将 frozen region 排除在对称外 |
| Rotational symmetry (Bead) | 选对称轴；Repeating segment size 为角度（度），必须 ≥ 2° |

## 常见误区
- **网格本身不满足对称/制造形态就加形状限制**：planar/rotational/point symmetry 及 stamp/turn/demold/drill 限制要求优化前网格已近似对称或可制造，否则首轮迭代会畸变网格；默认 Ignore in first design cycle 只给警告。
- **overhang 限制一刀切**：默认去除所有悬垂，某些几何会得到不合理结果；应通过自定义 base plane 点位置保留必要悬垂。
- **demold collision check region 设小**：应包含 demold 区域及相邻 cells，否则可能产生空腔。
- **对非形状优化用 local stop condition**：仅 shape optimization 支持，且很少需要；一般用 Job module 的 global stop condition（最大优化循环数）即可。

## 要点速记
1. 所有 geometric restriction 都走 Geometric Restriction → Create → 选类型 → 选区域 → Edit 对话框的同一流程，差异只在参数。
2. 形状优化的对称/制造限制本质是 main node 带动 secondary nodes 的等位移机制。
3. 接触面优化时把 main node 判定改为 Determine from least growth and most shrinkage。
4. general bead 优化必须配 growth restriction 限定筋高。
5. demold 的 draft angle 一般取 0°–10°。

## 关联
- **ch046**：design response/objective/constraint 的创建，及 frozen area、member size、thickness control 等拓扑/尺寸限制。
- **ch048**：Job module 的 Optimization Process Manager（global stop condition、提交与后处理）。
- **外部概念**：增材制造悬垂角准则、TOSCA 制造约束。
