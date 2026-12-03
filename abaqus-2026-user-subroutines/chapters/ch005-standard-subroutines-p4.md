# Chapter 005: Abaqus/Standard User Subroutines（4/4）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：USUPERELASHARDMOD、UTEMP、UTRACLOAD、UTRS、UTRSNETWORK、UVAREL、UVARM、UWAVE、UXFEMCRACK、UXFEMNONLOCALWEIGHT、VOIDRI

## 核心要点
本章为 Abaqus/Standard 用户子程序手册的末段（U–V 字母区），覆盖超弹性硬化、温度/载荷定义、粘弹性时温移位、单元级输出、Aqua 波浪载荷、XFEM 裂纹交互等子程序。查本章时机：需要在 Standard 中自定义非均匀载荷、时温移位函数、单元级输出量或 XFEM 裂面行为时。

## 关键概念
- **USUPERELASHARDMOD**：定义超弹性形状记忆合金（奥氏体/马氏体相变）硬化模型的材料参数子程序。
- **UTRS**：时域/频域粘弹性分析中定义温度-时间移位函数 A（A>0）的子程序。
- **UTRSNETWORK**：并行网络粘弹性/蠕变模型中按网络（network）定义移位函数的新式接口。
- **UVAREL**：定义单元级用户输出变量（UVARE 整单元量、UVARPT 积分点量）。
- **UVARM**：定义材料点级用户输出变量（输出标识 UVARMn），通过 GETVRM 取材料点数据。
- **UTRACLOAD**：定义非均匀分布牵引载荷（大小 ALPHA 与方向 T_USER）。
- **UWAVE**：Abaqus/Aqua 用户自定义重力波运动学（速度、加速度、动压、瞬时波面）。
- **UXFEMCRACK**：定义 XFEM 富集单元裂面间偏移（offset）与罚刚度。
- **UXFEMNONLOCALWEIGHT**：裂尖非局部平均应力/应变的权重函数。
- **VOIDRI**：定义初始孔隙比（initial void ratio）。

## 命令与 API

**USUPERELASHARDMOD** — 需定义 `EMODA, ENUA, EMODS, ENUS`（奥氏体/马氏体弹性模量与泊松比）、`SSAS, SFAS, SSSA, SFSA`（拉伸加载相变开始/结束应力、卸载逆相变开始/结束应力）及 `STATEV`；传入 `CMNAME, EQPLAS`（等效塑性应变）、`NOEL/NPT/LAYER/KSPT/KINC/KSTEP`、`TIME(2), DTIME`、`PROPS(NUMPROPS)`、`PREDEF/DPRED`、`CAS/CSA`（加卸载 σ-T 曲线斜率）及各参数参考值 `EMODAREF…SFSAREF`。

**UTEMP** — `SUBROUTINE UTEMP(TEMP,NSECPT,KSTEP,KINC,TIME,NODE,COORDS)`；定义 `TEMP(NSECPT)` 为指定温度。提取文本中该页仅含接口与导航，变量说明缺失。

**UTRACLOAD** — `SUBROUTINE UTRACLOAD(ALPHA,T_USER,KSTEP,KINC,TIME,NOEL,NPT,COORDS,DIRCOS,JLTYP,SNAME)`。定义 `ALPHA`（载荷大小，面载荷单位 FL⁻²、边载荷 FL⁻¹、边力矩 F；Riks 步中须定义为载荷比例因子 λ 的函数）与 `T_USER`（载荷方向，步内不应变化，否则可能收敛困难）。`JLTYP` 标识载荷类型：TRSHRNU=510+j、TRVECNU=520+j、EDLDNU=540+j、EDNORNU=550+j、EDSHRNU=560+j、EDTRANU=570+j、EDMOMNU=580+j（j 为面/边号）。`DIRCOS` 为参考构形下面/边方向余弦（实体单元法向指向内）。会忽略相关步定义中的 amplitude 引用；不能用于 mode-based 过程的时间变化。

**UTRS** — `SUBROUTINE UTRS(SHIFT,TEMP,DTEMP,TIME,DTIME,PREDEF,DPRED,STATEV,CMNAME,COORDS)`。定义 `SHIFT(1)`（增量开始移位函数）、`SHIFT(2)`（增量结束；频域粘弹性中忽略）。SHIFT ≤ 0 则分析出错终止。先于 UMATHT/HETVAL 调用；可更新 `STATEV`。频域中 `TIME(1)` 为频率、`TIME(2)=-1.0`。

