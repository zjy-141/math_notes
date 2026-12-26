# 一、Fejér 定理

## 一、Cesàro 和

设 $\sum_{n=1}^{\infty}u_n$ 是一个级数，用 $S_n$ 表示其第 $n$ 个部分和，即 $S_n=\sum_{k=1}^{n}u_k$ ， 再记
$$
\sigma_n = \frac{S_1 + S_2 + \cdots + S_n}{n}
$$
并称之为 $\sum_{n=1}^{\infty}u_n$ 的第 $n$ 个 Cesàro 和；
如果 $\{\sigma_n\}$ 收敛于 $A$ ，则称 $\sum_{n=1}^{\infty}u_n$ 是 Cesàro 可和的，并称 $A$ 为它的 Cesàro 和。


若 $\sum_{n=1}^{\infty}u_n$ 收敛，则该级数是 Cesàro 可和的，且 Cesàro 和等于该级数的和。


---

## 二、Dirichlet 核

### 1. 定义
定义 
$$
D_N(t)=\sum_{k=-N}^{N}e(nt)
$$
为 Dirichlet 核，它是以 $1$ 为周期的偶函数，满足：、
$D_N(0)=2N+1$ ，并且当 $t\in(0,1)$ 时，有
$$
D_N(t)=\frac{\sin(2N+1)\pi t}{\sin(\pi t)}
$$
### 2. Dirichlet 核与 Fourier 级数
若 $f\in \mathscr{R}[0,1]$ ，其 Fourier 级数的部分和 $S_N(x)$ 可以写成
$$
S_N(x)
=\sum_{k=-N}^{N}\hat{f}(n)e(nx)
=\int_{x-1}^{x}f(x-t)D_N(t)\,\mathrm{d}t
$$
### 3. Dirichlet 核的性质

$$
\int_0^{\frac{1}{2}} D_N(t)\,\mathrm{d}t = \frac{1}{2}
$$


---

## 三、Fejér 定理

设 $f$ 是定义在 $\mathbb{R}$ 上的以 $1$ 为周期的函数，且 $f$ 在 $[0,1]$ 上 Riemann 可积，又设 $f$ 至多有第一类间断点，则 $f$ 的 Fourier 级数是 Cesàro 可和的，且其在 $x$ 处的 Cesàro 和为$$
\dfrac{f(x+0)+f(x-0)}{2}
$$ 特别的，若 $x$ 为 $f$ 的连续点，则 $f$ 的 Fourier 级数在 $x$ 处的 Cesàro 和为 $f(x)$ 。


---
## 四、三角多项式逼近定理

设 $f$ 是定义在有界闭区间 $[a,b]$ 上的连续函数，则 $f(x)$ 可用三角多项式一致逼近，即对任意的 $\varepsilon>0$ ，存在三角多项式 $P(x)$ 使得
$$
\max_{x\in[a,b]} |f(x)-P(x)| < \varepsilon
$$

**证明**：

Fejér 定理中的 $\sigma_N(x)$ 是一个三角多项式。

---
## 五、Fourier 级数的唯一性

设 $f,g$ 均是以 $1$ 为周期的连续函数，如果对任意的 $n$ 有 $\hat{f}(n)=\hat{g}(n)$ ，那么 $f=g$ 。

---

# 二、均值定理

## 一、黎曼平方可积的函数空间

把在区间 $[a, b]$ 上 Riemann 可积或在区间 $[a, b]$ 上有有限多个奇点但是积分 $\int_a^b f(x)^2 \,\mathrm{d}x$ 是收敛的的全体函数组成的集合记作 $\mathscr{R}^2[a, b]$ 。

有  $\mathscr{R}^2[a, b] \subseteq \mathscr{R}[a, b]$ 。

## 二、函数的最佳三角级数逼近

设 $f$ 以 $1$ 为周期且 $f\in\mathscr{R}^2[0, 1]$ ，对任意的正整数 $N$ 及复数 $\alpha_n(-N\le n \le N)$  有：
$$
\int_0^1 \left| f(x)-\sum_{n=-N}^N \alpha_n e(nx) \right|^2 \,\mathrm{d}x 
\ge 
\int_0^1 \left| f(x)-\sum_{n=-N}^N \hat{f}(n) e(nx) \right|^2 \,\mathrm{d}x 
$$
等号成立当且仅当对任意 $n$ 都有 $\alpha_n=\hat{f}(n)$ 。
还有：
$$
\int_0^1 \left| f(x)-\sum_{n=-N}^N \hat{f}(n) e(nx) \right|^2 \,\mathrm{d}x 
=
\int_0^1  f(x)^2 \,\mathrm{d}x -  \sum_{n=-N}^N |\hat{f}(n)|^2 
$$

---

## 三、Bessel 不等式

设 $f$ 以 $1$ 为周期且 $f\in\mathscr{R}^2[0, 1]$ ，则对任意的正整数 $N$ 有
$$
\sum_{n=-N}^N |\hat{f}(n)|^2 \le \int_0^1  f(x)^2 \,\mathrm{d}x 
$$
---

## 四、积分均值意义下 Fourier 级数的收敛性


设 $f$ 以 $1$ 为周期且 $f\in\mathscr{R}^2[0, 1]$ ，则有
$$
\lim_{N\to \infty}
\int_0^1 \left| f(x)-\sum_{n=-N}^N \hat{f}(n) e(nx) \right|^2 \,\mathrm{d}x 
= 0
$$


## 五、 Parseval 恒等式

设 $f$ 以 $1$ 为周期且 $f\in\mathscr{R}^2[0, 1]$ ，则有
$$
\sum_{n\in \mathbb{Z}} |\hat{f}(n)|^2 = \int_0^1  f(x)^2 \,\mathrm{d}x  
$$
若使用三角级数形式，则有
$$\int_0^1  f(x)^2 \,\mathrm{d}x  =
\frac{a_0^2}{4}+\frac{1}{2}\sum_{n=1}^{\infty}(a_n^2+b_n^2) 
$$

## 六、广义 Parseval 恒等式

设 $f,g$ 均以 $1$ 为周期且 $f,g\in\mathscr{R}^2[0, 1]$ ，则有
$$
\sum_{n\in \mathbb{Z}} \hat{f}(n)\overline{\hat{g}(x)} = \int_0^1  f(x) g(x) \,\mathrm{d}x  
$$


---

# 三、 Fourier 级数的性质


不论 Fourier 级数是否收敛，都有

## 一、逐项积分

设 $f$ 以 $1$ 为周期且在 $[0, 1]$ 上可积，且其 Fourier 级数为
$$
f(x)\sim\sum_{n\in \mathbb{Z}}\hat{f}(n) e(nx)
$$
则对任意的 $[a,b]\subseteq [0,1]$ 有
$$
\int_a^b f(x) \mathrm{d}x   =
\sum_{n\in \mathbb{Z}}\hat{f}(n) \int_a^b e(nx) \mathrm{d}x 
$$

## 二、逐项求导

设 $f$ 以 $\ell$ 为周期且在 $[0, \ell]$ 上连续可微，且其 Fourier 级数为
$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(a_n\cos\frac{2\pi nx}{\ell}
+b_n\sin\frac{2\pi nx}{\ell}\right)
$$
那么
$$
f'(x)\sim
\sum_{n=1}^{\infty}\left(
\frac{2\pi n b_n}{\ell}\cos\frac{2\pi nx}{\ell}
-\frac{2\pi n a_n}{\ell}\sin\frac{2\pi nx}{\ell}
\right)
$$
即 $f'(x)$ 的 Fourier 级数可通过对 $f(x)$ 的 Fourier 级数进行逐项求导得到。
