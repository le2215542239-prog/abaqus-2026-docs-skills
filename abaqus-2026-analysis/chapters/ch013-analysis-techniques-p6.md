# Chapter 013: Analysis Techniques（6/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SPH、FE→SPH 转换、Particle Generator、Lumped Kinetic Molecular、External Field 导入、顺序耦合预定义场/载荷、热-应力与注塑-应力顺序耦合、Co-Simulation（概览/准备/结构-结构/电磁/执行/系统级）、Field Mapper、DSA（直接/伴随）、Scripting Parametric Studies

## 核心要点
本章覆盖无网格/粒子方法（SPH、DEM 粒子生成器、LKM）、外部场导入与顺序耦合、协同仿真（CSE）、场映射器、设计灵敏度分析（DSA）与参数化研究脚本。做流固冲击、多物理场耦合、优化灵敏度或 DOE 扫描时查阅。

## 关键概念
- **SPH**：无网格全 Lagrangian 方法，用 smoothing kernel 邻域粒子插值逼近场变量；粒子不是碰撞球体，而是连续 PDE 的离散方式；适合大变形、自由表面流体。
- **FE→SPH 转换**：父单元（C3D8R/C3D6/C3D4 减缩积分）满足用户准则时转为 SPH 粒子；载荷/接触/初始条件/质量缩放自动转移；小变形用 FE、大变形转 SPH 兼得两者优势。
- **Particle generator**：DEM 粒子在入口按概率密度随机粒径、多物种、随时间变化的形状/质量流率生成；用于填充初始条件或持续注入。
- **LKM**：把大量气体分子集总为单个气体粒子，按 Maxwell-Boltzmann 分布处理分子运动，近似气体宏观行为。
- **Co-simulation（CSE）**：segregated 求解，各子系统独立求解、运行时交换场；可与第三方 CFD/电磁求解器耦合；结构-结构耦合（Standard↔Explicit）为强耦合，推荐 enhanced subcycling 接口方法。

## 命令与 API
**顺序耦合预定义场（Standard→Standard）**：温度、归一化浓度、电位的节点时间历史可从 `.odb` 读入为预定义场；孔压场可读入后续 Standard 静态或 Explicit 动态应力分析。温度场先请求 `NT` 节点输出。场在节点读入、单元内插值；网格可不同（自动保守映射）。
**外部场导入**：从 `.sim`（默认 reader）或其他支持数据库导入场，定义 distributions、初始条件、历史相关场，亦用于 node-based submodeling；场量在全局笛卡尔系交换；`*EXTERNAL FIELD, FILE=plastic.sim`。
**注塑→应力顺序耦合**：`*DISTRIBUTION TABLE`（COORD3D/ORITENS）+ `*EXTERNAL FIELD` 读纤维取向与分散；`*ORIENTATION, TYPE=RECTANGULAR, DISPERSION` 定义局部系。
**顺序耦合载荷**：`abaqus emloads` 工具把时间谐波涡流分析的 Joule 热（`EMJH`）转换为点热流 odb，供后续热分析读取。
**Co-simulation 执行**：`abaqus cosimulation cosimjob=beam job=job-1,job-2`；CAE 可交互执行并自动生成配置文件；co-simulation event 必须从某 step 起点开始并在其内结束；接口区域可为点集/面/体；电磁-结构/热耦合支持与 Abaqus/Standard 电磁过程、CST 或第三方求解器。
**Field mapper**：点/面/体域间映射、点云映射、标量/矢量/张量/四元数场；用于 CSE 与 Abaqus 各能力；配置在 CSE configuration file 指定。
**DSA**：
- **Direct DSA**（Abaqus/Design 附加选项）：半解析直接微分法（默认中心差分、自动摄动步长，可覆盖）；static 与 frequency 分析；设计参数可影响材料（elastic/hyperelastic/hyperfoam）、截面、集中载荷、节点坐标；适合参数少、响应多。
- **Adjoint DSA**：elemental topology/sizing、composite layer sizing/orientation、circular beam sizing、nodal shape、bead 灵敏度；static/transient dynamic/frequency/direct SSD；含接触与几何非线性；可与 fe-safe 疲劳联合；适合参数多、响应少；常配 Tosca 流程。

## 代码示例
```python
# shell.psf — 参数化研究脚本（.psf, Python）
thick = ParStudy(par='thickness', token=..., dir=...)
thick.define(CONTINUOUS, par='thickness', domain=(10., 20.), reference=5.)
thick.sample(NUMBER, par='thickness', number=5)
thick.generate(template='shell')   # 由 shell.inp 模板生成 shell_id.inp
thick.execute(ALL)                  # 执行全部设计点
thick.output(file=ODB, step=1, inc=LAST)
# ... gather/report 见 ch014
```
- **说明**：`.psf` 脚本组织参数化研究：定义连续参数域与参考值、采样、生成输入文件、批量执行、设定结果收集位置。注意：参数化研究属较早的 Python 接口，文档示例可能为 Python 2 风格，2024 GA 起 Abaqus Python 为 3.10（见 ch001）。

## 参考表
**粒子/无网格方法选型**：

| 场景 | 方法 |
|---|---|
| 连续体大变形/流体飞溅 | SPH（或 FE→SPH 转换） |
| 刚性颗粒流、混合、分选 | DEM + particle generator |
| 稀薄气体宏观行为 | LKM |
| 极端变形含多材料/空隙 | Eulerian/CEL（ch012） |

## 常见误区
- **把 SPH 粒子当 DEM 球**：SPH 是连续体离散方法，张力下不表现为颗粒黏聚。
- **顺序耦合误用于双向耦合**：预定义场不被当前分析改变；双向影响显著时必须用全耦合或 co-simulation。
- **Standard↔Standard 或 Explicit↔Explicit 机械协同仿真**：缺少适当界面数值处理，不推荐；机械协同仿真用 Standard↔Explicit。
- **DSA 设计参数选错方法**：参数多用 adjoint、参数少响应用 direct，颠倒会浪费计算。
- **co-simulation event 跨越 step 边界**：event 必须始于 step 起点并止于 step 内，否则被强制终止。

## 要点速记
1. 小变形区保留 FE、大变形区转 SPH，转换准则按应变或单元失效设定。
2. 顺序耦合链路：上游分析请求节点输出 → 下游以预定义场读入。
3. 协同仿真接口区域与交换场必须两侧一致；结构耦合首选 enhanced subcycling。
4. 注塑纤维取向通过 external field + distribution 传入应力模型。
5. 灵敏度分析先按"参数数 vs 响应数"选 direct/adjoint。
6. 参数化研究 = 参数化 .inp 模板 + .psf 脚本，设计点变化仅限参数值。

## 关联
- **ch014**：`aStudy.*` 全部命令（combine/constrain/define/execute/gather/generate/output/report/sample/ParStudy）。
- **ch008**：import/submodeling 与场导入；ch012：Eulerian 与 DEM 基础。
- **ch001**：协同仿真 PROGRAM=ABAQUS 弃用与接口变更说明。
- **外部概念**：Maxwell-Boltzmann 分布、FMU 协同仿真、Tosca/fe-safe 联合流程。
