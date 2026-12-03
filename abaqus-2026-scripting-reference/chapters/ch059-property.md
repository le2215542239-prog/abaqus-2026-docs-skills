# Chapter 059: Python commands / Property commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SectionAssignment、CompositeLayup、CompositePly、MaterialOrientation、PlyStackPlot object、Property assignment commands

## 核心要点
本章覆盖属性（Property）模块脚本：把 section 赋给区域（SectionAssignment）、定义复合材料铺层（CompositeLayup/CompositePly）、材料方向（MaterialOrientation/ReferenceOrientation）、铺层堆叠图（MdbPlyStackPlot），以及 Part 上的属性指派命令族（assignMaterialOrientation、assignRebarOrientation、flipNormal/flipTangent 等）。建壳/复材模型时查。

## 关键概念
- **SectionAssignment**：`mdb.models[name].parts[name].SectionAssignment` 或 `rootAssembly.SectionAssignment`，将 section 绑定到 Set 区域。
- **CompositeLayup**：铺层容器，挂在 part 下 `compositeLayups` repository；`elementType` 支持 SHELL/CONTINUUM_SHELL/SOLID。
- **CompositePly**：单层铺层，定义厚度、材料、铺层角与区域，路径 `parts[name].compositeLayups[name].CompositePly`。
- **MaterialOrientation**：part 级材料方向；`ReferenceOrientation` 为 CompositeLayup 级参考方向；ODB 侧成员名由旧 `csys` 改为 `localCsys`（csys 将废弃）。
- **offsetType**：壳偏置定义方式：SINGLE_VALUE/MIDDLE_SURFACE/TOP_SURFACE/BOTTOM_SURFACE/(/FROM_GEOMETRY)/OFFSET_FIELD（需 offsetField）。

## 命令与 API
- `SectionAssignment(region, sectionName, thicknessAssignment=FROM_SECTION, offset=0.0, offsetType=SINGLE_VALUE, offsetField='')` → SectionAssignment 对象。`thicknessAssignment`：FROM_SECTION/FROM_GEOMETRY；offsetType=OFFSET_FIELD 时 offsetField 必填。
- `CompositeLayup(name, description='', offsetType=GLOBAL, offsetField='', offsetValues=0.0, elementType=SHELL, symmetric=OFF)` → CompositeLayup 对象，异常 AbaqusException。offset* 成员仅 elementType=SHELL 有效；offsetType 取值 SINGLE_VALUE/MIDDLE_SURFACE/TOP_SURFACE/BOTTOM_SURFACE/OFFSET_FIELD/GLOBAL。
- `CompositePly(thickness, region, material, plyName='', orientationType=ANGLE_0, thicknessType=SPECIFY_THICKNESS, orientationValue=0.0, thicknessField='', numIntPts=3, axis=AXIS_1, angle=0.0, additionalRotationType=ROTATION_NONE, orientation=None, additionalRotationField='')` → CompositePly 对象，异常 AbaqusException。
  - `orientationType`：CSYS（需 orientation）/SPECIFY_ORIENT（需 orientationValue）/ANGLE_0/ANGLE_45/ANGLE_90/ANGLE_NEG45。
  - `thicknessType`：SPECIFY_THICKNESS（需 thickness）/FIELD_THICKNESS/ANALYTICAL_FIELD_THICKNESS。
  - 用离散场指定逐点铺层角：`orientationType=ANGLE_0 + additionalRotationType=ROTATION_FIELD + additionalRotationField`。
  - `numIntPts` 仅 preIntegrate=OFF 有效，默认 3。
