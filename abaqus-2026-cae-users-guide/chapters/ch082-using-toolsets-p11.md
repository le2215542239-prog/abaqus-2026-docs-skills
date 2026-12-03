# Chapter 082: Using toolsets（11/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Why repair a part if I can use virtual topology、Creating virtual topology automatically、Combining faces、Combining edges、Ignoring edges and vertices、Restoring entities

## 核心要点
本章是 Virtual Topology toolset（仅 Mesh 模块）的操作手册：自动按几何参数创建、手工合并面/边、忽略边/顶点、恢复实体。虚拟拓扑只服务于网格划分，不改底层几何。

## 关键概念
- **Virtual topology 与 Geometry Edit 的分工**：virtual topology 让网格不必贴合每条边/顶点——粗网格跨越虚拟面插值、细网格趋于底层合并面几何；网格由种子等参数控制而不受小面约束。Geometry Edit 修改真实几何（缝合缝隙、删自相交面、去冗余拓扑），受几何约束限制；**要导出保留修改的 part 必须用 Geometry Edit**——虚拟拓扑不是真几何，导出（如 ACIS）时丢失。
- **特征化存储**：每次操作在 Model Tree 生成特征（`Auto virtual topology`、`Restore ignored geometry` 等），可改名/抑制/恢复/删除，不能编辑；Restore Entities 工具可部分恢复而不动其余虚拟拓扑。

## 操作要点
- **自动创建**：Mesh 模块 context bar 选 part/assembly → Tools → Virtual Topology → Create Automatic → 选目标区域（默认整 part/instance，可改选 faces；支持 drag/Shift/Ctrl/angle/face curvature）→ Create Virtual Topology 对话框：关闭不想用的判据；带尺寸参数的控制旁有**测量工具**（一次量多条边/面，message area 给平均/最小/最大值）与**高亮工具**（高亮满足参数的候选实体；Curvature Controls 的高亮表示将被**保留**的 corner/blend）→ **Preview** 高亮全部将被替换的实体（大模型较慢，可改用单项高亮工具）→ **Create**；对可能随之冗余的边/顶点会询问是否一并合并。目标区域若被虚拟拓扑失效，对话框关闭并回到选区步骤。
- **Combining faces**：Tools → Virtual Topology → Combine Faces；选面；边端顶点若可忽略会高亮询问（Yes 一并忽略 / No 保留）。
- **Combining edges**：Combine Edges；选边合并。
- **Ignoring edges and vertices**：Ignore Entities；选边/顶点忽略；边端顶点同样提示。
- **Restoring entities**：Restore Entities；所有被虚拟拓扑替换的实体蓝色高亮，选取要恢复的（可 drag/Shift/Ctrl），Done 后建 `Restore ignored geometry` 特征——原虚拟拓扑特征不变；还有可恢复项则继续选择流程。

## 恢复途径对比
| 途径 | 效果 |
|---|---|
| Model Tree 删除/抑制虚拟拓扑特征 | 恢复该特征涉及的全部实体 |
| Restore Entities 工具 | 选择性恢复部分实体，保留其余虚拟拓扑 |

## 常见误区
- **指望导出保留虚拟拓扑**：导出时全部丢失，需导出简化几何时改用 Geometry Edit。
- **对 dependent instance 用虚拟拓扑**：不支持；须复制 part 建 independent instance 替换后再用。
- **合并夹角尖锐的面**：夹角应在 120°–240°（接近 180°），否则网格不光顺；CAE 警告时可把尖锐边移出选择。
- **忽略自由边/三面共享边**：只允许忽略被两个相邻面共享或嵌入面内的边；顶点同理（两边共享或嵌入面内）。

## 要点速记
1. 先用自动创建的测量/高亮工具定参数，再 Preview，最后 Create。
2. 不关心区域的小细节用虚拟拓扑；要改真几何或要导出用 Geometry Edit。
3. 含虚拟拓扑的 instance 不能 merge/cut。
4. 部分恢复用 Restore Entities，整体回退用 Model Tree 抑制/删除特征。
5. 虚拟面上网格节点落在底层几何上——检查关键区域的网格贴合度。

## 关联
- **ch081**：Virtual Topology 概念（能做什么/限制）。
- **ch079**：Geometry Edit toolset（真实几何修复）。
- **ch075–ch077**：Edit Mesh toolset（网格级修复的另一手段）。
- **外部概念**：mesh seeding；swept meshing 的 target side 合并面技巧。
