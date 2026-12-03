# Chapter 002: Abaqus/Standard User Subroutines（1/4）——CREEP 至 UCOUPLEDCONSTRESP

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：CREEP、DECURRENT、DFLOW、DFLUX、DISP、DLOAD、FILM、FLOW、FRIC、FRIC_COEF、GAPCON、GAPELECTR、HARDINI、HETVAL、MPC、ORIENT、RSURFU、SDVINI、SIGINI、UAMP、UANISOHYPER_INV、UANISOHYPER_STRAIN、UCOHESIVEOFFSET、UCORR、UCOUPLEDCONSTRESP

## 核心要点
本章覆盖 Abaqus/Standard 用户子程序字母序前四分之一：材料蠕变/溶胀（CREEP）、各类分布载荷与通量（DLOAD/DFLUX/DECURRENT/FILM/FLOW/DFLOW）、接触与界面（FRIC/GAPCON/GAPELECTR/RSURFU）、初始条件（HARDINI/SDVINI/SIGINI）、约束与取向（MPC/ORIENT）以及多场耦合本构 UCOUPLEDCONSTRESP。查"非均匀载荷怎么定义""初始应力/硬化怎么设""自定义 MPC 怎么写"时先定位本章。

## 关键概念
- **JLTYP 载荷类型标识**：DLOAD/DFLUX/FILM/FLOW/DFLOW 均传入 JLTYP 区分面基（=0）、体力（如 1=BXNU/BRNU/BFNU）与单元面基载荷（11–16 对应 S1NU–S6NU/F1NU–F6NU，热壳用 SNEGNU/SPOSNU、FNEGNU/FPOSNU）。
- **flux 导数项（FLUX(2)、H(2)、dsourcedsol 等）**：提供通量/膜系数/电流对解变量的导数可显著改善非线性收敛，强依赖时必须给。
- **solution-dependent state variables（STATEV）**：随解演化的状态变量，CREEP/HETVAL/FRIC 等可在其中更新；定义初值用 SDVINI。
- **degree of freedom mode vs. nodal mode（MPC）**：自由度模式每次调用消去一个自由度；含有限转动的约束必须用 nodal mode。
- **table collection 访问**：UCOUPLEDCONSTRESP 等通过 `include 'aba_tcs_param.inc'` 访问属性/参数表。

## 命令与 API（按主题分组）

### 材料蠕变与溶胀
**CREEP**：定义金属蠕变/溶胀、扩展 Drucker-Prager 蠕变、修正 Drucker-Prager/Cap（凝聚+固结蠕变）、垫片（gasket）蠕变律。
```fortran
      SUBROUTINE CREEP(DECRA,DESWA,STATEV,SERD,EC,ESW,P,QTILD,
     1 TEMP,DTEMP,PREDEF,DPRED,TIME,DTIME,CMNAME,LEXIMP,LEND,
     2 COORDS,NSTATV,NOEL,NPT,LAYER,KSPT,KSTEP,KINC)
```
- 定义 `DECRA(1)`（等效蠕变应变增量，含义随材料模型而变）与 `DESWA(1)`（体积溶胀/固结蠕变增量，Drucker-Prager 与 gasket 时为 0）；隐式积分（`LEXIMP=1`）还需定义 DECRA(2)–(5)、DESWA(2)–(5) 各偏导数。
- `LEND` 标志本次调用在增量步起点还是终点；显式积分每迭代调两次（起点与终点），隐式积分由局部迭代多次调用——代码须防止物理上不合理的传入值引起浮点溢出。
- 蠕变先算、塑性后算：同时定义塑性与蠕变时，传入 CREEP 的应力可能超过屈服应力；有限应变下应变按对数应变、应力按"真应力"解释。

### 分布载荷与通量
**DLOAD**——非均匀分布载荷大小：`SUBROUTINE DLOAD(F,KSTEP,KINC,TIME,NOEL,NPT,LAYER,KSPT,COORDS,JLTYP,SNAME)`。定义 `F`（面载荷 FL⁻²，体力 FL⁻³）；Riks 步中 F 必须是载荷比例因子 λ（即 TIME(1)）的函数；忽略 amplitude 引用；对 PENU/PINU 管单元在刚度积分点调用以算有效轴力 ESF1。

