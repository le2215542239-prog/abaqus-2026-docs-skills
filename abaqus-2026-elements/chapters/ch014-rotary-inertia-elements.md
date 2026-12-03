# Chapter 014: Inertial, Rigid, and Capacitance Elements / Rotary Inertia Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rotary Inertia、Rotary Inertia Element Library

## 核心要点
`ROTARYI` 单元在节点处引入转动惯量，关联三个转动自由度（4,5,6）。节点被假设为物体的质心，因此只需二阶惯性矩；若节点属于刚体，节点与刚体质心之间的偏移会被自动计入。

## 关键概念
- **惯性张量**：全局坐标系下全部 6 个分量——I11、I22、I33、I12、I13、I23（关于全局系的惯量矩/惯量积）；张量必须**半正定**。
- **单位**：ML²（质量×长度²）；必须关联到模型区域。
- **局部方向**：可选引用 local orientation 定义惯量分量所用的局部轴。不给 orientation 时：单元定义在 part/part instance 内→按局部 part 轴；不在 part 内→按全局轴。
- **质心假设**：节点=质心，只输入二阶矩；刚体成员节点的偏移自动核算。

## 单元库
| 单元 | 说明 | Active DOF |
| --- | --- | --- |
| `ROTARYI` | 点转动惯量（Standard、Explicit、CAE） | 4,5,6 |

- 无附加变量；单节点单元；节点坐标 X,Y,Z。

## 命令与 API
- `*ROTARY INERTIA`：定义转动惯量（input file keyword）。
- 载荷：`*DLOAD`。

## 常见误区
- **惯性张量非半正定**：输入会被拒绝/导致错误；检查主值非负。
- **坐标系搞错**：未给 orientation 时，part 内外默认参照不同（part 轴 vs 全局轴），跨 part 复制输入易出错。
- **还需要平动质量却只给 ROTARYI**：`ROTARYI` 只管转动 DOF；平动质量另用 `MASS`（ch013）。

## 要点速记
1. `MASS`（DOF 1-3）+ `ROTARYI`（DOF 4-6）合起来才能完整表示一个集中刚体惯量。
2. 节点按质心处理；刚体节点偏移自动计入。
3. 6 分量 I11、I22、I33、I12、I13、I23，单位 ML²，半正定。

## 关联
- **ch013**：`MASS` 点质量单元。
- **ch015**：刚体单元（刚体惯量也可由截面+密度自动计算）。
- **外部概念**：Orientations、Assembly Definition。