- `mdb.models[name].parts[name].MaterialOrientation(region=None, localCsys=None, axis=AXIS_1, angle=0.0, stackDirection=STACK_3, fieldName='', orientationType=GLOBAL, normalAxisDirection=AXIS_3, normalAxisDefinition=NORMAL_VECTOR, normalAxisRegion=None, normalAxisDatum=None, flipNormalDirection=OFF, normalAxisVector=(), primaryAxisDirection=AXIS_1, primaryAxisDefinition=PRIMARY_VECTOR, primaryAxisRegion=None, primaryAxisDatum=None, flipPrimaryDirection=OFF, primaryAxisVector=(), ...)`；orientationType=SYSTEM 时 region+localCsys 必填，=FIELD 时 fieldName 必填；离散方向由 normal/primary 两套 axis* 参数定义。`stackDirection`：STACK_1/2/3/STACK_ORIENTATION。
- `mdb.models[name].parts[name].compositeLayups[name].ReferenceOrientation(...)`：与 MaterialOrientation 类似（无 region；normalAxisDefinition 取 SURFACE/DATUM/VECTOR，primaryAxisDefinition 取 EDGE/DATUM/VECTOR，另有 additionalRotationType/Field）。注意其默认值与 MaterialOrientation 略有差异（如 normalAxisDefinition 默认 VECTOR vs NORMAL_VECTOR）。
- Property assignment 命令（挂 `mdb.models[name].parts[name]`，需 import section 与 part 模块）：
  - `assignMaterialOrientation(region, localCsys, axis=AXIS_1, angle=0.0)`（region 为 Vertex/Edge/Face/Cell geomSequence 序列或元素序列）
  - `assignRebarOrientation(region, localCsys, axis=AXIS_1, angle=0.0)`
  - `flipNormal(regions, referenceRegion=None)`：翻转壳/膜单元或二维几何区域的法向；referenceRegion 仅当 regions 含四边形/三角形元素时可用。
  - `flipTangent(regions)`：翻转梁/桁架单元或一维几何的切向。
  - `unassignBeamSectionOrientation(...)`：删除梁截面方向指派。
- `section.MdbPlyStackPlot()` → 由含 composite shell layup 的 part 区域创建 PlyStackPlot 对象（必选/可选参数在提取文本中缺失）。

## 代码示例
```python
p = mdb.models['Model-1'].parts['Plate']
# 截面指派（壳偏置到底面）
p.SectionAssignment(region=p.sets['Skin'], sectionName='ShellSec',
                    offsetType=BOTTOM_SURFACE)
# 复材铺层
lay = p.CompositeLayup(name='Layup-1', elementType=SHELL, symmetric=ON)
lay.CompositePly(thickness=0.125, region=p.sets['Skin'], material='T300',
                 plyName='ply1', orientationType=ANGLE_45)
lay.CompositePly(thickness=0.125, region=p.sets['Skin'], material='T300',
                 plyName='ply2', orientationType=CSYS,
                 orientation=p.datums[7], axis=AXIS_3, angle=-45.0)
# 材料方向
p.MaterialOrientation(region=p.sets['Core'], localCsys=p.datums[9],
                      orientationType=SYSTEM, stackDirection=STACK_3)
# 翻转壳法向
p.flipNormal(regions=p.faces)
```
- **说明**：演示 SectionAssignment、CompositeLayup+CompositePly、MaterialOrientation、flipNormal 的典型用法；datum 索引按实际模型替换。

## 常见误区
- **orientationType 与其必填参数不配套**：CSYS 必须给 orientation，SPECIFY_ORIENT 必须给 orientationValue，SYSTEM 必须给 region+localCsys。
- **OFFSET_FIELD 不给 offsetField**：offsetType=OFFSET_FIELD 时 offsetField 必填。
- **在 ODB 里还用 csys 读材料方向**：ODB 侧已支持 localCsys，csys 成员将废弃。
- **referenceRegion 用错对象**：flipNormal 的 referenceRegion 只适用于 regions 为四边形/三角形元素时。
- **MaterialOrientation 与 ReferenceOrientation 默认值混用**：两者 normal/primaryAxisDefinition 默认取值不同，复制签名时注意。

## 要点速记
1. SectionAssignment 既可建在 part 上也可建在 rootAssembly 上。
2. 铺层角快捷值用 ANGLE_0/45/90/NEG45，任意角用 SPECIFY_ORIENT 或 CSYS+angle。
3. 逐点变化的厚度/角度走 FIELD_* 系列 thicknessType / ROTATION_FIELD。
4. CompositeLayup 支持 SHELL、CONTINUUM_SHELL、SOLID 三类单元；symmetric=ON 让分析自动对称化铺层。
5. 属性指派命令在 part 上调用，前处理 import section 与 part 模块。

## 关联
- **ch061/ch062**：Section commands（SectionAssignment 引用的 section 对象定义）。
- **ch056**：PlyStackPlotOptions（铺层堆叠图的显示选项）。
- **ch060**：Region commands（Set/Region 对象）。
- **外部概念**：*SHELL SECTION / 复材铺层角约定、壳偏置（offset）。
