# Chapter 001: 前言与更新说明（Abaqus User Subroutines Guide / What's New / About User Subroutines and Utilities / About Table Collections / About Event Series）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus User Subroutines Guide、What's New、About User Subroutines and Utilities、About Table Collections, Parameter Tables, and Property Tables、About Event Series

## 核心要点
本章是整本《User Subroutines Guide》的入口：说明指南用途、2024–2026 各版本新增/增强的子程序，以及编写任何用户子程序前必须遵守的通用规则（INCLUDE 文件、命名、精度、内存、并行、调用频率）。写任何子程序前先读本章，再查对应接口章节。

## 关键概念
- **用户子程序（user subroutine）**：用 Fortran（也可用 C/C++）编写、由 Abaqus 在分析中回调的用户代码；接口签名以本指南为准。
- **utility routine**：在用户子程序内部调用的预定义工具例程（如 GETVRM、GETPARTINFO），部分仅适用于特定子程序。
- **aba_param.inc / vaba_param.inc**：Fortran 子程序必含的 INCLUDE 文件（Standard / Explicit 各一），由安装提供，无需手工复制。
- **table collection**：向子程序传用户数据的容器，含 parameter tables（常量）与 property tables（随自变量/温度/场变量变化的属性）。
- **event series**：Abaqus/Standard 中随时间与空间变化的场数据，供 UMDFLUX、UEPACTIVATIONVOL 查询（典型应用：增材制造）。
- **solution-dependent state variables（SDV）**：随解演化的状态变量，在积分点/接触从属节点分配；同组子程序可共享，跨组不可。

## 编写通用规则（About User Subroutines and Utilities）
- **INCLUDE**：Fortran 子程序在参数表后第一句必须 `include 'aba_param.inc'`（Standard）或 `include 'vaba_param.inc'`（Explicit）；若主/子例程间交换变量，各例程都要 include 以保持精度。C/C++ 子程序必须 `#include <omi_for_c.h>`（Fortran-C 接口宏）。
- **命名**：自定义子例程/COMMON 块须以字母 `K` 开头（Abaqus 从不用 K 开头）。C/C++ 名须用 `FOR_NAME` 宏包装，参数按引用传递。
- **变量重定义**：只能改写文档标注为 "variables to be defined" 的变量；改写 "passed in for information" 变量后果不可预知。
- **内存**：大数组必须动态分配（堆而非栈），否则栈溢出导致分析退出；Abaqus 亦提供 Allocatable Arrays 机制。
- **调试**：Standard 的 .msg 文件用 Fortran unit 7，.dat/Explicit .log 用 unit 6（已被 Abaqus 打开，不要再 OPEN）；unit 15–18 或 >100 可自行 OPEN，且须用完整路径名。环境变量 `ABA_PARALLEL_DEBUG` 可打开详细输出、显示编译链接命令并辅助调试。
- **终止分析**：用 XIT（Standard）/ XPLB_EXIT（Explicit），不要用 Fortran `STOP`，以保证文件正确关闭。
- **坐标与编号**：除接口明确声明为局部系外，所有变量（含当前坐标）均以全局坐标系传入；节点/单元号是 Abaqus 内部全局号，需原始号时调 GETPARTINFO/VGETPARTINFO（开销不小，少用），反向查内部号用 GETINTERNAL/VGETINTERNAL。集合/面名传入时加装配与实例名前缀，如 `Assembly1_Part1-1_surf1`。
- **字母数字数据**：材料名、面名等传入时一律大写，比较时（如 UMAT 中 CMNAME 与 'MAT1' 比较）必须用大写。
- **Explicit 精度**：以 a–h、o–z 开头的变量自动取所运行可执行文件的精度（由 vaba_param.inc 定义）；Explicit 子程序为向量接口（nblock 数据块），临时数组可用 `maxblk` 定维。
- **并行**：线程并行下 COMMON 块、共享文件须防竞争，用专门 utility 保证线程安全（见 Ensuring Thread Safety）。
- **SDV 初值**：可直接表格定义，或 Standard 中用 SDVINI 子程序；接触及 VWAVE 的 SDV 初值内部置零。
- **单元删除**：由状态变量（material point）或 element solution-dependent variables（变量 1=激活、0=删除，不可恢复）控制；输出标识 `STATUS`、`ESDV`/`ESDVn`。

## 子程序调用频率
- 定义材料/单元/界面行为的子程序：每个增量步首迭代调两次（用于组集初始刚度），其后每迭代调一次。
- 隐式瞬态动力：零增量前多调两次（算初始加速度，除非抑制）；若检查半增量残差，每增量末再调一次（UVARM 除外）。
- UHARD、UHYPEL、UHYPER、UMULLINS 在平面应力分析中调用更频繁。
- 初值/取向类子程序：第一分析步初始增量首迭代前调用；预定义场类子程序：相关步首个增量首迭代前调用。
- 需要 Abaqus 传入变量的 utility routines：GETNODETOELEMCONN、GETVRM、GETVRMAVGATNODE、GETVRN、IGETSENSORID、IVGETSENSORID、MATERIAL_LIB_MECH、MATERIAL_LIB_HT、getElMPtVar——这些变量（如 GETVRM 需要 UVARM 传入的 JMAC）须原样传递，不可修改或自造。

