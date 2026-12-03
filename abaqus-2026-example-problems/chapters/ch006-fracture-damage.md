# Chapter 006: Static Stress/Displacement Analyses / Fracture and damage

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：弹性 line spring 板裂纹、圆锥裂纹 contour integral（6 案）、弹塑性 line spring 圆柱轴向裂纹、三点弯裂纹扩展（COD 准则）、蒙皮-加强筋脱粘、纤维金属层合板钝缺口失效、DCB 脱粘（9 案）、SLB 脱粘（5 案）、复合材料板后屈曲分层扩展

## 核心要点

本章是断裂与损伤例题集，覆盖四条技术路线：① contour integral（J-integral、应力强度因子 K、T-stress）+ 裂纹尖端奇异网格；② line spring 单元廉价评估壳体表面裂纹；③ VCCT / PRX-VCCT 裂纹扩展分析与 Paris 律疲劳分层；④ cohesive 单元/表面粘聚行为与 Hashin/Linde/多尺度纤维损伤模型。做裂纹驱动力计算、脱粘/分层模拟或复合材料渐进失效时查本章。

## 关键概念

- **contour integral 输出族**：J-integral（两种算法——直接积分 JA 与由 K 换算的 JK）、K_I/K_II/K_III（interaction integral 法，用辅助平面应变裂纹场）、T-stress（平行裂纹面应力，与 J 组成双参数断裂模型）。结果按 contour 环列出，**第一环受裂纹尖端奇异性影响不参与平均**；各环数值接近即"contour-independent"。
- **裂纹尖端奇异网格**：seam 裂纹（重合节点）+ 圆形（2D）/管状（3D）partition 映射同心环单元；塌缩四边形/六面体边产生三角/楔形奇异单元——线弹性小应变用 1/√r 应变奇异，充分发展理想塑性用 1/r 奇异；环区网格适度偏向裂尖，但过小单元会引起数值病态。
- **line spring elements（LS3S/LS6）**：把裂纹尖端奇异解引入无裂纹壳模型，廉价输出沿裂纹前沿的 J/K；裂纹端部（φ<30°）与裂纹深度变化剧烈区精度丧失；LS6 仅计 Mode I 塑性。
- **VCCT debond**：基于初始粘接节点的裂纹扩展分析，能量释放率达临界值即松开节点；PRX-VCCT 给出更光滑的载荷曲线和更清晰的分层起始点。输出变量 **BDSTAT**（粘接状态）可视化分层前沿。
- **Paris 律疲劳分层**：VCCT 算能量释放率 + Paris 律裂纹扩展速率，三种实现：direct cyclic approach、general fatigue crack growth、simplified fatigue crack growth。
- **cohesive 建模**：COH3D8 cohesive 单元或 surface-based cohesive behavior；traction-separation 本构；可与 VCCT 组合模拟无预置裂纹的分层起始、Z-pins/stitches 抑制分层。
- **粘性正则化（viscous regularization）**：损伤模型收敛手段；粘度过小失效更突然、强度略低，过大则刚度退化延迟——用 ALLCD（粘性耗散能）≪ ALLSE 校验，例中 Hashin/UMAT 取 0.001、多尺度取 0.0005。

## 命令与 API

- 断裂输出请求：contour integral / stress intensity factors / T-stress；求 K 时自动输出 JK。结果在 .dat 表（每环一行）与 .odb history 中。
- 圆锥裂纹六案要点：Case1/2 全模型（CAX8R / C3D20R 类砖楔形奇异）；Case3/4 子模型（全局 2 环 vs 子模型 12 环）；Case5/6 加无限元 CINAX5R / CIN3D12R（无需远场边界约束）。
- 无限域两种处理：远场扩大（≥20 倍裂纹尺度 + 远场边界）或 continuum infinite elements（10 倍尺度 + 无限元层）。
- surface-based submodeling 设计准则：子模型表面应穿过**低应力梯度**且**单元尺寸均匀**的全局网格区；用惯性释放力 IRF 小作平衡性判据（但非充分）；边界应力等值线与全局模型对比验证。违反准则本例 J 误差 6%，改正后 2%；node-based 始终 <1%。
- DCB 能量释放率 cutback tolerance：默认 0.2，网格收敛性研究时统一降到 0.1 排除干扰。
- SLB/分层稳定化：debond 界面加少量阻尼（自动稳定刚体运动），ALLSD < 3–4% ALLSE 即可接受。
- Explicit VCCT：降密度 + smooth-step 加载抑惯性；反力用 Butterworth 滤波（截止 500 Hz）去高频振荡；Explicit 无损伤稳定化，峰后响应比 Standard 更"动态真实"。
- 分层混合模态准则：Benzeggagh-Kenane（B-K）mixed-mode criterion；分层区用重叠壳单元 + 接触防穿透。
- COD 裂纹扩展：CMOD（裂口）或 CTOA（裂尖后 0.04 mm 等效张开位移）作 debond 准则；分步"加载步→debond 步"交替避免 COD 测点越界；未知脱粘载荷时用 restart 试探。

## 代码示例

本章无脚本代码示例；建模要点为 seam/contour integral 定义、初始粘接面（Defining Initially Bonded Crack Surfaces）与断裂准则的 inp 写法。圆锥裂纹例题附 CAE 建模/提交脚本（如 `AxisymmConeCrack_model.py`、`AxisymmConeCrack_job.py`），命令行运行：

```bash
abaqus cae noGUI=AxisymmConeCrack_model.py
abaqus input=AxisymmConeCrack.inp   # 或直接提交 inp
```

