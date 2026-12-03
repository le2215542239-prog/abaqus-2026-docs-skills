# Chapter 18: Heat Transfer and Thermal-Stress Analyses and Particle Methods / Particle methods

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Mixing of granular media in a drum mixer；Particle cluster drop

## 核心要点

本章演示 DEM（discrete element method，离散元法）颗粒仿真：滚筒混合机中颗粒的非黏着/黏着混合，以及用颗粒簇（particle clustering）描述非球形砾石的跌落堆积。做颗粒物料混合、输送、堆积类问题时查阅。

## 关键概念

- **PD3D 单元**：DEM 颗粒单元，颗粒本身为刚性球；颗粒间接触刚度单独指定以逼近 Hertz 解。
- **Hertz 接触**：两弹性球接触的力-逼近量（force vs. overclosure）非线性关系；在 Abaqus 中以 tabular 型 pressure-overclosure 接触面行为输入（颗粒接触面积取 1）。也可用 linear 型近似刚度 K，最大压入量取颗粒半径的 0.05–1.0% 来估算。
- **JKR 黏着接触（Johnson-Kendall-Roberts）**：以单位面积表面能 Γ 指定黏着强度；Γ=50 J/m² 时颗粒黏聚；Γ=0 退化为非黏着 Hertz 接触。
- **Froude 数**：Fr = ω²R/g，表征滚筒内颗粒翻滚/瀑落倾向；混合操作推荐 0.001–0.1，本例转速约 0.25 rev/s 对应 Fr=0.068。
- **重力沉降步（gravity settling）**：DEM 标准开局——颗粒阵列先在 0.5 s 哑步中仅受重力自由落体压实，再进入正式混合步；这部分是 DEM 固有的额外开销。
- **颗粒簇（particle clustering）**：用重叠小球拼出非球形（如长圆形）颗粒；簇的质量/惯量必须直接按原始几何给定，不能由单个球叠加计算（重叠会导致错误值）。
- **质量比例阻尼**：用于压低 DEM 分析噪声。

## 命令与 API

| 用途 | keyword / 设置 |
| --- | --- |
| DEM 颗粒 | `PD3D` 单元（球形刚性颗粒，本例半径 5/6 mm，共 8556+12478 个） |
| 接触刚度 | `*SURFACE BEHAVIOR`：tabular 型 pressure-overclosure（Hertz 表格）或 linear 型（近似 K） |
| 黏着接触 | JKR 模型，表面能参数 Γ（J/m²） |
| 滚筒刚体 | 壳网格 + `*RIGID BODY` 指派参考点 |
| 旋转驱动 | `CARDAN` 连接类型 connector 单元 + velocity 型 connector motion（幅值曲线），自由端 encastre |
| 重力 | 整体 gravity load，z 向 −9800 mm/s² |
| 阻尼 | mass proportional damping |
| 簇质量/惯量 | 按原始几何（圆柱+两半球）解析式直接赋值 |

## 代码示例

```text
*CONNECTOR SECTION, ELSET=DrumSpin
CARDAN,
*CONNECTOR MOTION, TYPE=VELOCITY
..., <amplitude>   ! 绕筒轴分量给转速，其余两分量固定
*SURFACE BEHAVIOR, PRESSURE-OVERCLOSURE=TABULAR
<F1>, <δ1>         ! Hertz 力-过闭合表格（按粒径组合分别给）
...
*DLOAD
, GRAV, 9800., 0., 0., -1.
```
- **说明**：滚筒用 CARDAN connector 施加转速；颗粒-颗粒 Hertz 接触以 tabular pressure-overclosure 给出（不同粒径组合用不同表）。第一分析步仅重力沉降 0.5 s，总时长 5.5 s。

## 参考表

| 算例 | 问题类型 | 关键参数 | 结果要点 |
| --- | --- | --- | --- |
| 滚筒混合（石灰石） | 非黏着 DEM 混合 | 筒长 760 mm、内径 600 mm、倾角 30°、5 块挡板；颗粒 μ=0.35，颗粒-筒壁 μ=0.3 | 颗粒翻滚瀑落，混合充分；可统计能量输入-时间曲线 |
| 滚筒混合（聚乙烯） | 黏着 DEM 混合 | JKR 黏着 Γ=50 J/m²（对照 Γ=0） | 黏着显著降低混合程度，翻滚/瀑落消失 |
| 砾石簇跌落 | 非球形颗粒堆积 | 长圆形 40×20 mm，簇重叠球拼接；质量惯量按解析式直接给定 | 不规则形状互锁影响散体宏观行为 |

## 常见误区

- **接触刚度盲目取大**：刚度越大所需稳定时间增量越小，成本剧增；慢速混合（低 Fr）可用较低刚度换取更大增量而精度仍合理。
- **簇质量按球叠加**：重叠颗粒直接求和会得到错误质量与惯量，必须按目标几何解析计算后显式指定。
- **跳过沉降步直接加载**：颗粒初始非平衡位形会产生剧烈冲击噪声，先重力沉降是 DEM 标准做法。
- **误认 PD3D 可变形**：PD3D 颗粒为刚性，材料 E、ν 只用于推导接触刚度（Hertz 参数）。

## 要点速记

1. DEM 分析先跑重力沉降哑步，再施加工艺载荷。
2. 颗粒接触用 Hertz 表格或近似线性刚度；刚度大小直接决定时间增量。
3. 黏着颗粒用 JKR 模型，Γ 控制黏聚强度，Γ=0 回到 Hertz。
4. 滚筒混合工况用 Froude 数核对转速合理性（0.001–0.1）。
5. 非球形颗粒用 clustering，质量/惯量按原始几何显式给定。
6. 刚体容器 + connector 单元是施加旋转/驱动运动的简洁方式。

## 关联

- **ch008**：动力/冲击类分析（Explicit 框架与 DEM 同属显式求解）。
- **ch010**：Eulerian 分析，同属非传统离散介质建模。
- **外部概念**：Hertz 接触理论、JKR/DMT 黏着模型、散体力学、Froude 相似准则。
