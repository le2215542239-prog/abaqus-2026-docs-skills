# Chapter gui-23: Issuing Commands / Picking in procedure modes

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：AFXPickStep；Refining what the user can select；Nonpickable entities；Highlighting while selecting；Selection options；Allowing the user to type in points；Picking by angle；AFXOrderedPickStep；Prepopulating a pick step；Limitations while selecting

## 核心要点
本章讲 procedure 中的视口拾取：`AFXPickStep` 让用户在当前视口选择实体，`AFXOrderedPickStep` 保留拾取顺序；配合 refinement 细化可选项、addPointKeyIn 允许键入坐标、prepopulate 预置选择，并列出拾取限制。

## 关键概念
- **AFXPickStep(procedure, keyword, prompt, entitiesToPick[, ...])**：拾取步骤；最少需 procedure、关键字、提示语、实体类型（如 `AFXPickStep.NODES/EDGES/POINTS`）。
- **关键字顺序规则**：多个 pick step 的关键字必须按对应 pick step 的使用顺序创建，保证 setup 命令按正确顺序发出。
- **ONE / MANY**：只允许拾取一个实体时，选中后 procedure 自动进入下一步（可回退改选）；允许多个时须鼠标中键或提示行按钮提交。
- **sequence style**：`AFXPickStep.ARRAY` 生成切片数组拼接（如 `v[3:4] + v[5:8]`）；`AFXPickStep.TUPLE` 生成独立对象元组（如 `(v[3], v[5], v[6], v[7])`）。选哪种取决于目标命令接受的格式。
- **refinement**：对构造器中实体类型的进一步限定，如 `step.setEdgeRefinements(AFXPickStep.STRAIGHT)` 只选直边；默认不设。
- **AFXOrderedPickStep**：保留拾取顺序的特殊步骤；用户须逐个拾取、不能框选；单步内视为一次拾取、不能部分回退；循环拾取直到鼠标中键。
- **Selection Options 对话框**：任何 pick step 自动可用，选项按拾取实体类型自动配置；需显式设置时用 procedure 的 `setSelectionOptions`，且必须在创建第一个 pick step 之前调用。
- **picking by angle**：拾取 face/edge 时按角度拾取始终自动启用，无法禁用。

## 命令与 API
| API | 说明 |
| --- | --- |
| `AFXPickStep(self, self.nodeKw, 'Select a node', AFXPickStep.NODES)` | 基本拾取步骤（关键字通常为 `AFXObjectKeyword`） |
| `step.setEdgeRefinements(AFXPickStep.STRAIGHT)` | 细化可选实体 |
| `step.allowRepeatedSelections(True)` | 允许同一几何实体在同一 procedure 中被重复选择（默认禁止；仅对顶点/边/面等几何有效，对节点/单元无效） |
| `step.addPointKeyIn(self.pointKw2)` | 提示行加键入文本框；传 tuple 关键字（如 `AFXTupleKeyword(cmd,'point',True,3,3,AFXTUPLE_TYPE_FLOAT)`） |
| `step.addNodeSetSelection('NodeSet-1')` | 预置节点集选择；同类方法：`addGeometrySetSelection`、`addElementSetSelection`、`addSurfaceSelection` |
| `procedure.setSelectionOptions(...)` | 显式设置 Selection Options；须在首个 pick step 创建前调用 |
| `AFXPickStep.MANY, 1, AFXPickStep.ARRAY` | 构造器可选参数位：数量、高亮级别、序列风格 |

**键入与拾取互斥规则**：步骤有 key-in 框时，用户键入并回车 → 用键入值（对象关键字停用、tuple 关键字激活）；用户在视口拾取 → 用拾取实体，无论框中是否已输入。mode 自动处理两个关键字的激活/停用。

## 代码示例
```python
class MyProcedure(AFXProcedure):
    def __init__(self, owner):
        AFXProcedure.__init__(self, owner)
        self.cmd = AFXGuiCommand(self, 'myMethod', 'myObject')
        self.nodeKw = AFXObjectKeyword(self.cmd, 'node', True)

    def getFirstStep(self):
        return AFXPickStep(self, self.nodeKw,
            'Select a node', AFXPickStep.NODES)

# 细化：只选直边，允许重复选择
step = AFXPickStep(self, self.edgeKw, 'Select a straight edge',
    AFXPickStep.EDGES)
step.setEdgeRefinements(AFXPickStep.STRAIGHT)
step.allowRepeatedSelections(True)

# 编辑流程：预置已存集合，自动高亮，用户可增删
step = AFXPickStep(self, self.nodesKw, 'Select some nodes',
    AFXPickStep.NODES, AFXPickStep.MANY, 1, AFXPickStep.ARRAY)
step.addNodeSetSelection('NodeSet-1')

# 拾取点或键入坐标
self.pointKw1 = AFXObjectKeyword(self.cmd, 'point', True)
self.pointKw2 = AFXTupleKeyword(self.cmd, 'point', True, 3, 3,
                                AFXTUPLE_TYPE_FLOAT)
step = AFXPickStep(self, self.pointKw1, 'Select a point',
    AFXPickStep.POINTS)
step.addPointKeyIn(self.pointKw2)
```
- **说明**：涵盖基本拾取、refinement、重复选择、编辑时预置集合、拾取/键入双通道五种典型用法。

## 常见误区
- **ARRAY 风格混拾多类型**：`AFXPickStep.ARRAY` 不支持同一步拾取多种实体（如节点+单元），因为只有同类型对象才能拼接；interesting points 也不能用 ARRAY（它们即时构造、不在数组切片中）。
- **Features/Instances 与其它类型混拾**：拾取 Features 或 Instances 不能与其它实体类型组合，且不支持 ARRAY 风格。
- **重复选择限制误用于节点/单元**：默认禁止重复选择只对几何（顶点/边/面）生效，对节点和单元无效。
- **取消选择子实体**：不支持从已选实体中取消其子实体（如选了面就无法取消属于它的某条边）。
- **不支持 probing**。
- **setSelectionOptions 调用太晚**：必须在创建第一个 pick step 之前设置。
- **高亮残留误解**：用户取消 procedure 时 procedure mode 清除全部高亮；回退步骤前会清除当前步骤的高亮——无需手动清理。

## 要点速记
1. 拾取用 `AFXPickStep(self, objectKeyword, prompt, AFXPickStep.<类型>)`，多个 pick step 的关键字按步骤顺序创建。
2. 命令格式要求数组切片用 `AFXPickStep.ARRAY`，要求独立对象用 `AFXPickStep.TUPLE`。
3. 用 `setEdgeRefinements` 等细化可选项；`allowRepeatedSelections(True)` 放开几何重复选择。
4. 顺序敏感（如四节点四边形）用 `AFXOrderedPickStep`。
5. 允许键入坐标：`addPointKeyIn(tupleKeyword)`，拾取优先于键入。
6. 编辑已有对象用 `addNodeSetSelection` 等预置选择。
7. 要在首个 pick step 创建前调用 `setSelectionOptions`。

## 关联
- **gui-ch22**：procedure mode 的步骤框架。
- **gui-ch17**：AFXObjectKeyword / AFXTupleKeyword 的定义。
- **外部概念**：拾取过滤器（refinement）与交互式选择状态。
