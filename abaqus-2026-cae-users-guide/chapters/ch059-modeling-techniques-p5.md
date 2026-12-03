# Chapter 059: Modeling techniques（5/6）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：load cases、midsurface modeling、skin/stringer reinforcements

## 核心要点
本章讲 Load module 的 load case（线性叠加多工况）、Part module 的 midsurface 建模（实体转壳）与 Property module 的 skin/stringer 加强层定义。

## 关键概念
- **Load case**：一组载荷+边界条件定义的工况，利用线性叠加原理，比多步分析高效。适用分析类型：static perturbation、direct steady-state dynamic、SIM-based steady-state dynamic（modal/subspace）、substructure generation。
- **Reference representation**：赋 midsurface 属性后原始实体几何的抽象副本（半透明棕色），不参与分析、不可编辑、不能施加载荷/边界/相互作用，用于构造壳面。
- **Skin reinforcement**：粘接在 part 表面（3D solid 面、轴对称边、2D 面）的加强层，视为 part 的属性，随底层网格一起生成共享节点的壳/膜单元。
- **Stringer reinforcement**：粘接在 part 边上的加强筋，生成共享节点的线单元；可用于屈曲分析。

## 操作路径
**Load case（Load module → Load Case→Create）**：命名并选步（仅限上述四种步类型）→ load case editor 两个 tabbed page：
- **Loads** tab：从列表选载荷，可输 scale factor（负值=反向）。
- **Boundary Conditions** tab：默认包含所有从 base state 传播/修改的边界条件，可在页顶 toggle 关闭；scale factor 仅对非零值 BC 有意义。
规则：一个载荷/BC 在每个 load case 中只能出现一次；若步含 load case，该步所有载荷/BC 都必须归入至少一个 load case；可用 BC manager 停用不需要的传播 BC。含 load case 的步只支持 field output request（对该步所有 load case 生效）。**Load Case Manager**（Load Case→Manager）做 suppress/resume/edit/copy/rename/delete。
**查看**：ODB 中每个 load case 存为独立 frame，state block 显示 load case 名；Visualization module 中可线性组合多个 load case（生成 session step 的新 frame），或取某变量在全部/部分 load case 上的 min/max。

**Midsurface 建模流程（Part module）**：
1. **Assign Midsurface Region**：主菜单选该工具，选 solid cells（可多次）→ 生成 Assign midsurface feature，cells 从 active representation 移除、进入 reference representation（默认显示，主工具栏 **Show Reference Representation** 开关）。注意：之前加在这些 cells 上的载荷/BC 等分析属性会挂到空区域，需重新关联到新建几何。仅对部分实体做 midsurface 时 CAE 自动建 shell-to-solid coupling 约束（壳面与实体面夹角明显偏离 90° 时不建）。
2. **创建壳面**（Geometry Edit toolset）：
   - **offset face 工具**：从 reference representation 选面偏移生成新面。可输固定距离，或选 target faces 让 CAE 计算——三种计算法：`Half the average distance`（默认）、`Fraction distance to closest point on face`、`Fraction distance to farthest point on face`（配合分数如 0.5）。`Auto trim to reference representation` 可自动延伸并裁剪到参考几何（失败时仅警告，结果常仍可用）。变厚度时壳厚随面间距变化，CAE 自动算节点厚度与单元偏移。
   - **extend faces 工具**：选边延伸或选面沿所有外边延伸；`Up to reference representation` 选项专为 midsurface 设计；延伸失败时减少所选边分批操作；`Trim to extended underlying target surfaces` 可延伸到隐含交线。
   - **blend faces 工具**：填补剩余缝隙。
3. **赋厚度/偏移**（**Assign Thickness and Offset** 工具）：无厚度数据的 shell 面显示黄色。方法：`Enter/Measure the thickness`，或 `Compute thickness from opposite faces`（选 reference representation 的顶/底面；只选一侧则两侧同厚，选两侧则同时算厚度+偏移使壳不居中）。
4. **赋 shell section（Property module）**：section 厚度可填任意值；在 Edit Section Assignment 对话框指定厚度与偏移 **From geometry**——CAE 忽略 section 中的厚度值，改用 Part module 中赋的面厚度。注意：Part module 赋的厚度不能用于 Abaqus/Explicit 的 offset 计算。
5. **网格**：Mesh module 中壳 part 显示粉色（free meshing）；先 **automatic virtual topology** 去除细节（相邻面法向不一致会失败，需回 Part module 用 Geometry Edit 修面法向），再 seed+mesh。
6. **可视化厚度**：Part Display Options 中 toggle **Render shell thickness**；光滑曲壳显示准确，面沿直边相交处角部会有显示缝隙/重叠（仅显示问题）。

**Skin reinforcement（Property module → Special→Skin→Create）**：选一个或多个面及（可选）层数；CAE 自动命名（多层时加唯一后缀）。随后在 Property module 赋 section/材料方向/rebar 参考方向/法向；Mesh module 赋单元类型——选择提示出现时须在 Selection toolbar 的对象类型列表选 **Skins**。底层网格生成时自动生成共享节点的 skin 单元，不能单独划分。几何轻微修改会更新 skin；orphan mesh 编辑/删除节点单元会更新（删除单元后 skin 重建、单元 ID 变，相关 set 失效需更新），新建节点/单元不更新。改名会使已赋的 section/orientation 等失效。也可用 Edit Mesh 的 **offset mesh** 工具以共享节点方式等效建 skin（不进 Model Tree 的 Skins 容器；多层时层间距设 0）。用途：蜂窝夹芯铝皮、结构-声学耦合界面的 ASI 单元层。表面属性（如压力）须施加到底层面，自动传播到 skin。输出：Step module 输出请求 Domain 选 **Skin**。

**Stringer reinforcement（Property module → Special→Stringer→Create）**：选 3D solid 或 2D planar 的边；同一边可建多层 stringer。创建后再赋 section、beam section orientation、材料方向、切向（Property→Special 菜单），Mesh module 赋单元类型（Selection toolbar 选 **Stringers**）。不同 stringer 可共享 section。默认不显示，用 color coding 显示。输出：Domain 选 **Stringer**。

## 常见误区
- **在 load case 步里请求 history output**：只支持 field output。
- **改名 skin/stringer 后继续用旧赋值**：改名使 section/orientation 赋值失效。
- **对 reference representation 施加载荷/BC**：不允许，它不参与分析。
- **独立网格化 skin/stringer**：只能随底层网格生成。
- **直接给 skin 加压力载荷**：须加到底层面/边上。

## 要点速记
1. load case 的每个载荷/BC 在单个 case 内只能用一次，且步内全部载荷/BC 都要入 case。
2. midsurface 第一步永远是 Assign Midsurface Region 生成 reference representation。
3. 壳厚用 From geometry，让 offset 操作自动算厚度与偏移。
4. 网格前用 automatic virtual topology 清理小特征。
5. skin/stringer 赋单元类型时先在 Selection toolbar 切对象类型。

## 关联
- **ch058**：gasket 中的 skin 应用、inertia
- **ch060**：springs/dashpots、submodeling、substructures
- **外部概念**：*LOAD CASE、shell-to-solid coupling、ASI 单元
