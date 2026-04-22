## Martingale

### Definition  
给定 filtration \(\{\mathcal{F}_t\}\)，随机过程 \(M_t\) 是 martingale，如果：

1. 可积性（integrability）：
\[
\mathbb{E}[|M_t|] < \infty
\]

2. 适应性（adapted）：
\[
M_t \text{ is } \mathcal{F}_t\text{-measurable}
\]

3. 条件期望：
\[
\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s \quad \text{for } s \le t
\]

👉 含义：**给定当前所有信息，对未来的最佳预测就是现在（公平游戏）**

---

### Filtration（信息流）

例如 Brownian motion：

\[
\mathcal{F}_t = \sigma(W_s: 0 \le s \le t)
\]

👉 表示到时间 \(t\) 为止所有路径信息

---

### 常见 martingale（必须背）

- \(W_t\) 是 martingale  
- \(W_t^2 - t\) 是 martingale  
- \(W_t^3 - 3tW_t\) 是 martingale  
- 指数型：
\[
\exp\left(\sigma W_t - \frac{1}{2}\sigma^2 t\right)
\]

---

### 风险中性世界（Risk-neutral measure）

现实世界（P measure）：

\[
dS_t = \mu S_t dt + \sigma S_t dW_t
\]

风险中性世界（Q measure）：

\[
dS_t = r S_t dt + \sigma S_t dW_t^Q
\]

---

### ⭐ 关键结论（非常重要）

贴现价格：

\[
\tilde{S}_t = e^{-rt} S_t
\]

是 martingale（在 Q measure 下）

---

### Itô product rule 推导

\[
d(e^{-rt} S_t)
= e^{-rt} dS_t - r e^{-rt} S_t dt
\]

代入：

\[
dS_t = rS_t dt + \sigma S_t dW_t^Q
\]

得到：

\[
d(e^{-rt} S_t)
= e^{-rt} \sigma S_t dW_t^Q
\]

👉 没有 drift（dt 项） → martingale

---

### 无套利定价

无套利 ⇔ 存在一个 **Equivalent Martingale Measure（EMM）**

在该测度下：

👉 所有贴现资产价格都是 martingale

---

### Martingale 定价公式

\[
\text{Price at } t
=
e^{-r(T-t)} \mathbb{E}^Q[X_T \mid \mathcal{F}_t]
\]

例如欧式看涨：

\[
C_t
=
e^{-r(T-t)}
\mathbb{E}^Q[(S_T - K)^+ \mid \mathcal{F}_t]
\]

---

## 如何构造 Martingale（Itô 方法）

设：

\[
M_t = f(t, W_t)
\]

Itô formula：

\[
dM_t
=
\left(
f_t + \frac{1}{2} f_{xx}
\right) dt
+
f_x dW_t
\]

👉 要成为 martingale：

\[
f_t + \frac{1}{2} f_{xx} = 0
\]

这就是：

👉 **backward heat equation**

---

## 常见题型（Quant 高频）

---

### 题型 A：判断是否 martingale

方法：

- 写成 increment（增量）
- 利用独立增量
- 计算条件期望
- 看是否等于当前值

典型例子：

- \(W_t\)
- \(W_t^2 - t\)
- \(\exp(\sigma W_t - \frac{1}{2}\sigma^2 t)\)

---

### 题型 B：构造 martingale

步骤：

1. 设 \(M_t = f(t, W_t)\)
2. 用 Itô formula  
3. 令 drift = 0  
4. 解 PDE  

---

### 题型 C：证明贴现价格是 martingale

套路：

1. 写 SDE  
2. 用 Itô product rule  
3. 看是否 drift = 0  

---

### 题型 D：定价问题

\[
\text{价格} = \text{贴现后的期望}
\]

核心：

👉 martingale + risk-neutral measure

---

### 题型 E：Optional stopping / hitting time

常见：

- Brownian hitting time  
- Gambler’s ruin  
- 停时后的 martingale  

---
