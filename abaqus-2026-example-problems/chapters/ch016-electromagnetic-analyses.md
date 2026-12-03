# Chapter 16: Electrochemical and Electromagnetic Analyses / Electromagnetic analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Eigenvalue analysis of a piezoelectric transducer；Transient dynamic nonlinear response of a piezoelectric transducer；Thermal-electrical modeling of an automotive fuse；Modeling of a silicon piezoresistive pressure sensor

## 核心要点

本章四个例题覆盖压电（piezoelectric）与热电（thermal-electrical）耦合分析：压电换能器的特征频率与瞬态响应、汽车保险丝的焦耳热熔断、硅压阻式压力传感器的全耦合仿真。做含电自由度（DOF 9）的机电/热电耦合问题时查阅本章。

## 关键概念

- **压电分析（piezoelectric analysis）**：材料力学行为与电场耦合，单元需带电势自由度（单元名后缀 E，如 `C3D20E`、`CAX8RE`）。
- **开路/闭路（open-circuit / closed-circuit）**：闭路即电势梯度被约束（换能器作"驱动器"），开路即电势为自由求解自由度（换能器作"接收器"）。开路时反共振频率（antiresonance）被求出，反应电荷为零。
- **极化方向（poling direction）**：由压电材料矩阵方向定义，如 PZT4 圆柱坐标下径向（1 向）极化，需用局部坐标系（`*ORIENTATION`）保证矩阵方向正确。
- **耦合热电分析（coupled thermal-electrical procedure）**：同时求解温度（DOF 11）与电势（DOF 9），电能耗散按 Joule heat fraction 转为热源。
- **压阻效应（piezoresistivity）**：电阻率随应力变化；硅压阻传感器中该效应使灵敏度从 −1.02×10⁻³ mV/kPa 提升至 0.113 mV/kPa（约 100 倍）。
- **全耦合热电结构分析**：压阻膜片用 `Q3D8R`（coupled thermal-electrical-structural）单元，其余区域用 `C3D8R`。

## 命令与 API

| 用途 | keyword / 单元 |
| --- | --- |
| 压电材料定义 | `*PIEZOELECTRIC`（应力分量顺序为 {σ11 σ22 σ33 τ12 τ13 τ23}，与电气惯例不同） |
| 压电单元 | `C3D20E`、`CAX8RE`（轴对称 8 节点带 E 后缀） |
| 热电单元 | `DC3D8E`、`DC3D6E`（一阶 brick/楔形，热电自由度） |
| 热电结构单元 | `Q3D8R`（全耦合热-电-结构） |
| 耦合热电步 | `*COUPLED THERMAL-ELECTRICAL`（可选稳态或瞬态） |
| 电学边界/载荷 | 电势约束用 `*BOUNDARY`（DOF 9）；集中电流、分布电流密度 |
| 电势耦合 | `*EQUATION` 线性约束方程，把电阻端面电势耦合到参考节点（Wheatstone 桥） |
| 完全粘结 | 面基 `*TIE` 约束，压电面作主面 |
| 对流换热 | 膜系数 `*FILM`，随温度变化的 h 用表格输入（film property table） |
| 冷却阶段 | 断电后改用非耦合 `*HEAT TRANSFER` |

## 代码示例

```text
*COUPLED THERMAL-ELECTRICAL
0.1, 100., , 20.        ! 初始步长0.1s, 总时长100s, 最大温升20°C/增量
...
*BOUNDARY
Nset_sink, 11, 11, 29.4 ! 温度自由度(11)设为槽温
Nset_gnd,   9, 9,  0.0  ! 电势自由度(9)接地
*CELOAD / *DLOAD        ! 集中电流 / 分布电流密度
```
- **说明**：保险丝例题的关键输入框架：瞬态热电步用自动时间增量（限制单增量温升 20°C），并以温度变化率 < 0.1°C/s 判定稳态终止；电势 DOF 9、温度 DOF 11 分别约束。

## 参考表

| 例题 | 问题类型 | 单元 | 分析步设置 | 结果要点 |
| --- | --- | --- | --- | --- |
| 压电换能器特征值 | 压电圆柱（PZT4+黄铜端帽）eigenspectrum | 轴对称 4/6/8 节点 + 三维 8/20 节点，低阶用集中质量、高阶用一致质量 | 内表面电势约束为零（开路→反共振频率）；闭路时内外均置零（共振频率） | 粗网格已接近 Mercer et al. (1987) 实验值 |
| 压电梁瞬态 | 层合弯曲换能器（PZT–5H+芯材） | 芯材 46 个 `C3D20`，压电条各 16 个 `C3D20E` | 11 步：制造（1000V→固定端→0V）→开/闭路模态→200V 方波脉冲 0.00265s→开/闭路自由振动 | 第 3 阶频率：闭路 150.9 Hz、开路 154.4 Hz、200V 偏置闭路 181.7 Hz |
| 汽车保险丝 | 锌导体焦耳热熔断 | `DC3D8E` 为主、`DC3D6E` 填角，厚度方向 1 层 | 30A 稳态电流加热至稳态→断电冷却；两段分析 | 电能 100% 转热（Joule heat fraction=1）；膜系数随温度表格化 |
| 压阻传感器 | 硅膜片+4 个 p 掺杂电阻组成 Wheatstone 桥 | 电阻用 `Q3D8R`，其余 `C3D8R`，部件间 `*TIE` | 全耦合热电结构步；膜顶 1000 kPa 压力 + 1 mA 恒定电流，电阻温度 25°C | 输出电压-压力近似线性；压阻效应是灵敏度主因 |

## 常见误区

- **压电矩阵方向搞错**：极化方向依赖局部坐标系，三维"切一片"轴对称模型必须把节点自由度变换到柱坐标并设 `*ORIENTATION`，否则矩阵方向错误。
- **混淆 DOF 编号**：电势是 DOF 9、温度是 DOF 11；约束写错自由度号直接导致错误边界。
- **忽略压阻效应**：小变形下纯几何电阻变化灵敏度仅 ~10⁻³ mV/kPa，漏掉压阻系数会低估传感器灵敏度两个量级。
- **稳态/瞬态混用**：`*COUPLED THERMAL-ELECTRICAL` 一个定义可请求稳态或瞬态，瞬态需指定最大温升控制自动增量。

## 要点速记

1. 压电问题选带 E 后缀单元（`C3D20E` 等），材料用 `*PIEZOELECTRIC` 并核对分量顺序。
2. 开路=电势自由（测输出电压），闭路=电势被约束（驱动结构）；两者频率不同。
3. 热电熔断类问题用 `*COUPLED THERMAL-ELECTRICAL`，冷却段切换为纯 `*HEAT TRANSFER`。
4. 电路连接（如 Wheatstone 桥）用参考节点 + `*EQUATION` 耦合电势自由度实现。
5. 温度相关材料/膜系数一律用表格化定义，避免常数近似误差。

## 关联

- **ch017**：热电耦合的冷却段即热传导问题，与热-应力分析直接衔接。
- **ch015**：电池全耦合热-电化学-结构分析，同属电耦合多物理场。
- **外部概念**：Wheatstone 桥电路、PZT 压电陶瓷、MEMS 压阻传感器标定。
