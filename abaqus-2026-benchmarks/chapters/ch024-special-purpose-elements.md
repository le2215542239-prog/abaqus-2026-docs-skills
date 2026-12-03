# Chapter 024: Element Tests / Special-purpose elements

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：封闭腔声学模态、充液橡胶囊、层合复合材料分层（delamination）

## 核心要点
本章考核特殊用途单元：声学单元（AC2D4/AC2D8）的封闭腔模态、fluid cavity 定义的充液结构，以及分层分析的四种实现（cohesive elements、connector elements、surface-based traction-separation contact、VCCT debond）。声学腔、轮胎/气囊、复材分层建模时查阅。

## 关键概念
- **封闭声学腔的零频模态**：腔体被刚性壁全封闭时声压无约束，存在相当于刚体模的零频模态，矩阵奇异；频率提取需加负 shift（例中 −10 cycles/sec²），保证频率仍按升序从零频开始提取。
- **声学对称/反对称边界**：对称（natural）边界即法向压力梯度为零，无需数据（未加载面）；反对称边界为 p=0。对称几何可半模型两步分别提取对称与反对称模态。
- **fluid cavity**：充液腔单元建模；参考节点必须在对称面/对称轴上；element-based surface 法向必须指向腔内才能得到正确腔体积；腔内流体预加压（gauge pressure）须与囊壁初始应力平衡。
- **fluid exchange**：两囊间流体转移，由粘性系数与水动力阻力系数决定质量流率-压差关系。
- **分层四方法**：cohesive elements（COH2D4/COH3D8）、CARTESIAN connector elements、surface-based traction-separation（Standard 用 contact pair、Explicit 用 general contact）、VCCT debond（Explicit 中经 contact clearance+cohesive behavior+general contact 裂纹扩展准则实现）。

## 模型设置与对比结论
- **封闭腔声学模态**：236×113 mm 矩形腔带半程 10 mm 厚内隔墙；流体密度 1.0 kg/m³、体积模量 0.1183 MPa；AC2D4 一阶与 AC2D8 二阶两模型（4 个一阶块换 1 个二阶单元）；频率与 Petyt et al. (1977) 吻合良好，未做收敛研究。
- **充液橡胶囊**：圆柱囊（M3D4R）与球囊（SAX1），半径 1.0 m、壁厚 0.05 m；Ogden N=3 超弹性（系数由 Abaqus 从实验数据标定）；环境压力 50 kPa、预加表压 8.2736 kPa；静平衡要求圆柱囊环向初应力 165.972 kPa、球囊面内初应力 82.736 kPa；fluid exchange 粘性系数 10000、阻力系数 100。
- **分层（Alfano 2001 / Robinson 1999 实验对照）**：200 mm 长、3.18 mm 厚、20 mm 宽、24 层试样，两条初始裂纹（中面 40 mm + 其右下两层 20 mm），端部反向位移 20 mm（疲劳峰值 1 mm）。2D：上 12 层/中 2 层/下 10 层各 1×200 网格，CPE4I（Standard）/CPE4R（Explicit）+ 每层界面一层 COH2D4 与实体共享节点；3D：C3D8I/C3D8R + COH3D8，宽度方向 1 单元并约束宽度自由度模拟平面应变；既有裂纹开面间定义接触防穿透。损伤：quadratic traction-interaction 起裂 + power law 能量演化；VCCT 用 BK 定律（临界能量释放率与 cohesive 相同）；connector 用 force-based 起裂 + 表格 motion-based 演化，并加 viscous regularization 改善收敛（起裂力 66 N 由界面应力×单元面积 20×10⁻⁶ m² 算得，连接器刚度 10⁹ N/m 量级）。
- **分层结果**：traction-separation 接触与 cohesive element 曲线几乎相同；位移约 20 mm 前与实验吻合，之后 cohesive 类结果出现反力骤降并低估约 30%（两裂纹同时扩展导致大批 cohesive 单元短时失效）；VCCT debond 无骤降、与实验吻合好；Explicit 结果趋势相同但因惯性效应不平滑，用二阶 Butterworth 滤波处理反力历程；粘性参数 μ 越大收敛越好但首峰越高、下降越缓（μ=1e-4 时在 >20 mm 段反而更贴近实验）；疲劳用 direct cyclic / general / simplified fatigue crack growth，刚度随循环数退化。

## 常见误区
- **声学腔不加 shift 提取频率**：全封闭腔矩阵奇异，必须负 shift。
- **fluid cavity 参考节点/法向错误**：参考节点不在对称面/轴、面法向不指向腔内都会出错。
- **traction-separation 接触不换算刚度**：无 cohesive 单元厚度时弹性须按厚度因子（例中 0.0132e-3）放大。
- **滥用 viscous regularization 拟合速率效应**：μ 是数值正则化参数，过大改变峰值与下降段形状，须按问题权衡。
- **Explicit 反力不滤波直接读**：惯性高频振荡需 Butterworth 类滤波。

## 要点速记
1. 分层首选 cohesive elements 或 traction-separation 接触互验；突变失效敏感时换 VCCT。
2. Explicit 分层结果须滤波并与 Standard 对照。
3. 声学封闭腔频率分析必须加负 shift。
4. fluid cavity 检查参考节点位置与面法向。
5. 连接器模拟界面时用 force-based 起裂并加粘性正则化。

## 关联
- **ch012**：声学分析基准（耦合声-结构）。
- **ch019**：XFEM 裂纹扩展（cohesive 段方法与 Paris law）。
- **ch025**：Ogden 超弹性标定。
- **外部概念**：BK 混合模式定律、VCCT、内聚力区模型。
