# Chapter scr-28: Accessing an Output Database / Example scripts that access data from an output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：odbMaxMises / odbWrite / odbPert(FPERT) / fieldOperation / sumRegionFieldValue / compDispMagHist / createLoadComb / stressRange / transformExa / compositeBeam / acousticVisualization / felbow

## 核心要点
一组可直接 `abaqus fetch` 取回的实战脚本目录，覆盖：遍历找最大 Mises、从零创建 ODB、场/场值/历史运算、载荷组合、包络应力范围、坐标变换、FPERT 扰动网格、梁截面与声学远场可视化、FELBOW 弯管后处理。

## 关键概念
- **odbMaxMises.py**：命令行 `abaqus python odbMaxMises.py -odb xx.odb [-elset " ALL ELEMENTS"]`；遍历全部 step/frame，用 `stressValue.mises` 比较找极值，记录 step/frame/单元号。
- **odbWrite.py**：完整 createODB() 示例——材料/壳截面/SectionCategory/SectionPoint、Part+addNodes+addElements、Instance、ElementSetFromElementLabels+assignSection、Step/Frame、U(VECTOR,NODAL) 与 S(TENSOR_3D_PLANAR, INTEGRATION_POINT, 上下 section point 两次 addData)、HistoryRegion/HistoryOutput、再用 `power(hist, 2.0)` 运算并 `addData(data=...)` 写回。
- **FieldOutput 运算**：`deltaDisp = field2 - field1` 后 `newField.addData(field=deltaDisp)` 存回（addData 可直接吃 field 参数）。
- **FieldValue 运算**：`sum = sum + val` 累加区域应力，`ave = sum/len(...)`，按 `field.componentLabels` 打印分量。
- **HistoryOutput 运算**：`sqrt(power(U1,2)+power(U2,2)+power(U3,2))/allowable` 得归一化位移模时程。
- **载荷组合**：`newStress = newStress + scaleFac*frame.fieldOutputs['S']`（帧来自 `step.getFrame(loadCase=...)`），`step.LoadCase(name=...)` + `step.Frame(loadCase=lcNew)` 写回。
- **odbPert（FPERT）**：`coords = coords + factor*frame.fieldOutputs['U']` 把模态位移叠加到 COORD，写扰动网格 inp 文件。

## 命令与 API
- 取回：`abaqus fetch job=odbMaxMises.py`、`odbWrite`、`odbPert`、`fieldOperation`、`sumRegionFieldValue`、`compDispMagHist`、`createLoadComb`、`stressRange`、`transformExa`、`compositeBeam`、`acousticVisualization`、`felbow`。
- `step.getFrame(loadCase=loadCase)`、`odb.rootAssembly.DatumCsysByThreePoints(name, coordSysType=CYLINDRICAL, origin, point1, point2)`、`displacement.getTransformedField(datumCsys=...)`、`field.getScalarField(componentLabel='U1')`、`odb.steps['Step-2'].getHistoryRegion(point=HistoryPoint(node=...))`。

## 代码示例
```python
# transformExa：柱坐标变换 + 畸变场
coordSys = odb.rootAssembly.DatumCsysByThreePoints(name='cylC',
    coordSysType=CYLINDRICAL, origin=(0,0,0),
    point1=(1.0, 0.0, 0), point2=(0.0, 0.0, 1.0))
cylindricalDisp = displacement.getTransformedField(datumCsys=coordSys)
radialDisp = cylindricalDisp.getScalarField(componentLabel='U1')
sum = 0.0
for val in radialDisp.values:
    sum = sum + val.data
aveDisp = sum / len(radialDisp.values)
distortion = radialDisp - aveDisp
frame.FieldOutput(name='Distortion', description=desc, field=distortion)
odb.save()
```
- **说明**：建柱坐标系→变换位移场→取径向标量场→求平均→场减标量得畸变→写回 ODB。

## 参考表
| 脚本 | 演示要点 |
| --- | --- |
| odbMaxMises | 全库遍历 + 可选 elset 子集找最大 Mises |
| odbWrite | 从零建 ODB（模型+场+历史+运算回写） |
| fieldOperation | 场相减并 addData(field=...) 保存 |
| sumRegionFieldValue | FieldValue 区域求和/平均 |
| compDispMagHist | HistoryOutput 平方和开根 |
| createLoadComb | 工况缩放叠加，新建 LoadCase |
| stressRange | maxEnvelope−minEnvelope 应力范围 |
| transformExa | 坐标变换 + 畸变计算 |
| odbPert | FPERT：模态叠加扰动网格 |
| compositeBeam | 网格化梁截面结果回写与云图 |
| acousticVisualization | 无限元声学远场投影到球面显示 |
| felbow | FELBOW：弯管积分点数据生成 X–Y 数据或新 ODB |

## 常见误区
- **含空格的命令行参数不加引号**：如 `-elset " ALL ELEMENTS"` 在某些系统必须双引号。
- **odbPert 缺 COORD 输出**：分析必须请求 COORD 场输出，否则脚本报错退出。
- **compositeBeam 直接写回原 ODB**：想保留原始截面 ODB 须先备份；脚本可重复运行多次写入。
- **felbow 选项 2 缺 COORD**：积分点坐标未输出时不能用投影模式。

## 要点速记
1. 用 `abaqus fetch job=<名>` 取任一示例脚本直接改造。
2. 遍历极值模式：`for step in odb.steps.values(): for frame in step.frames:`。
3. 场运算结果用 `frame.FieldOutput(field=..., name=...)` 写回。
4. 载荷组合 = 缩放场求和 + 新 `LoadCase` + 新 `Frame`。
5. 包络应力范围 = `maxEnvelope(sFields) - minEnvelope(sFields)`。

## 关联
- **scr-ch27**：这些脚本所用运算规则的定义。
- **scr-ch26**：odbWrite 涉及的写入 API 详解。
- **外部概念**：Fortran 工具 FPERT/FELBOW 的 Python 等价物；命令行参数解析（argv）。
