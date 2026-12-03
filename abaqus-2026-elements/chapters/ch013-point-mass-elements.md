# Chapter 013: Inertial, Rigid, and Capacitance Elements / Point Mass Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Point Masses、Mass Element Library

## 核心要点
点质量单元在节点处引入集中质量（各向同性或各向异性），关联该节点的三个平动自由度。还需要转动惯量时（如表示刚体）用 `ROTARYI`（见 ch014）。

## 关键概念
- **`MASS` 单元**：单节点点质量；Active DOF 1,2,3；无附加变量；两产品均可用。
- **指定质量而非重量**：输入质量幅值（不是重量），必须关联到模型区域。
- **各向异性质量**：给三个主值与主方向；未给主方向时取全局轴。大位移分析中，若所连节点的转动 DOF 激活（节点连有梁、常规壳、转动惯量单元或刚体），各向异性质量的局部轴随节点转动。可对各向异性质量施加质量比例载荷（如重力）；阻尼与质量缩放同样适用。
- **显式质量矩阵**（Standard）：需自定义对角/非对角质量矩阵项时用 User-Defined Elements。
- **Nonstructural mass**：将刚度可忽略的特征质量抹到相邻区域（总质量/单位体积/单位面积/单位长度四种形式），是点质量之外的便捷替代。

## 单元库
| 单元 | 说明 | Active DOF |
| --- | --- | --- |
| `MASS` | 点质量（Standard、Explicit、CAE） | 1,2,3 |

## 命令与 API
- `*MASS`：定义点质量（input file keyword）。
- 阻尼（Standard）：可为直接积分动态分析与支持非对角阻尼的模态分析定义 mass proportional damping；为不支持非对角阻尼的模态分析定义 composite damping——两者可同时定义，仅与当前分析过程匹配者生效。Explicit：可定义 mass proportional damping。
- 载荷：`*DLOAD`（质量比例载荷如重力）。

## 常见误区
- **输入重量当质量**：keyword 要的是质量，重量须先除以 g。
- **忘记关联区域**：质量必须关联到模型区域（element set）。
- **用点质量模拟需要转动惯量的刚体**：平动质量不含转动惯量，改用/加用 `ROTARYI`。

## 要点速记
1. 集中质量用 `MASS`（DOF 1-3）；转动惯量用 `ROTARYI`（DOF 4-6）。
2. 分布的"死重"用 nonstructural mass 而不是大量点质量。
3. 各向异性质量给主值+主方向；节点转动激活时局部轴随转。
4. 模态分析阻尼：支持非对角用 mass proportional，否则 composite。

## 关联
- **ch014**：`ROTARYI` 转动惯量单元。
- **ch015**：刚体单元（刚体质量/惯量自动来自截面与密度）。
- **外部概念**：Nonstructural Mass Definition、User-Defined Elements（显式质量矩阵）、Material Damping。
