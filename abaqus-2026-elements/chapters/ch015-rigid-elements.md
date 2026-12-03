# Chapter 015: Inertial, Rigid, and Capacitance Elements / Rigid Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rigid Elements、Rigid Element Library

## 核心要点
刚性单元用于定义完全不变形的刚体区域，必须隶属于某个刚体定义（Rigid Body），常用于接触主面、Aqua 载荷传递与刚体运动建模。查本章可获得各刚性单元的节点数、自由度、法向定义与载荷类型。

## 关键概念
- **R2D2**：2 节点二维刚性线单元，用于平面应力/平面应变；自由度 1, 2（副），主自由度在刚体参考节点为 1, 2, 6。
- **RAX2**：2 节点轴对称刚性连杆；坐标用 r, z。
- **RB2D2 / RB3D2**：2 节点刚性梁（S 表示 Abaqus/Standard）；RB2D2 副自由度 1, 2, 6；RB3D2 副自由度 1–6。常用于海洋结构传递 Abaqus/Aqua 载荷，或作为变形体节点间的刚性连杆。
- **R3D3 / R3D4**：3 节点三角形 / 4 节点双线性四边形三维刚性面片；副自由度 1, 2, 3。
- **SPOS / SNEG 面**：正外法向一侧为 SPOS，另一侧为 SNEG；接触主面的法向决定接触检测方向。
- **法向定义**：二维单元为节点 1→2 方向逆时针旋转 90°；R3D3/R3D4 按节点连接顺序右手定则；RB3D2 无唯一法向。
- **质量分布**：Abaqus/Standard 中刚性单元不提供质量，需用点质量与转动惯量单元补充；Abaqus/Explicit 可指定密度与厚度/截面积，自动计算质量与转动惯量。

## 命令与 API
- 截面属性（仅 Explicit）：R2D2/RB2D2/RB3D2 可给 `cross-sectional area`；RAX2/R3D3/R3D4 可给 `thickness`（Standard 不支持）。用于体力（力/体积单位）与总质量计算。
- **Offset（仅 Explicit）**：以厚度分数定义中面到参考面的偏置，+0.5 顶面为参考面，−0.5 底面，默认 0。只影响接触对处理；质量/惯量按零偏置计算。
- 坐标要求：R2D2/RB2D2 需 X, Y；RAX2 需 r, z；R3D3/R3D4/RB3D2 需 X, Y, Z。
- 分布载荷（`*DLOAD`）：
  - R2D2：BX, BY, BXNU, BYNU, CORIO, P(E)；CENT/PNU 不支持。
  - RAX2：BR, BZ, BRNU, BZNU, P, TRSHR, TRVEC；CENT/HP/PNU/TRSHRNU/TRVECNU 不支持。
  - R3D3/R3D4：BX, BY, BZ, BXNU/BYNU/BZNU, CORIO, P, TRSHR, TRVEC；CENT/HP/PNU 不支持。
  - RB 系列还有流体/风载荷（FD1/FD2/FDT/FI/FI1/FI2/PB/WDD/WD1/WD2，Aqua 类，Standard 不支持）。
- 面基载荷（`*DSLOAD`，仅 RAX2/R3D3/R3D4）：HP, P, PNU, TRSHR, TRSHRNU, TRVEC, TRVECNU；压力正方向与面法向相反。

## 参考表

| 单元 | 节点 | 类型 | 副自由度 | 坐标 |
| --- | --- | --- | --- | --- |
| R2D2 | 2 | 二维刚性线（平面应力/应变） | 1, 2 | X, Y |
| RAX2 | 2 | 轴对称刚性连杆 | 1, 2 | r, z |
| RB2D2 | 2 | 二维刚性梁 | 1, 2, 6 | X, Y |
| R3D3 | 3 | 三维三角刚性面片 | 1, 2, 3 | X, Y, Z |
| R3D4 | 4 | 三维双线性四边形面片 | 1, 2, 3 | X, Y, Z |
| RB3D2 | 2 | 三维刚性梁 | 1–6 | X, Y, Z |

主自由度均在刚体参考节点：2D 为 1, 2, 6；3D 为 1–6。无附加求解变量。

## 常见误区
- **在 Standard 中指望刚性单元自带质量**：Standard 不计刚性单元质量，必须另加 MASS/ROTARYI 单元。
- **忽略主面法向**：接触主面外法向错误会导致接触检测失效。
- **给 RB3D2 套用法向规则**：RB3D2 无唯一法向定义。

## 要点速记
1. 刚性单元必须挂在刚体定义下，不能单独存在。
2. 显式分析记得给密度与厚度/截面积，否则刚体无质量。
3. 接触主面建模先核对 SPOS 法向方向。
4. 海洋结构刚性传力用 RB2D2/RB3D2。
5. Standard 中的质量用 Point Mass + Rotary Inertia 补充。

## 关联
- **ch013**：点质量单元，补充 Standard 刚体质量。
- **ch014**：转动惯量单元，补充刚体惯量。
- **外部概念**：Rigid Body Definition、接触对主面定义、Abaqus/Aqua 载荷。
