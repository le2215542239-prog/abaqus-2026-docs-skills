# Chapter 038: Product Index

> 来源：Abaqus Keywords Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard, Abaqus/Explicit, Abaqus/CAE, Abaqus/AMS, Abaqus/Aqua, Abaqus/Design（按产品划分的 keyword 索引）

## 核心要点
本章是按求解产品组织的 keyword 适用性索引：每个 keyword 页头部的 "Products" 行决定它能在哪个求解器中使用。查"某 keyword 在 Explicit 里有没有"、Aqua/AMS/Design 这些小众产品支持哪些 keyword 时用本章。

## 关键概念
- **Products 行**：每个 -r- keyword 页第一行标注适用产品（Abaqus/Standard、Abaqus/Explicit、Abaqus/CAE、Abaqus/AMS、Abaqus/Aqua、Abaqus/Design 的组合）。
- **Abaqus/Standard 索引**：约 535 个 keyword，功能全集（隐式静力/动力、热、耦合场、岩土、子结构）。
- **Abaqus/Explicit 索引**：约 349 个 keyword，显式动力子集（冲击、接触、大变形、失效）。
- **Abaqus/CAE 索引**：约 377 个 keyword，指明哪些 keyword 能在 CAE 各模块中交互定义（其余只能手写输入文件）。
- **小众产品**：AMS（2 个）、Aqua（9 个）、Design（7 个），各自是严格限定的补充列表。

## 命令与 API（各产品索引内容）

### Abaqus/Standard（≈535 个）
覆盖全部分析过程与模型数据。Standard 有而 Explicit 没有的代表性 keyword：
- 分析过程：*BUCKLE、*COMPLEX FREQUENCY、*COUPLED TEMPERATURE-DISPLACEMENT、*COUPLED THERMAL-ELECTRICAL、*COUPLED THERMAL-ELECTROCHEMICAL、*DIRECT CYCLIC、*ELECTROMAGNETIC、*GEOSTATIC（见 ch015）、*STEADY STATE TRANSPORT、*SUBSTRUCTURE GENERATE、*VISCO。
- 材料：*CAP CREEP、*CLAY PLASTICITY（Standard/Explicit 均有，此处指专属项）、*CONCRETE、*CREEP、*CURE KINETICS 系列、*DRUCKER PRAGER CREEP、*POROUS ELECTRODE THEORY、*SOLID ELECTROLYTE THEORY。
- 接触/约束：*CHANGE FRICTION、*CONTACT INTERFERENCE、*CONTACT PERMEABILITY、*CONTACT STABILIZATION、*DEBOND、*SLIDE LINE。
- 输出/诊断：*CONTACT FILE、*CONTACT PRINT、*EL PRINT、*ENERGY PRINT、*MATRIX * 系列、*POST OUTPUT。

### Abaqus/Explicit（≈349 个）
显式专属或显式特色 keyword（Standard 无）：
- 载荷/边界：*BLOCKAGE、*DECHARGE 之外 Explicit 特有的通用接触质量控制、*CONTACT MASS SCALING。
- 材料/失效：*BRITTLE CRACKING、*BRITTLE FAILURE、*BRITTLE SHEAR、*BULK VISCOSITY、*CHARACTERISTIC LENGTH、*CONCRETE FAILURE、*EOS、*REACTION RATE、*TENSILE FAILURE、*SHEAR FAILURE、*PLY FABRIC * 系列。
- 粒子/DEM/SPH：*PARTICLE GENERATOR * 系列、*CLUSTER MASS INERTIA TABLE、*SPH SURFACE BEHAVIOR、*PROBABILITY DENSITY FUNCTION。
- 质量控制：*FIXED MASS SCALING、*VARIABLE MASS SCALING、*SCALE MASS 之外的质量缩放体系、*SUBCYCLING。
- 检测/停止：*STEADY STATE CRITERIA、*STEADY STATE DETECTION、*EXTREME * 系列监控。

### Abaqus/CAE（≈377 个）
CAE 索引不是独立功能集，而是标注哪些 keyword 可在 CAE 模块里交互定义，并给出对应模块（Property / Step / Interaction / Load / Job 等）。典型映射：
- Property module：材料与截面类（*MATERIAL 系、*SHELL SECTION、*SOLID SECTION、*BEAM SECTION 等）。
- Step module：分析过程与输出（*STATIC、*DYNAMIC、*STEP、*OUTPUT 系）。
- Interaction module：接触与约束（*CONTACT 系、*TIE、*COUPLING、*SFILM/*SRADIATE 等热相互作用）。
- Load module：载荷与边界（*BOUNDARY、*CLOAD、*DLOAD、*TEMPERATURE、*PRE-TENSION SECTION）。
- 注意：许多 keyword 页标 "Abaqus/CAE Unsupported"（如 *RADIATION FILE、*SLIDE LINE），只能手写输入文件。

### Abaqus/AMS（2 个）
仅 *FREQUENCY、*SUBSTRUCTURE DAMPING——AMS 作为附加产品配合子结构/模态分析使用。

### Abaqus/Aqua（9 个）
*AQUA（洋流）、*C ADDED MASS、*CLOAD、*D ADDED MASS、*DLOAD、*INITIAL CONDITIONS、*SURFACE SECTION、*WAVE、*WIND。海洋工程环境载荷在 Standard/Explicit 分析上叠加。

### Abaqus/Design（7 个）
*CONTACT RESPONSE、*DESIGN GRADIENT、*DESIGN PARAMETER、*DESIGN RESPONSE、*DSA CONTROLS、*ELEMENT RESPONSE、*NODE RESPONSE——设计灵敏度分析（DSA）专用，配 *STEP 的 DSA 参数。

## 代码示例
```text
** keyword 页头部 Products 行示例（决定可用求解器）
Products: Abaqus/Standard  Abaqus/Explicit  Abaqus/CAE
Type: Model data
Level: Part  Part instance
```
- **说明**：Products 行列出全部适用产品；Type 区分 Model data / History data；Level 指明可出现的层级（Model / Part / Part instance / Assembly / Step）。

## 常见误区
- **把 Standard 专属过程写进 Explicit 输入文件**：如 *VISCO、*SUBSTRUCTURE GENERATE——求解器直接报 keyword 不支持错误。
- **以为 CAE 索引=功能全集**：CAE 不支持的 keyword 仍可在 input 文件中使用（需手工编辑或 Keywords Editor）。
- **Aqua 载荷单独运行**：*WAVE/*WIND 只是载荷定义，必须叠加在 Standard/Explicit 结构分析之上。
- **忽略 Type/Level**：History data keyword（如 *CLOAD）放在 Step 外、或 Model data 放在 Step 内都会报错。

## 要点速记
1. 用 keyword 前先看页头 Products 行确认求解器适用性。
2. Standard≈535 / Explicit≈349 / CAE≈377：Explicit 约为 Standard 子集加显式专属功能。
3. AMS 仅 2 个、Aqua 仅 9 个、Design 仅 7 个 keyword——小众产品列表极短，直接背下来。
4. CAE 索引同时给出模块映射，手写 input 时按 Type/Level 放置 keyword。
5. 遇 "keyword not valid for this product" 报错，回本索引核对。

## 关联
- **ch002–037**：各字母段 keyword 的完整定义；本章是其产品维度交叉索引。
- **外部概念**：Abaqus/Standard 隐式求解器、Abaqus/Explicit 显式求解器、设计灵敏度分析（DSA）、Abaqus/Aqua 海洋工程模块。
