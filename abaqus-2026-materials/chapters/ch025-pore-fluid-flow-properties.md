# Chapter 025: Other Material Properties / Pore Fluid Flow Properties

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Pore Fluid Flow Properties；Permeability；Porous Bulk Moduli；Sorption；Swelling Gel；Moisture Swelling

## 核心要点
本章覆盖充液孔隙介质的材料属性：渗透性（Darcy/Forchheimer）、孔隙体积模量、吸湿/脱湿（sorption）部分饱和行为、凝胶膨胀与吸湿膨胀。用于 Abaqus/Standard 耦合孔隙流体扩散-应力分析与 Abaqus/Explicit 不排水孔流-应力分析，典型场景为岩土固结、非饱和渗流、凝胶/泥土膨胀。

## 关键概念
- **孔隙介质**：固体骨架+连通孔隙中孔隙流体；Standard 做完全耦合孔压-位移分析，Explicit 做不排水分析。
- **Forchheimer 定律**：高流速降低有效渗透性（"choking"）；省略速度项即退化为 Darcy 定律（Abaqus/Standard 默认速度系数 β=0 即 Darcy）。
- **Abaqus 渗透性定义 k**：量纲为速度（部分文献称 hydraulic conductivity）；若数据为 k̂（量纲 L²，或 Darcy 单位，k̂ = νk/g，ν 运动粘度），必须换算。
- **饱和渗透性**：由低流速实验获得；可为孔隙比 e（固结问题常见）、温度、场变量函数；各向同性 1 值 / 正交 3 值 / 各向异性 6 值；非各向同性须局部取向。
- **饱和度依赖 kₛ(s)**：s=1 全饱和，s=0 全干；默认 s<1 时 kₛ=s³、s≥1 时 kₛ=1；表格须给 s≤1 区间。
- **孔隙体积模量**：固体颗粒与流体体积模量分别给定（温度函数）；省略或置零表示该相不可压。
- **Sorption**：孔隙压力 u_w 为负（毛细效应）时介质部分饱和；须分别定义吸收（absorption）与脱湿（exsorption）极限曲线及两者间的扫描（scanning）直线；不定义 sorption 则假设全程全饱和；部分饱和方程强不对称，自动启用非对称求解。
- **Swelling gel**：凝胶理想化为等径球形颗粒集合；膨胀率由全膨胀半径、松弛时间、周围饱和度、干半径、堆积极限半径等参数控制；定义参数为 a⁰、a_max、τ₁、f₀ 等（见原页）。
- **Moisture swelling**：骨架体积膨胀为饱和度函数，可逆；对数膨胀应变以初始饱和度为参考；比值 r₁、r₂、r₃ 允许各向异性膨胀。

## 命令与 API
- 湿液比重 γ_w 必须正确指定，即使分析不考虑流体重量（仅计算超孔压）。
- 低渗透材料压力伪振荡：可加稳定化项（把压力投影到应变空间），见 Spurious Oscillations due to Small Time Increments。
- 孔隙介质固体骨架与孔隙流体可各自定义热膨胀（见 ch021）。

## 常见误区
- **渗透性单位混淆**：文献中 L² 量纲的"permeability"须换算成 Abaqus 的速度量纲定义，否则结果差几个数量级。
- **Forchheimer 数据给错形式**：β≠0 时速度系数必须以表格形式定义。
- **部分饱和分析意外**：定义 sorption 会触发非对称求解并显著改变方程性质；不要为全饱和问题定义 sorption。
- **s>1 区间给表**：kₛ 表格只需 s≤1。

## 要点速记
1. 岩土固结给 k(e) 随孔隙比变化；默认 Darcy，需要惯性效应才开 Forchheimer。
2. 湿液比重 γ_w 永远要正确给。
3. 部分饱和三曲线：吸收、脱湿、扫描；缺一不可。
4. 颗粒/流体不可压缩时对应体积模量省略即可。
5. 膨胀类问题区分凝胶膨胀（颗粒堆理想化）与吸湿膨胀（饱和度函数）。
6. 低渗透问题出现压力振荡时启用稳定化系数。

## 关联
- **ch021**：孔隙流体压力顺序耦合与固体颗粒可压缩性。
- **ch023**：质量扩散属性（不同的扩散机制）。
- **外部概念**：有效应力原理、毛细压力、Darcy 定律、Biot 固结。
