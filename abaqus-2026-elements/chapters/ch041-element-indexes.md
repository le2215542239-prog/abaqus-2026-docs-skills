# Chapter 041: Element Indexes

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard Element Index、Abaqus/Explicit Element Index

## 核心要点
两份索引分别按字母顺序列出 Abaqus/Standard（约 620 个）与 Abaqus/Explicit（92 个）全部单元类型及一行描述（节点数、插值阶次、积分方式、特殊属性）。查"某个单元名是否存在/属于哪个求解器/精确拼写"时用本章。

## 关键概念
- **Standard 索引组织**：纯字母序平铺列表，无分类；每条 = 单元名 + 简述（如 "AC3D10 — 10-node quadratic acoustic tetrahedron"）。
- **Explicit 索引**：同格式但只有 92 条——Explicit 单元库是 Standard 的真子集风格，且大量单元带 R（减缩积分 + 沙漏控制）后缀。
- **命名规则**（从索引条目归纳）：
  - 前缀表类别：`C`=连续体（plane stress CPS / plane strain CPE / 轴对称 CAX / 广义平面应变 CGA / 3D）、`S`=壳（SAX 轴对称、SC 连续壳）、`B`=梁、`T`=桁架、`M`=膜、`AC`=声学、`GK`=垫片、`COH`=粘结、`DC`=扩散传热、`Q`=热-电-结构耦合、`SFM`=表面、`FP/FPC`=流体管/连接件、`CIN`=无限元、`CONN`=连接器、`EC`=Eulerian、`WAR`=翘曲、`PIP`=管、`COD`=一维实体、`ASI`=声-固界面。
  - 后缀：`R`=减缩积分、`H`=杂交、`I`=非协调模式、`M`=修改形函数、`T`=热耦合、`W`=小应变壳变体、`P/E`（CPE/CPS 中）表应变/应力假定。
- **节点数即名中数字**：如 C3D8R = 3D 8 节点减缩积分砖；CPE6M = 平面应变 6 节点修改三角形。

## Abaqus/Explicit 单元全表（92 个，按索引字母序）
- 声学/声界面：AC2D3, AC2D4R, AC3D4, AC3D6, AC3D8R, ACAX3, ACAX4R, ACIN2D2, ACIN3D3, ACIN3D4, ACINAX2
- 梁：B21, B22, B31, B32
- 连续体 3D：C3D4(+H/T), C3D5, C3D6(+T), C3D8(+I/R/T/RT), C3D10(+M/MT)
- 连续体轴对称/平面：CAX3(+T), CAX4R(+T), CAX6M(+T)；CPE3(+T), CPE4R(+T), CPE6M(+T)；CPS3(+T), CPS4R(+T), CPS6M(+T)
- 无限元：CIN3D8, CINAX4, CINPE4, CINPS4
- 粘结：COH2D4, COH3D6, COH3D8, COHAX4
- 连接器/其他：CONN2D2, CONN3D2, DASHPOTA, SPRINGA, MASS, ROTARYI, HEATCAP
- Eulerian/粒子/刚体：EC3D8R, EC3D8RT, PC3D, PD3D, R2D2, R3D3, R3D4, RAX2
- 管/桁架：PIPE21, PIPE31, T2D2, T3D2
- 壳/膜/表面：S3R(+S/T), S4(+R/RS/RSW/RT), SAX1, SC6R(+T), SC8R(+T), M3D3, M3D4(+R), SFM3D3, SFM3D4R

（括号内为该基名下的衍生型号；完整逐条描述见官方索引页。）

## Standard 索引类别规模（按前缀统计，约 620 条）
| 前缀 | 约条数 | 含义 |
|---|---|---|
| CPE/CPS/CAX/CGA | ~170 | 二维/轴对称连续体 |
| C3D/C3D*H 等 | 多 | 三维连续体（C 前缀共 ~260） |
| DC/DCC/DCA | ~60 | 扩散/传热/热电 |
| B | ~26 | 梁 |
| T | ~23 | 桁架 |
| GK | ~20 | 垫片 |
| S/SAX/SC | ~20+ | 壳 |
| AC/ACI | ~20 | 声学/声界面 |
| COH | ~12 | 粘结 |
| SFM | ~12 | 表面 |
| FP/FPC | ~21 | 流体管/连接件 |
| Q | ~13 | 热-电-结构耦合 |
| CIN | ~9 | 无限元 |
| PIP | ~8 | 管单元 |

其余小类：COD（一维实体）、WAR（翘曲）、ASI、EMC、MASS/ROTARYI/R*（惯性/刚体）、JOINT/PSI/ITS/LS/DASHPOT/SPRING/DRAG 等专用单元。

## 常见误区
- **在 Explicit 输入文件用 Standard 专有单元**：如 C3D8（全积分）、CAX4、GK 垫片、JOINT、线弹簧 LS6、fluid pipe FP 系列均不在 Explicit 索引中；提交前对照本索引。
- **凭记忆拼单元名**：后缀组合敏感（C3D8I ≠ C3D8R ≠ C3D8RT）；索引是唯一权威拼写来源。
- **把索引当选型指南**：索引只有一行描述；选型请回到对应章节（ch003–ch040）。

## 要点速记
1. 查拼写/存在性用索引；查选型与用法用对应章节。
2. Explicit 仅 92 个单元，远少于 Standard 的约 620 个。
3. 名字 = 类别前缀 + 维数 + 节点数 + 特性后缀，可按规则反解含义。
4. R 后缀（减缩积分 + 沙漏控制）是 Explicit 连续体/壳的主流。
5. T/RT 后缀表热耦合型号，仅在需要温度自由度时选用。

## 关联
- **ch003–ch040**：各单元类别的详细选型与用法。
- **外部概念**：Abaqus Keywords Guide 中 *ELEMENT 的 TYPE 参数、单元命名约定总表。