- **说明**：子模型流程必须先跑全局模型生成 .odb，子模型脚本引用该 .odb。

## 参考表

| 例题 | 方法/单元 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 板半椭圆表面裂纹 | S8R + LS3S/LS6；C3D20R 壳-实体子模型 | 拉伸/弯曲 × 厚/薄板；子模型 1/√r 奇异、4 环聚焦网格 | 裂纹中部 φ>30° 与 Raju-Newman 解吻合良好；端部精度差（网格粗+理论限制） |
| 圆锥裂纹 | contour integral，六案对比 | 参考解 J=1.33e-7、K_I=0.491、K_II=−2.03、T=0.979 | 各案 contours 2–5 偏差 <2%（JA）/<3.5%（JK）；JK 比 JA 对数值精度更敏感；三维裂纹开口端节点精度下降是已知限制 |
| 圆柱轴向裂纹弹塑性 | S8R + LS3S；1/r 奇异子模型；全 C3D20R 参考 | LS6 塑性仅 Mode I；裂纹面压力线性叠加，非线性时无理论依据故不施加 | φ>30° 与 Parks-White 吻合；壳中面加载使 J 偏高 ~10%；近表面须用壳-实体子模型补准 |
| 纤维金属层合板钝缺口 | Hashin（SC8R，平面应力限定）/ Linde UMAT（C3D8R/C3D8）/ 多尺度（Mori-Tanaka，HSNFIBER/HSNMATRIX 判据）+ COH3D8 层间 | 铝层 C3D8I（三维塑性+局部弯曲）；粘性正则化；cohesive 名义厚度 1.0 mm、刚度按实际 0.001 mm 缩放 | 载荷-位移"双线性"后突降；0° 层纤维损伤沿缺口韧带扩展、90° 层无纤维损伤、层间损伤以 0° 层-铝界面最重——与实验一致；加载角 45° 时缺口强度最低 |
| DCB | VCCT / PRX-VCCT / cohesive 单元 / 表面粘聚，2D+3D | CPE4 厚度 4 层；matched vs mismatched 网格；疲劳 0.05 in 循环位移 | 起始预测与 fracture interface elements 差 <3%；粘聚法起始前响应非线性（所有节点同时软化）而 VCCT 逐节点释放呈线性；疲劳裂纹长-循环数与理论吻合 |
| SLB | VCCT 2D（CPE4I）/3D（S4）；PRX-Fatigue | 混合 I+II 模态；界面阻尼稳定化 | ALLSD<3% ALLSE；Explicit 反力经 500 Hz Butterworth 滤波后与 Standard 一致 |
| 后屈曲分层 | S4 壳 + 重叠分层区 + B-K 准则；Standard（阻尼）/Explicit | 分层在第 5/6 铺层间；压缩位移 0.76 mm | 分层起始预测在实验 10% 以内；PRX-VCCT 起始点更清晰；稳定化耗能 <4% 总应变能 |

## 常见误区

- **用第一环 contour 结果**：受裂尖奇异性污染，报告平均值必须排除 contour 1。
- **JK 与 JA 混用比较**：JK（由 K 换算）对数值精度更敏感，收敛判据/对比统一用 JA 更稳。
- **弹塑性裂纹沿用线弹性奇异**：理想塑性充分发展区应切换 1/r 奇异；圆形 partition 尺寸在弹塑性问题中须包住塑性区且外环留在弹性区。
- **MPC 加密薄壳网格**：薄壳中 MPC 加密会"锁死"细网格区响应，细网格区应延伸远离高应变梯度区。
- **surface-based 子模型边界贴裂尖**：高应力梯度+不均匀单元使 J 误差达 6%；把驱动面移远、细化全局网格即降到 2%。
- **忽视粘性能量**：粘性正则化/界面阻尼是收敛手段不是物理，必须核对 ALLCD、ALLSD 相对 ALLSE 的比例。
- **Hashin 模型配实体单元**：内置 Hashin 损伤仅限平面应力公式单元（ continuum shell SC8R 可用，C3D8R 不行；实体单元需走 UMAT/多尺度路线）。

## 要点速记

1. 线弹性断裂三件套：seam 裂纹 + 塌缩奇异单元（1/√r）+ 同心环 partition；验收标准是 contour 无关性。
2. 表面裂纹快速评估先用 line spring，端部与近表面精度不足再上壳-实体子模型。
3. 分层/脱粘优先 VCCT（PRX-VCCT 曲线更光滑）；无预置裂纹或需模拟 Z-pin 时叠 cohesive 单元。
4. 疲劳分层用 Paris 律 + direct cyclic，避免逐循环瞬态。
5. 所有稳定化（粘性、阻尼）都做能量占比检查：ALLCD、ALLSD 应远小于 ALLSE。
6. 远场边界两选一：≥20 倍特征尺寸的扩大域，或 continuum infinite elements（CINAX5R/CIN3D12R）。
7. Explicit 断裂结果与 Standard 对比前先降惯性（密度/加载速率）并做低通滤波。

## 关联

- **ch002**：复合材料开孔板 Chang-Lessard 失效准则与脆性失效网格敏感性讨论（damagefailcomplate）。
- **ch004**：分层板后屈曲承接本章 postbuckling-delamination 例题的屈曲侧。
- **ch008**：铝型材准静态/动态渐进失效（failurealuminumextrusion）是动态断裂应用。
- **ch027**：断裂参数的设计灵敏度分析入口。
- **外部概念**：Raju-Newman 表面裂纹解、Benzeggagh-Kenane 准则、Paris 律、Mori-Tanaka 均匀化、Duvaut-Lions 粘性正则化。
