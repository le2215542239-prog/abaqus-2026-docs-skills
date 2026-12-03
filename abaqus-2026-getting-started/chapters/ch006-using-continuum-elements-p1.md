# Chapter 006: Using Continuum Elements（1/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：About element formulation and integration、Full integration、Reduced integration、Incompatible mode elements、Hybrid elements、Selecting continuum elements、Connecting lug analysis 及该算例前处理与后处理各页

## 核心要点
本章讲 continuum（实体）单元的 formulation 与积分选择——shear locking、hourglassing、volumetric locking 三大数值问题及对应单元（C3D8/C3D8R/C3D8I/C3D20R、hybrid "H" 单元），并以 connecting lug（连接耳片）算例走通三维实体建模到后处理全流程。为实体模型选单元或诊断锁定问题时查阅。

## 关键概念
- **Full integration**：精确积分规则形状单元刚度矩阵所需 Gauss 点数；线性单元每方向 2 点（C3D8 为 2×2×2），二次单元每方向 3 点。
- **Shear locking**：全积分线性单元在弯曲下太刚——单元边不能弯曲导致积分点出现虚假剪应力，应变能耗在剪切而非弯曲上。只影响受弯的全积分线性单元；悬臂梁测试中 CPS4/C3D8 即使 8×24 细网格也只有理论挠度的 56%。
- **Reduced integration**：每方向少一个积分点（线性单元仅质心 1 点，采用 uniform strain formulation）。仅四边形/六面体可用；楔形/金字塔/四面体/三角形只能全积分。
- **Hourglassing**：减积分线性单元的零能模式——纯弯曲在单积分点不产生应力，单元对该变形无刚度，粗网格下会传播产生无意义结果。Abaqus 加人工 "hourglass stiffness" 抑制；**受弯结构厚度方向至少 4 个单元**。
- **Incompatible mode elements**（名含 I，如 C3D8I）：给一阶单元内部增加增强变形梯度的自由度（不产生单元间重叠/孔洞，易推广到有限应变），弯曲精度接近二次单元且成本低；**但对单元畸变敏感**（trapezoidal 畸变使单元过刚）。
- **Hybrid elements**（名含 H）：材料不可压（ν=0.5）或近不可压（ν>0.475，如橡胶）时必须使用；附加压力自由度直接确定压力应力，节点位移只算偏量应变。Standard 几乎所有 continuum 单元都有 hybrid 版；Explicit 仅线性 hybrid 四面体。
- **Volumetric locking**：全积分单元在（近）不可压材料下对无体积变化变形过刚（详见 Materials 章）。

## 单元选择建议（两求解器通用）
- 尽量减少网格畸变；畸变线性单元粗网格结果很差。
- 大应变/大畸变分析：用**细网格线性减积分单元**（CAX4R、CPE4R、CPS4R、C3D8R），它们对畸变最宽容。
- 三维尽量用六面体（精度/成本最优）；C3D4、C3D5、C3D6 线性单元很差，只用于补网格且远离关心区域。
- 四面体自由网格：Standard 用二次 C3D10/C3D10HS（接触时仅配 surface-to-surface 离散）；两求解器通用的替代是 modified 二次四面体 **C3D10M**（大变形与接触健壮，几乎无 shear/volumetric locking）。**绝不只用 C3D4 线性四面体。**
- Standard 用户额外建议：一般分析用二次减积分（CAX8R、CPE8R、CPS8R、C3D20R）；应力集中区局部用二次全积分（C3D20 等）；接触问题用细网格线性减积分或 incompatible mode（C3D8I 等）。

悬臂梁归一化端部挠度（理论值 3.09 mm）：

| 单元 | 1×6 | 2×12 | 4×12 | 8×24 |
| --- | --- | --- | --- | --- |
| CPS4 / C3D8（全积分线性） | 0.074/0.077 | 0.242/0.248 | 0.242/0.243 | 0.561/0.563 |
| CPS8 / C3D20（全积分二次） | 0.994 | 1.000 | 1.000 | 1.000 |
| CPS4R / C3D8R（减积分线性） | 20.3*/70.1* | 1.308/1.323 | 1.051/1.063 | 1.012/1.015 |
| CPS8R / C3D20R（减积分二次） | 1.000/0.999** | 1.000 | 1.000 | 1.000 |

