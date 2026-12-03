# Chapter 030: Special-Purpose Elements / Eulerian Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Eulerian Elements、Eulerian Element Library

## 核心要点
Eulerian 单元用于材料发生极端变形乃至流体流动的仿真：网格固定不动，材料在单元之间流动。本章给出单元类型、截面定义、载荷 ID 与输出规则，做多材料 Eulerian（CEL）分析选型与输入时查本章。

## 关键概念
- **EC3D8R**：8 节点线性六面体、多材料、减缩积分带沙漏控制的 Eulerian 单元；自由度 1, 2, 3。（注：提取文本中该单元名称行缺失，按 EC3D8RT 配对及官方命名惯例补全。）
- **EC3D8RT**：8 节点热耦合线性六面体、多材料、减缩积分带沙漏控制；自由度 1, 2, 3, 11（11 为温度）。
- **多材料截面**：必须在 Eulerian section 中列出可能进入单元的材料清单，并可为每种材料指定 material instance name。
- **固定网格**：Eulerian 网格不动，材料跨单元输运；典型应用见官方算例 collapsing water column、rivet forming。
- **退化单元不支持**：所有单元必须满 8 节点；单一积分点位于单元质心，单元内所有材料在该点求值。

## 单元定义
- 截面：Property module → Create Section → Category 选 **Solid**，Type 选 **Eulerian**；输入文件用 Eulerian section definition 指定材料列表与 instance name。
- 节点坐标：必须给出 X, Y, Z。
- 附加解变量：无。

## 载荷（Load ID 速查）
Element-based 分布载荷（`*DLOAD`，热类仅 EC3D8RT）：

| Load ID | 类型 | 说明 |
|---|---|---|
| BX / BY / BZ | 体力 | 全局 X/Y/Z 向均布体力 |
| BXNU / BYNU / BZNU | 体力 | 非均布，幅值由 DLOAD（Standard）/VDLOAD（Explicit）给出 |
| GRAV | 重力 | 指定方向重力（输入加速度） |
| Pn | 压力 | 面 n 压力 |
| TRSHRn / TRVECn | 表面牵引 | 面 n 剪切 / 一般牵引 |
| PnNU、SBF、SPn、VBF、VPn | — | Eulerian 单元**不支持** |

Surface-based（`*DSLOAD`）：P、PNU、SP、TRSHR、TRVEC、VP 均可用。
热载荷（仅 EC3D8RT）：`*DFLUX`（BF、Sn）、`*FILM`（Fn）、`*RADIATE`（Rn）；surface-based 对应 `*DSFLUX`（S）、`*SFILM`（F）、`*SRADIATE`（R）。

## 输出规则
- 每个 material instance 各写一套输出变量，变量名自动追加 instance 名后缀，如材料实例 `steel`、`tin` 的应力写作 `S11_steel`、`S11_tin`。
- 全部输出在**全局坐标系**。
- 应力张量分量：S11/S22/S33（正应力）、S12/S13/S23（剪应力）；总应变张量除外的其他张量同样可用。
- **单元平均量**：按体积分数加权的平均值（如 SVAVG 为体积分数平均应力），可显著减小多材料模型的 ODB 体积。

## 参考表：面编号
| 面 | 节点 |
|---|---|
| Face 1 | 1–2–3–4 |
| Face 2 | 5–8–7–6 |
| Face 3 | 1–5–6–2 |
| Face 4 | 2–6–7–3 |
| Face 5 | 3–7–8–4 |
| Face 6 | 4–8–5–1 |

## 常见误区
- **在 Eulerian 单元上用不支持的载荷**：PnNU、SBF、SPn、VBF、VPn 的 element-based 形式不支持；粘性压力/滞止压力需改用 surface-based 的 VP/SP。
- **忘记列出全部可能材料**：未在截面材料清单中的材料不能流入该单元。
- **期望拉格朗日式自由表面跟踪**：Eulerian 材料界面靠体积分数重构，不随网格运动。

## 要点速记
1. 纯力学用 EC3D8R，热-力耦合用 EC3D8RT（多自由度 11）。
2. 截面必须给完整材料清单并命名 material instance，输出变量名依赖该名字。
3. 单元不可退化为楔形/四面体，必须 8 节点。
4. 多材料模型优先请求 SVAVG 等单元平均量控制输出体积。
5. 重力用 GRAV，非均布体力用 BXNU/BYNU/BZNU 配 VDLOAD。

## 关联
- **ch023 Continuum Particle Elements**：另一类处理大变形/流动的离散方法（SPH）。
- **外部概念**：Eulerian Analysis（CEL 耦合 Eulerian-Lagrangian）、体积分数法、`*DLOAD`/`*DSLOAD`/`*DFLUX` keyword。