**DFLUX**——传热/质量扩散非均匀通量：`SUBROUTINE DFLUX(FLUX,SOL,KSTEP,KINC,TIME,NOEL,NPT,COORDS,JLTYP,TEMP,PRESS,SNAME)`。定义 `FLUX(1)`（流入模型的通量大小；非默认幅值的瞬态传热须给增量时间平均值）、`FLUX(2)`（传热为 dq/dθ，质量扩散为 dq/dc）；`SOL` 为解变量估值（传热=温度，扩散=浓度）；一阶单元以节点作通量积分点。

**DECURRENT**（2025 FD03 新）——电流密度：`subroutine decurrent(currentsource, dsourcedsol, solutionvar, dsolutionvar, nsolutionvar, predef, dpredef, npredef, coords, ncoords, i_array, niarray, r_array, nrarray, c_array, ncarray)`。定义 `currentsource`（面/面元 CL⁻²T⁻¹、体 CL⁻³T⁻¹）与 `dsourcedsol`（对电势、温度的导数）；`solutionvar(1)`=电势、`solutionvar(2)`=温度；`i_array` 索引用 parameter 名 `i_decurrent_jltyp/kstep/kinc/noel/npt/proc`，`r_array` 用 `ir_decurrent_timestep/timetotal/dtime`；忽略 amplitude 引用。

**FILM**——非均匀膜系数与汇温：`SUBROUTINE FILM(H,SINK,TEMP,KSTEP,KINC,TIME,NOEL,NPT,COORDS,JLTYP,FIELD,NFIELD,SNAME,NODE,AREA)`。定义 `H(1)`（膜系数 JT⁻¹L⁻²θ⁻¹）、`H(2)`（dh/dθ）、`SINK`（汇温）；节点基膜条件时 NOEL/NPT=0 而用 NODE/AREA。

**FLOW / DFLOW**（土体固结渗流）：
- `SUBROUTINE FLOW(H,SINK,U,KSTEP,KINC,TIME,NOEL,NPT,COORDS,JLTYP,SNAME)`：定义渗流系数 `H`（F⁻¹L³T⁻¹）与汇孔压 `SINK`；JLTYP 61–66 对应 Q1NU–Q6NU。
- `SUBROUTINE DFLOW(FLOW,U,KSTEP,KINC,TIME,NOEL,NPT,COORDS,JLTYP,SNAME)`：定义孔液穿越表面的有效流速 `FLOW`（LT⁻¹）。

**DISP**——指定位移边界条件：`SUBROUTINE DISP(U,KSTEP,KINC,TIME,NODE,NOEL,JDOF,COORDS)`，`DIMENSION U(3),TIME(3),COORDS(3)`，定义 `U`（位移/转角及其一、二阶时间导数分量；提取文本中变量说明表缺失，详见原文）。

### 接触与界面
**FRIC**——摩擦模型：`SUBROUTINE FRIC(LM,TAU,DDTDDG,DDTDDP,DSLIP,SED,SFD,DDTDDT,PNEWDT,STATEV,DGAM,TAULM,PRESS,DPRESS,DDPDDH,SLIP,KSTEP,KINC,TIME,DTIME,NOEL,CINAME,SECNAME,MAINNAME,NPT,NODE,NPATCH,COORDS,RCOORD,DROT,TEMP,PREDEF,NFDIR,MCRD,NPRED,NSTATV,CHRLNGTH,PROPS,NPROPS)`。核心是 `LM` 相对运动标志：0=允许相对运动（滑移或弹性粘结，须定义 TAU 及其对滑移/压力的导数 DDTDDG/DDTDDP）；1=刚性粘结（Lagrange 乘子法，无需再定义）；2=点先前张开。仅在接触点闭合（压力为正或过闭合）时调用。

