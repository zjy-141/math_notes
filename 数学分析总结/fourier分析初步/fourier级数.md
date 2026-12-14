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

### 1. Dini pan'b'fa