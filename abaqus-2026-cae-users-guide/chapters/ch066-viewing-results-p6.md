# Chapter 066: Viewing results（6/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：X–Y 运算（二）：数学函数、滤波、平滑、极值/范围、append/combine/swap

## 核心要点
本章是 Operate on XY Data 运算的下篇：数学函数（normalize/sqrt/srss/power/exp/log/trig）、五种滤波器（Butterworth/Chebyshev/SAE/sine-Butterworth/decimate）、平滑、极值与范围函数、对象拼接与组合。

## 关键概念
- **对齐规则**：多对象运算时 X 取并集，缺失点用插值/外推补齐（同 ch065）。
- **恒定时间步要求**：滤波类函数要求等间距数据；非常量步长时 CAE 先按数据中最小步长插值重采样。
- **滤波器公共可选参数**（Butterworth/Chebyshev/SAE/sine-Butterworth 共用）：`filterOrder`（正偶数）、`startCondition`/`endCondition`（`ZERO`/`CONSTANT`/`MIRROR`/`REVERSE_MIRROR`/`TANGENTIAL`，默认 CONSTANT，控制信号首尾的投影与预充）、`interpolation`（`QUADRATIC`/`CUBIC_SPLINE`/`LINEAR`，默认 QUADRATIC）、`startslope`/`endslope`（仅 CUBIC_SPLINE，默认 0.0）、`backwardPass`（默认 True；False 时忽略 endCondition）。

## 运算清单
**数学函数**：
- `normalize(X)`：Y 除以全体 Y 的均方根（类似向量归一化）。
- `sqrt(A)`：Y 开方。
- `srss(A,B,...)`：多对象对齐后 Y 平方和开方（可交换），求总量级。
- `magnitude(A,B,C)`：同 srss 但最多 3 个对象，用于矢量三分量合成量级。
- `sum(A,B,...)`：等价于 `+` 运算符。
- `power(A,B)`：`power(标量,对象)`、`power(对象,标量)`、`power(对象,对象)`（对齐后逐点幂）。
- `exp(A)`：指数；`log`/`log10`：对数；三角函数 sin/cos/tan/asin/acos/atan/sinh/cosh/tanh（输入按弧度）。

**滤波器**：
- `butterworthFilter(X,F)`：必需 name+cutoffFrequency（高于此频率至少衰减一半信号）；filterOrder 默认 2。去高频噪声。
- `chebyshev1Filter(X,F,R)` / `chebyshev2Filter(X,F,R)`：额外必需 `rippleFactor`（允许的振荡换取更陡响应）；Type I 与 II 都要求 >0，Type II 还要求 <1；两者纹波出现位置与 rippleFactor 处理不同（详见 Abaqus/Explicit 输出滤波文档）。
- SAE 滤波：两通零相移二阶 Butterworth，用 NHTSA 的 Signal Analysis Software（SAE J211 OCT88）。`saeGeneralFilter(X,F)`：name+cutoffFrequency。类专属 `sae60Filter/sae100Filter/sae180Filter/sae600Filter/sae1000Filter`：name+`timeScaleFactor`（1=秒、0.001=毫秒），不支持自定义截止频率；截止频率=类乘子 CM×时间尺度因子 TSF，CM 表：60→100、100→165、180→300、600→1000、1000→1650。
- `sineButterworthFilter(X,F)`：filterOrder 默认 6；曲线按采样频率重采样；默认采样频率对远高于截止频率的信号不够，过高采样频率会产生大量数据点。
- `decimateFilter(X,D)`：降采样；必需 `decimationFactor`（>1 的整数，采样率提高/抽取因子）；可选 `cutoffFactor`（≥2 整数，默认 3，抽取前滤波截止比）。

**平滑**：
- `smooth(X,n)`：简单移动平均；n=当前点两侧各取的点数（默认 2，即平均 5 个值），越大越平滑。
- `smooth2(X,f)`：指数移动平均；f=0–1 平滑因子（默认 0.75），越小越平滑。

**极值与范围**：
- 单对象：current maximum / current minimum / current range——Y=截至当前 X 的最大/最小/(max−min)；末点=整体极值/范围。
- 多对象：max/min/range of two or more objects——对齐后逐 X 取各对象 Y 的最大/最小/差值（可交换）。

**拼接与组合**：
- `append(A,B,...)`：按指定顺序首尾串联多个对象。
- `combine(A,B)`：X 匹配处取 (A 的 Y, B 的 Y) 组成新数对——把两条 time 序列合成 load–displacement 或 stress–strain 曲线；参数不可交换；X 不匹配时自动补点对齐。
- `swap(X)`：交换 X/Y 值。
- `degree`/`radian` 类函数：转换角度单位（用于三角函数前后）。

## 参考表：滤波器选型

| 滤波器 | 必需参数 | 特点 |
|---|---|---|
| butterworthFilter | cutoffFrequency | 通用低通，order 默认 2 |
| chebyshev1/2Filter | cutoffFrequency+rippleFactor | 响应更陡但有纹波 |
| saeGeneralFilter | cutoffFrequency | SAE J211 两通零相移 |
| saeNNNFilter | timeScaleFactor | 固定 SAE 类，车载碰撞常用 |
| sineButterworthFilter | cutoffFrequency | order 默认 6，按采样频率重采样 |
| decimateFilter | decimationFactor | 减少数据点数 |

## 常见误区
- **对非等间距数据直接滤波**：CAE 虽自动按最小步长重采样，但插值可能引入伪影；必要时先 interpolate。
- **设 backwardPass=False 又指望 endCondition 生效**：此时 endCondition 被忽略。
- **filterOrder 填奇数**：必须是正偶数。
- **chebyshev2 rippleFactor ≥1**：Type II 必须 <1。

## 要点速记
1. 求矢量和用 magnitude；求多曲线包络用 max/min。
2. 碰撞数据按 SAE 类滤波，注意 timeScaleFactor 单位。
3. 微分前先 smooth/fit 降噪。
4. combine 生成应力–应变曲线，append 串联分段数据。
5. 滤波参数多时用命名参数形式写在表达式里。

## 关联
- **ch065**：X–Y 运算（一）与表达式语法
- **ch067**：X–Y 图轴/曲线/图面定制
- **外部概念**：SAE J211、Chebyshev 滤波、移动平均
