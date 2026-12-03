# Chapter 046: Python commands / Model commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Model object、KeywordBlock object

## 核心要点
Model 是 Abaqus/CAE 脚本的核心容器对象（`mdb.models[name]`），汇集部件、装配、材料、截面、步、载荷、边界条件、相互作用、输出请求等全部仓库；KeywordBlock 提供输入文件 keyword 级别的直接编辑。写建模脚本时几乎所有路径都从 Model 出发。

## 关键概念
- **Model(name, ...)**：创建模型；物理常数参数 `stefanBoltzmann`、`absoluteZero`、`universalGas`（None=不设）、`waveFormulation`（声学入射波形式 NOT_SET/SCATTERED/TOTAL，默认 NOT_SET）。
- **重启动参数**：`restartJob`（生成重启动数据的作业名）、`restartStep`（起始步名）、`restartIncrement`（增量/间隔/迭代/循环号，或 STEP_END 表示步末）、`endRestartStep`（是否在 restartIncrement 处终止该步）。
- **子模型参数**：`globalJob`（生成全局模型结果的作业名）、`shellToSolid`（壳全局模型驱动实体子模型）。
- **linkedParts / linkedInstances**：跨模型链接的部件/实例对应表（元组的元组）。
- **copyConstraints / copyConnectors / copyInteractions**：本模型被其他模型实例化时，其约束/连接器/相互作用是否随附。
- **noPartsInputFile**：ON 时写无部件/装配结构的输入文件。
- **KeywordBlock**：`mdb.models[name].keywordBlock`；`synchVersions(storeNodesAndElements=True)` 将模型改动同步到 `sieBlocks` 成员并更新 `lastSynchCount`。

## 命令与 API
Model 的主要仓库成员（均为 repository，按键访问）：

| 成员 | 内容 |
|---|---|
| `rootAssembly` | Assembly 对象 |
| `parts` / `sketches` | Part / ConstrainedSketch 仓库 |
| `materials` / `sections` / `profiles` / `calibrations` | 材料、截面、梁剖面、标定 |
| `steps` / `timePoints` | 分析步、时间点 |
| `boundaryConditions` / `loads` / `predefinedFields` | 边界条件、载荷、预定义场 |
| `constraints` / `interactions` / `interactionProperties` | 约束、相互作用及其属性 |
| `contactControls` / `contactInitializations` / `contactStabilizations` | 接触控制/初始化/稳定化 |
| `amplitudes` / `analyticalFields` / `discreteFields` / `filters` | 幅值、解析场、离散场、滤波器 |
| `fieldOutputRequests` / `historyOutputRequests` / `integratedOutputSections` | 输出请求 |
| `adaptiveMeshConstraints` / `adaptiveMeshControls` / `remeshingRules` | 自适应网格 |
| `optimizationTasks` / `tableCollections` / `eventSeriesTypes` / `eventSeriesDatas` | 优化任务、表集合、事件序列 |
| `keywordBlock` / `featureOptions` | KeywordBlock / FeatureOptions 对象 |
| `lastChangedCount` / `description` | 变更时间戳 / 描述 |

KeywordBlock：
- `synchVersions(storeNodesAndElements=True)`：同步模型编辑到 sieBlocks；`storeNodesAndElements=True`（默认）会同时保存 *NODE/*ELEMENT 数据行，数据库变大、同步变慢；仅当要修改节点/单元数据行时才用 True，只读建议从 Mdb 其他位置访问。
- 首次调用前 `sieBlocks` 为空；调用后 `lastSynchCount` 置为 Mdb 当前计数，用于判断是否需再次同步。

## 代码示例
```python
m = mdb.models['Model-1']
m.setValues(stefanBoltzmann=5.67e-8, absoluteZero=-273.15,
            description='thermal stress model')
# 重启动设置
m.setValues(restartJob='Job-1', restartStep='Step-2',
            restartIncrement=STEP_END)
# keyword 级编辑
kb = m.keywordBlock
kb.synchVersions(storeNodesAndElements=False)
for block in kb.sieBlocks:
    print(block[:80])
```
- **说明**：演示设置物理常数、重启动参数，以及 KeywordBlock 同步与遍历。

## 常见误区
- **synchVersions(True) 的代价**：存储 *NODE/*ELEMENT 数据行会让 .cae 接近输入文件大小并拖慢同步；只读节点坐标时不要开。
- **先同步再读**：`sieBlocks` 首次调用前为空，忘记 synchVersions 会读到空块。
- **restartIncrement=STEP_END**：要选步末必须用 SymbolicConstant STEP_END，不是字符串。

## 要点速记
1. 所有建模对象都在 `mdb.models[name]` 的各 repository 下，按键名访问。
2. 重启动分析三参数：restartJob + restartStep + restartIncrement。
3. 子模型用 globalJob（+shellToSolid 壳到实体）。
4. KeywordBlock 是输入文件级后门，适合 CAE 不支持的 keyword。
5. 物理常数（绝对零度、Stefan-Boltzmann、气体常数）在 Model 层统一设置。

## 关联
- **ch043**：Mdb（models 仓库的容器）。
- **ch007**：Assembly（rootAssembly）。
- **ch027**：Input File Parser（与 KeywordBlock 对应的读侧接口）。
- **外部概念**：Abaqus 输入文件 keyword 结构、重启动分析、子模型技术。
