## 一、正交系

### 1. 线性空间
用 $\mathbb{C}^S$ 表示从非空集合 $S$ 到 $\mathbb{C}$ 的全部映射组成的集合，即定义在 $S$ 上全体复值函数组成的集合。
对任意 $x\in S$ ， $f,g\in \mathbb{C}^S$ 以及 $\lambda \in \mathbb{C}$ ，令
$$
(f+g)(x)=f(x)+g(x)\\
(\lambda f)(x)=\lambda f(x)
$$
则在该运算下 $\mathbb{C}^S$  是 $\mathbb{C}$ 上的一个线性空间，从而 $\mathbb{C}^S$ 有一个基 $\mathscr{B}$ 。

当 $\mathbb{C}^S$ 是有限维时，有标准正交基；
当 $\mathbb{C}^S$ 为无限维时，可以求其极大正交向量系。

### 2. 内积空间

考虑 $\mathbb{C}^{[0,\ell]}$ ，此时通过定义内积 
$$
\langle f,g \rangle=\int_0^\ell f(x)\overline{g(x)} \;dx
$$
使得 $\mathbb{C}^{[0,\ell]}$ 成为一个内积空间。

### 3. 正交系1

记 $e(t)=e^{2\pi i t}$ ，因为
$$
\begin{aligned}
\langle e\left(\frac{nx}{\ell}\right),e\left(\frac{mx}{\ell}\right) \rangle
&=\int_0^\ell e\left(\frac{nx}{\ell}\right)\overline{e\left(\frac{mx}{\ell}\right)} \;dx\\
&=\int_0^\ell e\left(\frac{nx}{\ell}\right){e\left(-\frac{mx}{\ell}\right)} \;dx \\
&=
\begin{cases}
\ell,m=n\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
所以 $\left\{e\left(\dfrac{nx}{\ell}\right):n\in \mathbb{Z}\right\}$ 是内积空间 $\mathbb{C}^{[0,\ell]}$ 的一个正交系。

### 4. 正交系2

因为
$$
\begin{aligned}
\langle \cos\frac{2\pi nx}{\ell} ,\cos\frac{2\pi mx}{\ell} \rangle
&=\int_0^\ell \cos\frac{2\pi nx}{\ell} \cos\frac{2\pi mx}{\ell}  \;dx\\
&=
\begin{cases}
\frac{\ell}{2},m=n\ge 1\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
$$
\begin{aligned}
\langle \sin\frac{2\pi nx}{\ell} ,\sin\frac{2\pi mx}{\ell} \rangle
&=\int_0^\ell \sin\frac{2\pi nx}{\ell} \sin\frac{2\pi mx}{\ell}  \;dx\\
&=
\begin{cases}
\frac{\ell}{2},m=n\ge 1\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
$$
\langle \cos\frac{2\pi nx}{\ell} ,\sin\frac{2\pi mx}{\ell} \rangle
=\int_0^\ell \cos\frac{2\pi nx}{\ell} \sin\frac{2\pi mx}{\ell}  \;dx 
=0
$$
所以 $\{1\}\cup \left\{\cos\dfrac{2\pi nx}{\ell},\sin\dfrac{2\pi nx}{\ell}:n\in \mathbb{Z}_{\ge 1}\right\}$ 也是内积空间 $\mathbb{C}^{[0,\ell]}$ 的一个正交系。


## 二、三角级数

设 $\ell$ 是一个给定的正常数，我们将形如
$$
\frac{a_0}{2}+\sum_{n=1}^\infty\left(  a_n\cos\frac{2\pi nx}{\ell}
+b_n\sin\frac{2\pi nx}{\ell} \right)
$$
或 
$$
\sum_{n\in \mathbb{Z}}c_n e\left(\frac{nx}{\ell}\right)
$$
的关于变量 $x$ 的函数项级数为三角级数，称这两个级数的部分和为三角多项式。

## 三、Fourier 级数


把在区间 $[a, b]$ 上 Riemann 可积或在区间 $[a, b]$ 上有有限多个奇点但是积分 $\int_a^b |f(x)| \mathrm{d}x$ 是收敛的的全体函数组成的集合记作 $\mathscr{R}[a, b]$ 。



若 $f(x)$ 定义在 $\mathbb{R}$ 上的周期为 $\ell$ 的函数，且 $f\in \mathscr{R}[a,b]$，令
$$
a_n=\frac{2}{\ell}\int_0^\ell f(x)\cos\frac{2\pi nx}{\ell}\,dx,\qquad n\ge 0\\
b_n=\frac{2}{\ell}\int_0^\ell f(x)\sin\frac{2\pi nx}{\ell}\,dx,\qquad n\ge 1\\
c_n=\frac{1}{\ell}\int_0^\ell f(x)e\left(-\frac{nx}{\ell}\right)\,dx,\qquad n\in \mathbb{Z}
$$
则把级数
$$
\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(a_n\cos\frac{2\pi nx}{\ell}
+b_n\sin\frac{2\pi nx}{\ell}\right)
$$
以及
$$
\sum_{n\in \mathbb{Z}}c_n e\left(\frac{nx}{\ell}\right)
$$
称作是 $f(x)$ 的 Fourier 级数或 Fourier 展式。 

