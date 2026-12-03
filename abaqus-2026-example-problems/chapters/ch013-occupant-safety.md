# Chapter 013: Tire and Vehicle Analyses / Occupant safety analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：简化碰撞假人安全带分析、侧气帘冲击器试验（多腔 fluid cavity）、侧气帘 lumped kinetic molecular（LKM）方法

## 核心要点

本章是乘员约束系统建模专题：① 安全带系统全套连接器建模——SLIPRING 织带滑移、RETRACTOR 卷收器、HINGE 预紧/锁止/卷轴效应、预紧器；② 安全气囊两种气体建模路线——多腔 surface-based fluid cavity（均匀压力）与 LKM 粒子法（非均匀压力），及 LKM→UPM 切换策略。做安全带/气囊约束系统或织物-气体耦合仿真时查本章。

## 关键概念

- **SLIPRING 连接器**：模拟织带穿过滑环的流动与拉伸；激活节点的材料流自由度（DOF 10）。相邻 SLIPRING 间材料可自由流动，但与膜网格区的连接点必须对 DOF 10 加边界条件封住材料流。
- **混合建模策略**：织带主体用 SLIPRING 串联（高效），与假人胸部/膝部接触的短段用膜单元（精确接触）。
- **RETRACTOR 连接器**：把节点处材料流转换成绕局部轴的转动；与若干 HINGE 连接器组合实现卷收器全机构：preload HINGE（弱扭转弹簧消间隙，常并联）、spool lock HINGE（connector lock——出带速度超阈值即锁止）、spool effect HINGE（connector plasticity——张力-卷出量曲线，与锁止 HINGE 串联，锁止后才生效）。
- **预紧器（pretensioner）**：HINGE（amplitude-delayed connector motion 规定进带速率）→ RETRACTOR 把规定转动转为材料流 → SLIPRING（卡扣钢索缩短）；腰部滑环节点与卡扣节点用 PIN MPC 相连（经中间节点隔离两侧材料流）。
- **多腔 fluid cavity 气囊**：18 个腔近似非均匀气压分布，腔间用面单元做虚拟隔壁（流体交换面积）；3 个 inflator 在 1/6/9 腔分时激活（inflation time amplitude），注入 6 组分理想气体（分子分数/质量流率/温度随时间），绝热温度更新；织物泄漏 discharge coefficient 0.0003 + 跨织物温差热流。
- **fabric material model（织物）**：经纬向单轴纤维行为 + 双线性剪切（初始 9.44 N/mm²、>60° 时 47.2 N/mm² 防过度剪切）；纤维压缩阻力可忽略（超过压缩应变限后给有限阻力防单元过度变形）；initial reference mesh（初始度规）定义展开无应力构型，折叠初始构型 + 参考构型共同刻画褶皱；初始压缩应变可设为无应力恢复。
- **LKM（lumped kinetic molecular）法**：粒子（PD3D 离散单元，本例 20 万）模拟气体分子运动，能捕捉气囊内压力非均匀性——单腔即可；particle generator 在刚性充气管（SFM3D4R）内生成粒子，经管上开口进入气囊；多气体按分子量/热容加权合成单一当量气体。
- **LKM→UPM 切换**：展开早期用 LKM 抓非均匀压力，近充满后（本例 25 ms）切到 uniform pressure method 降成本并支持漏气建模；切换后全部粒子失活；切换前用 PDMASS/PDTEMP/PDPAVG 输出，切换后改用 CMASS/CTEMP/PCAV，CVOL 全程记录气囊体积。

## 命令与 API