**UTRSNETWORK** — 新式接口：`outputData(io_trs_shift_begin/end)` 须定义；`statev` 可更新；只读信息经 `i_array(i_trs_kstep…i_trs_kspt)`（6 项）、`r_array(ir_trs_step_time/total_time/creep_time/timeinc)`（4 项）、`c_array(ic_trs_material_name)`、`networkid`、`temp/dtemp`、`props(nprops)` 传入。材料名不得以 `ABQ_` 开头。页面附 WLF 移位函数完整示例：`shift = exp(-dln10*C1*(T-θ0)/(C2+(T-θ0)))`，C1/C2/θ0 取自 `props`。

**UVAREL** — `subroutine uvarel(uVarE,uVarPt,jOutput,time,dTime,nuUarE,nuVarPt,noel,nPt,nLayer,nSpt,nRebar,kStep,kInc,nDir,nShr,props,nProps,abqInternal)`。`jOutput=1` 表示本增量有输出请求。可调 `getElMPtVar`（取单元内任意材料点数据）、`getSecVar`、`getUVarElMaterialName`、`getUVarElOrientationName`；材料点数据经 `ARRAY/JARRAY/FLGRAY`（维数 ≥15）回收，浮点为双精度。不能用于线性摄动过程；仅用于含力学自由度的过程。

**UVARM** — `SUBROUTINE UVARM(UVAR,DIRECT,T,TIME,DTIME,CMNAME,ORNAME,NUVARM,NOEL,NPT,LAYER,KSPT,KSTEP,KINC,NDI,NSHR,COORD,JMAC,JMATYP,MATLAYO,LACCFLA)`。`JMAC/JMATYP/MATLAYO/LACCFLA` 须传给 `GETVRM`。`DIRECT(3,3)` 为材料方向余弦，`T(3,3)` 为取向矩阵（梁/桁架不可用）。页面示例：取 `'S'` 与 `'ALPHA'` 相减得到相对屈服面中心的应力位置。

**UWAVE** — `SUBROUTINE UWAVE(V,A,PDYN,DPDYNDZ,SURF,LPDYN,LRECOMPUTE,LUPLOCAL,LUPGLOBAL,LSURF,NDIM,XCUR,XINTERMED,GRAV,DENSITY,ELEVB,ELEVS,SEED,NSPECTRUM,FREQWAMP,TIME,DTIME,NOEL,NPT,KSTEP,KINC)`。`LSURF=0` 时定义 `V`（传入为稳定流速度，需叠加波浪贡献）、`A`、`PDYN`、`DPDYNDZ`（后两者仅浮力载荷需要）；`LSURF=1` 时只返回瞬时波面高度 `SURF`。`LPDYN=1` 只算动压，`LPDYN=0` 只算速度/加速度。随机分析中 `LRECOMPUTE=1` 时可用 `LUPLOCAL`/`LUPGLOBAL` 更新中间构形（逐单元或全局）。`FREQWAMP(2,NSPECTRUM)` 为频率-波幅谱对。竖直方向：2D 为全局 y，3D 为全局 z。

**UXFEMCRACK** — 定义 `OFFSETNEW`（增量末偏移）与 `JFLGOPT`：`JFLGOPT=1` 更新 OFFSETNEW 与罚刚度 `STIFFNESS`；`JFLGOPT=2` 还须更新裂面应力 `STRESSNEW`（=1 时对 STRESSNEW 的修改被忽略）。STIFFNESS 调用前已按基体单元体刚度与特征长度初始化。传入 `DELTA`（当前裂纹张开）、`OPENMAX`（历史最大张开）、`SDEG`、`DIAMETERP/CV`（浆液颗粒直径/浓度）等。页面示例：第 3 步起设 OFFSETNEW=0.15 保持裂缝张开（支撑剂场景），当 OPENMAX 与 DELTA(1) 均大于偏移时将 STIFFNESS 对角清零。

