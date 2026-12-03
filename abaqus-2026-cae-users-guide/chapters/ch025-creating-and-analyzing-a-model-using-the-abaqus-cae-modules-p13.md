# Chapter 025: Creating and analyzing a model using the Abaqus/CAE modules（13/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：continuum shell / solid composite layup、ply 显示控制、截面指派与管理、梁方向/材料方向/rebar 参考方向/壳膜法向/梁桁切向方向、discrete orientation、材料标定（data sets、convert/scale/smooth/truncate、各向同性弹性/弹塑性/带永久变形的超弹性）

## 核心要点
本章覆盖 Property 模块后段：composite layup 编辑器的另外两类单元类型、把截面/方向"指派"到区域（Assign 菜单），以及 Model Tree 中 **Calibrations** 容器的材料标定工作流。查本章的场景：铺层定义收尾、截面指派与方向检查、由试验数据生成材料参数。

## 关键概念
- **Composite layup 三种 Element Type**：Conventional Shell / Continuum Shell（选 cells 或 3D 单元，厚度为 Element Relative Thickness 相对厚度）/ Solid（选 cells；方向需指定 Rotation axis 与附加转角）。
- **Display tab**：控制所选 ply 高亮（On/Off，层数多时关掉提性能）与方向矢量显示（Ply / Layup / None；1、2、3 方向及参考方向）。
- **Section assignment 颜色**：Property 模块中区域绿=已指派、黄=重叠指派、红=所指截面被删除；重叠时**最后创建**的指派优先。Eulerian 部件只能有一个截面指派。
- **Material orientation**：默认用全局坐标系；可选 datum 坐标系（rectangular/cylindrical/spherical，可附加转角）、离散场、discrete orientation，或（Standard）ORIENT 子程序。
- **Discrete orientation**：在每个单元质心定义空间变化方向；指定 normal axis + primary axis，Abaqus 构造右手笛卡尔系；二维/轴对称部件 normal 恒为面外 +3 方向；可用于材料方向与 layup 方向。
- **Shell/membrane normal**：壳区域/轴对称线区域创建时有默认法向，可反转；同一面上多个 skin 的法向须一起反转（mesh part 特征面可单独反转）。
- **Material calibration**：Model Tree→**Calibrations** 容器，双击创建；由试验数据导出弹性/塑性/超弹性等材料行为并映射到材料定义。

## 命令与 API（界面操作路径）

- **指派截面**：Assign→Section（或 toolbox）；可用 **Section Assignment Manager** 查看/创建/编辑/suppress/resume/delete；用 **Query** toolset 验证指派。指派给部件即自动应用到其所有实例。
- **Assign→Beam Orientation**：定义截面近似局部 1 方向；**Assign→Material Orientation**；**Assign→Rebar Reference Orientation**（选区域后指定坐标系轴：壳区域给 Normal Direction，实体区域给 Additional Rotation Direction，可加 Angle 附加转角）；**Assign→Tangent Directions**（梁/桁）；**Assign→Normal**（壳/膜法向反转）。
- **标定数据**：Model Tree 展开 Calibrations→双击 **Data Sets** → **Import Data Set**（Read Data From Text File；分隔符默认空格/tab/逗号，可选 other；Data Set Type 默认 Stress/Strain；Data Set Form 选 True 或默认 nominal）；右键数据集→**Process**：**Convert**（Nominal↔True）、**Scale**（Col 1/Col 2 缩放系数）、**Smooth**（Weight 0–1，越小越光滑，默认 0.75）、**Truncate and Shift**（左右截断 + Offset first point to (0,0) 或 Offset X/Y）；均可保留原数据集另存新数据集。
- **标定行为**：Calibrations→双击 **Behaviors**：
  - **Elastic Isotropic**：Parameter Set 1 选数据计算 Young's modulus，Parameter Set 2 计算 Poisson's ratio，选目标 Material。
  - **Elastic Plastic Isotropic**：选数据→自动或拾取 Ultimate point→拾取 Yield point（算 E）→Plastic points 滑块或拾取塑性点→Poisson's Ratio 数据→映射到材料（**会覆盖该材料已有 Elastic/Plastic 行为**）。
  - **Hyperelasticity with permanent set**：Uniaxial/Biaxial tab 选循环（Last/First cycle found）提取 primary loading + 各级应变 unloading/reloading + permanent set 曲线；勾选参与计算的数据集；设 Yield Point；Options tab 用 Weight 滑块调配单轴/双轴权重（线性或对数插值）；映射 plastic + hyperelastic + Mullins effect 行为。

## 常见误区
- **重叠截面指派顺序**：最后创建者生效；不要靠 suppress 原指派给 Eulerian 部件加第二个截面——不允许。
- **continuum shell 显示方向不投影**：Abaqus/CAE 不把显示的材料方向投影到中面；用 data check + Visualization 验证。
- **标定映射覆盖**：把标定行为映射到材料会覆盖同名行为，先备份。
- **坐标系奇点**：在系统奇点处方向显示会塌缩，属显示问题非数据错误。
- ** discrete field 与对称铺层冲突**：旋转角用离散场时不能勾 symmetric。

## 要点速记
1. 指派对象到部件即覆盖全部实例；改局部用区域/set 级指派。
2. 用 Query toolset 验证 section/orientation 指派，别靠肉眼。
3. 绿/黄/红三色快速检查截面指派完整性。
4. 标定流程：Data Sets 导入 → Process 清洗 → Behaviors 计算 → 映射到 Material。
5. 超弹性永久变形标定默认取最后循环的卸载/再加载曲线，可改 First cycle。
6. 壳法向影响接触与厚度偏移，导入几何后先检查法向。

## 关联
- **ch024**：conventional shell layup 与 ply table 基础操作。
- **ch023**：composite shell/solid 截面（layup 的替代方案）。
- **ch026**：Assembly 模块入门。
- **外部概念**：ORIENT 子程序、analytical/discrete field、ply stack plot。