记作
$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(a_n\cos\frac{2\pi nx}{\ell}
+b_n\sin\frac{2\pi nx}{\ell}\right)
$$
以及
$$
f(x)\sim\sum_{n\in \mathbb{Z}}c_n e\left(\frac{nx}{\ell}\right)
$$
称 $a_n,b_n,c_n$ 为 $f(x)$ 的 Fourier 系数，通常把 $c_n$ 也记作 $\hat{f}(n)$ 。

## 四、延拓

### 1. 奇偶性延拓
设 $f$ 是定义在 $(0,\ell)$ 上的函数，如果以 $2\ell$ 为周期的函数 $g$ 满足
$$
g(x) = 
\begin{cases} 
f(x), & \text{若 } x \in (0,\ell), \\ 
f(-x), & \text{若 } x \in (-\ell,0), 
\end{cases}
$$
则称 $g$ 为 $f$ 的偶性延拓，此时 $g$ 是 $(-\ell,\ell) \setminus \{0\}$ 上的偶函数。
若以 $2\ell$ 为周期的函数 $h$ 满足
$$
h(x) = 
\begin{cases} 
f(x), & \text{若 } x \in (0,\ell), \\ 
-f(-x), & \text{若 } x \in (-\ell,0), 
\end{cases}
$$
则称 $h$ 为 $f$ 的 奇性延拓，此时 $h$ 是 $(-\ell,\ell) \setminus \{0\}$ 上的奇函数。

>为了方便起见，我们通常将由 $f$ 作偶性延拓或奇性延拓后所得的函数仍记作 $f$。

### 2. 奇偶性延拓对应的 Fourier 级数

设 $f$ 是定义在 $(0,\ell)$ 上的函数。
如果对 $f$ 作偶性延拓，那么它的 Fourier 级数中只含余弦项，此时我们称这一 Fourier 级数为 $f(x)$ 的余弦级数，记作
$$
 f(x) \sim \frac{a_0}{2} + \sum_{n=1}^{\infty} a_n \cos \frac{\pi n x}{\ell}, 
$$

其中
$$
 a_n = \frac{1}{\ell} \int_{-\ell}^{\ell} f(x) \cos \frac{\pi n x}{\ell} \mathrm{d}x = \frac{2}{\ell} \int_{0}^{\ell} f(x) \cos \frac{\pi n x}{\ell} \mathrm{d}x
$$

若对 $f$ 作奇性延拓，那么它的 Fourier 级数中只含正弦项，此时我们称这一 Fourier 级数为 $f(x)$ 的正弦级数，记作
$$
 f(x) \sim \sum_{n=1}^{\infty} b_n \sin \frac{\pi n x}{\ell}, 
$$

其中
$$
b_n = \frac{1}{\ell} \int_{-\ell}^{\ell} f(x) \sin \frac{\pi n x}{\ell} \mathrm{d}x = \frac{2}{\ell} \int_{0}^{\ell} f(x) \sin \frac{\pi n x}{\ell} \mathrm{d}x
$$

## 五、逐点收敛性

### 1.  Riemann-Lebesgue 引理

设 $f\in \mathscr{R}[a,b]$，那么
$$
\lim_{\lambda \to \infty} \int_a^b f(x) e(\lambda x) \, dx = 0
$$
特别的，
$$
\lim_{|n| \to \infty} \hat{f}(n)= 0
$$
等价地，
$$
\lim_{\lambda \to \infty} \int_a^b f(x) \sin(\lambda x) \, dx = 0, \quad \lim_{\lambda \to \infty} \int_a^b f(x) \cos(\lambda x) \, dx = 0
$$
特别的，
$$
\lim_{n \to \infty} a_n=\lim_{n \to \infty} b_n= 0
$$

### 📍 黎曼局部化原理 (Riemann's Localization Principle)

**黎曼局部化原理**揭示了一个深刻的事实：**傅里叶级数在一点 $x$ 处的收敛性，完全由函数在该点的一个任意小邻域内的行为决定，而与该邻域之外的值无关**。

