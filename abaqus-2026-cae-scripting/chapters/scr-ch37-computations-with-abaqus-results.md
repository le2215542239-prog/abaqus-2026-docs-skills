# Chapter scr-37: Accessing an Output Database / Computations with Abaqus results（C++）

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rules for the mathematical operations / Valid mathematical operations / Envelope calculations / Transformation of results（均为 C++ 版）

## 核心要点
C++ API 中 FieldOutput / FieldValue / HistoryOutput 支持运算符重载与数学函数，可做结果的线性叠加或派生计算，计算所得 FieldOutput 可写回 ODB；FieldOutput 级运算显著快于 FieldValue 级。

## 关键概念
- **用途**：线性叠加（load case 组合）或派生结果（应力范围、畸变等）。
- **保存计算结果**：新建 Step/Frame/FieldOutput，`newField.addData(deltaDisp)`（addData 直接接受 FieldOutput）。
- **包络**：`odb_SequenceFieldOutput flds = maxEnvelope(odb_SequenceFieldOutput& fields);` / `minEnvelope(...)`；可选第二参数 `odb_Enum::odb_InvariantEnum invariant` 或 `const odb_String& componentLabel`；返回两个 FieldOutput（包络值与工况索引）。适合多工况取极值。
- **变换四步**：建坐标系 → 取场 → `fieldOutput.getTransformedField(...)` → 大位移/随动系时取全模型位移场。
- **变换规则**：梁/桁架/轴对称壳结果不变换；柱/球坐标分量按 R,θ,Z / R,θ,φ 映射（三维实体转柱坐标时环向应力落在 S22，与轴对称单元 S33 约定不一致）；壳/膜/平面单元按绕单元法线旋转处理；投影轴与法线夹角小于容差（默认 30°）时改用下一轴并警告。

## 命令与 API
```cpp
// 场差值并写回
odb_FieldOutput& field1 = stepCon["Step-1"].frames().get(1).fieldOutputs()["U"];
odb_FieldOutput& field2 = stepCon["Step-2"].frames().get(1).fieldOutputs()["U"];
odb_FieldOutput deltaDisp = field2 - field1;
odb_Step& newStep = odb.Step("user", "user defined results", odb_Enum::TIME, 1.0);
odb_Frame newFrame = newStep.Frame(0, 0.0);
odb_FieldOutput& newField = newFrame.FieldOutput("U", "delta displacements",
                                               odb_Enum::VECTOR);
newField.addData(deltaDisp);
```
- **说明**：从两个 step 取位移场、相减、写为新 FieldOutput 的标准三段式（取场—运算—保存）。

## 参考表
合法运算表与 Python 版一致（缩写 all/FO/FV/HO；加减、一元负、标量 FO 乘除、abs/三角/对数/幂/power、degreeToRadian/radianToDegree、complexMagnitude/complexPhase/complexReal/complexImag），详见 scr-ch27。要点：
- `FO * FO` / `FO / FO` 仅当 FO 为标量；
- 不变量由分量重算（`abs` 张量可致负压强）；
- 三角函数参数用弧度；
- 向量与张量不可混合，INTEGRATION_POINT 与 ELEMENT_NODAL 数据不可相加。

## 常见误区
- **逐 FieldValue 运算**：慢；改用整场运算。
- **getSubset 不一致的场混合运算**：各场须按相同顺序施加相同 getSubset。
- **忽视坐标系一致性**：张量运算在局部系进行，多张量局部系默认假定一致。
- **对梁/轴对称壳做变换**：这些单元类型不会被变换，结果静默保持原系。

## 要点速记
1. 用场运算符做线性叠加，`addData(field)` 写回。
2. 用 `maxEnvelope`/`minEnvelope(odb_SequenceFieldOutput&)` 跨工况取极值。
3. 用 `getTransformedField` 变换；随动坐标系必须提供全模型位移场。
4. 三角函数用弧度；乘除仅限标量场之间。
5. 优先 FieldOutput 运算，避免 FieldValue 循环。

## 关联
- **scr-ch27**：Python 版同一运算体系。
- **scr-ch38**：C++ 脚本的效率技巧。
- **scr-ch39**：stressRange/FELBOW 等 C++ 示例程序。
- **外部概念**：C++ 运算符重载。

## 提取异常说明
"Envelope calculations" 页面末尾"The following rules apply to envelope calculations:"的规则列表未包含在分配区间的提取文本中，本章未列该细则。
