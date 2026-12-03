# Chapter 015: Materials（2/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating an assembly and a step definition / Applying loads and boundary conditions / Creating the mesh and the job / Postprocessing / Mesh design for large distortions / Techniques for reducing volumetric locking / Related Abaqus examples / Suggested reading / Summary

## 核心要点
本章是 Materials 下半部分：轴对称橡胶支座（hyperelastic）算例的建模收尾与后处理（刚度曲线提取、镜像/扫掠显示）、大畸变网格设计、体积锁死缓解技术。查本章的场景：做超弹性轴对称分析、从 X–Y 数据派生刚度、处理橡胶大变形下的网格畸变与体积锁死。

## 关键概念
- **hybrid elements（CAX4H）**：模拟完全不可压超弹性材料必须使用的杂交单元；完全积分一阶轴对称实体。
- **CAX4I**：incompatible mode 轴对称单元，单层用于钢板以捕捉可能的弯曲。
- **Nlgeom**：超弹性模型默认会大变形，但 Abaqus/Standard 默认不含几何非线性；必须打开 Nlgeom，否则以输入错误终止。
- **对称边界**：对称面上 U2 = 0（或 YSYMM）；轴对称模型径向不需约束——Abaqus 自动阻止径向刚体运动。
- **镜像/扫掠显示**：`View → ODB Display Options → Mirror/Pattern`（需局部坐标系）与 `Sweep/Extrude`（0–270°、45 段）仅是可视化辅助，数值结果仍只对应所分析的部分。
- **体积锁死来源**：粘结线处钢约束橡胶侧向变形 + 不可压约束 → 过约束；畸变单元呈 keystoning 图案、单元间压力应力剧烈波动。

## 命令与 API
- Step：Static, General；time period 1.0，initial increment 0.01；**必须 toggle on Nlgeom**。
- 单元类型：橡胶 CAX4H（一阶杂交），钢板 CAX4I（incompatible mode）。
- 网格种子：水平边 30 单元、橡胶竖直/曲边 14、钢板竖边 1。
- 体积锁死缓解：在 polynomial 应变能势中给压缩系数 D1 非零值。例：由试验数据得到 C10=176051、C01=4332.63 时，设 D1 = 5.E−7 使初始 Poisson's ratio ≈ 0.46（公式见 Hyperelastic Behavior of Rubberlike Materials）。
- 后处理：Results Tree → History Output → 右键 Save As 时用 `swap(XY)` 交换轴；Operate on XY data 运算符 `differentiate(X)`、`combine(X,X)`、乘常数；`Viewport → Viewport Annotation Options → Legend → Show min/max values`。
- Field Output：S 的 Max. Principal 不变量；NE（名义应变）Max/Min. Principal 核对拟合范围。

## 代码示例
```text
X–Y 数据派生流程（Operate on XY data 表达式）：
  "SWAPPED" * 5500                     → FORCEDEF   （力-位移曲线）
  differentiate( "FORCEDEF" )          → STIFF      （刚度曲线）
  differentiate( "SWAPPED"*5500 )      → STIFFNESS  （合并表达式，一步完成）
```
- **说明**：载荷随时间线性增大时，先 swap 时间-位移曲线，再乘总载荷幅值得力-位移曲线，微分即得支座轴向刚度。本例刚度随变形增大近 100%（橡胶非线性 + 形状变化）。

## 常见误区
- **忘记打开 Nlgeom**：超弹性模型在 Standard 中不打开几何非线性会直接以输入错误终止。
- **只按初始形状评估网格质量**：大畸变问题要求网格在分析的每个阶段形状都合理；需凭经验/手算/粗网格预分析预估变形再设计网格。
- **完全不可压模型过约束**：引入小压缩性（D1 非零、ν 接近 0.5）可消除体积锁死且结果几乎不变，但压缩性不能大到影响总体结果。
- **误信锁死区的峰值应力**：畸变 + 锁死单元的积分点最大主应力不可靠；应参考远离畸变区的值（本例锁死区峰值 vs 对称面附近约 88.2 kPa）。
- **核对应变范围**：模型最大名义拉应变约 100%、压应变约 56%，需确认落在超弹性拟合良好的数据范围内。

## 要点速记
1. 超弹性 + Standard：必开 Nlgeom；橡胶用 CAX4H，薄钢板用 CAX4I。
2. 派生曲线三件套：swap(XY) → 乘常数 → differentiate(X)。
3. 单元间压力应力不平滑（关闭平均后波动）是体积锁死的直接证据。
4. 缓解锁死：引入小压缩性 + 局部网格细化双管齐下。
5. 大畸变网格按"变形后的形状"设计，不是按初始形状。
6. 稳定性警告提示超弹性模型不适用于目标应变范围，须换模型或补数据。

## 关联
- **ch014**：Materials 上半部分——塑性定义、超弹性试验数据拟合、单元选择总表。
- **ch006**：连续体单元的 incompatible mode、hybrid 概念。
- **ch024**：Visualization 模块的 X–Y 曲线操作与云图定制细节。
- **外部概念**：Mooney-Rivlin 参数 D1、体积锁死、keystoning 畸变。
