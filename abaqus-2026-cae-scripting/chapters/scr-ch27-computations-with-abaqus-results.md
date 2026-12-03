# Chapter scr-27: Accessing an Output Database / Computations with Abaqus results

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rules for the mathematical operations / Valid mathematical operations / Envelope calculations / Transformation of results / Improving the efficiency of your scripts

## 核心要点
FieldOutput / FieldValue / HistoryOutput 对象支持直接数学运算（加减、函数、包络、坐标变换），运算结果可保存为新 FieldOutput 写回 ODB。FieldOutput 级运算效率远高于 FieldValue 级。

## 关键概念
- **运算规则**：按张量/向量分量逐分量运算，不变量由分量重算（故 `abs(张量)` 可能给出负压强）；三角函数参数用弧度；张量运算在局部坐标系（若可用）中进行，Abaqus 假定多张量局部系一致。
- **类型兼容**：向量不能加张量；3D surface 张量不能加 3D planar 张量；`INTEGRATION_POINT` 数据不能加 `ELEMENT_NODAL` 数据；两向量/两张量之间不支持乘除。
- **getSubset 一致性**：若场来自 `getSubset`，表达式中各场必须按相同顺序施加相同的 getSubset。
- **FieldValue 跨位置运算**：仅数据类型相同才允许；位置不同则结果不关联位置，局部系不同则结果被丢弃局部系。
- **包络**：`maxEnvelope`/`minEnvelope` 取多个场（常用于多 load case）的极值，返回 `(env, lcIndex)` 两个 FieldOutput——包络值与取到极值的场索引。
- **变换**：`fieldOutput.getTransformedField(...)`；大位移/随动坐标系需提供全模型位移场。

## 命令与 API
- `(env, lcIndex) = maxEnvelope([f1, f2, ...])` / `minEnvelope(...)`；可选 `invariant`（SymbolicConstant）或 `componentLabel`（odb_String）指定比较量。
- 变换四步：建坐标系 → 取场 → `getTransformedField` → （大位移时）取全模型位移场。

## 代码示例
```python
# 多工况应力范围：包络差
sFields = []
for loadCase in step.loadCases.values():
    stressField = step.getFrame(loadCase=loadCase).fieldOutputs['S']
    sFields.append(stressField.getScalarField(componentLabel='S11'))
maxStress, maxLoc = maxEnvelope(sFields)
minStress, minLoc = minEnvelope(sFields)
stressRange = maxStress - minStress
newFrame = step.Frame(incrementNumber=0, frameValue=0.0, description='Stress Range')
newFrame.FieldOutput(field=stressRange, name='S11 Range')
odb.save()
```
- **说明**：对每个 load case 取 S11 标量场，max/min 包络相减得应力范围，写为新帧的 FieldOutput。

## 参考表
合法运算（FO=FieldOutput, FV=FieldValue, HO=HistoryOutput, all=三者或 float）：

| 运算 | 限制 | 返回 |
| --- | --- | --- |
| `all ± float`、`FO±FO`、`FV±FV`、`HO±HO` | 加减 | 同型 |
| `-all` | 一元取负 | all |
| `FO * FO`、`FO / FO` | 仅当 FO 为标量 | FO |
| `all * float`、`all / float` | 标量乘除 | all |
| `abs/acos/asin/atan/cos/sin/tan/exp/exp10/log/log10/sqrt(all)` | 三角用弧度 | all |
| `power(FO/FV/HO, float)`、`float ** float` | 幂 | 对应型 |
| `degreeToRadian/radianToDegree(all)` | 角度换算 | all |
| `complexMagnitude/complexPhase/complexReal/complexImag(FO)` | 复数场 | FO |

## 常见误区
- **逐 FieldValue 循环做运算**：FieldOutput 运算显著更快；优先整场运算再取子集。
- **循环内反复访问 `field.values`**：每次访问都重建 FieldValue 序列；应先把 `values` 存到临时变量。同理 `odb.steps[name].frames` 仓库应先缓存（load case 帧无此问题）。
- **对子集场做混合运算**：各场的 getSubset 参数与顺序必须一致，否则出错。
- **张量运算忽略坐标系**：局部系不一致时 Abaqus 不报错但结果无局部系/无位置关联。
- **壳/膜/平面单元变换误解**：变换是绕单元法线旋转结果；三维实体转柱坐标时环向应力在 S22，与轴对称单元的 S33 约定不一致。

## 要点速记
1. 用 FieldOutput 级运算代替 FieldValue 循环。
2. 用 `maxEnvelope`/`minEnvelope` 跨 load case 取极值，返回值含 `(包络, 工况索引)`。
3. 用 `getTransformedField` 变换结果坐标系；随动系须供全模型位移场。
4. 梁/桁架/轴对称壳结果不会被变换。
5. 缓存 `.values` 与 frames 仓库到临时变量以提速。
6. 三角函数一律用弧度。

## 关联
- **scr-ch28**：FieldOutput/FieldValue/HistoryOutput 运算与变换的完整示例脚本。
- **scr-ch25**：运算前如何取出场对象。
- **外部概念**：运算符重载；NumPy 式逐元素语义。

## 提取异常说明
"Envelope calculations" 页面在分配区间内末尾被截断，"The following rules apply to envelope calculations:" 的具体规则列表未包含在提取文本中，本章未列出该细则。
