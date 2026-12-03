# Chapter 026: Special-Purpose Elements / Dashpot Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Dashpots、Dashpot Element Library

## 核心要点
阻尼器单元模拟相对速度相关的力/力矩阻力与粘性耗能，常用于不稳定非线性静力分析中控制构形突变。查本章选型 DASHPOT1/DASHPOT2/DASHPOTA 与确认 Explicit 稳定性影响。

## 关键概念
- **DASHPOT1**（S）：节点某自由度与"地"之间的阻尼器，固定方向；仅 Standard。
- **DASHPOT2**（S）：两节点指定自由度对之间的阻尼器，固定方向；仅 Standard。注意其"压缩/拉伸"定义与节点速度方向约定可能反直觉——力为正时单元可能被压缩，建模时核对连接顺序。
- **DASHPOTA**：两节点间的轴向阻尼器，作用线为两节点连线；Standard 与 Explicit 均可用；激活自由度 1, 2, 3（Standard 中两节点均连二维实体时不激活 3 向）。
- **行为**：线性或非线性；线性时在 direct-solution 稳态动力分析中可依赖频率；可依赖温度与场变量。转动自由度上为扭转阻尼器（力矩-相对角速度）。
- **速度定义**：动力分析中速度来自积分算子；Standard 准静态分析中速度 = 位移增量/时间增量。

## 命令与 API
- 激活自由度：DASHPOT1/DASHPOT2 为 1–6 中指定的一个（给了局部 orientation 则为局部自由度，否则全局）。
- CAE 操作路径：Property/Interaction module → Special → Springs/Dashpots → Create：Connect points to ground（=DASHPOT1）；Connect two points, Axis: Specify fixed direction（=DASHPOT2）；Connect two points, Axis: Follow line of action（=DASHPOTA）。
- 均无附加求解变量。

## Explicit 稳定性
- Abaqus/Explicit **不把阻尼器计入稳定时间步长**。DASHPOTA 只引入阻尼力而无刚度/质量，可能降低稳定增量：Δt_stable = (2/ω)(√(1+ξ²)−ξ)，阻尼系数 c 越大步长越小。
- 对策：阻尼器与弹簧/桁架单元并联使用，使组合稳定步长不成为控制因素；若并联刚度不可接受，直接为步指定固定时间增量。

## 常见误区
- **指望 Explicit 自动考虑阻尼器稳定性**：不计入，需自行并联弹簧或固定步长。
- **DASHPOT2 方向搞反**：相对速度 = v_i(节点1) − v_j(节点2)，"压缩"与"拉伸"阻尼器的接法不同。
- **静力稳定化阻尼取得过大**：阻尼应与时程配合——足以控制突变，又在稳态时阻尼力可忽略。

## 要点速记
1. 接地阻尼用 DASHPOT1，固定方向两点间用 DASHPOT2（均仅 Standard），轴向两点用 DASHPOTA。
2. 不稳定静力分析可用阻尼器替代 modified Riks 法控制突变。
3. Explicit 中务必评估 DASHPOTA 对稳定步长的影响。
4. 需要方向时用局部 orientation，否则自由度按全局解释。

## 关联
- **ch037**：弹簧单元（常与阻尼器并联）。
- **ch021**：连接器阻尼行为（更一般的阻尼建模）。
- **外部概念**：Unstable Collapse and Postbuckling Analysis、接触阻尼（Contact Damping）、质量缩放/稳定步长。
