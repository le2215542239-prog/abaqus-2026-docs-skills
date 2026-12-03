# Chapter 014: Analysis Procedures and Techniques / Dynamic analysis

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Modal dynamic analysis with baseline correction、Steady-state dynamic（2D elements / infinite elements）、Random response analysis、Single DOF spring-mass systems、Linear kinematics element tests、Mass scaling

## 核心要点

本章验证动力学分析程序：modal dynamic 基线修正、steady-state dynamic（含无限元）、随机响应、显式单自由度系统、小位移理论与质量缩放。配置动力学分析步或核对基准响应数字时查本章。

## 各组算例要点

### Modal dynamic 基线修正（B23/CAX4H，Standard）
- **考核功能**：加速度时程基线修正（baseline correction）、primary 与 secondary base motion。
- **模型**：单单元 B23 悬臂，正弦形加速度时程（一个正弦周期）；用 Baseline correction of accelerograms 的公式解析计算抛物线修正。
- **关键数字**：抛物线修正三常数 C1=−0.8308、C2=0.4207、C3=2.1717（pmodbase.inp/pmodbas2.inp/pmodbas2a.inp）。

### Steady-state dynamic 二维单元（CPE/CPS 全系，Standard）
- **考核功能**：direct-solution 与 subspace-based steady-state dynamic（带阻尼）。
- **模型**：方板一边固定、对边谐和压力；E=20 GPa、ν=0、ρ=8000 kg/m³；材料阻尼为质量+刚度比例阻尼（α=5.36、β=7.46×10⁻⁵）；谐和力 F=30000 N/m，f=10–15 Hz。
- **参考解（mode-based 对照）**：峰值位移 16.90 mm、峰值应力 0.478 N/mm²、频率 12.18 Hz；3 节点单元 17.55/0.481/12.07，6 节点 16.46/0.539/12.4x（提取文本末位截断）。

### Steady-state dynamic 无限元（CIN3D8/CIN3D12R/CIN3D18R/CINAX4/CINAX5R/CINPE4/CINPE5R/CINPS4/CINPS5R，Standard）
- **考核功能**：direct-solution steady-state dynamic 中的无限元。
- **模型**：单个无限元连接一个常规连续体单元；施加平面波与剪切波。
- **参考解**：用 dashpot 替代无限元的模型——平面波阻尼系数 cp=ρ·cp（纵波速）、剪切波 cs=ρ·cs（提取文本中公式符号缺失，按文字描述）；E=1.0、ν=0.1、ρ=0.01；波幅 1.0×10⁻⁴ 沿 CD 边。

### 随机响应（B21，Standard）
- **考核功能**：correlated 与 uncorrelated random base motions。
- **模型**：两单元悬臂梁，地面加速度激励全局自由度 1 与 6；白噪声功率谱密度；先用 frequency 步提取模态；只用前两阶模态、各模态阻尼比 0.01。
- **步设计**：Steps 2/3 测相关/不相关激励；Steps 4/5 测任意 load case 编号（Steps 2 与 4 结果应相同，3 与 5 应相同）。
- **验证结论**：各频率（含固有频率）处响应 PSD 与手算一致。

### 单自由度弹簧-质量系统（SPRINGA/MASS/DASHPOTA/CPE4R，Explicit）
- **考核功能**：时间积分、非线性弹簧与 dashpot、分布载荷、点载荷、重力。
- **模型**：六个单自由度系统，各由两个弹簧连接一个只允许竖向运动的 CPE4R 单元。
- **验证结论**：Case 1/2/3 解相同且与解析解一致；Case 6 因 dashpot 振幅减小；Case 4 与附加质量解析解一致；Case 5 无解析解但定性正确；两个输入文件设计为给出相同结果。

### 线性运动学（20 类单元，Explicit）
- **考核功能**：小位移变形理论（small-displacement theory）。
- **模型**：单单元，全部自由度指定（无动态效应），施加所有适用的基本变形模式；总应变取大值以证明结果保持线性、不受当前构形变化影响；E=1.0×10⁵、ν=0.33、ρ=1000。
- **验证结论**：各单元对其基本变形模式给出正确结果（如二维桁架的纵向/横向两模式）。

### 质量缩放（fixed 与 variable mass scaling）
- **考核功能**：每个可缩放单元的质量矩阵生成。
- **模型**：参考单元（不缩放）与测试单元对，几何相同、材料除密度外相同；测试单元密度用 FACTOR 参数缩放，使单元质量矩阵与参考单元一致；等效位移（梁/壳含转动）激励动态响应；允许 rebar 的单元均含 rebar；膜/壳分有无 nodal thickness。
- **验证结论**：各单元对约束节点反力历史几乎一致。

## 常见误区

- **随机响应忘做 frequency 步**：random response 是 modal-based 程序，必须先提取模态。
- **基线修正只修正记录段**：文档对记录的整个时长做修正，抛物线常数依赖记录总时长。
- **无限元当吸波精确边界用**：无限元验证以 dashpot 等效模型为参考，非精确解。
- **质量缩放验证只比位移**：判据是约束节点反力历史一致；密度 FACTOR 缩放须保证质量矩阵严格相等。

## 要点速记

1. 基线修正基准：正弦加速度时程 + 抛物线修正常数 −0.8308/0.4207/2.1717。
2. 二维 SSD 参考解：16.90 mm / 0.478 N/mm² / 12.18 Hz（α=5.36、β=7.46×10⁻⁵）。
3. 随机响应用前两阶模态 + 阻尼比 0.01 + 白噪声 PSD，可与手算对照。
4. Explicit 单自由度六工况是时间积分与弹簧/阻尼器验证的最小集。
5. 小位移理论用大应变指定场验证结果与构形无关。
6. 质量缩放按 FACTOR 调密度，反力历史与参考一致为合格。

## 关联

- **ch012**：structural/material damping 材料侧验证。
- **ch016**：substructuring 中的频率提取与动力学。
- **ch003**：特征值提取（模态分析的前置）。
- **外部概念**：Rayleigh 阻尼（α/β）、PSD 随机振动、dashpot 吸波边界。
