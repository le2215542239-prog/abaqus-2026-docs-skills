# Chapter 006: Analysis Tests / Steady-state transport analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Steady-state transport analysis、Steady-state spinning of a disk in contact with a foundation

## 核心要点
本章验证 steady-state transport（稳态滚动）分析：轮胎类结构在移动地面上的自由滚动角速度、摩擦效应、旋转可变形体与刚性体接触。查"轮胎/滚动接触建模流程、与 Faria(1989) 参考解的误差水平"时用本章。

## 关键概念
- **Steady-state transport analysis**：稳态滚动分析，把滚动接触问题从瞬态 Lagrangian 转为稳态参考系求解，大幅降低成本；要求用 symmetric model generation 由轴对称截面旋转生成三维网格以定义材料流动的 streamlines。
- **Symmetric model generation**：轴对称截面（CAX 单元）旋转成三维模型（CAX4RH→C3D8RH 等）；先生成二维模型做 datacheck 写 restart 文件，再读 restart 生成三维模型。
- **Free rolling angular velocity**：滚动阻力为零时的角速度，是本 benchmark 的核心对比量。
- **Cornering vs straight-line rolling**：大转弯半径（如 R=100）近似直线滚动。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Steady-state transport analysis（摩擦效应系列测试）
- **考核对象**：不同几何（内半径 0.2/1.0/1.7）、接触压力（刚面压入 0.05/0.1）、摩擦系数（0.02/0.2）、材料（线弹性 E=800、ν=0.3 与不可压缩超弹性 C10=80、C01=20）和单元类型下，环（外半径 2.0）的自由滚动角速度；与 Faria(1989) 数值解对比。
- **模型设置**：第一步 static 分析压入刚面建立接触压力（此步摩擦系数保持 0）；第二步 steady-state transport 施加坡面速度（直线 v=2.0 或转弯 ω=0.02）与旋转角速度，摩擦系数 ramp 到终值。一阶单元：周向 34 × 径向 5；二阶与圆柱单元：18 × 3；轴向 1 单元。单元组合：CAX4H/CAX4RH/CAX8H/CAX8R/CAX4I/CAX3H → C3D8H/C3D8RH/C3D20/C3D20R/C3D8I/C3D6H，另有 CCL12H 圆柱单元。
- **误差水平**：多数工况与参考解差 0.01%–1.5%；例外：超弹性 + 薄壁（内半径 1.7）工况差 2.53%，高压入（0.10）薄壁工况差 9.95%——薄壁大变形工况精度下降明显。
- **附加验证**：旋转刚性体接触可变形环的内表面（轮胎-轮辋，无参考解）与外表面（转鼓，R=1000 大半径恢复直线滚动）；齿轮状厚圆柱（外半径 8.5，15° 扇形旋转成模）与瞬态 Lagrangian 分析对比；含内压预载与粘性超弹性的 3D 扇形预载模型。

### Steady-state spinning of a disk（粘弹性盘自旋）
- **考核对象**：无摩擦平面上恒角速度自旋的盘（纯自旋不平移，忽略惯性）。
- **模型设置**：内径 1、外径 2；不可压缩超弹性 + 粘弹性（瞬态模量 100/25、剪切松弛系数 0.2、松弛时间 0.1 s）；轴向平面应变约束；轴对称截面用 CAX4RH；内缘经 kinematic coupling 接轴心参考节点以施加运动；datacheck 写 restart → symmetric model generation 旋转成 C3D8RH 三维模型；非轴对称刚性地基在三维模型中定义为 rigid surface；附 CCL12 圆柱单元模型；参考解用全周向加密的 Lagrangian 分析。

## 常见误区
- **直接建三维模型做稳态滚动**：稳态输送要求由轴对称截面经 symmetric model generation 生成三维网格，否则无法定义 streamlines。
- **接触压力步带摩擦**：建立接触压力的静态步应保持摩擦系数为 0，摩擦在稳态输送步中 ramp 上去。
- **薄壁大压入工况轻信结果**：超弹性薄壁 + 大压入组合误差可达 ~10%，需加密网格或换单元确认。

## 要点速记
1. 滚动接触成本敏感时用 steady-state transport 替代瞬态 Lagrangian。
2. 建模两阶段：二维轴对称 datacheck + restart → symmetric model generation 生成三维。
3. 刚面压入步关摩擦，滚动步再 ramp 摩擦系数。
4. 自由滚动角速度典型误差 <1.5%，薄壁大变形工况警惕 10% 级误差。
5. 直线滚动可用大转弯半径（R≫）的 cornering 工况近似。

## 关联
- **ch004**：旋转/摩擦接触动力 benchmark（带传动、制动）。
- **ch025**：超弹性/粘弹性材料模型细节。
- **外部概念**：tire modeling（Faria 1989 博士论文）；Eulerian-Lagrangian 滚动描述。
