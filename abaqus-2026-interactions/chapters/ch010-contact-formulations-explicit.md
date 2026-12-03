# Chapter 010: Contact Formulations and Numerical Methods / Contact Formulations, Numerical Methods, and Controls in Abaqus/Explicit

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact Formulation for General Contact in Abaqus/Explicit、Contact Formulations for Contact Pairs in Abaqus/Explicit、Contact Constraint Enforcement Methods in Abaqus/Explicit、Contact Controls for General Contact in Abaqus/Explicit、Contact Controls for Contact Pairs in Abaqus/Explicit

## 核心要点
本章是 Explicit 接触数值方法参考：kinematic vs penalty 执行、balanced vs pure main-secondary 权重、滑动 formulation（finite/small/infinitesimal）、跟踪搜索算法与各类 contact controls。Explicit 接触穿透过大、时间增量骤降或需要专门 formulation 时查本章。

## 关键概念
- **执行方法**：kinematic（contact pair 默认；predictor/corrector 严格防穿透；不影响稳定时间增量；冲击为"塑性"——接触节点动能被吸收，网格越细损失越小；balanced 时做第二次修正消除残余穿透，softened 不做第二次修正）与 penalty（general contact 恒用；contact pair 可选；刚度影响稳定时间增量；允许 kinematic 不能处理的情形：一节点多接触、刚体间接触、与 MPC/tie/connector 共存）。两法均守恒动量。
- **必须用 penalty 的情形**：刚体节点上有 linear constraint equation / MPC / surface-based tie / connector element 时，含刚体的接触对必须 penalty；其他约束与 kinematic 接触冲突时接触通常覆盖约束。
- **权重（weighting factor f）**：f=1.0 第一面为 main、f=0.0 第一面为 secondary、中间值为 balanced（默认 0.5 等权）。默认选择：kinematic——刚面×变形面、element-based×node-based、continuum×shell 用 pure（前者为 main）；自接触与同类网格两变形面用 balanced。penalty——analytical rigid 或含 node-based 用 pure；自接触与两 element-based 面用 balanced。密度差数量级时低密度面应为纯 secondary（防接触噪声）。
- **滑动 formulation**：finite（默认；唯一可用于自接触/analytical rigid/penalty）；small（anchor point+局部切平面，仅第一步定义，kinematic，不能用 penalty/自接触/刚面；滑动须远小于单元尺寸，否则锚点不更新产生非物理力矩与能量误差——与 Standard 小滑移不同，Explicit 不随滑动更新载荷分配）；infinitesimal（small+小位移步，切平面不更新）。
- **General contact formulation 指派**：仅 weighting 与 polarity 可调；finite-sliding 唯一。cohesive 与 no-separation 默认 pure main-secondary（避免弯曲锁死）：cohesive 指派中第一面默认作 secondary；no-separation 取较细面为 secondary。polarity：双面元素默认两侧都考虑，可改 single-sided 防节点"卡"到背面或 Eulerian 泄漏；edge-to-edge 不考虑 polarity。
- **跟踪搜索**：global（bucket sort；两面对默认每 100 增量、自接触每 4 增量一次；每增量全局搜索会使运行时间翻倍以上）+ local（仅搜上一跟踪节点相邻 facet，迭代至跟踪节点不变）；small/infinitesimal 只在第一步开头做一次全局搜索。
- **局部切向**：contact pair 每增量按标准约定重建（不随面共旋）；general contact 的 element-based 面随 secondary 面共旋。

## 命令与控制（contact controls）
- **penalty 刚度缩放**：general contact 按区域、contact pair 按对指定 scale factor；大因子缩小稳定时间增量增加耗时；可用 contact mass scaling 抵消。默认刚度基于底层单元代表刚度自动选择；穿透过大常见于：位移控制加载、界面纯弹性/变形硬化材料、自身质量小的膜/面元素或刚体经 connector 参与接触。
- **nodal erosion**：默认失效单元节点残留为自由质点继续接触（并行时增加搜索与通信成本，但保留动量传递）；可选侵蚀移除；node-based 面节点永不移除。
- **fold inversion check**：按面激活，检测折叠面将反转时施加力场阻止（安全气囊展开类模型）。
- **初始过盈控制**：默认 strain-free 调整；可指定某面对全部初始过盈存为 contact offset；offset 在滑动时尝试转移，多重接触/角点处可能丢失（edge-to-edge 更敏感），导致局部解退化或处理器数相关。
- **厚度回缩检查**：厚度球与邻 facet 不重叠检查 + 壳周边 bull-nose 消除（周边节点内移最多 50% facet 尺寸）；不可接受时对局部排除自接触并关闭检查。
- **壳/梁厚度 offset 矩（非默认）**：考虑结构转动项可改善滑移增量计算并在节点产生接触力矩，使接触力有效作用点落在实际接触点（摩擦力矩与法向力矩两种情形）。

## 常见误区
- **期望 kinematic 零穿透**：pure main-secondary 下 main 面仍可穿透 secondary；需细化 secondary 网格。
- **penalty 刚度缩放过大**：时间增量缩短、耗时增加；大穿透问题应优先对症（见上文四因素）而非盲目加刚度。
- **小滑移假设被破坏**：滑动超过单元长度后载荷仍按原锚点分配——非物理行为；曲面 main 只允许滑动单元长度的分数。
- **对称面端 main 法向错误**：曲面 main 面止于对称面且用直接分量 BC 时法向偏出对称面，secondary 节点"看不见" main 面无约束——改用 XSYMM/YSYMM/ZSYMM 类型边界条件。
- **软化 kinematic 的精度**：穿透可能与 p-h 曲线不同步、摩擦系数不准；要精确用 pure main-secondary kinematic。
- **质点撞墙测试**：penalty/softened kinematic 反弹、hard kinematic 粘墙——算法本性，不是错误。

## 要点速记
1. 默认选择通常最佳；仅在明确原因时覆盖 weighting/执行方法。
2. 含 MPC/tie/connector 的刚体接触一律 penalty。
3. 密度悬殊界面让轻面作纯 secondary。
4. 穿透过大先查四因素（位移控制、弹性界面、轻质膜/刚体经 connector），再考虑刚度缩放+contact mass scaling。
5. small-sliding 接触对必须第一步定义；确认滑动真"小"。
6. cohesive/no-separation 注意默认 pure 角色与 secondary 面选择，可显式覆盖。

## 关联
- **ch005 / ch006**：两种算法的域与属性指派。
- **ch009**：Standard formulation 对照。
- **ch007**：cohesive/no-separation 属性；penalty 刚度与 softened 模型。
- **ch012**：Explicit 接触诊断与常见困难。
- **外部概念**：bucket sort 全局搜索、stable time increment 与接触质量缩放、Hertz 接触算例。
