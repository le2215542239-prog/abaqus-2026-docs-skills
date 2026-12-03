# Chapter 008: Contact Initialization

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact Initialization for General Contact in Abaqus/Standard、Contact Initialization for Contact Pairs in Abaqus/Standard、Additional Contact Initialization Options for Small-Sliding Contact in Abaqus/Standard、Contact Initialization for General Contact in Abaqus/Explicit、Contact Initialization for Contact Pairs in Abaqus/Explicit

## 核心要点
本章覆盖两个求解器、两类接触算法的初始接触状态处理：初始过盈/间隙的 strain-free 调整、interference fit（shrink fit）、接触 offset 存储、精确 clearance/overclosure 定义与 reference thread geometry。模型有初始穿透、绑定界面或螺纹连接时查本章。

## 关键概念
- **默认行为（Standard general contact）**：小于过盈容差（按 secondary facet 尺寸算）的初始过盈用 strain-free 节点调整消除；初始间隙默认不动；超过容差的过盈区域自动生成 contact exclusion（全分析可自由穿透！）。步级新激活不做节点调整。
- **默认行为（Standard contact pairs）**：初始过盈默认按 interference fit 处理（与 general contact 相反）；`ADJUST=a` 或节点集改为 strain-free 调整：a 为调整区深度（沿 main 法向），a=0 只调过盈节点，省略 a=按干涉处理；调整不产生应变、仅分析开始时可做、tied 接触必需、不能用于 symmetric main-secondary。
- **默认行为（Explicit）**：自动 strain-free 调整消除初始过盈（刚体 secondary 或 VUINTER 时除外）；balanced 对两面节点都可能被调；第一步新域不调整。STRAINFREE 输出（零时刻原始帧）可查看调整矢量。
- **Interference fit / shrink fit**：general contact 可选把过盈当干涉，在（第一）步内渐进解决（Standard 按步完成比例，Explicit 可给步时间分数）；Standard contact pair 用 allowable interference v（见 ch004）。干涉解决期间不要加其他载荷、建议暂时停用摩擦（`*CHANGE FRICTION`）。
- **Contact offsets（存储偏移替代调整）**：Standard 仅 small-sliding/tied 对与 general contact 的 small-sliding/无机械自由度区域；Explicit 可用于非干涉情形——接触力按修改后穿透 h+c 计算，大 offset 降低稳健性。
- **精确 clearance/overclosure（仅 small-sliding）**：给定值覆盖几何计算值，不动节点坐标；正=间隙（视为未接触），负=过盈（按干涉处理）；可均匀、空间变化表格或外部文件；可指定接触法向矢量（全局坐标）。

## 命令与 API
- `*CONTACT INITIALIZATION DATA, NAME=<名>` 定义方法；指派到面对（空面名=全域）；重叠时最后指派优先，域外忽略；步级指派优先于模型级。
- `*CLEARANCE`（named clearance，general contact 的 small-sliding 区域引用）：精确 clearance、接触方向、reference thread geometry。
- Reference thread geometry：给螺纹参数+轴上两点 a/b（a 近尖端、b 近头部→支持螺栓受拉；反向→受压）；默认右旋，可选左旋；默认所有 secondary 节点统一关联 top/bottom 牙面（单向轴向阻力），可选按位置关联（双向）；仅 small-sliding 可用——相对扭转后不准，扭转大时改用 surface 元素+tie+finite-sliding penalty 方案。contact pair 必须把螺纹数据放在 secondary 面；general contact 任一面均可（2024 FD02 起）。
- Explicit 诊断：初始过盈与 crossed surface 诊断可查；相邻 secondary 节点分居双面 main 两侧时 .sta 发警告（node-based 面无警告）。

## 参考表：四种默认行为对比
| 算法 | 小初始过盈 | 大初始过盈 | 初始间隙 |
|---|---|---|---|
| Std general contact | strain-free 调整 | 自动 exclusion（自由穿透） | 不动 |
| Std contact pair | 按 interference fit | 按 interference fit（可分增量） | 不动 |
| Exp general contact | strain-free 调整 | 搜索区外不处理 | 扩展搜索区后第一步消除 |
| Exp contact pair | strain-free 调整（第一步定义时） | 双面厚度内检测并移到最近自由面 | 不动 |

## 常见误区
- **Standard general contact 大过盈静默排除**：超过容差的区域不建接触，结果像"穿透无阻力"——必须检查初始过盈诊断并加大搜索容差或改用干涉。
- **调整解决网格大错**：两类接口都明确"不用于纠正网格设计 gross errors"；大调整会扭曲单元。
- **overlap 调整冲突**：多个约束/接触定义共享节点时顺序敏感——共享节点应先作 secondary、后作 main 处理；Explicit 中冲突调整导致噪声或严重畸变。
- **接触 offset 的可视假象**：offset 使表观穿透与实际接触力不符，后处理解读要小心。
- **softened 模型零过盈非零压**：调整后满足零过盈而非零压力，初始非平衡压力可能扭曲接触面附近单元。

## 要点速记
1. 先跑初始接触状态诊断（COPEN 第 0 增量云图 / .dat 打印 / Explicit 诊断），再决定调整策略。
2. Standard 干涉配合：contact pair 用 allowable interference、general contact 用 shrink-fit 初始化方法，单独成步。
3. tied 接触必须 ADJUST（或等效初始化），否则未精确接触节点全程不受约束。
4. cohesive 初始粘结依赖初始接触状态：目标 bonded 区给零 clearance、unbonded 区给小正 clearance。
5. 螺纹连接小滑移直接用 reference thread geometry；有相对扭转改用 surface 元素方案。
6. 不要用初始化修正网格大错——回前处理器修几何。

## 关联
- **ch003 / ch005**：general contact 域与步级激活（新激活不调整）。
- **ch004 / ch006**：contact pair 定义、interference fit 的 v 参数细节。
- **ch007**：cohesive 初始粘结、softened 零压非零过盈。
- **ch011 / ch012**：接触诊断。
- **外部概念**：Distribution Definition（Explicit 节点分布 clearance）、VCCT 初始 bonded 节点集。
