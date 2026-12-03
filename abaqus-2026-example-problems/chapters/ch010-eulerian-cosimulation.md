# Chapter 010: Dynamic Stress/Displacement Analyses / Eulerian and co-simulation analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rivet forming（铆钉成形 CEL）、Impact of a water-filled bottle（水瓶跌落 CEL/SPH/单元转 SPH 三案）、Dynamic impact of a scooter with a bump（Standard–Explicit 共仿真）

## 核心要点

本章演示处理**极端变形与流固耦合**的三条路线：coupled Eulerian-Lagrangian（CEL）、smoothed particle hydrodynamics（SPH）、以及 Abaqus/Standard–Explicit 共仿真（co-simulation）。当 Lagrangian 网格畸变到结果不可信、涉及流体晃动/飞溅、或想把"小应变部件用子结构 + 高速接触用显式"组合省钱时查本章。

## 关键概念

- **CEL（coupled Eulerian-Lagrangian）**：大变形体用 Eulerian 单元（EC3D8R）——网格固定不动、材料在网格内流动；刚硬/结构件用 Lagrangian 单元；general contact 在 Eulerian 材料边界与 Lagrangian 单元间施加接触。Eulerian 网格必须完全包住材料可能到达的区域，材料流到网格外即丢失。
- **Eulerian volume fraction（EVF）**：单元被某材料占据的百分比；初始材料分布用 CAE **volume fraction tool** 计算（把参考几何件与 Eulerian 网格做 Boolean 比较生成 discrete field，再建 material assignment predefined field）。材料边界由体积分数平均插值而来，是近似面（尖角显圆、界面处可见"穿透"是可视化近似而非约束失效）。
- **SPH（PC3D 单元）**：纯 Lagrangian 框架下的伪粒子法，邻接关系每增量自动重建，适合剧烈晃动；粒子只需填充材料初始占据区，比 CEL 的 Eulerian 网格省单元。
- **finite element conversion to SPH**：先用常规 C3D4 网格划水（免摆粒子），分析开始按 time-based 准则整体转成 PC3D 粒子，连续体单元失效、粒子激活；内部为粒子自动生成 node-based surface 加入接触域。
- **Standard–Explicit co-simulation**：两求解器各自按自动增量推进、按需在共仿真区域（本例轮轴）交换数据；subcycling 方案下每个 Explicit 增量交换一次。Standard 侧可用 Explicit 没有的子结构。
- **质量调整（mass adjustment）**：把超出稳定时间增量所需的多余质量在部件内重分配，目标时间增量的同时**不改变总质量**（本例仅移动 0.12% 多余质量）；semi-automatic mass scaling 总质量微增（0.11%）换近半机时。

## 命令与 API

- CEL 建模注意：general contact 不在刚体与 Eulerian **元素**间起作用，刚体可无阻穿过 Eulerian 网格直到碰到其中材料；Lagrangian-Eulerian 接触不要靠近 Eulerian 网格边界（流入流出导致接触约束执行不当），网格外延几个单元；**解析刚面不能与 Eulerian 材料接触**——工具必须建成带刚体约束的 Lagrangian 件。
- 水瓶跌落三案共享：瓶/盖/地板 S3R/S4R/SFM3D4R（地板加刚体约束）、水用 Mie-Grüneisen 线性 Hugoniot EOS（密度 9.96e-7 kg/mm³、体积模量 2.094 GPa）、初速 -2444 mm/s（等效 300 mm 自由落体）、输出 EVF/CSTRESS/CFORCE/DMICRT/STATUS。
- 共仿真运行流程：先跑 `scooter_subgen`（子结构生成，Lanczos 保留 100 阶特征模态）与 `scooter_tire_inflation`（Standard 静态充气+接地，用 static stabilization），再以 co-simulation execution procedure 同时启动 Standard（车架，implicit dynamic，half-increment residual limit 200 N）与 Explicit（轮胎+路面）两作业；结果用 Abaqus/Viewer overlay 功能叠加显示。
- 显式步默认 bulk viscosity、不用 mass scaling（共仿真例）；响应曲线 Butterworth 滤波（水瓶 2000 Hz、踏板车 100 Hz）。

## 代码示例

本章无脚本代码示例；CEL 初始材料分布在 Abaqus/CAE 中完成：

```text
1. 建 Eulerian part 并先划分网格（EC3D8R）
2. 导入材料参考几何（如 cel_bottle_drop_watergeom.sat）并按目标姿态放入装配
3. Volume Fraction Tool → 生成 discrete field（逐单元体积分数）
4. Load 模块建 Material Assignment predefined field 关联到水材料
5. 抑制参考几何件（它不参与分析）
```

