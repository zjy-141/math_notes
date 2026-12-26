# 一、Fourier 变换
## 一、定义

设 $f(x)$ 是定义在 $\mathbb{R}$ 上的函数且 $\int_{-\infty}^{+\infty} |f(x)| \, \mathrm{d}x$ 收敛，则记
$$
\hat{f}(y)=\int_{-\infty}^{+\infty} f(x) e(-xy) \, \mathrm{d}x
$$
并称 $\hat{f}$ 为 $f$ 的 Fourier 变换。

下用记号 
$$
f(x)\mapsto \hat{f}(y)
$$
表示 $\hat{f}$ 是 $f$ 的 Fourier 变换。

## 二、性质

设 $f(x)$ 在 $\mathbb{R}$ 上有定义，且 $\int_{-\infty}^{+\infty} |f(x)| \, \mathrm{d}x$ 收敛，那么：

### 1. 平移

对任意的 $h\in \mathbb{R}$ ，
$$
f(x+h)\mapsto \hat{f}(y)e(hy)
$$
且
$$
f(x)e(-hx)\mapsto \hat{f}(y+h)
$$
### 2. 伸缩

对任意的 $\delta>0$ ，
$$
f(\delta x)\mapsto  \delta^{-1}\hat{f}(\delta^{-1} y) 
$$

### 3. 求导化为乘积

若 $f(x)$ 在 $\mathbb{R}$ 上可微，且 $\int_{-\infty}^{+\infty} |f'(x)| \, \mathrm{d}x$ 也收敛，则
$$
f'(x) \mapsto  2\pi i y \hat{f}(y) 
$$
若 $xf(x)$ 在 $\mathbb{R}$ 上可微，且 $\int_{-\infty}^{+\infty} |xf(x)| \, \mathrm{d}x$ 也收敛，那么 $\hat{f}$ 可导，并且
$$
-2\pi ixf(x) \mapsto  \hat{f'}(y) 
$$

## 三、反演公式

假设函数 $f(x)$ 在 $\mathbb{R}$ 上连续并且分段可微，又设 $\int_{-\infty}^{+\infty} |f(x)| \, \mathrm{d}x$ 收敛，则
$$
{f}(x)=\lim_{A\to + \infty} \int_{-A}^{+A} \hat{f}(x) e(xy) \, \mathrm{d}y ,\quad \forall x\in \mathbb{R}
$$
特别的，如果 $\int_{-\infty}^{+\infty} |\hat{f}(y)| \, \mathrm{d}y$ 收敛，那么
$$
{f}(x)=\int_{-\infty}^{+\infty} \hat{f}(x) e(xy) \, \mathrm{d}y ,\quad \forall x\in \mathbb{R}
$$
# 二、卷积的 Fourier 变换


## 一、卷积

设 $f,g$ 均是定义在 $\mathbb{R}$ 上的函数，若对任意的 $x\in \mathbb{R}$ ，
积分 $\int_{-\infty}^{+\infty} f(x-t)g(t) \, \mathrm{d}t$ 都收敛，那么记
$$
(f*g)(x)=\int_{-\infty}^{+\infty} f(x-t)g(t) \, \mathrm{d}t
$$
称之为 $f$ 与 $g$ 的卷积。

## 二、性质

设 $f, g, h$ 均是定义在 $\mathbb{R}$ 上的连续函数，并且 $|f|, |g|, |h|, |f|^2, |g|^2$ 及 $|h|^2$ 均在 $\mathbb{R}$ 上可积，则

### 1. 交换律

$f * g = g * f$
### 2. 分配律
 
$(f + g) * h = f * h + g * h$

### 3. 结合律

$(f * g) * h = f * (g * h)$;

### 4. Fourier 变换

对任意的 $y \in \mathbb{R}$ 有
$$
\widehat{(f * g)}(y) = \hat{f}(y)\hat{g}(y)
$$

