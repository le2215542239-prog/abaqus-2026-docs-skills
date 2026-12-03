# Chapter 017: Contact（1/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact capabilities in Abaqus / Defining surfaces / Behavior normal to the surfaces / Sliding of the surfaces / Friction models / Other contact interaction options / Surface-based constraints / Contact interactions / Secondary and main surfaces / Contact discretization / Small and finite sliding / Element selection / Contact algorithm / Modeling issues for rigid surfaces in Abaqus/Standard / Simulation of the forming of a channel / Preprocessing / Job monitoring / Troubleshooting Abaqus/Standard contact analyses / Postprocessing / General contact in Abaqus/Standard / Simulation of the shearing of a lap joint / Preprocessing (lap) / Postprocessing (lap) / Defining contact in Abaqus/Explicit / Correct surface definitions

## 核心要点
本章是 Contact 上半部分：接触算法体系（contact pair vs general contact）、面定义规则、法向/切向行为、主从面与离散化、Standard 接触算法与诊断、Explicit 接触公式（kinematic/penalty、balanced main-secondary），含成形槽钢与搭接剪切两个算例。查本章的场景：定义接触、选主从面、诊断 Standard 接触收敛问题。

## 关键概念
- **contact pair vs general contact**：pair 需显式配对面；general contact 用自动生成的全包含面，定义高度自动化。Standard 两者皆可（pair 往往更高效）；Explicit 只有 surface-based。
- **hard contact**：默认法向行为——clearance=0 时施加约束、接触压力无限值不传拉力，压力变零/负即分离。
- **Coulomb friction**：默认摩擦系数 0；临界剪应力 = μ·接触压力，低于则不滑。默认 penalty friction 带允许"elastic slip"以平滑 stick/slip 切换。
- **secondary / main surface**：Standard 的 pair 是纯主从算法——从面节点不可穿透主面，主面却可在从面节点间穿透；rigid surface 永远做主面。
- **node-to-surface vs surface-to-surface discretization**：general contact 只用 surface-to-surface；pair 可两者。
- **small vs finite sliding**：默认 finite-sliding（持续跟踪主面接触段）；small-sliding（仅 pair）在分析开始时建立从节点-主面段关系并保持不变，更高效；判据：滑移量小于单元面特征长度的小份额。
- **severe discontinuity iteration**：Standard 中接触状态发生变化的迭代；增量内迭代 = severe discontinuity + equilibrium 迭代之和。
- **tie constraint**：把从面节点永久绑到主面最近点，适合不同网格间快速过渡；按未变形构型确定绑定，大距离调整会畸变单元。

## 命令与 API
- 面定义：实体单元选 region；结构/刚体单元用 single-sided（SPOS/SNEG 按单元正法向）、double-sided（仅三维壳/膜/表面/刚体单元；Standard 默认公式不支持）、edge-based、node-based 四种。
- 接触属性：interaction 必须引用 contact property（含 pressure-clearance 关系与摩擦），如同单元引用单元属性。
- Standard 诊断：Visualization → Job Diagnostics → Contact 页查看 severe discontinuity iteration 中状态改变的从节点；打开 Highlight selections in viewport 定位。
- 接触输出变量：PEEQ（积分等效塑性应变）/ PEMAG（非积分，比例加载时二者相等）；RF1/RF2 反力（刚体参考点 NSET）；ALLSD（稳定化耗散能）对比 ALLIE 验证稳定化不影响物理。
- 法线检查：datacheck 分析 + Visualization 中 Common Plot Options → Normals 绘制面/单元法向。

## 代码示例
```text
Explicit 接触约束执行：
- general contact  → penalty 法：搜索 node-into-face 与 edge-into-edge 穿透，
  罚刚度自动选择，兼顾时间增量影响最小与穿透不显著
- contact pair     → 默认 kinematic：predictor/corrector，先假设无接触，
  增量末发现 overclosure 则修正加速度
- 权重：balanced main-secondary = 正反两趟主从加权平均，穿透最小、更精确；
  general contact 尽可能用 balanced；node-based 面只能做纯从面
```
- **说明**：Explicit 接触三要素 = constraint enforcement method + contact surface weighting + sliding formulation。

## 常见误区
- **刚性面太小**：从节点滑出边缘"fall behind"主面导致不收敛——应延伸刚性面或周边加拐角；刚面法向必须指向变形体，否则全部严重过闭合。
- **变形网格粗于刚性面特征**：10 mm 特征配 20 mm 单元，刚性特征直接穿透。
- **二阶单元做从面（node-to-surface）**：常压力下一致节点力符号混乱；Standard 自动给三维二阶砖/楔从面加 midface node；复杂网格接触用 C3D10M（修正二阶四面体），普通 C3D10 角节点接触力为零。
- **Standard 中盲目加摩擦**：stick/slip 不连续易致不收敛；只在显著影响响应时加，出问题先去摩擦重跑。
- **面定义不完整/有缝**：Explicit 不自动延伸面，节点会从边缘滑落或从背面穿入；双节点（imported mesh）会形成隐性 seam——画 free edges 检查；建议接触面覆盖整个接触体。
- **高扭曲面**：相邻 facet 法向差 >20° 触发警告并切换到更贵的搜索算法；变形面默认每 20 增量检查一次，可改频率与阈值。
- **忽视 ALLSD**：接触稳定化能量应远小于 ALLIE，否则物理被改变。

## 要点速记
1. 先 datacheck + 画法线，再跑接触分析。
2. 刚性面：做主面、要够大、要光滑（解析刚面用 fillet radius；离散刚面靠加密；Explicit 刚体单元不光滑）。
3. chattering（同一从节点反复 severe discontinuity）→ 局部加密网格或加约束。
4. 能用 small-sliding 就别用 finite-sliding（pair 专属，更省）。
5. Standard 接触分析约 180 增量级属正常；别因 severe discontinuity 迭代多就放弃，区分两类迭代计数。
6. 单节点接触极不稳定，增加该区域单元数。

## 关联
- **ch018**：Contact 下半部分——过约束、初始过闭合、跌落试验算例、Standard/Explicit 兼容性。
- **ch019**：Explicit 成形准静态分析中的接触应用。
- **ch011**：Newton-Raphson 与收敛概念是 severe discontinuity 诊断的基础。
- **外部概念**：penalty stiffness、elastic slip、kinematic predictor/corrector。
