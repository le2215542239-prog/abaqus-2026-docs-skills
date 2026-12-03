# Chapter 009: Using Beam Elements

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Beam cross-section analysis、Section points、Cross-section orientation、Beam element curvature、Nodal offsets、Shear deformation、Torsional response—warping、Selecting beam elements、Cargo crane analysis 算例各页（含 Keywords Editor）、Postprocessing、Related examples、Suggested reading、Summary

## 核心要点
本章讲梁单元建模的核心问题：截面定义三法、截面方向（n₁/n₂/t 矢量）与法向平均陷阱、剪切变形（Timoshenko vs. Euler-Bernoulli）、翘曲与开口截面，并用 cargo crane（货运吊机）算例演示梁网格、约束方程与"弯矩图"后处理。建梁/桁架混合框架时查阅。

## 关键概念
- **截面定义三法**：① 内置截面库（box、circular 等，输入尺寸；任意薄壁截面用 ARBITRARY）；② generalized section（直接给面积、惯性矩、扭转常数等工程特性，更省）；③ meshed beam cross-section（二维特殊单元网格数值计算，支持多材料复杂截面）。Standard 支持线性 tapered 截面。
- **截面刚度计算时机**：分析中数值积分（支持非线性材料，如屈服后截面刚度变化）vs. 分析开始预计算（线性弹性更高效）。预计算时 section points 仅作输出位置。
- **截面方向**：局部切向 **t** = 单元节点 1→2 矢量；截面轴 **n₁**、**n₂** 与 t 成右手系。三维梁用"近似 n₁ 矢量"定义（默认 (0,0,−1)；也可在单元数据行加第三节点，优先于近似矢量）；二维梁 n₁ 恒为 (0,0,−1)。可用节点坐标后第 4–6 数据值或 NORMAL option（Keywords Editor）直接指定法向，后者优先。
- **梁曲率与法向平均**：t 与梁轴不正交即为初始曲梁。多区域共享节点处法向夹角 <20° 会被平均——直梁结构中这会意外引入曲率（cargo crane 顶点 V1/V2 即此问题），**必须显式指定法向**；目前 Abaqus/CAE 中只能经 Keywords Editor 修改 input file。
- **剪切变形**：B21/B22/B31/B32 是 Timoshenko 剪切可变形梁，截面尺寸 < 特征轴向尺寸 1/10 内有效；B23/B33（Euler-Bernoulli，仅 Standard）不记剪切，适用 < 1/15 的细长构件，静力分析常一根构件一个单元。
- **翘曲**：开口薄壁截面用 B31OS/B32OS（Standard），正确模拟扭转与翘曲（含翘曲约束），附加第 7 自由度。
- **Nodal offsets**：I、TRAPEZOID、ARBITRARY 截面可使截面形心偏离节点——如 I 梁贴在 1.2 厚壳上时偏置 −0.6（壳厚一半），便于建加筋肋；关心翼缘/腹板屈曲时应改用壳单元。

## 单元选择建议
- 含接触的模拟：一阶 Timoshenko 梁（B21、B31）。
- 横向剪切重要：Timoshenko（B21、B22、B31、B32）。
- 几何非线性中极刚/极柔结构：hybrid 梁（B21H、B32H 等）。
- 分布载荷动力/振动分析：Euler-Bernoulli 三次梁（B23、B33）精度高。
- 开口薄壁截面：B31OS、B32OS。

