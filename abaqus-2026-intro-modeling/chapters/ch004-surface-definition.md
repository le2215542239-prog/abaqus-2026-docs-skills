# Chapter 004: Spatial Modeling / Surface Definition

> 来源：Abaqus Introduction & Spatial Modeling Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Surfaces、Element-Based/Node-Based/Analytical Rigid/Eulerian Surface、Operating on Surfaces、Rigid Body、Integrated Output Section、Mass Adjustment、Nonstructural Mass、Distribution、Display Body、Assembly、Probability Density Function

## 核心要点
表面四类定义（element-based/node-based/analytical rigid/Eulerian）及组合操作、刚体定义、integrated output section、mass adjustment/nonstructural mass、distribution 空间分布、display body、part-instance assembly 组织规则与概率密度函数。定义接触、面载荷、截面输出或装配模型时查本章。

## 关键概念
- **表面四类**：element-based（面/边/端，含网格面元信息最多，可关联节点面积与壳厚偏置）；node-based（节点集，不连续，Explicit 接触对中节点面积恒为 1.0，CPRESS 应解读为接触力）；analytical rigid（线/圆弧段 profile 扫掠或旋转，恒为单面刚体主面）；Eulerian（Explicit 材料实例外表面，每增量按体积分数计算，不可 combine/crop）。
- **接触限制**：node-based 面不能与自身或另一 node-based 面接触；两个解析刚面之间不能接触；Standard 中两刚体元面不能接触（Explicit 仅 penalty 可）；解析刚面只能作主面。
- **`*RIGID BODY`**：参考节点（≤6 DOF）统辖全部运动；pin nodes（仅平动）/tie nodes（平动+转动）；壳/梁/管/刚梁产生 tie 节点，实体/膜/杆/其他刚元产生 pin 节点；解析刚面不贡献质量惯量。
- **integrated output section**：把表面关联坐标系/参考节点，跟踪平均运动或按局部系输出穿过面的力/力矩（"force-flow"）；参考节点不连接模型其余部分，因而不构成约束。
- **mass adjustment（Explicit）**：把单元集总质量调到目标值或按稳定时间增量重分配；只在模型定义阶段指定一次；输出变量 `MASSADJUST`。
- **nonstructural mass**：`UNITS=TOTAL MASS / MASS PER VOLUME / MASS PER AREA / MASS PER LENGTH`；涂覆在单元集上；无 structural mass 的单元不能接受；import 时不会转移，需重定义。
- **distribution**：amplitude 的空间类比；位置（element/node）+ field data，须引用 distribution table（数据项数与物理量纲）；element 分布必须有 default data。

## 命令与 API
```text
*SURFACE, TYPE=ELEMENT, NAME=名          # 单元面：面标识 S1..S6/SPOS/SNEG/E1..E4/END1/END2
*SURFACE, TYPE=NODE, NAME=名             # 节点面：节点或节点集[, 面积]
*SURFACE, TYPE=SEGMENTS|CYLINDER|REVOLUTION, NAME=名   # 解析刚面 profile
*SURFACE, TYPE=EULERIAN MATERIAL, NAME=名
*SURFACE INTERACTION / combine: union | intersection | difference（同类型才可合并）
*RIGID BODY, REF NODE=n [, ELSET= | PIN NSET= | TIE NSET= | ANALYTICAL SURFACE=]
    [, POSITION=CENTER OF MASS] [, ISOTHERMAL]
*INTEGRATED OUTPUT SECTION, NAME=名, SURFACE=面 [, ORIENTATION=] [, REF NODE=]
    [, POSITION OUTPUT=TRANSLATION|TRANSLATION AND ROTATION]
*MASS ADJUST, ELSET=集 [, TOTAL MASS=值 | FACTOR=f] [, DT TARGET=值] ...
*NONSTRUCTURAL MASS, ELSET=集, UNITS=...
*DISTRIBUTION, NAME=名 [, LOCATION=ELEMENT|NODE] / *DISTRIBUTION TABLE, NAME=名
*PROBABILITY DENSITY FUNCTION, NAME=名, TYPE=UNIFORM|NORMAL|LOGNORMAL|
    PIECEWISE LINEAR|DISCRETE [, TRUNCATED]
part/assembly：*PART,NAME→*END PART；*ASSEMBLY,NAME→*INSTANCE,NAME[,LIBRARY]→
    *END INSTANCE→*END ASSEMBLY；跨级引用用点记法 Hinge.Flange-2.Flat
```

