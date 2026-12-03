# Chapter 003: Defining Contact Interactions / Defining General Contact in Abaqus/Standard

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About General Contact in Abaqus/Standard、Surface Properties for General Contact in Abaqus/Standard、Contact Properties for General Contact in Abaqus/Standard、Stabilization for General Contact in Abaqus/Standard

## 核心要点
本章是 Abaqus/Standard general contact 的完整参考：接触域（inclusions/exclusions、跨步激活/停用）、四种接触 formulation（surface-to-surface / edge-to-surface / edge-to-edge / vertex-to-surface）、beam/shell 接触面表示、surface/contact 属性指派规则、输出变量与 contact stabilization。做大装配、自接触或含 beam 接触的 Standard 分析时查本章。

## 关键概念
- **General contact domain**：接触域 = 模型级 contact inclusions 减去 contact exclusions 的包络；exclusions 优先于 inclusions。可在模型级定义包络后在步级 deactivate/reactivate（exclusion 停用、inclusion 重新激活）。
- **默认全包面**：含所有外部 element faces 与 analytical rigid 面，但**不含 cohesive 单元面**（视同 cohesive 单元不存在）；不考虑 node-based 面。
- **接触 formulation**：默认 finite-sliding surface-to-surface 为主，edge-to-surface、edge-to-edge、vertex-to-surface 为补充（补充 formulation 恒用 penalty 法）；二维/轴对称只有 surface-to-surface。可对全域或局部指定 small-sliding（仅 surface-to-surface）。
- **自动 exclusions**：contact pairs、surface-based tie 已处理的面会自动从 general contact 排除；刚体自接触自动排除；指定 pure main-secondary weighting 时自动生成反向排除。
- **Beam/shell 接触面表示**：默认对非圆截面 beam 内部生成表面单元网格；圆截面可选开启。shell 可选沿 perimeter 生成表面单元（使 surface-to-surface 与 cohesive 能处理 shell 边缘）。节点运动经内部 beam MPC 驱动。

## 命令与 API
- `*CONTACT` + `*CONTACT INCLUSIONS, ALL EXTERIOR`：全域自动接触。
- `*CONTACT EXCLUSIONS` / `*CONTACT INCLUSIONS`（step 级）：跨步停用/激活；激活不在模型级包络内的相互作用会报错。
- `*SURFACE INTERACTION, NAME=...` + `*FRICTION`：接触属性定义；`*CONTACT PROPERTY ASSIGNMENT` 指派到面对（空面名 = 默认全域面；第二面名省略 = 自接触）。
- `*CHANGE FRICTION, INTERACTION NAME=...`：步内修改某 surface interaction 的摩擦（唯一允许跨步修改的接触属性）。
- `*SURFACE PROPERTY ASSIGNMENT`：surface 厚度（值或比例因子）、surface offset（仅 shell/membrane/rigid/surface 元素）、特征边准则、顶点准则；用面名或材料名标识区域，区域重叠时**最后一次指派优先**，域外指派被忽略；分析开始时一次指定，不可跨步修改。
- 内部面名：`General_Contact_Faces(_k)`、`General_Contact_Edges(_k)`、`General_Contact_Vertices(_k)`、`_MATSURF_<材料名>_`（仅后处理查看，禁用于模型定义）。

## 代码示例
```
*SURFACE INTERACTION, NAME=contProp1
*FRICTION
0.1
*SURFACE INTERACTION, NAME=contProp3
*FRICTION
0.20
*CONTACT
*CONTACT INCLUSIONS, ALL EXTERIOR
*CONTACT PROPERTY ASSIGNMENT
 , , contProp1 
surf1, surf1, contProp2 
surf2, surf3,
 , surf4, contProp3
...
*STEP
*STATIC
...
*CHANGE FRICTION, INTERACTION NAME=contProp3
*FRICTION
0.05
*END STEP
```
- **说明**：全域指派 contProp1、surf1 自接触用 contProp2、surf2–surf3 用默认属性、全域–surf4 用 contProp3；第二步把 contProp3 摩擦系数从 0.20 改为 0.05。

## 参考表
| 项目 | 默认/规则 |
|---|---|
| feature angle 截止角（edge-to-surface） | 45°；凹角为负、永不激活；范围 0–180°；<20° 会显著增加耗时 |
| feature angle（edge-to-edge） | 默认不激活特征边；beam/truss 边随域包含自动激活 |
| vertex angle 阈值 | 20°；顶点按球形处理，半径=节点处表面厚度 |
| surface 厚度 | 默认=父单元原始厚度；可给值或比例因子（缩厚度可避免初始过盈而不动节点） |
| stabilization | 默认关闭；sconst=1、stang=0（默认仅法向）；sincr 每增量 ×0.1（fincr=0.1），步末增量无稳定化 |
| 输出 | CDISP 同时给 COPEN+CSLIP；CLINELOAD（edge 线载荷，网格无关）；CPOINTLOAD（edge-edge 叉乘版/vertex，单位力）；CSTRESS 含各 formulation 贡献但 edge/vertex 应力网格相关 |

其他能量输出：ALLCCEN/ALLCCET/ALLCCE（penalty spring 弹性能）、ALLCCSDN/ALLCCSDT/ALLCCSD（稳定化与阻尼耗散）、ALLCCDW（约束不连续功，ALLWK+ALLCCDW 常代表物理外功）。这些"数值能量"相对 ALLIE 显著时提示解可能不准。

## 常见误区
- **期望 cohesive 单元面参与默认接触域**：不会，需另行处理。
- **Edge/vertex 接触参与热/电/孔隙流体属性**：edge-to-surface 与 vertex-to-surface 恒为 penalty 且仅涉位移自由度，不贡献热 gap 导通等。
- **跨步激活/停用的限制**：纯传热、热电耦合、含 XFEM 面、small-sliding 区域均不支持步级激活/停用。
- **用 CSTRESS 分布反推接触力分布**：后处理做了加权平均/滤波/平滑，会夸大接触区；要力分布应直接请求 nodal contact force 输出。
- **Whole surface 变量（CFN 等）**：按整个接触域累加，不同相互作用互相抵消，通常无实用价值；只能用 node set 限定。
- **切向稳定化**：stang≠0 时大滑移会耗散显著能量——能量被稳定化大量吸收即结果已被影响的信号。

## 要点速记
1. 大装配默认用 `*CONTACT INCLUSIONS, ALL EXTERIOR`，再用 exclusions 排除已知不接触区域提效。
2. 接触属性与 surface 属性都用面名/材料名指派，重叠区域后者优先，域外忽略。
3. beam 接触注意：beam section offset 在 Standard 接触中被忽略；大直径 beam（半径一半超过对面 facet 尺寸）自动转为 edge-to-surface 的 main。
4. 特征边/顶点准则可全局或局部控制；edge-to-surface 与 edge-to-edge 准则互相独立。
5. 刚体模态收敛困难时启用 contact stabilization，保持默认 sampl/sincr 使步末无残余稳定化。
6. 诊断接触区大小时注意 COPEN 默认只在小间隙范围提供，可用 tracking thickness 扩展（增加成本）。

## 关联
- **ch002**：接触途径总览与选型。
- **ch008**：general contact 初始化（初始过盈处理）。
- **ch009**：Standard 接触 formulation 与约束执行方法细节。
- **ch001**：beam/shell 接触面表示的版本沿革。
- **外部概念**：MPC type BEAM、cohesive elements、XFEM crack surfaces。