**UXFEMNONLOCALWEIGHT** — `SUBROUTINE UXFEMNONLOCALWEIGHT(WEIGHT,JELNO,NPT,COORDS,CRACKTIPCOORD,NNCRD,RADIUS,KSTEP,KINC,TIME)`；定义标量权重 `WEIGHT`，用于裂尖 `RADIUS` 影响半径内应力/应变平均。

**VOIDRI** — `SUBROUTINE VOIDRI(EZERO,COORDS,NOEL)`；定义初始孔隙比 `EZERO`。提取文本中该页仅含接口与导航（关联 *INITIAL CONDITIONS、渗流-应力耦合分析），变量详表缺失。

## 代码示例
```fortran
C     UTRSNETWORK 示例：WLF 移位函数（props(1)=θ0, props(2)=C1, props(3)=C2）
      parameter( zero=0.0d0, one=1.0d0, dln10=2.30258509299d0)
      outputData(io_trs_shift_begin) = zero
      outputData(io_trs_shift_end) = zero
      temp0 = temp-dtemp
      theta0 = props(1)
      C1 = props(2)
      C2 = props(3)
      outputData(io_trs_shift_begin) =
     &  exp(-dln10*C1*(temp0-theta0)/(C2+(temp0-theta0)))
      outputData(io_trs_shift_end) =
     &  exp(-dln10*C1*(temp-theta0)/(C2+(temp-theta0)))
```
- **说明**：演示 UTRSNETWORK 中用 Williams-Landel-Ferry 模型按当前温度与增量开始温度分别计算增量两端的移位函数。

```fortran
C     UVARM 示例：应力减随动硬化移位张量
      CALL GETVRM('S',ARRAY,JARRAY,FLGRAY,JRCD,JMAC,JMATYP,
     1 MATLAYO,LACCFLA)
      JERROR = JERROR + JRCD
      UVAR(1) = ARRAY(1)   ! ... 共 6 个分量
      CALL GETVRM('ALPHA',ARRAY,JARRAY,FLGRAY,JRCD,JMAC,JMATYP,
     1 MATLAYO,LACCFLA)
      JERROR = JERROR + JRCD
      UVAR(1) = UVAR(1) - ARRAY(1)   ! ... 逐分量相减
      IF(JERROR.NE.0) WRITE(6,*) 'REQUEST ERROR IN UVARM ...'
```
- **说明**：演示 UVARM 中用 GETVRM 取应力与随动移位张量并累加错误码。

## 常见误区
- **UTRS 返回 SHIFT≤0**：分析立即出错终止；移位函数必须恒正。
- **UTRACLOAD 步内改变 T_USER 方向**：会引起收敛困难；方向应在步内保持固定。
- **UXFEMCRACK 设 JFLGOPT=1 却手动改 STRESSNEW**：修改被忽略，应力由 Abaqus 按偏移与刚度计算。
- **UVAREL 用于线性摄动过程**：不支持；仅可用于含力学自由度的过程。
- **UVAREL/UVARM 输出精度**：数据写 .odb 为单精度，双精度结果过大时 .odb 可能溢出（即使子程序内未溢出）。
- **材料名以 ABQ_ 开头**：与内部材料模型冲突，须避免（UTRSNETWORK）。

## 要点速记
1. UTRACLOAD 在 Riks 步中必须把 ALPHA 定义为载荷比例因子 λ 的函数。
2. UTRS/UTRSNETWORK 的移位函数分别走旧式 SHIFT(2) 与新式 outputData 数组接口，勿混用。
3. UVARM 取材料点数据一律经 GETVRM，并记得把 JMAC/JMATYP/MATLAYO/LACCFLA 透传。
4. UWAVE 中 V 传入时已是稳定流速度，需叠加波浪贡献后再返回。
5. UXFEMCRACK 不更新 STIFFNESS 时，Abaqus 沿用其按基体刚度初始化的罚刚度。
6. USUPERELASHARDMOD 的 8 个硬化量（模量、泊松比、4 个相变应力）全部需在子程序内定义。

## 关联
- **ch006/ch007**：VUTEMP、VUTRS、VUSUPERELASHARDMOD 等为对应 Explicit 版本。
- **ch008**：GETVRM、环境变量、线程安全等通用工具例程。
- **外部概念**：WLF 时温等效原理、XFEM 富集单元、Abaqus/Aqua 波浪理论（Airy/Stokes）。