**GAPCON**——间隙热传导（q=k(θA−θB)）：`SUBROUTINE GAPCON(AK,D,FLOWM,TEMP,PREDEF,TIME,CINAME,SECNAME,MAINNAME,COORDS,NOEL,NODE,NPRED,KSTEP,KINC)`。定义 `AK(1)`=k（JT⁻¹L⁻²θ⁻¹）、`AK(2)`=∂k/∂d、`AK(3)`=∂k/∂p（d=间隙、p=压力，后两者仅耦合温度-位移/热电-结构分析需要）等 AK(5) 个量。接触对/通用接触时 A 在从属面、B 在主面；DGAP/GAPUNIT 单元时 A、B 为单元两节点。

**GAPELECTR**——间隙电导（J=σg(φA−φB)）：`SUBROUTINE GAPELECTR(SIGMA,D,TEMP,PREDEF,TIME,CINAME,SECNAME,MAINNAME,COORDS,NODE,NPRED,KSTEP,KINC)`。定义 `SIGMA(1)`=σg 及 SIGMA(2)/(3)=∂σg/∂θA,∂θB、SIGMA(4)=∂σg/∂d、SIGMA(5)=∂σg/∂p（后两项仅全耦合热电-结构分析需要）。

**RSURFU**——用户定义刚性面（接触对）：`SUBROUTINE RSURFU(H,P,TGT,DNDS,X,TIME,U,CINAME,SECNAME,MAINNAME,NOEL,NODE,LCLOSE)`。定义穿透量 `H`（沿刚面外法线，负值=A 在体外）、最近点 `P(3)`、两单位切向 `TGT(3,2)`（其右手叉乘须为外法线；二维只给第一切向，Abaqus 设第二切向为 (0,0,−1)）、法线随弧长变化率 `DNDS(3,2)`（面-面接触不需要）。必须给出局部几何的两种情形：A 真穿透刚面，或增量开始时 A 在接触（`LCLOSE=1`）；面应定义得光滑，不连续会损害收敛。

### 初始条件
**HARDINI**：`SUBROUTINE HARDINI(ALPHA,EQPS,COORDS,NTENS,NCRDS,NOEL,NPT,LAYER,KSPT,LFLAGS,NAMES)`。定义初始等效塑性应变 `EQPS` 与随动/混合硬化的初始背应力 `ALPHA(NTENS,*)`（分量次序同应力分量，三维连续体为 α11,α22,α33,α12,α13,α23）；`LFLAGS(1)`=rebar 标志、`LFLAGS(2)`=多尺度 constituent 标志，`NAMES` 给 rebar/constituent 名。
**SDVINI**：`SUBROUTINE SDVINI(STATEV,COORDS,NSTATV,NCRDS,NOEL,NPT,LAYER,KSPT)`，定义初始 STATEV(NSTATV)。
**SIGINI**：`SUBROUTINE SIGINI(SIGMA,COORDS,NTENS,NCRDS,NOEL,NPT,LAYER,KSPT,LFLAGS,NAMES)`，定义初始应力 `SIGMA(NTENS)`（土体为有效应力）；应先用静力/地应力步校核初始应力场与载荷平衡。

### 约束、取向与幅值
**MPC**——用户多点约束，签名同两种模式：
```fortran
      SUBROUTINE MPC(UE,A,JDOF,MDOF,N,JTYPE,X,U,UINIT,MAXDOF,
     * LMPC,KSTEP,KINC,TIME,NT,NF,TEMP,FIELD,LTRAN,TRAN)
```
- 自由度模式（默认，MDOF=1）：定义 `A(N)`（约束函数对各自由度的导数）与 `JDOF(N)`（自由度标识）；非线性约束还应更新 `UE` 为增量末被消去自由度的精确值，否则 Abaqus 按线性化方程更新、约束不被精确满足。
- nodal mode：`UE(MDOF)`、`A(MDOF,MDOF,N)`（第一列 NDEP×NDEP 子矩阵将被求逆，必须非奇异）、`JDOF(MDOF,N)`（每列从顶部连续填活动自由度，零表示结束）。
- `LMPC`=0 关闭该 MPC（可分析中切换，但会引起平衡突扰）；涉及大转动的约束必须用 nodal mode；MPC 涉及的自由度必须在模型某单元上存在；节点有局部坐标系时 MPC 基于变换后的自由度。