## 代码示例
```text
** 解析刚面（二维 profile，圆弧须 <179.74°，法向由线段顺序决定）
*SURFACE, TYPE=SEGMENTS, NAME=punch
START, 0., 0.
LINE, 5., 0.
CIRCL, 5., 2., 5., 1.
** 刚体：单元集 + pin/tie 节点 + 解析面，参考节点放质心
*RIGID BODY, REF NODE=100, ELSET=tool, TIE NSET=com, POSITION=CENTER OF MASS
** interior 截面（cutting plane）做 force-flow 输出
*SURFACE, TYPE=CUTTING SURFACE, NAME=cut1
*INTEGRATED OUTPUT SECTION, NAME=sec1, SURFACE=cut1, REF NODE=200
** restart 时向 assembly 添加集合（不可重定义已有集合/解析面）
*NSET, NSET=Hinge.Top, INSTANCE=Flange-1
21, 22, 23
** 概率密度：离散型（概率和 1，2% 容差内自动归一化）
*PROBABILITY DENSITY FUNCTION, NAME=dice, TYPE=DISCRETE
2, 0.0278
...
```
- **说明**：展示解析刚面、刚体、截面输出与 PDF 的典型写法（具体 keyword 细节以 Keywords Guide 为准）。

## 参考表
element-based 面在各类单元上的定义要点：

| 底层单元 | 方式 | 注意 |
| --- | --- | --- |
| solid/continuum shell/cohesive | 自动 free surface、指定面号、Explicit 内表面（eroding：推荐动态演化，省内存） | cohesive 顶/底面总视为暴露；侧面永不 |
| shell/membrane/surface/rigid | SPOS/SNEG 单面、双面（自动）、edge-based | 法向须一致，否则 tie/接触对报错；Standard 接触对不许双面 |
| 3D beam/pipe/truss（长度向） | 只能自动生成 curve-type | 不能施分布面载荷；Standard 接触对中只能作 secondary；3+ 单元共节点不允许 |
| 2D beam/pipe/truss | 可作主面、可施面载荷 | 法向在模型平面内唯一 |
| gasket | 只能直接指定顶/底面 | link 单元不可（Standard） |
| 梁端截面 | END1/END2 | 仅用于 integrated output（Explicit 接触对须用 node-based 面） |

surface trimming：递归去除开放面周边凸角（Standard finite-sliding 主面与 Explicit 接触对面不 trim；分布载荷面与 Standard secondary 面默认 trim）。

## 常见误区
- **element 面法向不一致**：分布载荷会出错；Standard tie/接触对直接报错终止——拆成两个不同面标识的单元集。
- **Explicit node-based 面当真实面积用**：接触对中面积恒 1，CPRESS 实为接触力。
- **解析刚面段序写反**：法向整体反向，只能倒序重定义；段数上千会拖慢接触跟踪（此时改用 element-based 刚面）。
- **刚体参考节点乱设边界**：Standard 中非参考节点的边界条件会尝试转移到参考节点（成功则警告，失败报错）；Standard 刚体节点不能进 MPC/方程约束（Explicit 可以）。
- **重复定义同名 surface**：同一层级同名 surface 出现两次即错误（集合同名是追加，surface 不是）；restart 不可重定义已有集合/面，也不能新建解析面。
- **distribution 忘 default data**：element 分布必须给默认值；element 与 node 不能混在同一分布；node 分布仅用于初始接触间隙。
- **mass adjustment 与 mass scaling 混淆**：redistribution 不改集合总质量但动质心/惯量主轴，且只在初始构形做；fixed mass scaling 在请求步的构形上做，叠加在调整后的质量上。
- **非 SI 单位下用 tire lift equation**：帘线映射公式基于柱坐标系，三维模型必须配用户自定义 cylindrical orientation。

## 要点速记
1. 接触建模优先 element-based 面；曲面工具优先解析刚面（更光滑、更省）。
2. 双面 vs 单面：general contact 无所谓；Explicit 接触对大初始过盈用单面更稳健。
3. 刚体质量属性三来源：单元离散（低阶单元用 lumped mass，惯量偏差可加点质量修正或直接给值）、MASS/ROTARYI 元素、参考节点直接输入；直接输入时把其余单元密度置零。
4. 用 integrated output section + cutting surface 研究内力流；同一面可定义多个 section 换不同坐标系/参考节点。
5. 补油漆/附件质量用 `*NONSTRUCTURAL MASS`，别撒点质量（Explicit 时间增量更小）。
6. assembly 组织：part 外不能定义 assembly；material 在 model 级；interaction 在 model 级（Explicit 可在 step 内）；constraint 跨 instance 时放 assembly 级；section 随网格所在级。
7. 命名避坑：不要用下划线拼接 instance 名与集合名（可能与内部名冲突）；label 内不能用 `.`；跨级引用完整名 ≤80 字符。
8. PDF 选择：uniform/normal/lognormal/piecewise linear/discrete；normal/lognormal 可 truncate；histogram 数据用 piecewise linear 并靠 2% 自动归一化。

## 关联
- **ch001**：约定（局部切向方向）、输入语法、model/history 结构。
- **ch002**：节点面、NSET from SURFACE、adjust。
- **ch003**：单元面标识、rebar、orientation（integrated output section 引用）。
- **外部概念**：general contact、MpCCI、particle generator（PDF 应用）。

## 提取文本缺口说明
部分页面（element-based 面的 Table 1 实体面标识全表、rigid body 可用单元 Table 1、distribution table 全部标签、assembly 术语表）在提取文本中为占位或残缺，本章按已提取内容归纳；具体面标识全集请回查原件。
