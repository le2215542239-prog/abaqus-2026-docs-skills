# Chapter 020: Connector Elements / Connection-Type Library（2/2）

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SLIPRING、SLOT、TRANSLATOR、UJOINT、UNIVERSAL、WELD

## 核心要点
连接类型库第二块：SLIPRING～WELD。重点是 SLIPRING 带/缆材料流建模与摩擦（安全带、滑轮系统），以及 UJOINT 万向节摩擦参数化。

## 关键概念与逐条说明
- **SLIPRING**（复杂）：无运动学约束；模拟两节点间带/缆材料的流动与拉伸（安全带、滑轮、张紧缆）。激活两节点的材料流自由度 10。
  - 分量：u1 为带拉伸（stretch 变化）；u2 为经过节点 b 的材料流；第三个分量（流入 a 的材料流）仅用于输出。
  - 参考长度按增量更新：Δl_ref = l_ref_prev − Δflow_a + Δflow_b（流入 a 为正、流出 b 为正）；应变 = (l − l_ref)/l_ref；可通过 connector constitutive reference 指定初始应变。
  - 摩擦：相邻两段张力比遵循 Euler-Eytelwein 毛细公式 T2 = T1·exp(μθ)，θ 为包角；摩擦力 CSF2 为两张力之差；压缩时无摩擦。接触力报告为 CNF2。
  - 包角 θ：Explicit 默认由节点坐标自动算（0～π）；Standard 默认取 0，可在 section 定义中指定或请求自动计算（用增量开始时的坐标）。
  - 限制：最多 2 个 SLIPRING 共享同一节点；Explicit 中两节点距离默认不得小于初始距离的 1/100（可用分量 1 的 connector stop 下限覆盖）；Standard 中 stick 刚度与带弹性刚度之比应 < 1000，否则收敛困难/反向滑移，可增大 slip tolerance。
- **SLOT**（基本平移）：约束 b 停留在由 a 的局部 1-方向与 b 初始位置定义的槽线上（垂直槽线方向固定）；1 个可用平移分量 u1（沿槽线）。预定义摩擦 CSF1 为沿槽的摩擦力（可选内接触力参数）。3D 中 b 不能沿法向移动；若需法向自由改用 SLIDE-PLANE。orientation a 必需、b 忽略。与 REVOLUTE 或 ALIGN 组合时摩擦按 CYLINDRICAL/TRANSLATOR 计算。
- **TRANSLATOR**（组合）：SLOT + ALIGN，沿槽平移且两节点局部方向对齐（1 个可用平移分量）。预定义摩擦 CSF1（可选 μ 相关、L 等参数）。
- **UJOINT**（组合）：JOIN + UNIVERSAL，位置重合 + 绕十字轴两方向的两个自由转动（可用分量 θ4、θ6）。不可用于 2D/轴对称。
  - 摩擦：视为十字轴四端的 4 个铰链摩擦叠加，输出绕局部 1、3 方向的摩擦力矩 CSM1/CSM3。必需参数：销平均半径、十字臂特征长度；可选内接触力矩等。缩放因子 α/β 由 Abaqus 按轴细长比自动选取（刚性体→Timoshenko 梁→Euler-Bernoulli 梁插值）。
  - 输出力矩在 b 点施加约束；解释输出时 b 应位于十字中心。
- **UNIVERSAL**（基本转动）：约束"局部方向 e1_b 垂直于 e1_a"（等价 Cardan 第二角为 0）；2 个可用转动分量（第 1、3 Cardan 角）。初始不满足约束时固定初始 Cardan 角。不可用于 2D/轴对称。单独使用无预定义摩擦（与 JOIN 组合时按 UJOINT）。
- **WELD**（组合）：JOIN + ALIGN，两节点完全固接（全约束），无可用分量；orientation 两端均可选。

## 参考表

| 类型 | 类别 | 约束 | 可用分量 | 摩擦 |
| --- | --- | --- | --- | --- |
| SLIPRING | 复杂 | 无 | 拉伸 + 材料流 ×2 | 毛细公式 exp(μθ)，CSF2 |
| SLOT | 基本平移 | 垂直槽线 2 方向 | u1 沿槽 | CSF1 |
| TRANSLATOR | 组合 | SLOT + ALIGN | u1 | CSF1 |
| UJOINT | 组合 | JOIN + UNIVERSAL | θ4, θ6 | CSM1, CSM3（4 铰链叠加） |
| UNIVERSAL | 基本转动 | 轴垂直约束 | 2 个 Cardan 角 | 无（单独） |
| WELD | 组合 | JOIN + ALIGN | 无 | 无 |

## 常见误区
- **SLIPRING 中忘记约束自由度 10**：材料流自由度必须通过其他 SLIPRING/RETRACTOR 或边界条件闭合，否则奇异。
- **Standard 中 SLIPRING 包角取默认 0**：含摩擦时包角为零等于无摩擦增益；需显式指定或启用自动计算。
- **Standard 中对 SLIPRING 指定 connector motion/载荷**：不支持（见 ch017）。
- **UJOINT 摩擦漏给几何参数**：销半径与十字臂长为必需，缺失则摩擦无法正确缩放。

## 要点速记
1. 安全带/滑轮系统：SLIPRING 连成链，端部用 RETRACTOR/FLOW-CONVERTER 收放。
2. 带摩擦的 SLIPRING 必须核对包角来源（Standard 默认 0）。
3. 万向节用 UJOINT；只要转动约束用 UNIVERSAL。
4. 滑槽+防转用 TRANSLATOR；滑槽+自由转用 SLOT+REVOLUTE（即 CYLINDRICAL）。
5. 全固接用 WELD（等价 JOIN+ALIGN）。

## 关联
- **ch019**：类型库第一块（ACCELEROMETER～SLIDE-PLANE）。
- **ch018**：类型组合规则。
- **ch021**：stop/lock、摩擦、失效行为细节。
- **外部概念**：Seat belt analysis（安全带卷收器建模示例）。