**ORIENT**：`SUBROUTINE ORIENT(T,NOEL,NPT,LAYER,KSPT,COORDS,BASIS,ORNAME,NNODES,CNODES,JNNUM)`，定义局部取向方向余弦 `T(3,3)`（方向不必归一，第二方向不正交时 Abaqus 会正交化）；也用于耦合约束与惯性释放载荷的局部方向。

**UAMP**——用户幅值：`SUBROUTINE UAMP(ampName, time, ampValueOld, dt, nProps, props, nSvars, svars, lFlagsInfo, nSensor, sensorValues, sensorNames, jSensorLookUpTable, AmpValueNew, lFlagsDefine, AmpDerivative, AmpSecDerivative, AmpIncIntegral, AmpDoubleIntegral)`。显式解依赖（传入值均为增量起点）；用 `lFlagsDefine(iComputeDeriv/iComputeSecDeriv/iComputeInteg/iComputeDoubleInteg/iStopAnalysis/iConcludeStep)` 声明需计算的导数/积分或请求停步/结束分析；utility `GetSensorValue(name, jSensorLookUpTable, sensorValues)` 取传感器值（见下方代码示例）。

**UCORR**——随机响应互相关：`SUBROUTINE UCORR(PSD,CORRR,CORRI,KSTEP,LCASE,JNODE1,JDOF1,JNODE2,JDOF2,COOR1,COOR2)`，定义互相关系数实部 `CORRR` 与虚部 `CORRI`（集中/分布载荷按节点-自由度组合调用，基础激励按激励方向组合调用）。

### 多场耦合本构
**UCOUPLEDCONSTRESP**（2025 FD03 新）——全耦合本构响应（应力、热流、各物理场通量、体积产热 qLoss 及其全部偏导数）。签名要点：
```fortran
      subroutine ucoupledconstresp(
     * stress, dDStress_dDStrain, dDStress_dGradT, dDStress_dGradSol,
     * dDStress_dT, dDStress_dSol,
     * qHeat, dqHeat_dDStrain, dqHeat_dGradT, dqHeat_dGradSol,
     * dqHeat_dT, dqHeat_dSol,
     * fluxesSol, dfluxes_dDstrain, dfluxes_dGradT, dfluxes_dGradSol,
     * dfluxes_dT, dfluxes_dSol,
     * qLoss, dqLoss_dDStrain, ..., ! 及各 iCoupledAssemble* 装配标志
     * nDim, nTens, nSolutionVar, props, nprops, predef, dpredef, npredef,
     * statev, statevOld, nstatv, temp, dtemp, solutionVar, dSolutionVar,
     * strain, dStrain, GradT, GradSol, coords, energy, time, dtime,
     * CMNAME, ndi, nshr, celent, dRot, dFgrd0, dFgrd1, noel, npt,
     * kstep, lFlags, kinc, i_array, niarray, r_array, nrarray, c_array, ncarray)
```
- 额外 INCLUDE：`aba_tcs_param.inc`（属性/参数表）、`aba_phcon_param.inc`（普适常数）、`aba_echemsolutionvarloc.inc`（解变量位置参数 i_sol_phiS/phiE/Ce/porP）。
- `stress` 传入增量初应力、须更新为增量末应力；`dDStress_dDStrain` 默认只取对称部分，除非启用非对称求解；strain/dStrain 为机械应变（已减热膨胀应变）；`iCoupledAssemble*` 整型标志数组置 1 表示对应导数项需装配（默认 0）。官方警告：实现任何现实本构需大量开发与测试，强烈建议先在单单元模型上验证。

