# Chapter 057: Modeling techniques（3/6）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：fastener 创建各选项卡、crack/contour integral、seam

## 核心要点
本章讲 Interaction module 中 fastener 的详细创建选项（Edit Fasteners 对话框各 tabbed page）与断裂力学建模：seam 的创建、contour integral crack 的定义（crack front / crack tip / 扩展方向）、奇异性控制与输出请求。

## 关键概念
- **Fasteners Manager**：Interaction module 中创建/编辑/复制/重命名/删除/suppress fastener 的管理器；主菜单 Special→Fasteners 同效。
- **Region of influence**：fastening point 周围参与 distributing coupling 的节点区域，最少 3 节点；`Facet-based default` 自动算半径（取内部计算值、物理半径、投影点到最近节点距离三者最大），`Specify` 可自输但不小于计算默认值。
- **Seam**：原本闭合、分析中可张开的嵌入 edge（2D face 内）或 face（3D cell 内）；网格生成时放置重合重复节点；不能位于 part 边界，也不能建在 dependent part instance 上。
- **Crack front**：裂纹前缘，Abaqus 用其内单元+外一层单元算第 1 个 contour integral，之后每个 contour 加一层；3D 时沿 crack line 每节点各算一组。
- **Crack tip / crack line**：2D 选 vertex/node，3D 选连成一线的 edges；若与 crack front 选择相同则自动代选。

## 操作路径
**Point-based fastener（Interaction module → Special→Fasteners→Create → Point-based）**，Edit Fasteners 各 tabbed page：
- **Domain**：投影方向默认沿最近面法向，可 Specify 自定义方向向量；目标面选 `Whole model` / `Fasten specified surfaces by proximity` / `Fasten in specified order`（在 target surfaces 表中双击选面，右键编辑）。
- **Criteria**：Attachment method 选 `Face-to-Face / Face-to-Edge / Edge-to-Face / Edge-to-Edge`；搜索半径 `Facet-based default` 或 `Specify`；投影层数 `All` 或 `Specify`。
- **Adjust**：默认局部 z 轴取最近面法向；可选 datum CSYS（z 应近似法向、x/y 切向）；`Adjust CSYS to make Z-axis normal to closest surface` 默认开，关掉则严格使用所选 CSYS。
- **Formulation**：耦合方式 `Continuum distributing`（默认，通用）或 `Structural distributing`（计入面内节点转动，弯曲时 fastening point 保持在壳面上）；权重 `Uniform`（默认）/`Linear`/`Quadratic`/`Cubic`；平动自由度恒约束，转动自由度可逐个关闭。
- **Property**：输入 **Physical radius**；Section 页选 **Connector section**（可有弹性/阻尼/塑性/损伤/摩擦行为，可输出 connector 结果）或 **Rigid MPC**（beam MPC，无输出）。Connector Orientation 1/2 页定义两端局部方向：No modifications to CSYS / Additional rotation angle（第二端可 Use orientation 1）。

**Discrete fastener**：Special→Fasteners→Create → **Discrete fasteners**，选已建好的 attachment line；必须为每条 attachment line 赋 connector section（各线可不同）；Coupling type 与权重选项同上；可指定 radius of influence 或用整个面。创建后 CAE 显示 distributing coupling 圆（半径=影响半径）。

**Assembled fastener 相关 tab**：**Orientations**（`Compute orientation based on first surface normal` 默认，可 Flip normal；或 `Specify uniform CSYS`；可显示 attachment point 处 triad / 仅法向 / 每 x 点显示 template 面轮廓）；**Surfaces**（template 约束面映射到主模型目标面，两面都必须已命名）；**Properties**（选已注册的 property generation script，仅在点击 OK 时于主模型运行）；**Re-run**（仅编辑已存在 fastener 时可用，重新复制属性并重跑脚本）。

