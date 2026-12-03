# Chapter 019: Analysis Tests / Modeling discontinuities using XFEM

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：单边缺口裂纹扩展、含孔板裂纹、梁冲击裂纹、单边缺口动态剪切失效、水力致裂

## 核心要点
本章考核 XFEM（extended finite element method）模拟裂纹起裂与任意路径扩展：XFEM-based cohesive segments 方法、XFEM-based LEFM 方法与 XFEM-based low-cycle fatigue 准则，覆盖准静态、冲击与水力致裂场景。做无需裂尖网格贴合的裂纹扩展分析时查阅。

## 关键概念
- **XFEM 裂纹**：裂纹作为 enriched feature，网格不必贴合裂纹几何；扩展路径由富集函数+额外自由度自由演化。
- **cohesive segments method**：富集单元内指定 cohesive 行为；damage initiation 用 maximum principal stress 准则，damage evolution 用能量型混合模式准则（power law 或 BK law）。
- **XFEM-based LEFM approach**：线弹性断裂力学方法，可与 cohesive 方法对同一模型互验。
- **low-cycle fatigue（Paris law）**：支持 fracture energy release rate–based Paris law（参数 c1, c2, c3, c4, Gthresh/GC, Gpl/GC）与 stress intensity factor–based Paris law（等效 c3, c4）；配 direct cyclic 步做亚临界循环载荷疲劳寿命评估。
- **扩展方向准则**：maximum tangential stress（Erdogan–Sih 1963）：$\hat{\theta}=\cos^{-1}\!\left[\dfrac{3K_{II}^{2}+\sqrt{K_I^{4}+8K_I^{2}K_{II}^{2}}}{K_I^{2}+9K_{II}^{2}}\right]$（提取文本公式排版错乱，此处按 MTS 准则标准形式整理，引用前请回原文核对）；纯 Mode II 理论角 70.5°（原文表述为 70°）。
- **submodeling**：Mode II 疲劳扩展同时用 traditional node-based 与 field import–based 两种子模型方法，裂纹轮廓结果一致。

## 模型设置与对比结论
- **单边缺口（SEN）**：试样一 3 m×3 m×1 m、初裂 0.3 m、纯 Mode I（两端反向位移 0.001 m；疲劳峰值 8e-5 m）；试样二 6 m×3 m×1 m、初裂 1.5 m、纯 Mode II 或混合模式（位移 0.01 m；疲劳峰值 8e-4 m）。E=210 GPa，ν=0.3；cohesive 数据：σmax=220 MPa，G1C=G2C=G3C=42.2×10³ N/m，α=1.0；能量 Paris：c1=0.5, c2=-0.1, c3=4.88e-6, c4=1.15, Gthresh/GC=0.001, Gpl/GC=0.85；K-based Paris：c3=4.17e-19, c4=2.3。**结论**：纯 Mode I 下 XFEM 反力-位移曲线与 cohesive element 结果吻合良好（2D 平面应变与 3D 皆然）；纯 Mode II 下 XFEM 预测扩展角 66.5°，与 MTS 理论 70° 接近；起裂扩展时可在开裂单元面上施加分布压力载荷。
- **含孔板**：0.34×0.2×0.02 m、孔半径 0.02 m、纯 Mode I、位移 0.00055 m；半模型对称；三种网格（原始 2060 平面应变单元、4 倍、16 倍）考核网格敏感性；低周疲劳用"静态步成核 + direct cyclic 步（峰值 1.25 MPa）"两段流程；cohesive 损伤演化用 BK law（材料参数数值在提取文本中缺失）。
- **梁冲击**：0.2286 m 梁、支座距 0.2032 m，0.019 m 偏心边裂（距中跨 0.06604 m）诱发混合模式；中跨施加速度边界 $v_0$=0.06 m/s、$t_0$=1.96e-4 s 模拟动态冲击；E=31.37 GPa、ρ=2400 kg/m³、ν=0.2；σmax=10.45 MPa、G=19.58 N/m、power law 指数 1.0。
- **单边缺口动态剪切**：L=0.003 m、W=0.0015 m、a=0.0015 m，下部施加水平脉冲速度 $v_0$=25 m/s、$t_0$=1.0e-7 s；E=3.24 GPa、ρ=1190 kg/m³、ν=0.35；σmax=100 MPa、G=700 N/m。
- **水力致裂**：直径 160 m 含油岩层圆切片（厚 1 m，半模型对称），CPE4P 为主，另测 C3D8P/C3D8RP/C3D4P/CAX4P/CAX4RP/CPE4RP；四种网格（2/4/8 倍加密）；两步分析：geostatic 步平衡初始孔压与原位应力 → 注液步（1.0e-3 m³/s、140 s），井筒旁富集单元定义为 initially open 让流体进入；裂区法向+切向流动均建模：gap flow 为 Newtonian（粘度 1e-6 kPa·s，约等于水），fluid leakoff 系数 5.879e-10 m/(kPa·s)。

## 常见误区
- **用 XFEM 但不设损伤演化准则**：仅给 damage initiation 不能扩展裂纹，必须配套能量型演化定律（power law / BK）。
- **忽略网格敏感性**：扩展路径与载荷-位移曲线受网格密度影响，本章多算例均以 2–16 倍加密序列考核。
- **疲劳分析漏掉成核步**：低周疲劳可先用静态步在应力集中处成核，再进 direct cyclic 步。
- **水力致裂忘开 initially open**：井筒旁富集单元不开放则流体无法进入裂缝。

## 要点速记
1. XFEM 裂纹无需贴合网格，但必须指定 cohesive 或 LEFM 演化准则。
2. Mode I 基准先用 cohesive element 结果交叉验证。
3. Mode II/混合模式用 MTS 准则校核扩展角（理论约 70°）。
4. 疲劳寿命用 Paris law（能量型或 K 型两套参数）。
5. 子模型两种驱动方式（node-based / field import）结果一致，可任选。
6. 水力致裂必须先 geostatic 平衡，再注液。

## 关联
- **ch017**：传统断裂力学围道积分（与 XFEM 围道积分互补）。
- **ch024**：cohesive 单元分层（delamination）基准。
- **ch016**：土力学 geostatic 步与孔压单元（水力致裂所用）。
- **外部概念**：level set、cohesive zone model、BK 混合模式定律。
