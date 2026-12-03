# Chapter 19: Additive Manufacturing Process Simulation

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Sequential thermomechanical analysis of a laser powder bed fusion build；Sequential thermomechanical analysis of a directed energy deposition build

## 核心要点

本章两个例题覆盖主流金属增材制造（AM）工艺仿真：激光粉末床熔融（LPBF，NIST AMB2018-01 基准）与定向能量沉积（DED，Denlinger 实验）。两者均采用顺序热-力耦合：先瞬态传热（渐进单元激活 + 移动热源 + 自由表面散热），再静态结构分析读入温度场。预测变形与残余弹性应变均与试验吻合。

## 关键概念

- **toolpath-mesh intersection 模块**：Abaqus/Standard AM 核心引擎；读入事件序列（event series，时间-空间坐标-工艺参数表），自动与任意网格求交，计算单元激活时机与能量沉积。
- **event series**：以表格形式描述铺粉（recoater）与激光扫描路径的时间-位置历史；table collection 封装参数表/属性表。
- **渐进单元激活（progressive element activation）**：full activation——单元被激活时体积分数置 1；输出 `EACTIVE` 可查当前单元体积分数。
- **移动热源**：LPBF 用集中移动热通量（concentrated moving heat flux）；DED 用 Goldak 分布移动热源（`*DFLUX` 引用 table collection，如 `ABQ_AM.Moving Heat Flux.1`），吸收效率标定为 40%。
- **渐进冷却**：演化自由表面施加 film + radiation 边界（发射率 0.45，膜系数 0.018 mW/(mm²·°C)）。
- **松弛温度（relaxation temperature）**：结构分析中新建材料的初始温度，高于此温度热应变不产生显著热应力；LPBF 取 750°C，DED 取固相线 1290°C。
- **UACT 输出**：自节点激活时刻起算的位移，用于衡量打印过程中的真实变形累积。

## 命令与 API

| 用途 | keyword / 设置 |
| --- | --- |
| 传热单元 / 结构单元 | `DC3D8` → `C3D8`（同网格拓扑） |
| 渐进激活 | `*PROGRESSIVE ELEMENT ACTIVATION`（由 toolpath-mesh 模块驱动） |
| 移动热通量 | `*DFLUX` 引用 table collection 中的 Moving Heat Flux 参数表 |
| 温度场传递 | 结构步 `*TEMPERATURE` 预定义场，自动时空插值前一 .odb 结果 |
| 模拟切割 | model change（`*MODEL CHANGE, REMOVE`）移除腿部底单元层，模拟线切割 EDM |
| 关键输出 | `NT`、`U`、`UACT`、`S`、`EE`、`LE`、`PE`、`PEEQ`、`EACTIVE` |
| 材料 | IN625：固相线 1290°C、液相线 1350°C、潜热 2.72×10¹¹ mJ/tonne；温度相关导热/比热/热膨胀/弹性模量；正交塑性（水平屈服 725 MPa、z 向 615 MPa、R33=0.8483） |

## 代码示例

```text
*DFLUX
Surf, BFNU, <flux>, ABQ_AM.Moving Heat Flux.1   ! Goldak 移动热源
...
*STEP                            ! 结构步
*STATIC
*TEMPERATURE, FILE=thermal_odb   ! 读入传热分析温度（自动插值）
*MODEL CHANGE, TYPE=ELEMENT, REMOVE
CutLayer
*OUTPUT, FIELD, TIME POINTS=...
*NODE OUTPUT
U, UACT
```
- **说明**：顺序耦合的标准骨架：`*DFLUX` 通过 table collection 引用移动热源事件序列；结构步以 `*TEMPERATURE` 读热结果，并用 model change 模拟线切割释放残余应力（切割后截面上翘）。

## 参考表

| 项目 | LPBF（桥结构） | DED（悬臂薄壁） |
| --- | --- | --- |
| 几何 | 75×5×12 mm 桥 + 90×15×12.7 mm 基板 | 101.6×6.7×38.1 mm 墙 + 152.4×38.1×12.7 mm 基板 |
| 工艺参数 | 轮廓 900 mm/s/100 W，填充 800 mm/s/195 W，光斑 50 μm，层厚 0.02 mm，625 层；奇偶层填充方向正交（间距 0.1 mm） | 喷嘴 10.6 mm/s，每层 3 道、42 层，道间冷 4.66 s，层间停留 0/20/40 s 三工况；激光 2 kW、光斑 4 mm、穿透 1.1 mm |
| 网格 | 特征高度 0.2 mm（每单元约 10 层粉） | 1.016×0.838×0.907 mm，一道 = 4 宽×1 高单元 |
| 初始/边界 | 基板 80°C、粉料 40°C；板底恒温 80°C | 室温 26°C；夹具底/顶面全固定 |
| 冷却 | 末次加热后追加 600 s | 沉积步增量 0.5 s，后续冷却步 10 s/100 s，总冷却 10500 s |
| 验证 | 切割后上翘变形与 X 射线衍射残余应变对标 NIST 基准 | 三点热电偶温度史与端部挠度史对标实验 |

## 常见误区

- **结构分析初始温度取室温**：必须用松弛温度（≥熔点或固相线），否则熔融态材料会产生虚假热应力。
- **网格与扫描路径脱节**：单元高度应容纳多层粉（LPBF 约 10 层/单元），过细会导致计算爆炸，过粗丢失温度梯度。
- **忽略冷却段**：末次加热后的长时冷却（600 s / 10500 s）对最终残余应力与变形至关重要。
- **遗漏吸收效率标定**：DED 激光能量吸收效率（本例 40%）是温度史吻合的关键标定量。

## 要点速记

1. AM 工艺仿真用顺序耦合：先瞬态传热（激活+移动热源），再静态结构读温度场。
2. 用 event series + table collection 描述铺粉/扫描路径，交给 toolpath-mesh 模块求交。
3. 结构分析初始温度设为松弛温度而非室温。
4. 用 `UACT` 输出从激活时刻起算的真实位移。
5. 切割/去支撑用 model change 在新步中移除单元实现。
6. 热边界必须覆盖演化自由表面的对流+辐射。

## 关联

- **ch017**：热传导与热-应力耦合的基础设置（film/radiation、顺序耦合）。
- **ch020**：固化工艺仿真同属"渐进材料状态演化"问题。
- **外部概念**：NIST AMB2018-01 基准、Goldak 双椭球热源、IN625 高温合金、X 射线衍射残余应变测量。
