# Chapter 004: Static Stress/Displacement Analyses / Buckling and collapse analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Snap-through buckling of circular arches、带孔复合材料圆柱板屈曲、点焊柱屈曲、弹塑性 K 形框架、加筋板不稳定静力问题、缺陷敏感圆柱壳屈曲

## 核心要点

本章覆盖屈曲与坍塌类静力问题：snap-through 跳跃屈曲、特征值屈曲 + 缺陷引入 + Riks 后屈曲的标准流程、frame 单元的塑性铰/压杆屈曲包络、以及用粘性阻尼/自动稳定处理接触分离与失稳的技巧。做失稳路径跟踪、缺陷敏感性研究或坍塌载荷评估时查本章。

## 关键概念

- **modified Riks method（弧长法）**：不稳定静力问题的标准解法。载荷大小不可直接指定，实际载荷 = 前步末载荷 + LPF×本步给定载荷幅值（LPF = load proportionality factor，作为解的一部分算出）；可用最大 LPF 或某节点最大位移终止分析。
- **load proportionality factor (LPF)**：Riks 步中载荷的缩放因子；给定载荷只定义方向与初始增量估计（初始增量 = 初始时间增量/步时长 × 载荷幅值）。
- **imperfection-sensitive structure**：特征值密集的结构（如圆柱壳），微小缺陷即显著改变屈曲载荷；第一阶模态不一定给出最低屈曲载荷。
- **out-of-roundness**：圆柱壳缺陷大小的度量——受扰节点到轴线的径向距离减去完美半径，取为壳厚的分数（本例 0.5t）。
- **frame element 塑性/屈曲响应**：frame 单元默认塑性行为（轴力 mild hardening、弯矩 strong hardening，源自细长钢构件实验）；PIPE 截面可按 ISO 准则切换到 buckling strut 行为，默认 Marshall strut envelope 描述屈曲后行为。
- **contact viscous damping**：接触面粘性阻尼（压力 ∝ 相对速度），用于 snap-through 瞬时结构脱离压头、Riks 失去位移控制时帮助收敛。
- **automatic stabilization（体积比例阻尼）**：恒定阻尼因子或自适应阻尼因子两种形式，作为接触阻尼的替代方案稳定失稳求解。

## 命令与 API

- Riks 步设置：`初始时间增量/步时长 × 载荷幅值` 估计首增量；终止条件可给最大 LPF（snap-through 后结构可继续承载时常用）或节点位移阈值（卸载回跳时给位移阈值 0.0）。
- **Riks 之后的多步**：后续步必须作为 restart job 从前一步接力（Abaqus 需读取前步末的载荷幅值起点）。
- 缺陷引入：`*IMPERFECTION`，以线性屈曲分析的特征向量线性组合作为几何缺陷；各模态缩放系数用 Fortran 程序 `cylsh_maximp.f` 按 out-of-roundness = 指定值（壳厚分数）计算；非轴对称重复特征值模态对需先做相位固定后处理（使其线性组合沿全局 X 轴最大位移为 1.0），否则结果不可重复。
- 特征值求解器：特征值密集问题用 **Lanczos**（精度与收敛率优于 wavefront 求解器）。
- 收敛控制：Riks 步中需收紧力残差容差，防止算法越过极限点后折返原路径；仅限制最大弧长不够。K 形框架例中把"最大解修正/最大增量解"比设为 1.0 以减少迭代。
- 点焊建模：mesh-independent fastener + connector elements（CARTESIAN + CARDAN 截面，或 BUSHING 连接类型）；connector elasticity 给平动/转动弹簧刚度（本例 2×10¹¹ N/m）；Explicit 中用 force-based coupled damage initiation（connector potential 含力与弯矩成分，阈值 2×10⁵ N）+ 损伤后等效位移 1×10⁻⁷ m 表征焊点失效。

## 代码示例

```bash
# 缺陷敏感圆柱壳参数研究的准备步骤
abaqus fetch job=cylsh_maximp.f     # 取 Fortran 缺陷缩放程序
abaqus make job=cylsh_maximp.f      # 编译
# Python 参数研究脚本随后：跑线性屈曲 → 调 Fortran 生成带缺陷输入文件 → 跑 Riks 后屈曲
```

- **说明**：展示例题配套的 fetch/make 流程与 Python 参数研究（parametrized template input data）驱动方式；脚本可改变缺陷模态组合、out-of-roundness、几何、网格密度与材料属性。

## 参考表

