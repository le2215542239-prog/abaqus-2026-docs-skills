# Chapter 008: General Utility Routines / Execution

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Printing Messages to the Message or Status File、Obtaining Abaqus Environment Variables、Obtaining the Abaqus Job Name、Obtaining the Abaqus Output Directory Name、Obtaining Parallel Processes Information、Ensuring Thread Safety、Allocatable Arrays、Terminating an Analysis

## 核心要点
本章汇总通用工具例程（utility routines）：消息打印、环境/作业信息获取、并行进程信息、线程安全（互斥锁与线程局部/全局数组）、分析终止。Standard 与 Explicit 各有一套（后者多以 V 或 XPLB_ 前缀区分），在任意用户子程序中调用。

## 关键概念
- **STDB_ABQERR / XPLB_ABQERR**：向 .msg（Standard）或 .sta（Explicit）文件发消息。
- **GETENVVAR / VGETENVVAR**、**GETJOBNAME / VGETJOBNAME**、**GETOUTDIR / VGETOUTDIR**：取环境变量、作业名、输出目录。
- **GETNUMCPUS / VGETNUMCPUS**、**GETRANK / VGETRANK**、**GETNUMTHREADS**、**get_thread_id**、**GETCOMMUNICATOR / get_communicator**：并行进程/线程信息与 MPI 通信子。
- **MutexInit / MutexLock / MutexUnlock**：100 个预定义互斥锁（编号 1–100）保护共享资源。
- **线程局部数组 vs 全局数组**：SMALocal*Array* 系列为 COMMON BLOCK / SAVE 变量的线程安全替代；全局数组需互斥锁保护。
- **XIT / XPLB_EXIT**：终止分析（不能用 Fortran STOP）。

## 命令与 API

**消息打印** — `CALL STDB_ABQERR(LOP,STRING,INTV,REALV,CHARV)`（Standard）/ `CALL XPLB_ABQERR(LOP,STRING,INTV,REALV,CHARV)`（Explicit），其中 `DIMENSION INTV(*),REALV(*)`、`CHARACTER*8 CHARV(*)`。可向 .msg/.sta 发 informational、warning 或 error 消息。

**环境/作业信息**（字符变量均为 `character*256`）：
- `CALL GETENVVAR('ENVVARNAME', ENVVAR, LENVVAR)` / `CALL VGETENVVAR(...)`：取环境变量值。
- `CALL GETJOBNAME(JOBNAME, LENJOBNAME)` / `CALL VGETJOBNAME(...)`：取当前作业名。
- `CALL GETOUTDIR(OUTDIR, LENOUTDIR)` / `CALL VGETOUTDIR(...)`：取当前作业输出目录。

**并行进程信息**：
- `GETNUMCPUS`（Standard）/ `VGETNUMCPUS`（Explicit 域并行）：返回 MPI 进程数。
- `GETRANK` / `VGETRANK`：返回调用进程 rank（≥0 整数；混合 MPI+线程模式下多个线程返回其父 MPI 进程的 rank）。
- `GETNUMTHREADS`：返回单元循环中活动进程的线程数（任意 Abaqus 用户子程序可调用）。
- `get_thread_id`：返回 Abaqus 分配的线程 ID（主线程 0，其余 1,2,…,N）；Fortran 与 C/C++ 均可调用。
- `GETCOMMUNICATOR`（Fortran，返回 INTEGER）/ `get_communicator`（C++，返回 `MPI_Comm`）：返回 Abaqus 为 worker 进程定义的通信子（类似 MPI_COMM_WORLD）；非 MPI 运行时返回 0，也可用 `MPI_Initialized(flag)` 测试。Fortran 需 `#include <SMAAspUserSubroutines.hdr>`，C++ 需 `#include <mpi.h>` 与 `#include <SMAAspUserSubroutines.h>`。

**线程安全（互斥锁）**：
- `call MutexInit(1)`：初始化互斥锁（共 100 个，编号 1–100 由用户任选）；建议在分析最开始的 UEXTERNALDB/VEXTERNALDB 中初始化。
- `call MutexLock(1)` / `call MutexUnlock(1)`：锁定/解锁临界区；遇锁线程休眠，解锁后逐个进入。
- 一个互斥锁保护一个资源或一组总是一起访问的资源（如一个锁护文件、另一个护 common block），可实现文件访问与变量更新并行。
- C++ 接口同名：`MutexInit(1); MutexLock(1); MutexUnlock(1);`。
- 也可用其他并行编程技巧（如文件操作仅限线程 0），往往比互斥锁性能更好。

