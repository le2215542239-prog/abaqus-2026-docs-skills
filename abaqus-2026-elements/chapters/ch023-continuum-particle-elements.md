# Chapter 023: Particle Elements / Continuum Particle Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Continuum Particle Elements、Continuum Particle Element Library

## 核心要点
连续粒子单元 PC3D 用光滑粒子流体动力学（SPH）公式模拟极端变形：自由液面流动、结构粉碎/碎裂。仅 Abaqus/Explicit 可用。查本章确认单元定义方式与输出约定。

## 关键概念
- **PC3D**：1 节点连续粒子单元。单元以节点（粒子）为中心，从"影响球"内的所有粒子接收贡献；影响球半径即**光滑长度（smoothing length）**。
- **SPH 特性**：每个增量步重新确定粒子连接关系，无固定节点连接，因此不存在单元畸变，允许极高应变梯度。
- **建模方式**：节点像质量单元一样定义，可像常规六面体网格一样在空间布置；典型 SPH 网格是与几何贴合的均匀间距粒子点阵，表面与内部节点都用 PC3D。
- **自由度**：1, 2, 3（仅平动，无转动自由度）。

## 命令与 API
- 单元类型：`PC3D`（1-node continuum particle，应力/位移单元）
- 激活自由度：1, 2, 3
- 节点坐标：X, Y, Z；节点数：1
- 截面：`*SOLID SECTION`；可通过 section 赋予局部坐标系（orientation），大位移下局部系随动，输出即在局部系中
- 载荷：仅重力载荷可用（指定方向、加速度幅值）
- 输出：应力、应变及其他张量均可输出；注意张量分量顺序与 VUMAT 用户子程序中的顺序**不同**

## 参考表

| 属性 | PD3D（ch022） | PC3D |
| --- | --- | --- |
| 方法 | DEM | SPH |
| 节点数 | 1 | 1 |
| 自由度 | 1–6 | 1–3 |
| 介质 | 不连续颗粒 | 连续介质极端变形 |
| 张量输出 | 无 | 有（应力/应变） |

## 常见误区
- **把 PC3D 当颗粒**：PC3D 是连续介质粒子（SPH），颗粒物料用 PD3D。
- **张量分量顺序照抄 VUMAT**：PC3D 输出分量顺序与 VUMAT 不一致，后处理时注意核对。

## 要点速记
1. 极端变形（飞溅、破碎）用 PC3D/SPH，避免网格畸变。
2. 粒子网格宜均匀布置并贴合几何。
3. 分布载荷只有重力可用。
4. 需要局部输出方向时在 section 中定义 orientation。

## 关联
- **ch022**：离散粒子单元 PD3D（DEM）。
- **外部概念**：Smoothed Particle Hydrodynamics（SPH 方法）、State storage。
