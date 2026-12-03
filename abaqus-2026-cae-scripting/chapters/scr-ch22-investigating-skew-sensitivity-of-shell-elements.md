# Chapter scr-22: Putting it all Together: Abaqus Scripting Interface Examples / Investigating the skew sensitivity of shell elements

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating the model to analyze / Using a script to perform a parametric study / Editing display preferences and GUI settings

## 核心要点
完整的参数化研究范例：用脚本修改草图角度尺寸、重新划分网格、循环提交作业、从 ODB 提取中心点位移与弯矩，并用 Mohr 圆计算最大/最小弯矩，最后绘制"结果 vs 斜角"X–Y 图与理论值对比。附赠 `caePrefsAccess` 编辑 CAE 首选项的方法。

## 关键概念
- **参数化流程**：`openMdb` → 取 part/feature/assembly/instance → 复制特征草图 `model.ConstrainedSketch('tmp', feature.sketch)` → 改 `dimensions` → `feature.setValues(sketch=tmpSketch)` → `part.regenerate()`。
- **`assembly.setLogicalCorners(region, corners)`**：为结构化网格指定逻辑四角，斜板每次重划分前必须设置。
- **`assembly.setMeshControls(regions, technique=STRUCTURED)`** / `setElementType(regions, elemTypes=(mesh.ElemType(elemCode=S4, elemLibrary=STANDARD),))`。
- **`job.submit()` + `job.waitForCompletion()`**：同步提交并等待分析结束。
- **`frame.fieldOutputs['U'].getSubset(region=nodeSet)`**：按集合取子场；`position=ELEMENT_NODAL` 取单元节点贡献以做平均。
- **`caePrefsAccess`**：编辑 `abaqus_2026.gpr` 中的 `sessionOptions`（显示选项）与 `guiPreferences`（GUI 设置），两者互不影响。

## 命令与 API
- `abaqus fetch job=skewExample` / `skewExampleUtils.py`：取回示例脚本。
- `assembly.deleteMesh(regions=(instance,))`：改几何前先删旧网格。
- `session.XYData(name, xyValues)`、`session.Curve(xyData)`、`session.XYPlot(name)`、`chart.setValues(curvesToPlot=...)`、`chart.axes1[0].axisData.setValues(useSystemTitle=False, title=...)`：构建 X–Y 图。
- `caePrefsAccess.getGuiPrefsFileName()` / `openSessionOptions()` / `printValuesList()` / `openGuiPreferences(displayName)` / `getDisplayNamesInGuiPreferences(file)` / `.save()`。

## 代码示例
```python
for elemCode in elemTypeCodes:            # [S4, S8R]
    elemName = repr(elemCode)
    elemType = mesh.ElemType(elemCode=elemCode, elemLibrary=STANDARD)
    assembly.setElementType(regions=(instance.faces,), elemTypes=(elemType,))
    for angle in angles:                  # [90, 80, 60, 40, 30]
        assembly.deleteMesh(regions=(instance,))
        d[0].setValues(value=angle)       # 修改草图角度尺寸
        feature.setValues(sketch=tmpSketch)
        part.regenerate()
        assembly.regenerate()
        assembly.setLogicalCorners(region=face1, corners=(v1,v2,v9,v8))
        # ... 其余三个面 ...
        assembly.generateMesh(regions=(instance,))
        job.submit()
        job.waitForCompletion()
        disp, maxMoment, minMoment = getResults()
```
- **说明**：双重循环遍历单元类型与斜角；每轮改几何→重生成→重划网格→提交作业→取结果。`getResults()` 内部：打开 `skew.odb`，取 `odb.steps['Step-1'].frames[-1]`，对 `CENTER` 节点集取 `U` 的 z 分量；对 `SM` 用 `getSubset(position=ELEMENT_NODAL)` 累加平均 m1/m2/m3，再由 Mohr 圆公式 `maxMoment = 0.5(|m1|+|m2|) + sqrt(0.25(m1-m2)^2 + m3^2)` 求极值，最后 `odb.close()`。

## 参考表
| 首选项段 | 内容 | 打开方式 |
| --- | --- | --- |
| `sessionOptions` | 显示选项（动画帧率、AVI 压缩等） | `caePrefsAccess.openSessionOptions()` |
| `guiPreferences` | GUI 窗口/对话框几何位置，按 displayName 分记录 | `caePrefsAccess.openGuiPreferences(displayName)` |

## 常见误区
- **改几何前不删网格**：斜角变化后旧网格失效，必须先 `deleteMesh` 再 `regenerate`。
- **漏设 logical corners**：非四边形逻辑面无法生成 STRUCTURED 网格。
- **`waitForCompletion` 缺失**：直接读 ODB 会拿到未完成或上一次的結果。
- **sessionOptions 与 guiPreferences 混为一谈**：改一段不影响另一段；guiPreferences 必须指定 displayName。
- **首选项赋值类型不匹配**：文档要求新值类型与旧值一致（如 frameRate 须为 int）。

## 要点速记
1. 用草图副本改参数：`ConstrainedSketch('tmp', feature.sketch)` → `d[0].setValues(value=...)` → `feature.setValues(sketch=...)` → `regenerate()`。
2. 每次改几何后先 `deleteMesh`、设 `setLogicalCorners`、再 `generateMesh`。
3. 用 `job.submit(); job.waitForCompletion()` 保证结果就绪。
4. 用 `getSubset(region=..., position=ELEMENT_NODAL)` 提取集合内单元节点贡献做平均。
5. 用 `caePrefsAccess.openSessionOptions()/openGuiPreferences()` 读写 `abaqus_2026.gpr`，改完 `.save()`。

## 关联
- **scr-ch21**：同一教程 ODB 的云图打印脚本。
- **scr-ch25**：`getSubset`/fieldOutputs 读取的完整说明。
- **外部概念**：Mohr 圆求主弯矩；参数化 DOE 循环。