**动态数组（Allocatable Arrays）**：
- 线程局部数组：`SMALocalIntArrayCreate(ID,SIZE,INITVAL)` / `SMALocalFloatArrayCreate` 创建或扩缩；`SMALocalIntArrayAccess(ID)` / `SMALocalFloatArrayAccess(ID)` 定位；`SMALocalIntArrayDelete` / `SMALocalFloatArrayDelete` 删除；`SMALocalIntArraySize` / `SMALocalFloatArraySize` 取大小。线程局部数组各线程私有、内存互不重叠（不同线程可有同 ID 的不同数组；同 ID 的 int 与 float 数组也互不相关），无需加锁、比全局数组快，是 COMMON BLOCK 与 SAVE 变量的线程安全替代品。ID 为用户任取正整数，数组存活至显式删除或分析终止。
- 全局数组：所有线程可见共享；创建与写访问须用互斥锁保护（先到线程创建，后到线程仅连接）。
- 结构体数组（全局）：`SMAStructArrayCreate(ID, NUM_ITEMS, ITEM_SIZE, INITVAL)`（INITVAL 可省略则内存清零）、`SMAStructArrayAccess(ID)`（不存在返回 0）、`SMAStructArraySize(ID)`、`SMAStructArrayDelete(ID)`；NUM_ITEMS 上限 INT_MAX；Fortran 返回 INTEGER*8 地址指针，可与本地数组关联后用原生语法（如 `structs(5).a = -51`）；C/C++ 中须用指针修改元素（直接赋值得到的是副本，不改原数组）。

**终止分析** — `CALL XIT`（Standard）/ `CALL XPLB_EXIT`（Explicit）：在任意用户子程序中调用（UEXTERNALDB 除外）以终止分析；必须用它们代替 Fortran `STOP`，以保证分析相关文件被正确关闭。

## 代码示例
```fortran
C     获取 Abaqus MPI 通信子并按并行/单进程分支（页面接口节录）
#include <SMAAspUserSubroutines.hdr>
      integer ABA_COMM_WORLD
      ABA_COMM_WORLD = GETCOMMUNICATOR()
      if (ABA_COMM_WORLD.ne.0) then
C       ...do some parallel work, using MPI ...
      else
C       ...do some work in a single process ...
      end if
```
- **说明**：GETCOMMUNICATOR 返回的通信子可直接用于后续 MPI 通信例程；非 MPI 运行为 0。

```fortran
C     互斥锁保护共享变量（在 UEXTERNALDB/VEXTERNALDB 中初始化）
      call MutexInit( 1 )      ! initialize Mutex #1
      call MutexLock( 1 )      ! lock Mutex #1
C     < critical section : update shared variables >
      call MutexUnlock( 1 )    ! unlock Mutex #1
```
- **说明**：锁 ID 从 1–100 中任选；其他线程遇锁休眠。

## 常见误区
- **用 Fortran STOP 终止分析**：文件不能被正确关闭；必须用 XIT/XPLB_EXIT。
- **在 UEXTERNALDB 中调 XIT**：不允许（该子程序除外）。
- **用 COMMON BLOCK/SAVE 变量做跨子程序数据传递**：线程并行下不安全；改用线程局部数组或加互斥锁的全局数组。
- **互斥锁未初始化就 Lock**：须先在 UEXTERNALDB/VEXTERNALDB 中 MutexInit。
- **C/C++ 中直接给 SMAStructArrayAccess 返回值赋结构体**：得到的是副本；须用指针修改原数组。
- **误以为线程局部数组可跨线程引用**：不能；跨线程共享须用全局数组+锁。

## 要点速记
1. 发消息用 STDB_ABQERR/XPLB_ABQERR；终止用 XIT/XPLB_EXIT，绝不用 STOP。
2. 环境变量、作业名、输出目录分别用 GETENVVAR/GETJOBNAME/GETOUTDIR（Explicit 加 V 前缀）。
3. 混合并行下用 GETRANK+GETNUMTHREADS+get_thread_id 定位进程与线程。
4. MPI 通信前先取 GETCOMMUNICATOR 并判断非零。
5. 共享资源用 MutexInit/MutexLock/MutexUnlock（1–100 号），或干脆把文件操作限制在线程 0。
6. 跨子程序传数据优先 SMALocal*Array*（线程私有免锁）；全局共享用全局数组并加锁。

## 关联
- **ch006**：VEXTERNALDB（互斥锁初始化与并行 MPI 聚集/散发的挂接点）。
- **ch005/ch007**：UEXTERNALDB 为 Standard 侧的对应挂接点。
- **外部概念**：MPI 域分解、混合 MPI+线程并行、竞态条件与临界区。
