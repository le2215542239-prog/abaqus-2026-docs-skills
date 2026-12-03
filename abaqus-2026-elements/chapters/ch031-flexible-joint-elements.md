# Chapter 031: Special-Purpose Elements / Flexible Joint Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Flexible Joint Element、Flexible Joint Element Library

## 核心要点
JOINTC 是 Abaqus/Standard 中模拟两个几何上（几乎）重合节点之间带内部刚度和/或阻尼的柔性连接的单元，允许第二节点相对第一节点小幅平动与转动；典型应用如汽车悬架橡胶衬套。需要柔性衬套式连接建模时查本章。

## 关键概念
- **JOINTC**：柔性节点相互作用单元，两节点，自由度 1–6（三平动 + 三转动），Abaqus/Standard 专用。
- **局部轴系**：单元第一节点的转动定义局部坐标系的转动。
- **内部刚度/阻尼**：节点间相互作用由所涉及自由度上的刚度与阻尼行为定义，而非几何坐标。

## 命令与 API
- 输入文件 keyword：`*JOINT`（见其他指南）。
- 单元属性：无必需节点坐标（节点无需定义坐标，单元作用通过自由度指定）；无 element-based loading；无附加解变量。
- 输出：力/力矩对应的相对位移与相对转角通过请求相应 "strain" 输出获得。

## 单元库速查
| 项目 | 内容 |
|---|---|
| 单元类型 | JOINTC（joint interaction element） |
| 自由度 | 1, 2, 3, 4, 5, 6 |
| 节点数 | 2 |
| 求解器 | Abaqus/Standard |
| 附加解变量 | 无 |
| 单元载荷 | 无 |

## 常见误区
- **用 JOINTC 模拟纯铰接**：只有一/两根转轴且无相对位移的连接（如铰链、万向节），用 REVOLUTE 或 UNIVERSAL 类型 MPC 更合适。
- **忽视 connector 替代方案**：连接行为（含非线性、阻尼、失效）更复杂时，应优先考虑 connector 单元（见 Connector Elements 章节），JOINTC 只覆盖柔性刚度/阻尼场景。
- **给节点赋坐标纠结**：JOINTC 节点不需要坐标，靠自由度关联定义作用，不必为几何重合问题烦恼。

## 要点速记
1. 橡胶衬套类带刚度/阻尼的小相对运动连接，首选 JOINTC。
2. 纯转动铰接改用 REVOLUTE/UNIVERSAL MPC。
3. 需要弹塑性、损伤等丰富本构时改用 connector 单元。
4. JOINTC 是 Standard 专用，Explicit 中不可用。
5. 相对运动结果通过 "strain" 类输出变量读取。

## 关联
- **ch029 Elastic-Plastic Joints**：JOINT2D/JOINT3D，小转动但含塑性的节点单元；大转动无塑性时用本章 JOINTC。
- **ch017–ch021 Connector Elements**：功能更强的连接建模框架。
- **外部概念**：General Multi-Point Constraints（REVOLUTE、UNIVERSAL MPC）、橡胶衬套动力学。