### 其余条目
- **FRIC_COEF**：定义摩擦系数（FRIC 的简化替代，仅 6 行页面，接口细节见原文页面）。
- **UANISOHYPER_INV / UANISOHYPER_STRAIN**：各向异性超弹（不变量形式 / 应变形式）。页面给出不变量枚举方案（多族纤维时不变量按序编号，ZETA 数组存纤维方向点积项）与导数数组存储约定：UANISOHYPER_STRAIN 中 EBAR 按 NDI 个直接分量+NSHR 个张量剪切分量存储；`DU1` 含 NTENS+1 个分量（最后为对体积比 J 的导数）；`DU2` 含 (NTENS+1)(NTENS+2)/2 个分量、三角存储。
- **UCOHESIVEOFFSET**：粘聚单元粘着/偏移行为，签名含 OFFSETOLD/OFFSETNEW（或 OFFSETCUR）、DELTA、OPENMAX、STRESSOLD/STRESSNEW、DDSDDE（或 STIFFNESS）、STATEV 及通用 i_array/r_array/c_array 数组。

## 代码示例
```fortran
c     UAMP：传感器过零两次后结束分析步（电机幅值控制，节选自官方示例）
      if (tim .le. tAccelerateMotor) then
         AmpSecDerivative  = zero
         AmpDerivative     = omegaFinal/tAccelerateMotor
         ampValueNew       = omegaFinal*tim/tAccelerateMotor
         AmpIncIntegral    = dt*(ampValueOld+ampValueNew)/two
         AmpDoubleIntegral = dt**2*(ampValueOld+ampValueNew)/four
      else
         AmpDerivative     = zero
         ampValueNew       = omegaFinal
         ...
      end if
      vTrans_CU1 = GetSensorValue('HORIZ_TRANSL_MOTION',
     *             jSensorLookUpTable, sensorValues)
      if (vTrans_CU1_old*vTrans_CU1 .le. zero .and.
     *    tim .gt. tAccelerateMotor) svars(2) = svars(2) + one
      if (int(svars(2)).eq.2) then
         ampValueNew = zero
         lFlagsDefine(iConcludeStep)=1   ! 传感器二次过零即结束本步
      end if
```
- **说明**：UAMP 中声明 lFlagsDefine 各导数/积分标志后，用 GetSensorValue 读传感器、用 svars 跨增量记忆状态（旧传感器值与过零计数），并以 iConcludeStep 结束分析步。

## 常见误区
- **CREEP 隐式积分漏给导数**：LEXIMP=1 时 DECRA/DESWA 各偏导数必须准确给出，否则收敛差。
- **DLOAD 忽略 Riks**：Riks 步中 TIME(1) 是 λ，F 未写成 λ 的函数会出错。
- **DFLUX 瞬态非默认幅值给端点值**：必须给时间增量内的平均通量。
- **MPC 大转动用自由度模式**：含三维有限转动必须用 nodal mode，否则约束错误。
- **RSURFU 切向叉乘方向错**：TGT 两切向的右手叉乘必须是外法线，方向反了约束方程就错。
- **SIGINI 不做平衡校核**：初始应力场须先用静力/地应力步验证平衡，尤其含孔压问题。

## 要点速记
1. 分布载荷族（DLOAD/DFLUX/FILM/FLOW/DFLOW/DECURRENT）一律忽略 amplitude 引用，时间变化自己在子程序内定义。
2. 给出通量对解变量的导数（FLUX(2)、H(2)、dsourcedsol）是非线性收敛的关键。
3. FRIC 用 LM 三态（0 滑移/1 刚粘/2 张开）控制摩擦行为，仅在闭合点调用。
4. MPC 非线性约束必须更新 UE，否则按线性化方程更新、约束不精确满足。
5. 初始硬化/应力/状态变量分别用 HARDINI/SIGINI/SDVINI，复杂分布才需要子程序。
6. UCOUPLEDCONSTRESP 先在单单元模型上充分测试，再用于生产分析。

## 关联
- **ch003**：UCREEPNETWORK…UFLUIDCONNECTORLOSS（电化学子程序族、UEL/UFIELD 等）。
- **ch004**：UMAT/UHYPER/UMESHMOTION 等核心材料与网格子程序。
- **ch001**：通用编写规则（INCLUDE、K 命名、精度、并行、调用频率）。
- **外部概念**：*DLOAD/*DFLUX/*FILM/*BOUNDARY/*MPC keyword；About the Element Library 的单元面编号。