| 例题 | 单元 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 浅圆拱 snap-through | B21（10 个，半拱） | Riks；首增量压力 −250，LPF>0.4 终止；第二步卸载以位移阈值 0.0 终止 | 首 snap 约在压力 −1000；卸载步必须 restart |
| 深圆拱（一端固支一端铰接） | B31H（60 个，hybrid 适合不可伸长） | 载荷幅值 100，最大 LPF=9.5；严收敛容差防走岔路 | 大挠度小应变；向铰端侧倾后坍塌；首 snap 载荷 ~900 |
| 刚压头压浅拱 | 同浅拱（改铰支） | snap 时拱脱离压头，Riks 失效 → 接触粘性阻尼：clearance 10.0、常数段 0.9、系数 1.0（峰值压力×0.1%）；或自动稳定 | 阻尼系数 0.1 不足以过 snap 点；1.0 可完成 |
| 带孔复合材料圆柱板 | S4R5 / S9R5 / STRI65 | 预屈曲线性分析→前五阶特征值屈曲→以第 4 阶模态为缺陷的 Riks 后屈曲 | 各向异性排除对称简化，需整板建模；薄壳+对称铺层使横向剪切不重要，故可用数值罚薄壳单元 |
| 点焊柱 | 壳 + mesh-independent fastener | Ramberg-Osgood 折线化（屈服 170 MPa）；焊点直径 2 mm；Explicit 加 connector damage | 对比 Standard/Explicit；CAE Python 脚本的 discrete fastener 会生成 coupling + distributing coupling 约束，且须自给 radius of influence |
| K 形框架 | 19 个 frame 单元（PIPE + I 截面） | 死载 444.8 kN 后水平加载；三种模型：全弹塑性 / ISO 准则+Marshall strut / 预置 strut 单元；Riks 越过失稳段 | 目标是塑性铰机构极限载荷；大转动小应变假设下 frame 大位移分析有效 |
| 加筋板 | S4 + S3 + B31 | 体积比例阻尼自动稳定（恒定/自适应两式） | 纵边对称、横边铰支，两处弹簧模拟柔性连接 |
| 缺陷敏感圆柱壳 | S4（全积分，避免 hourglass） | Lanczos 取 19 阶（最大相差 1.3%）；缺陷 0.5t；Riks 收紧残差容差 | 模态 1 缺陷 → 屈曲载荷 90% 预测值；全部 19 模态 → 33%；最低出现在模态 12+13；第一模态坍塌常为灾难性，不再延续分析 |

## 常见误区

- **Riks 步里直接给载荷大小**：Riks 中给定载荷只决定方向和初始增量估计，实际载荷由 LPF 决定；终止条件必须用 LPF 或位移阈值。
- **忘记 restart**：Riks 步之后的任何步只能以 restart 方式从前步继续。
- **只取第一阶模态做缺陷**：特征值密集结构中最低模态不一定对应最低屈曲载荷；多模态组合的屈曲载荷可能远低于单模态（本例 33% vs 90%）。
- **不固定重复模态相位**：轴对称结构的非轴对称模态相位任意，直接组合会得到不可重复的缺陷形状与后屈曲响应。
- **网格按直觉划分**：每个空间变形波上需若干单元，网格密度由环向/轴向最高波数模态决定，以特征值相对变化判断收敛。
- **缺陷尺寸不固定就比较模态组合**：固定 out-of-roundness 时，多模态组合会摊薄单模态贡献，比较结论受度量方式影响——"找最低坍塌载荷"本身仍是开放研究问题，需结合实验与工程经验。

## 要点速记

1. 失稳问题首选 modified Riks；多平衡路径问题收紧收敛容差防走岔。
2. snap-through 后有承载能力时用最大 LPF 终止，卸载回跳用位移阈值终止。
3. 缺陷敏感性研究 = 特征值屈曲（Lanczos）→ 模态组合缺陷（固定 out-of-roundness、固定相位）→ Riks 后屈曲，三段流程缺一不可。
4. 接触分离导致的失稳（压头-拱）用接触粘性阻尼或体积比例自动稳定；阻尼系数可按"峰值接触压力×0.1%"量级估算。
5. frame 结构坍塌分析先用默认塑性响应 + ISO/Marshall strut 屈曲包络，再用 Riks 越过极限点。
6. 点焊优先 mesh-independent fastener；Explicit 中用 connector damage 模拟焊点失效。
7. 缺陷敏感结构的设计不能只靠数值：数值 + 实验 + 建造经验结合。

## 关联

- **ch002**：混凝土板用 Riks 跟踪开裂失稳、elbowcollapse 的 Riks 弧长与子模型时间尺度对应关系。
- **ch006**：复合材料 postbuckling 与分层扩展（postbuckdelamcompos）延续本章层合板屈曲主题。
- **ch008**：accordion 折叠等进一步坍塌模拟更适合 Abaqus/Explicit。
- **ch029**：FPERT 可从特征向量生成受扰网格（与 *IMPERFECTION 互补）。
- **外部概念**：Marshall strut theory、ISO 压杆准则、Ramberg-Osgood 关系、Lanczos 特征值求解。