**数学表述**
设 $f$ 是以 $2\pi$ 为周期的可积函数。$f$ 的傅里叶级数在点 $x_0$ 处收敛于某个值 $A$ 的**充分必要条件**是：对于任意小的 $\delta > 0$，都有：
$$
\lim_{n \to \infty} \int_{0}^{\delta} [f(x_0 + t) + f(x_0 - t) - 2A] \cdot \frac{\sin\left((n+\frac{1}{2})t\right)}{\sin(t/2)} \, dt = 0
$$
这个积分只涉及到 $f$ 在 $(x_0-\delta, x_0+\delta)$ 内的值。一个直接的推论是：如果 $f$ 在 $x_0$ 的某个邻域内恒为零，那么它的傅里叶级数在 $x_0$ 处必然收敛到 0。

**直观理解与证明关键**
傅里叶级数的部分和 $S_N(f, x_0)$ 可以表示为函数 $f$ 与**狄利克雷核 (Dirichlet Kernel)** $D_N(t)$ 的卷积：
$$
S_N(f, x_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x_0 - t) D_N(t) \, dt
$$
狄利克雷核 $D_N(t)$ 在 $t=0$ 附近有一个高度集中的“尖峰”，而在远离 $0$ 的地方则剧烈振荡。当 $N \to \infty$ 时，这个“尖峰”越来越窄，因此积分的主要贡献只来自于 $t=0$ 附近的一个小邻域，也就是 $f$ 在 $x_0$ 附近的取值。邻域外的 $f$ 值乘上剧烈振荡的核函数，其积分贡献会被黎曼-勒贝格引理“抹平”为零。

### ✅ Dini判别法 (Dini's Criterion)

**Dini判别法**提供了傅里叶级数在一点收敛的一个非常实用的**充分条件**。它将收敛性归结为一个局部积分的敛散性。

**数学表述**
设 $f \in L^1(\mathbb{T})$ 是周期可积函数。如果存在 $\delta > 0$，使得在点 $x$ 处以下积分收敛（有限）：
$$
\int_{|t| < \delta} \left| \frac{f(x+t) - f(x)}{t} \right| dt < +\infty
$$
那么，$f$ 的傅里叶级数在点 $x$ 处收敛于 $f(x)$，即 $\lim_{N \to \infty} S_N f(x) = f(x)$。

有时，该条件会写成等价的形式，涉及函数在 $x$ 点的对称差商：
$$
\int_{0}^{\delta} \frac{|f(x+t) + f(x-t) - 2f(x)|}{t} \, dt < \infty
$$

**Dini条件的含义与推论**
Dini条件衡量的是函数在点 $x$ 附近的“平均光滑度”。它并不要求函数在 $x$ 点可导，只要求函数值与线性函数 $f(x)$ 的偏差除以 $t$ 后仍然是可积的。
一个重要的推论是：**如果 $f$ 在点 $x$ 处满足 Hölder 条件（或称 Lipschitz 条件）**，即存在常数 $C>0$ 和 $\alpha \in (0, 1]$ 使得 $|f(x+t) - f(x)| \le C |t|^\alpha$，那么 Dini 条件自动满足。因为此时被积函数 $\left| \frac{f(x+t)-f(x)}{t} \right| \le C |t|^{\alpha-1}$，而 $\alpha-1 > -1$，所以积分在 $0$ 附近是收敛的。
特别地，如果 $f$ 在 $x$ 点可导（或存在有限导数），则满足 $\alpha=1$ 的 Lipschitz 条件，因此傅里叶级数在该点收敛于 $f(x)$。

**证明思路**
证明的核心是将部分和与函数值的差 $S_N f(x) - f(x)$ 写成积分形式，并利用狄利克雷核。然后，将积分区间分为“小邻域” $|t| < \delta$ 和“外部” $|t| \ge \delta$ 两部分。
*   **小邻域部分**：利用 Dini 条件，被积函数中的因子 $\frac{f(x+t)-f(x)}{\sin(\pi t)}$ 被保证是 $L^1$ 可积的。因此，根据黎曼-勒贝格引理，这部分积分在 $N \to \infty$ 时趋于 0。
*   **外部部分**：在 $|t| \ge \delta$ 上，函数 $\frac{f(x+t)-f(x)}{\sin(\pi t)}$ 是有界的，因此同样是 $L^1$ 可积的，再次由黎曼-勒贝格引理，其积分也趋于 0。
两部分都趋于 0，从而证明了 $S_N f(x) \to f(x)$。

### 💎 总结

这三个概念构成了一个逻辑严密的体系：
**黎曼-勒贝格引理**是基础工具，它保证了高频振荡项的积分贡献会消失。**黎曼局部化原理**基于此，指出收敛性是一个纯粹的局部现象。而 **Dini判别法**则是在局部化原理的框架下，给出了一个具体的、可计算的充分条件，将收敛性转化为一个局部积分是否有限的问题。