**Seam**：Interaction module 主菜单 Special→Crack→Create Seam；选 2D face 内的嵌入 edge 或 3D cell 内的嵌入 face，鼠标中键完成。之后按 contour integral crack 流程使用。

**Contour integral crack**：Interaction module → Special→Crack→Create → **Contour integral** → 命名 → 选 crack front（几何：2D=单 vertex/相连 edges/相连 faces；3D=相连 edges/faces/cells；orphan mesh：2D=单 node/相连 element edges/相连 elements；3D=相连 element edges/faces/elements；提示行可 toggle **Select mesh entities**）→ 选 crack tip/line → 定义扩展方向：
- **Normal to crack plane**：选起点/终点定义法向（要求整个 crack line 上方向一致）；Abaqus 由 q = t × n 算扩展方向，可 Flip。
- **q vectors**：直接选两点定义扩展方向；若 q 沿 crack front 变化（如截锥边缘），先用单一向量定义→网格→写 inp→导入 inp 生成 orphan mesh→编辑 crack，用 Query 查每节点起止坐标逐点修改。

Edit Crack 对话框：**General** tab——`On symmetry plane (half-crack model)`（对称面建模，Abaqus 把势能变化加倍）；改 crack front/tip 选择与扩展方向。**Singularity** tab（小应变、sharp crack 时提高精度）：
- 弹性断裂（1/√r 奇异性）：Midside node parameter = `0.25`，Degenerate Element Control = `Collapsed element side, single node`。
- 理想塑性（1/r）：Midside node = `0.5`，控制 = `Collapsed element side, duplicate nodes`。
- 幂硬化（复合奇异性）：`0.25` + duplicate nodes。
通常须给 crack front 区赋二阶 tri/wedge 单元，一阶单元忽略 midside 设置（但选 duplicate nodes 仍得 1/r 奇异性）。orphan mesh 实例恒为 dependent，须在原 orphan mesh 上用 Edit Mesh 调 midside 节点，且不能从 orphan tri/wedge 建 collapsed 单元。

**网格要求**：crack tip 附近需加密（partition+seed）；J-integral 为能量度量，较粗网格也可，但材料非线性越强需越细。大应变分析用 quad/hex；小应变分析 crack front 用一圈 tri/wedge（wedge 需 swept meshing，受 swept 区域限制）。网格够细或只关心 contour integral 时可忽略奇异性。

**输出**：Step module → History Output Request 编辑器，Domain 选 **Crack** 并选 contour integral；设输出频率、contour 数；可 toggle **Step for residual stress initialization values** 选读取残余应力的步（不能选输出请求所在步之后的步）；计算类型：**J-integral**（准静态能量释放）、**Ct-integral**（蠕变）、**T-stress**、**Stress intensity factors**（需选起裂方向准则，同时算裂纹扩展方向）。

## 常见误区
- **在 dependent part instance 上建 seam**：seam 改网格，不允许。
- **seam 选在 part 边界**：必须嵌入 face/cell 内部。
- **期望 contour integral 预测裂纹扩展**：它只评估起裂，不预测扩展。
- **用一阶单元却指望 1/√r 奇异性**：midside 设置被忽略。
- **normal to crack plane 用于法向沿 crack line 变化的情况**：此时应改用 q vectors 并逐节点修正。

## 要点速记
1. fastener 平动自由度恒被约束，只能关闭转动自由度。
2. Rigid MPC 无输出；要输出 connector 变量必须用 connector section。
3. seam 不能在边界、不能在 dependent instance 上。
4. crack front 选择决定可用的 crack tip/line 实体类型。
5. 奇异性控制三要素：midside 位置 + collapsed 控制 + 二阶 tri/wedge 单元。
6. contour integral 结果必须先在 Step module 的 History Output Request 中请求。

## 关联
- **ch056**：fastener 三类概览与选型
- **ch058**：XFEM 与 VCCT 裂纹、crack 管理
- **外部概念**：J-integral、Ct-integral、T-stress、应力强度因子、distributing coupling
