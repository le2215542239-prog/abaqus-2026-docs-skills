# Chapter 28: Postprocessing of Abaqus Results

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About user postprocessing of Abaqus results files

## 核心要点

本章介绍用户自定义后处理程序（Fortran）读写 Abaqus 结果文件（.fil）的基础设施：512 字缓冲 ARRAY/JRRAY、文件单元号与格式变量、初始化子程序 INITPF/DBRNU。需要绕过 CAE/Viewer 直接批量处理 .fil 结果文件时查阅。

## 关键概念

- **结果文件缓冲**：Abaqus 用 512-word 缓冲 `ARRAY` 读写结果文件数据记录，维数为 `ARRAY(513)`。
- **整实等价**：整型等价数组 `JRRAY(513)`（64 位机）或 `JRRAY(2,513)`（32 位机）；用 `EQUIVALENCE` 语句把 ARRAY 与 JRRAY 关联，简化同一记录中实数/整数的混合操作。
- **文件单元与格式**：`LRUNIT(2,NRU)` 保存各输入结果文件的 Fortran 单元号与格式；`LRUNIT(1,n)` 为第 n 个文件单元号，`LRUNIT(2,n)` 为格式（1=ASCII，2=binary）；输出文件格式由 `LOUTF` 同样定义。
- **文件命名**：根文件名存于字符变量 `FNAME`；根名大小写与用户定义一致，扩展名由 Abaqus 以小写定义。
- **初始化调用**：`INITPF` 完成文件级初始化，`DBRNU` 连接单元号。

## 命令与 API

```fortran
CALL INITPF(FNAME, NRU, LRUNIT, LOUTF)
CALL DBRNU (JUNIT)
```

| 变量 | 含义 |
| --- | --- |
| `FNAME` | 输入/输出结果文件根名（字符型） |
| `NRU` | 待处理结果文件个数 |
| `LRUNIT(1,n)` | 第 n 个文件的 Fortran 单元号 |
| `LRUNIT(2,n)` | 第 n 个文件格式：1=ASCII，2=binary |
| `LOUTF` | 输出文件格式：1=ASCII，2=binary |
| `JUNIT` | DBRNU 连接的 Fortran 单元号 |

## 代码示例

```fortran
      DIMENSION ARRAY(513)
      INTEGER JRRAY(513)          ! 64-bit；32-bit 用 JRRAY(2,513)
      EQUIVALENCE (ARRAY, JRRAY)
      DIMENSION LRUNIT(2,NRU)
      ...
      CALL INITPF(FNAME, NRU, LRUNIT, LOUTF)
      CALL DBRNU(JUNIT)
```
- **说明**：用户后处理程序的标准初始化骨架；先填好 FNAME/LRUNIT/LOUTF 再调 INITPF，随后 DBRNU 接管文件连接。记录的具体变量布局见 "Accessing the Results File Information"。

## 常见误区

- **维数写错**：ARRAY 必须声明为 (513)（512 字缓冲 + 附加字），写成 512 会越界。
- **32/64 位 JRRAY 声明混淆**：64 位用一维 `JRRAY(513)`，32 位用 `JRRAY(2,513)`；二者不可互换。
- **忘记 EQUIVALENCE**：不显式等价 ARRAY/JRRAY 会导致整实转换手工处理出错。
- **大小写假设**：扩展名一律小写由 Abaqus 控制，不要假设与 FNAME 大小写一致。

## 要点速记

1. 后处理程序初始化两步走：填变量 → INITPF → DBRNU。
2. 512 字缓冲 + EQUIVALENCE 是读写 .fil 记录的固定套路。
3. ASCII=1、binary=2，输入输出格式分别用 LRUNIT(2,:) 与 LOUTF 指定。
4. 记录内变量布局细节查 "Accessing the Results File Information"。

## 关联

- **ch029**：FJOIN/FPRIN/FPERT/FRAD/FELBOW 等具体后处理程序示例。
- **外部概念**：Fortran EQUIVALENCE、Fortran 单元号、Abaqus .fil 结果文件格式。
