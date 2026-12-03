# Chapter 54: Creating and analyzing a model using the Abaqus/CAE modules（42/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Resetting the view、Managing stand-alone sketches、Creating stand-alone sketches、Saving the current sketch as a stand-alone sketch、Adding stand-alone sketches

## 核心要点
本章覆盖 Sketch module 的视图重置工具与 stand-alone sketch（独立草图）的管理：创建、保存当前草图、添加已有草图。查本章的场景：需要跨 part/feature 复用同一份草图轮廓。

## 关键概念
- **Reset view tool**：Sketcher toolbox 中的视图重置工具，把视图恢复到进入 Sketcher 时的原始方向；可用 view manipulation tools 先检查草图平面与被草绘对象的相对方位，再一键复位。
- **Stand-alone sketch**：存储在模型中、独立于任何 part 或 assembly 的草图。可在 Sketch module 中直接创建，也可在草绘过程中把当前草图另存为 stand-alone sketch；创建或编辑 feature/partition 时可把它添加进当前草图，加入后与原草图原点重合叠加。
- **Sketch Manager / Sketch 菜单**：仅在 **Sketch module** 中可用，用于 create、retrieve、copy、rename、delete stand-alone sketches。在 Part module 中为 feature 草绘时不可用。

## 命令与 API
| 操作 | 路径与要点 |
| --- | --- |
| 创建 stand-alone sketch | 主菜单栏选择创建入口（该菜单项名称在提取文本中缺失，页面仅显示"select ."）→ **Create Sketch** 对话框：输入 sketch 名称与 **approximate size**（反映草图最大尺寸，须介于 10⁵–10⁻³ 单位，用于推算 sheet 大小与 grid 间距）→ Continue 进入 Sketcher（方形 sheet 边长约等于输入值）→ 完成后点 prompt area 的 **Done**。草图超出边界可用 Sketcher customization options 改 sheet size |
| 保存当前草图为 stand-alone sketch | 草绘过程中保存；**只保存 sketch 内部对象**——reference geometry 不保存，reference geometry 顶点/线之间的 dimensions 也不保存；保存后可被 retrieve 回 Sketcher 并叠加在已有几何上 |
| 添加 stand-alone sketch | Sketcher toolbox → **add sketch** 工具 → **Add Sketch** 对话框从 stand-alone sketch 列表选择 → OK → prompt area 按钮选择定位方式（见下表）→ **Done** 完成添加 |

**Add Sketch 定位方式**（prompt area 按钮）：
| 方式 | 参数 |
| --- | --- |
| **Translate** | 沿指定向量平移；向量起止点可从草图选取或输入 X/Y 坐标 |
| **Rotate** | 绕指定点旋转指定角度；中心可选取或输入坐标；角度介于 –360° 到 +360° |
| **Mirror** | 绕所选直线镜像；mirror line 必须是已有直线（不能选被添加草图中的线） |
| **Scale** | 绕指定点按比例缩放顶点间距；点可选取或输入坐标 |

定位操作可重复执行，预览随设定更新；最后选 Done 把草图并入已有几何。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 常见误区
- **在 Part module 找 Sketch Manager**：Sketch 菜单与 Sketch Manager 只在 Sketch module 可用。
- **指望 reference geometry 随 stand-alone sketch 保存**：不保存；与其相关的 dimensions 同样丢失，需要时在新草图中重新投影。
- **用被添加草图内部的线做 mirror line**：必须选草图中已有直线。

## 要点速记
1. 迷失视图方向时用 reset view 工具一键回到进入 Sketcher 时的视角。
2. 需要复用轮廓就建 stand-alone sketch，而不是在每个 part 里重画。
3. 保存前清理依赖 reference geometry 的对象与标注，它们不会被保存。
4. 添加草图后用 Translate/Rotate/Mirror/Scale 定位，再 Done 合并。

## 关联
- **ch052**：Sketcher 定制选项（sheet size 由 approximate size 推算、grid 设置）。
- **ch053**：约束/标注/修改工具，用于编辑添加进来的 stand-alone sketch。
- **外部概念**：Stand-alone sketches（概念页）；Using the view manipulation tools；Using basic dialog box components（命名规则）。