## What's New（2024 FD01 – 2026 GA）
| 版本 | 新增/增强 |
| --- | --- |
| 2026 GA（2025-11） | **VUTRSNETWORK**（新）：Explicit 并行流变框架下定义非线性粘弹网络的温度-时间移位，等效 Standard 的 UTRSNETWORK；可访问 networkID。 |
| 2025 FD03（2025-06） | 电化学新子程序：DECURRENT、UCOUPLEDCONSTRESP、UECHEMECDBV、UECHEMECDDISS、UECHEMECDLPL、UECHEMECDSEI、UECHEMECDSEIREFORM、UEIGENSTRAIN、UEREF、UINTFLUXGEN（电池仿真）。 |
| 2025 FD01（2025-01） | UHYPER、UHYPER_STRETCH 在并行流变框架下可接收 networkID；**VUHYPER**（新，Explicit 超弹）；PDF 指南随每版更新。 |
| 2024 FD03（2024-06） | **UVAREL**（新）：Standard 单元/积分点级自定义输出变量；配套 getElMPtVar、getSecVar 及 `*ELEMENT USER OUTPUT VARIABLES`；子程序概念性文档并入本指南。 |
| 2024 FD02（2024-04） | VDLOAD 的 velocity 数组更名 `vua` 并扩展为含速度/位移/加速度。 |
| 2024 FD01（2024-02） | UEXPAN 可直接定义场膨胀应变与多孔介质孔隙流体场膨胀应变，参数表扩展以区分热/场膨胀定义。 |

## Table Collections / Parameter Tables / Property Tables
- table collection 命名后可被子程序引用；一个分析可定义任意多个，每个可含任意多张表。
- **parameter table**：先声明类型（参数个数与 integer/float/string 类型，可给默认值）；类型声明全局唯一；同类型多表须加 label。
- **property table**：定义随一个或多个自变量、温度或预定义场变量变化的实数属性；属性数与自变量数由类型声明定，温度/场变量依赖在定义表时声明；数据排布规则同材料数据（单变量升序、线性插值、范围外默认常数、可要求线性外推；多变量按第二、第三…变量升序固定其余变量逐层给出）。
- 材料定义块是 table collection 的特例：Abaqus 以材料名建内部 table collection，该材料相关子程序自动可用其中各表。
- Abaqus/Explicit 默认对 property table 数据做规则化（regularization，默认容差 0.03）以加速查表；可关闭（性能下降）或指定保留某些原始数据点。

## Event Series
- 用于定义随时间/空间变化的场（如增材制造的原料沉积、移动热源），在分析中仅可访问当前时间增量的一个"切片（slice）"。
- 先声明 event series 类型（决定字段数），再以时间递增的离散事件列表给出各字段；Abaqus 不在事件间插值，解释由用户负责。
- 类型与定义全局唯一；事件时间默认 step time，可改用 total time。
- 数据可来自 SIM 数据库文件（须含完整类型声明，文件名不带扩展名，可改名引用）或独立输入文件；可对事件坐标施加平移/旋转。
- 查询接口见 Accessing Abaqus Event Series Data；使用方为 UMDFLUX、UEPACTIVATIONVOL。

## 常见误区
- **忘记 include aba_param.inc/vaba_param.inc**：导致精度/接口错误；C/C++ 忘记 `FOR_NAME` 宏会链接失败。
- **改写了只读传入变量**：结果不可预知——只写 "variables to be defined"。
- **用大数组放在栈上**：栈溢出直接退出，必须动态分配。
- **用 STOP 终止分析**：文件可能未正确关闭，应调 XIT/XPLB_EXIT。
- **SDV 跨组共享假设**：同组子程序可共享 SDV，不同组之间不能。
- **把内部节点/单元号当原始号**：传入的是 Abaqus 内部全局号，需要原始编号必须调 GETPARTINFO。

## 要点速记
1. 每个 Fortran 子程序参数表后第一句写 `include 'aba_param.inc'`（或 `vaba_param.inc`）。
2. 自定义子例程与 COMMON 块一律以 K 开头命名。
3. 只改写文档标注"to be defined"的变量。
4. 调试输出写 unit 7（.msg）或 unit 6（.dat/.log），用户文件用 unit 15–18 或 >100 并给完整路径。
5. 终止分析调 XIT（Standard）/XPLB_EXIT（Explicit），不要用 STOP。
6. 字母数字比较（如 CMNAME）一律用大写。
7. 查 2026 新功能先核对 What's New 表，尤其电化学子程序族与并行流变框架 networkID 增强。

## 关联
- **ch002–ch004**：Abaqus/Standard 各子程序接口（CREEP…UMAT…USETTLING），本章通用规则对它们全部适用。
- **ch005 及以后**：Abaqus/Explicit 子程序（VUHYPER、VUTRSNETWORK 等）与 utility routines 详述。
- **外部概念**：Abaqus Analysis Guide 的 Initial Conditions、Predefined Fields、Regularizing User-Defined Data；Fortran Unit Numbers；Ensuring Thread Safety。
