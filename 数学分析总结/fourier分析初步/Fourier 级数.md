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
\langle f,g \rangle=\int_0^\ell f(x)\overline{g(x)} \,\mathrm{d}x
$$
使得 $\mathbb{C}^{[0,\ell]}$ 成为一个内积空间。

### 3. 正交系1

记 $e(t)=e^{2\pi i t}$ ，因为
$$
\begin{aligned}
\langle e\left(\frac{nx}{\ell}\right),e\left(\frac{mx}{\ell}\right) \rangle
&=\int_0^\ell e\left(\frac{nx}{\ell}\right)\overline{e\left(\frac{mx}{\ell}\right)} \,\mathrm{d}x\\
&=\int_0^\ell e\left(\frac{nx}{\ell}\right){e\left(-\frac{mx}{\ell}\right)} \,\mathrm{d}x \\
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
&=\int_0^\ell \cos\frac{2\pi nx}{\ell} \cos\frac{2\pi mx}{\ell}  \,\mathrm{d}x\\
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
&=\int_0^\ell \sin\frac{2\pi nx}{\ell} \sin\frac{2\pi mx}{\ell}  \,\mathrm{d}x\\
&=
\begin{cases}
\frac{\ell}{2},m=n\ge 1\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
$$
\langle \cos\frac{2\pi nx}{\ell} ,\sin\frac{2\pi mx}{\ell} \rangle
=\int_0^\ell \cos\frac{2\pi nx}{\ell} \sin\frac{2\pi mx}{\ell}  \,\mathrm{d}x 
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

满足 
$$
c_0=\frac{a_0}{2},\quad
c_n=\frac{a_n-i b_n}{2},\quad
c_{-n}=\frac{a_n+i b_n}{2}
$$
## 三、Fourier 级数


把在区间 $[a, b]$ 上 Riemann 可积或在区间 $[a, b]$ 上有有限多个奇点但是积分 $\int_a^b |f(x)|\,\mathrm{d}x$ 是收敛的的全体函数组成的集合记作 $\mathscr{R}[a, b]$ 。



若 $f(x)$ 定义在 $\mathbb{R}$ 上的周期为 $\ell$ 的函数，且 $f\in \mathscr{R}[a,b]$，令
$$
a_n=\frac{2}{\ell}\int_0^\ell f(x)\cos\frac{2\pi nx}{\ell}\,\mathrm{d}x,\qquad n\ge 0\\
b_n=\frac{2}{\ell}\int_0^\ell f(x)\sin\frac{2\pi nx}{\ell}\,\mathrm{d}x,\qquad n\ge 1\\
c_n=\frac{1}{\ell}\int_0^\ell f(x)e\left(-\frac{nx}{\ell}\right)\,\mathrm{d}x,\qquad n\in \mathbb{Z}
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
 a_n = \frac{1}{\ell} \int_{-\ell}^{\ell} f(x) \cos \frac{\pi n x}{\ell}\,\mathrm{d}x = \frac{2}{\ell} \int_{0}^{\ell} f(x) \cos \frac{\pi n x}{\ell}\,\mathrm{d}x
$$

若对 $f$ 作奇性延拓，那么它的 Fourier 级数中只含正弦项，此时我们称这一 Fourier 级数为 $f(x)$ 的正弦级数，记作
$$
 f(x) \sim \sum_{n=1}^{\infty} b_n \sin \frac{\pi n x}{\ell}, 
$$

其中
$$
b_n = \frac{1}{\ell} \int_{-\ell}^{\ell} f(x) \sin \frac{\pi n x}{\ell}\,\mathrm{d}x = \frac{2}{\ell} \int_{0}^{\ell} f(x) \sin \frac{\pi n x}{\ell}\,\mathrm{d}x
$$

## 五、逐点收敛性

### 1.  Riemann-Lebesgue 引理

设 $f\in \mathscr{R}[a,b]$，那么
$$
\lim_{\lambda \to \infty} \int_a^b f(x) e(\lambda x) \,\mathrm{d}x = 0
$$
特别的，
$$
\lim_{|n| \to \infty} \hat{f}(n)= 0
$$
等价地，
$$
\lim_{\lambda \to \infty} \int_a^b f(x) \sin(\lambda x) \,\mathrm{d}x = 0, \quad \lim_{\lambda \to \infty} \int_a^b f(x) \cos(\lambda x) \,\mathrm{d}x = 0
$$
特别的，对 Fourier 级数，有：
$$
\lim_{n \to \infty} a_n=\lim_{n \to \infty} b_n= 0
$$


### 2. Riemann 局部化原理

假设 $f$ 是以 $1$ 为周期的函数并且 $f\in \mathscr{R}[a,b]$，那么对于给定的 $x$ ， $f$ 的 Fourier 级数在点 $x$ 处收敛于某个值 $s$ 的当且仅当存在 $\delta > 0$ 使得：
$$
\lim_{N \to \infty} \int_{0}^{\delta} \big(f(x + t) + f(x - t) - 2s \big)  \frac{\sin (2N+1)\pi t}{t} \,\mathrm{d}t = 0
$$
Fourier 级数在 $x$ 处的收敛性仅与 $f$ 在 $x$ 附近的形态有关。

### 3. Dini 判别法

假设 $f$ 是以 $1$ 为周期的函数并且 $f\in \mathscr{R}[a,b]$，如果对给定的 $x$ 及 $s$ ，存在 $\delta \in (0,1)$ 使得 $\dfrac{f(x+t)+f(x-t)-2s}{t}$ 是关于变量 $t$ 的属于 $\mathscr{R}[a,b]$ 的函数（单独定义该函数在 $t=0$ 处的值），那么 $f$ 的 Fourier 级数在 $x$ 收敛于 $s$ 。

### 4. 收敛的判定1

假设 $f$ 是以 $1$ 为周期的函数并且 $f\in \mathscr{R}[a,b],\alpha\in (0,1]$ ，如果 $f$ 在 $x$ 的附近满足 $\alpha$ 阶 Lipschitz 条件，那么 $f$ 的 Fourier 级数在 $x$ 处收敛于 $\dfrac{f(x+0)+f(x-0)}{2}$ 。

特别的，若 $f$ 满足以上条件且 $x$ 是 $f$ 的连续点，则 $f$ 的 Fourier 级数在 $x$ 处收敛于 $f(x)$ 。

### 5. 收敛的判定2

假设 $f$ 是以 $1$ 为周期并且在 $[0,1]$ 上分段可微的函数 ，则 $f$ 的 Fourier 级数在 $x$ 处收敛于 $\dfrac{f(x+0)+f(x-0)}{2}$ 。

特别的，若 $f$ 满足以上条件且 $x$ 是 $f$ 的连续点，则 $f$ 的 Fourier 级数在 $x$ 处收敛于 $f(x)$ 。