\* 厚度方向单单元时积分点全在中性轴上，无抗弯刚度；\*\* C3D20R 1×6 网格需宽度方向两单元否则 hourglass 不收敛。

## Connecting lug 算例主线
- 问题：耳片一端焊接固定，孔中螺栓承受 30 kN 负 2 向载荷；先用 Abaqus/Standard 求静力挠度（后改 Abaqus/Explicit 研究突加载荷动态效应）。
- 建模：`abaqus cae` → With Standard/Explicit Model；建三维 deformable solid extrusion part `Lug`（Approximate size `0.250`）；材料 Steel（E=200.0E9，ν=0.3）；solid homogeneous section `LugSection` 赋给整个 part；assembly 中建 instance（每模型仅一个 assembly）。
- Step：General → **Static, General**，命名 `LugLoad`。编辑 Field Output Request：关 CF、开 **NFORC**、关 Strains 与 Contact、保留位移；**删除全部 history output requests**（提交时会警告未请求 history output，Yes 继续）。`Exterior only` 选项可只输出三维单元外表面以减小 .odb。
- 边界/载荷：左端 **ENCASTRE**（Symmetry/Antisymmetry/Encastre 类型，约束区域全部结构自由度）；孔面施压强载荷。
- 网格：先 partition——黄色表示默认只能 sweep 网格，用三点切面与 Point & Normal 切面做两道竖直 partition 后变绿（structured 六面体网格）。Mesh module 可在 part/assembly 间切换，其他模块 dependent instance 只能在 part 级操作。
- Job：模型改名 `Elastic`，存 `Lug.cae`，建 job `Lug`，Submit 后用 **Monitor** 对话框看进度与 errors/warnings。
- 后处理：Plot→Contours→On Deformed Shape（默认 S, Mises）；Result→Field Output 换变量；Contour Plot Options 看 min/max；render style 有 shaded/wireframe/hidden line/filled；view cut 看内部 Mises 分布；**Display Groups**（Results Tree 双击）按 set 或视口拾取显示子集并 Save Selection As；**Tools→Free Body Cut→Manager** 显示截面合力（单箭头）与合力矩（双箭头）。
- 子集表格报告：display group 配合 Report→Field Output——built-in 单元 Mises 最大约 330 MPa；约束节点 RF 的 2 向 Total = 30.0000E+03 与外载平衡；孔底 U2 ≈ −314 μm（挠度约 0.3 mm）。

## 常见误区
- **报告值与 contour 图最大值不一致**：contour 图应力是外推到节点的值，报告默认写积分点值——位置与数值略有差异属正常；差异大说明网格太粗。可请求节点（外推+平均）应力写入报告对齐。
- **厚度方向单元太少**：线性减积分单元受弯时厚度方向少于 4 个会失真，1 个则完全无抗弯刚度。
- **不可压材料用普通单元**：ν≥0.475 时必须用 hybrid（H）单元，否则压力应力不确定。
- **依赖 incompatible mode 单元于畸变网格**：C3D8I 对畸变敏感；复杂几何网格畸变大时改用二次减积分单元。

## 要点速记
1. 受弯模型禁用全积分线性单元（C3D8/CPS4）；首选二次减积分（C3D20R）。
2. 大应变/接触用细网格 C3D8R；厚度方向 ≥4 层。
3. 近不可压材料（橡胶）必须用 H 后缀 hybrid 单元。
4. 六面体优先；四面体只用 C3D10/C3D10M/C3D10HS，远离 C3D4。
5. 用表格报告核对反力平衡，contour 与报告峰值差异大时加密网格。

## 关联
- **ch007**：lug 算例改用 Explicit 重跑与网格收敛讨论。
- **ch005**：单元命名规则总表。
- **ch014 / ch015**：volumetric locking 与超弹性材料中的 hybrid 单元应用。
- **外部概念**：Gauss 积分、零能模式、不可压材料的混合 formulation。
