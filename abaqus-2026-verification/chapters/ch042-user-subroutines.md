# Chapter 042: User Subroutines

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About user subroutine verification tests

## 核心要点
用户子程序（user subroutine）验证部分的总说明：解释为什么需要子程序、验证测试的定位。查具体子程序（DFLUX、UMAT、VUMAT 等）的验证算例请转 ch043–ch045。

## 关键概念
- **user subroutine**：当常规数据输入方式过于局限时，用于扩展若干 Abaqus 功能的编程接口。
- **编写与接口文档**：各子程序的编写方法与详细说明见在线《Abaqus User Subroutines Guide》，该指南同时列出并解释配套的 utility routines（工具例程）。
- **验证测试定位**：本节测试算例提供证据，表明用户子程序实现产生的结果可与独立计算的解或实验结果对比——即验证策略是"子程序结果 vs 独立参考解"。

## 命令与 API
本章无具体命令；子程序清单见后续三章：
- **ch043**（1/3）：DFLUX、DISP、DLOAD、FRIC、FRIC_COEF、GAPCON、GAPELECTR、HARDINI、HETVAL、RSURFU、SDVINI、UAMP、UANISOHYPER_INV/VUANISOHYPER_INV、UCOHESIVEOFFSET、UCREEPNETWORK、UCURE、UEL、UELMAT、UEPACTIVATIONVOL、UEXPAN、UFLUID、UGENS、UHARD、UHYPER_STRETCH、UINTER
- **ch044**（2/3）：UMAT/UHYPER、UMATHT、URDFIL、USDFLD、UTEMP/VUTEMP/UFIELD/UMASFL/UPRESS、UTRSNETWORK、UVAREL、UVARM、UWAVE/UEXTERNALDB、VDISP、VDLOAD、VFILM、VFRIC/VFRIC_COEF/VFRICTION、VHETVAL、VSDVINI、VUAMP、VUCHARLENGTH、VUCREEPNETWORK、VUEL、VUFIELD、VUGENS、VUHARD、VUHYPER、VUINTER、VUINTERACTION
- **ch045**（3/3）：VUMAT、VUMATHT、VUSDFLD、VUTRSNETWORK、VUVISCOSITY、VWAVE

## 常见误区
- **把 Verification Guide 当子程序语法手册**：本章只提供验证证据；语法、变量表、utility routines 须查《Abaqus User Subroutines Guide》。

## 要点速记
1. 子程序验证的判据是与独立计算解或实验结果对比，不是"能跑通"。
2. 写子程序前先查 User Subroutines Guide，再回本指南找对应验证算例作模板。
3. 以 V 开头的子程序属于 Abaqus/Explicit，其余多为 Abaqus/Standard。

## 关联
- **ch043–ch045**：各子程序的具体验证算例
- **外部概念**：Abaqus User Subroutines Guide、utility routines