- **说明**：同一流程也用于铆钉成形（以 Lagrangian 铆钉为参考件）。也可用实体瓶几何（`cel_bottle_drop_solidgeom.sat`）在 Assembly 模块 Boolean 切出水几何。

## 参考表

| 例题/案例 | 方法 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 铆钉成形（纯 Lagrangian） | C3D8R + 刚体约束模具 | 上模 3 mm、下模 2 mm，0.8 ms 线性 ramp + 0.2 ms 保持 | 能跑完但铆钉底部网格极度畸变；后半段反力有噪声且系统性偏高 |
| 铆钉成形（CEL） | EC3D8R 17×17×11.5 mm 域 | 网格种子同 0.25 mm 便于对比；输出 EVF | 变形形状相近但网格始终规整；大变形下结果更可信；峰值塑性应变位置与 Lagrangian 不同（畸变区 vs 真实弯拉区） |
| 水瓶跌落 Case 1 | CEL | Eulerian 域 300×250×200 mm、5 mm 立方单元，略低于地板；semi-automatic mass scaling（Δt→7.5e-7 s，省近半机时）或 mass adjustment | 瓶侧壁应变随水晃动出现/恢复，底部应变最大；聚乙烯损伤准则未达到 |
| 水瓶跌落 Case 2 | SPH（PC3D，5 mm 均布） | 粒子只填水初始占据区 | 与 CEL 各阶段吻合良好 |
| 水瓶跌落 Case 3 | C3D4 → SPH 转换 | time-based 准则开局即转；常规网格代替摆粒子 | 接触域自动包含内部面+生成的粒子 node-based surface |
| 踏板车 Case 1 | 纯 Explicit（参考） | 轮胎 C3D8I 超弹+粘弹（C10=1 MPa、D1=5.085e-8、ḡ1=0.3、τ1=0.1）；充气 Standard 静态完成并 import | 参考解；总成本归一 1.0 |
| 踏板车 Case 2 | 共仿真 subcycling | Standard 侧车架+deck 子结构（100 保留模态）；轮胎从 inflation 作业 import；车重/人重以轴处集中力代替重力（忽略 deck 静态下垂） | 操作员位移/速度/加速度史与参考高度一致；总 CPU 0.126 vs 1.002——约 8 倍提速 |

## 常见误区

- **Eulerian 网格刚恰好包住初始材料**：材料流动中到达网格外即丢失；接触界面附近的网格外延几个单元。
- **用解析刚面做 CEL 工具**：解析刚面不与 Eulerian 材料发生接触，必须改用带刚体约束的 Lagrangian 件（这也保证与 Lagrangian 模型定义一致）。
- **把 CEL 界面"穿透"当错误**：可视化中的穿透来自体积分数平均的近似材料面；加密网格（更多采样点）可改善；CEL 接触约束本身不像畸变 Lagrangian 网格那样失效。
- **指望 CEL 比 Lagrangian 便宜**：Eulerian 分析机时与文件都更大；付费买的是极端变形下的鲁棒性，变形不极端时用 Lagrangian。
- **共仿真后只看一个 ODB**：结果分散在 Standard/Explicit 多个输出数据库，必须用 Viewer overlay 合并评估。

## 要点速记

1. 选型顺序：变形可控用 Lagrangian；极端畸变用 CEL；纯流体剧烈晃动可 SPH；已有规整网格想转粒子用 FE→SPH conversion。
2. CEL 三查：网格域够大、接触界面远离网格边界、工具是 Lagrangian 刚体而非解析刚面。
3. 初始材料分布一律走 volume fraction tool + material assignment，别手写体积分数。
4. 结构/流体或隐式/显式混合问题评估共仿真——本例 8 倍提速且精度无损。
5. 时间增量被少数畸变单元卡住时，先试 mass adjustment（总质量不变）再考虑 mass scaling。
6. 流体反力/加速度曲线先 Butterworth 滤波再下结论。

## 关联

- **ch005**：ALE 自适应网格是 Lagrangian 框架内控制畸变的另一路线，与 CEL 互补。
- **ch008**：水箱晃动（线性 EOS 水模型）、容器跌落（SPH 版本 PC3D）与本书跌落例直接呼应。
- **ch007**：轮胎充气 Standard→Explicit import 与本书踏板车流程一致。
- **ch013**：安全气囊用 LKM 方法，是另一类流固耦合（腔室气体）建模。
- **ch023**：扬声器 Abaqus-Dymola 共仿真（cosimspeaker）是共仿真在声学的应用。
- **外部概念**：Mie-Grüneisen EOS、SPH 邻接搜索、FMU 共仿真、Butterworth 滤波。