- 接触：气囊自接触+周围结构用 general contact，织物全部棱边激活提高解质量；更省的做法是 dynamic feature edge criteria（按需在分析中自动激活/停用棱边，比全棱边便宜、比仅初始特征角准确）。
- LKM 相互作用：粒子间及粒子-气囊间定义 LKM-type pressure-overclosure 接触；discrete section 的 section control 设包围盒，越界粒子失活。
- 初始气体：LKM 无法直接定义初始气体——用 particle generator 在分析开头极短时间内把初始质量/温度的气体喷入。
- 假人：上/下躯干刚面元 + 胸部变形壳区近似人体柔度，4 个 CARTESIAN/CARDAN 连接器（非线性弹性+阻尼）连胸-背；躯干腰部重叠区排除接触；座椅用单个 crushable foam 实体元。
- 计算设置：LKM 分析 domain parallel + 双精度；冲击器 7.2 kg、4500 mm/s（对应侧碰头部质量/速度）。

## 代码示例

本章无脚本代码示例；安全带连接器拓扑（节点编号即数据流）：

```text
卷收器出口 8300228 → B柱饰件出口 8300237 → 肩环 8300243 → 膜区上端 8300247
   [3×SLIPRING；DOF10 在 8300247 加边界条件]
胸部膜区 8300247–8300248
8300248 → 腰扣滑环 8300251 → 膜区左端 8300253   [2×SLIPRING]
膝部膜区 8300253–8300254
8300254 → 车架固定点 8301398                    [1×SLIPRING]
```

- **说明**：织带拉伸由非线性弹性连接器行为控制；膜区两端节点均封 DOF 10。

## 参考表

| 模型 | 方法 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 安全带假人 | SLIPRING+膜混合织带、RETRACTOR/HINGE 卷收器、预紧器 | 假人 ~35 kg、45 mph 初速、座椅与固定点约束 | 织带滑移、卷收锁止与预紧触发全过程 |
| 侧气帘多腔 | 18 腔 fluid cavity + M3D3 织物 | 3 inflator 分时；6 气体；泄漏 0.0003；参考网格定义褶皱 | 冲击器-气囊相互作用；织物褶皱继承自折叠构型 |
| 侧气帘 LKM | 单腔 + 20 万 PD3D 粒子 | 当量气体分子量 3.6614e-5 t/mol；25 ms 切 UPM；环境压力 0.101329 MPa；重力 | 头型位移/速度/加速度与实验高度吻合 |

## 常见误区

- **膜区连接点忘封材料流自由度**：DOF 10 不加边界条件，织带材料会"穿过"膜网格区，力学失真。
- **spool effect 与锁止并联**：卷轴效应必须等锁止后才生效，故两 HINGE 串联；preload 才并联。
- **多腔法追求过细分腔**：腔数是为近似压力梯度的人为划分；若需真实非均匀压力，直接用 LKM 单腔。
- **LKM 全程使用**：展开后期压力已近均匀，继续 LKM 浪费机时且无法建模漏气；按时刻切换到 UPM。
- **初始气体用 LKM 直接给定**：不支持；须用 particle generator 短时喷入等效初始气体。

## 要点速记

1. 织带"长段 SLIPRING、接触短段膜单元"是精度/成本的标准折中。
2. 卷收器 = RETRACTOR + preload（并联）+ spool lock→spool effect（串联）四件套。
3. 气囊选路：只要均匀/分段均匀压力用多腔 fluid cavity；要展开期非均匀压力用 LKM，后期切 UPM。
4. 织物材料必须配 initial reference mesh，否则折叠褶皱无从谈起。
5. 棱边接触优先 dynamic feature edge criteria，别默认全棱边。
6. 多气种先合成当量气体（分子量、热容按分数加权）再上 LKM。

## 关联

- **ch008**：膝部缓冲垫（knee bolster）同为乘员舱碰撞保护件。
- **ch012**：整车连接器用法（CARTESIAN/CARDAN 衬套）与本章连接器机构一脉相承。
- **ch014**：机构连接器（HINGE 等）在机构分析中的通用用法。
- **ch002**：crushable foam 材料在准静态压入例题中的标定。
- **外部概念**：Autoliv 侧气帘模型、理想气体绝热更新、discrete element method（DEM）。
