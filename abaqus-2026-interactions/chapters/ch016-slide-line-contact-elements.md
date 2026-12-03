# Chapter 016: Contact Elements in Abaqus/Standard / Slide Line Contact Elements

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Slide Line Contact Elements、Axisymmetric Slide Line Element Library

## 核心要点
本章是 ISL slide line 接触单元的参考：两变形体沿特定平面内一条线有限滑动的接触，轴对称单元专用，适用于子结构表面或 CAXA/SAXA 非对称轴对称问题。螺纹连接器等轴对称滑动接触查本章。

## 关键概念
- **ISL 元素**：slide line 接触元素构成 secondary 面；用户指定的 slide line 节点构成 main 面；严格 main-secondary 概念（secondary 节点不穿透 main）。假设垂直 slide line 的切向运动为零或小（按无限小处理）。
- **适用场景**：许多 finite-sliding 问题应优先用 surface-based 接触（ch003/ch004）；ISL 推荐用于接触面为子结构表面或 CAXA/SAXA 元素参与接触的情形。
- **局部基**：t1=slide line 节点序列方向；n=slide line 法向（由接触平面法向 e 定义）；t2=−e 方向。接触应力与相对运动按此局部基输出。
- **Slide line 定义**：一阶单元配线性段 slide line；二阶单元配抛物线段（节点数应为奇数）；可直接给连续节点序列或按首/末节点号+增量生成；段间切向不连续可平滑改善收敛。
- **接触面积**：每个 secondary 节点的接触面积=slide line 元素当前长度×元素常数"宽度"（宽度取决于底层有限单元）。
- **Section**：轴对称 slide line 元素无 section 数据（但仍需关联 section 属性）。默认 hard、无摩擦；可指派非默认机械表面相互作用模型（清单在提取文本中缺失）。
- **Main/secondary 选择**：与面接触相同——刚者/粗网格者为 main。

## 命令与 API
- 最大扭矩输出：CAX/CGAX 元素 slide line 可输出绕 z 轴可传最大扭矩 T（∮p·r ds，隐含 μ=1），写入 .dat，每条 slide line 一份，可设输出频率（默认 1）；面接触等价物为 CTRQ（ch004）。
- 单元库：ISL21A（2 节点，配一阶轴对称元素）、ISL22A（3 节点，配二阶）；自由度 1,2；每节点 2 个附加求解变量（接触应力相关）。

## 常见误区
- **三维或一般二维问题误用 ISL**：ISL 仅轴对称应力/位移与耦合温度-位移；其他情形用面接触。
- **slide line 节点顺序乱**：节点序列定义切向，必须连续有序。
- **二阶网格配线性 slide line**：二阶元素须配抛物线 slide line（奇数节点）。

## 要点速记
1. 先确认能用 surface-based 接触；ISL 保留给子结构面与 CAXA/SAXA 场景。
2. slide line 放刚/粗一侧（作 main），ISL 元素放另一侧（作 secondary）。
3. 螺纹类问题用最大扭矩输出评估轴向-扭转耦合承载。
4. 长 slide line 用节点生成 + 平滑。

## 关联
- **ch013**：接触单元选型；**ch015**：ITT（slide line 类近亲）。
- **ch004**：非对称轴对称接触限制（必须 ISL/IRS）；CTRQ。
- **ch009**：slide line 平滑机制。
- **ch017**：IRS（刚面侧的轴对称接触）。
