# Chapter 030: Creating and analyzing a model using the Abaqus/CAE modules（18/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Buckle、Complex frequency、Modal dynamics、Random response、Response spectrum、Steady-state dynamics（Direct/Modal/Subspace）、Substructure generation、time-harmonic electromagnetic；输出请求创建与编辑、step control、integrated output section、restart/diagnostic/monitor、time points、ALE 域/约束/控制、general solution controls

## 核心要点
本章上半是 **Linear perturbation** 类 procedure 的配置，下半是 Step 模块中输出与控制对象的详细操作步骤。查本章的场景：动力学摄动分析配置、精细管理输出请求、ALE 自适应网格设置。

## 关键概念
- **Buckle**：Eigensolver 选 Lanczos 或 Subspace iteration（多阶模态时 Lanczos 一般更快）；Other tab 矩阵存储不可改——特征值屈曲只支持对称矩阵，Abaqus/Standard 对称化刚度矩阵所有贡献。
- **Complex frequency**：Other tab 可选 Matrix solver（solver default / Unsymmetric / Symmetric）；可勾 **Evaluate dependent properties at frequency** 指定频率相关材料属性的求值频率。
- **Steady-state dynamics**：Direct（物理自由度直接求解）、Modal（模态叠加）、Subspace（子空间投影）三种；Basic tab 选 **Compute real response only**（忽略阻尼、省时）或 **Compute complex response**；Scale 选 Logarithmic/Linear 划分频率区间；可勾 Use eigenfrequencies 细分频率。
- **Response spectrum**：Excitations 字段选方向组合方法（Single direction 等：先方向求和后模态求和）。
- **Substructure generation**：Substructure identifier 填 1–9999 整数（库中存为 Z+数字）；可勾 Evaluate recovery matrix。
- **Time points**：命名的输出时刻集合；逐个输入或 **Specify using delimiters** 按区间+增量定义（两法互斥）；可从 ASCII 文件导入。

## 命令与 API（界面操作路径）

- **Modal dynamics**：Basic tab 选是否 **Use initial conditions**（承接上一步初始条件）；**Damping** tab 定义模态/频率阻尼。Random response 同有 Damping tab；要 Mises 应力 PSD/RMS：前置 frequency 步 field 输出选 S（应力分量与不变量），random 步 history 输出 Domain=Set 选 **MISES** 变量。
- **Time-harmonic electromagnetic**：Other tab Matrix storage 三选一。
- **创建输出请求**：Output→**Field Output Requests→Create / History Output Requests→Create** → 命名、选 Step → Continue 进编辑器。
- **编辑输出请求**：Output→…→Manager → 选步 → **Edit**；只有在其**创建步**编辑才能改 Domain（Whole model + Exterior only / Set / 等）；顶部显示请求名、步、procedure。
- **Step control**：Other→**Step Control→Create/Manager**；Edit Step Control 编辑器：Action（默认 Continue）、DT Refinement（默认 Yes）、Tolerance（默认 0.001）+ 数据表（仅所需列可编辑）。
- **Integrated output section**：Output→Integrated Output Sections→Create → 选 surface（视口/Region Selection；混合模型可选 Geometry/Mesh）；默认锚定全局原点；**Anchor at reference point**：可勾 Move point to center of surface；Point motion 选 **Average translation and rotation / Average translation**；CSYS 默认全局，可换局部系并勾 Project orientation onto surface。
- **Restart requests**：Output→Restart Requests；Standard 按 Frequency（增量数）或 Intervals（时间间隔数，勾 **Time Marks** 在精确时刻写）；默认不写；Explicit 默认每步首尾写。
- **Diagnostic printing**：Output→Diagnostic Print；Standard 写 .msg、Explicit 写 .sta；不影响 ODB 诊断。
- **DOF Monitor**：Output→DOF Monitor；值报给 Job 模块、.sta（和 Standard 的 .msg）。
- **ALE 域**：Other→ALE Adaptive Mesh Domain→Manager → 选步 Edit → 勾 Use the ALE adaptive mesh domain below → 选 Region（红高亮）→ 可关联自定义 mesh controls → 填 **Frequency**（每多少增量重划）与 **Remeshing sweeps per increment**；Explicit 另有 **Initial remeshing sweeps**。
- **ALE 约束**：Other→ALE Adaptive Mesh Constraint；约束网格运动——让节点独立运动或强制跟随材料。
- **ALE controls**：Other→ALE Adaptive Mesh Controls，分 Standard 与 Explicit 两套参数。
- **General solution controls**：Other→General Solution Controls→Customize（仅 general Standard 步）。

## 常见误区
- **期望在非创建步改输出 Domain**：只有在请求的创建步编辑时才能改区域，传播步中不行。
- **time points 两种定义混用**：逐点法与区间法互斥，不能混合。
- **Integrated output section 的参考点连到模型**：参考点不得与有限元模型其他部分相连。
- **忘记 ALE 频率设置**：默认每增量重划代价高；按变形速率设 Frequency 与 sweeps。
- **random response 没请求 MISES**：Visualization 无法算 Mises 应力 PSD/RMS。

## 要点速记
1. 稳态动力学三选一：精度用 Direct，大模型用 Modal 或 Subspace。
2. 无阻尼近似用 Compute real response only 显著省时。
3. 屈曲分析矩阵恒对称，不要找矩阵存储选项。
4. ALE 域按步配置，域选区用 set 更稳妥。
5. 重启频率按"增量数"或"时间间隔数"填，Standard 要精确时刻勾 Time Marks。
6. 关键响应时段用 time points 做不规则加密采样。

## 关联
- **ch028**：输出请求传播与管理器概念。
- **ch029**：general 类 procedure 配置。
- **ch003**：step-dependent manager 的 suppress/resume 机制。
- **外部概念**：子结构恢复矩阵、功率谱密度（PSD）、ALE 方法。