## Cargo crane 算例要点
- 问题：轻型吊机，两桁架 + 螺栓连接的 cross bracing（视为 pin joint）；10 kN 端部静载，Abaqus/Standard；截面尺寸/轴向长度 << 1/15，梁单元适用。
- 建模决策：焊接节点全连续→单 part 表示两桁架；螺栓连接与桁架端部需特殊处理（pin joint/约束方程）。assembly 级几何 set：`Attach`（A–D 点）、`Tip-a`/`Tip-b`（E 点）、`Inner-a`/`Leg-a`、`Inner-b`/`Leg-b`（需指定法向的区域）。
- 材料/截面：钢 E=200.0×10⁹、ν=0.25、G=80.0×10⁹ Pa；box 截面；线性弹性→预计算截面特性更高效。
- 截面方向：桁架 A 近似 n₁=(−0.1118, 0.0, −0.9936)，桁架 B=(−0.1118, 0.0, 0.9936)（正交于桁架平面）；cross bracing 以轴向为主，近似 n₁=(0.0, 1.0, 0.0)。用 Render beam profiles 检查；Property module 中指定 beam tangent 方向必要时 flip。
- 网格：B33 三次梁，全局种子 2.0，每根构件一个单元。
- 约束方程：Tip-a 与 Tip-b 的 dof 1、2 各建一个线性方程约束（dof 3–6 独立）。**方程中第一个 set 的自由度被消去——该 set 不能再出现在其他约束方程中，也不能加边界条件**；载荷须加在 Tip-b（−10000 N，两桁架均分）。Attach set 加 encastre。
- Keywords Editor：专门文本编辑器，在提交前修改 Abaqus/CAE 生成的 input file，用于加入 CAE 不支持的功能（本例即 beam 法向指定）。
- 后处理：
  - 画梁截面轴与切向：Options→Common→Normals 页 Show normals（n₁ 蓝、n₂ 红、t 白）。
  - **Render beam profiles**：View→ODB Display Options，按真实尺寸与方向渲染梁截面。
  - Section forces/moments：变量 **SM**（SM1=绕梁 1 轴弯矩），局部梁坐标系。
  - **"Bending moment"型图**：Options→Contour，Contour Type 选 **Show tick marks for line elements**——适用于任何一维单元（梁、桁架、轴对称壳）的任何变量。
  - 硬拷贝：File→Print 输出 PNG/PS/EPS/TIFF/SVG。
  - 吊机端部 2 向峰值位移 0.0188 m。

## Summary 要点
- 梁行为可由截面数值积分或直接给工程特性确定；线性弹性时预计算更省。
- 截面方向必须用第三节点或法向矢量定义；法向可在 Visualization 中画出检查。
- 截面可相对节点偏置，适合壳上加筋。
- 线性/二次梁含剪切变形；三次梁不含；开口截面单元模拟扭转翘曲。
- MPC、约束方程、connector 可模拟铰接、刚性连接。
- 一维单元结果用 tick-mark 弯矩图最直观。

## 常见误区
- **忽略法向平均**：共享节点法向夹角 <20° 被平均，直梁变"曲梁"；显式指定法向并用 Visualization 核对。
- **对被消去自由度的 set 加 BC/载荷**：约束方程第一个 set 的 dof 从刚度矩阵消去，再加 BC/载荷会出错——加在保留 set 上。
- **厚短构件用三次梁**：截面尺寸 > 1/10 轴向尺寸时梁理论本身失效，更不用说 Euler-Bernoulli 假设。
- **用梁单元研究加筋局部屈曲**：翼缘/腹板屈曲要换壳单元。

## 要点速记
1. 先判细长比：<1/15 可用 Euler-Bernoulli；1/15–1/10 用 Timoshenko；>1/10 考虑实体/壳。
2. 截面方向必须显式定义并渲染检查（Render beam profiles + 法向显示）。
3. 共享节点法向夹角 <20° 时用 Keywords Editor 指定法向。
4. 约束方程/ MPC/connector 模拟铰接；被消去 set 不加 BC。
5. 梁结果看 SM 截面力/弯矩，用 tick-mark 图展示。

## 关联
- **ch005**：梁单元库与自由度总表。
- **ch003**：truss 单元与销接框架入门。
- **ch017**：接触中为何用一阶 Timoshenko 梁。
- **外部概念**：Timoshenko 梁理论、Euler-Bernoulli 假设、翘曲扭转（Vlasov）。
