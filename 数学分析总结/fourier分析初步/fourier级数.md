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

考虑 $\mathbb{C}^{[0,l]}$ ，此时通过定义内积 
$$
\langle f,g \rangle=\int_0^l f(x)\overline{g(x)} \;dx
$$
使得 $\mathbb{C}^{[0,l]}$ 成为一个内积空间。

### 3. 正交系1

记 $e(t)=e^{2\pi i t}$ ，因为
$$
\begin{aligned}
\langle e\left(\frac{nx}{l}\right),e\left(\frac{mx}{l}\right) \rangle
&=\int_0^l e\left(\frac{nx}{l}\right)\overline{e\left(\frac{mx}{l}\right)} \;dx\\
&=\int_0^l e\left(\frac{nx}{l}\right){e\left(-\frac{mx}{l}\right)} \;dx \\
&=
\begin{cases}
l,m=n\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
所以 $\left\{e\left(\dfrac{nx}{l}\right):n\in \mathbb{Z}\right\}$ 是内积空间 $\mathbb{C}^{[0,l]}$ 的一个正交系。

### 4. 正交系2

因为
$$
\begin{aligned}
\langle \cos\frac{2\pi nx}{l} ,\cos\frac{2\pi mx}{l} \rangle
&=\int_0^l \cos\frac{2\pi nx}{l} \cos\frac{2\pi mx}{l}  \;dx\\
&=
\begin{cases}
\frac{l}{2},m=n\ge 1\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
$$
\begin{aligned}
\langle \sin\frac{2\pi nx}{l} ,\sin\frac{2\pi mx}{l} \rangle
&=\int_0^l \sin\frac{2\pi nx}{l} \sin\frac{2\pi mx}{l}  \;dx\\
&=
\begin{cases}
\frac{l}{2},m=n\ge 1\\
0,m \neq n\\
\end{cases}
\end{aligned}
$$
$$
\langle \cos\frac{2\pi nx}{l} ,\sin\frac{2\pi mx}{l} \rangle
=\int_0^l \cos\frac{2\pi nx}{l} \sin\frac{2\pi mx}{l}  \;dx 
=0
$$
所以 $\{1\}\cup \left\{\cos\dfrac{2\pi nx}{l},\sin\dfrac{2\pi nx}{l}:n\in \mathbb{Z}_{\ge 1}\right\}$ 也是内积空间 $\mathbb{C}^{[0,l]}$ 的一个正交系。


## 二、三角级数







若 $f(t)$ 是周期为 $T$ 的函数，且满足一定条件，可以写成

$$
f(t)=\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(a_n\cos\frac{2\pi nt}{T}
+b_n\sin\frac{2\pi nt}{T}\right)
$$

其中系数由积分给出：

$$
a_n=\frac{2}{T}\int_0^T f(t)\cos\frac{2\pi nt}{T}\,dt,
\quad
b_n=\frac{2}{T}\int_0^T f(t)\sin\frac{2\pi nt}{T}\,dt
$$

直观理解：$a_n,b_n$ 表示第 $n$ 个频率成分有多强。

用复指数写更统一：

$$
f(t)=\sum_{n=-\infty}^{\infty}c_n e^{i2\pi nt/T},
\quad
c_n=\frac1T\int_0^T f(t)e^{-i2\pi nt/T}\,dt
$$

复指数形式看起来抽象，但它把正弦和余弦统一起来，后续傅里叶变换也更自然。

**例子：方波**  
方波可以分解为奇次正弦波之和：

$$
\frac{4}{\pi}\left(\sin t+\frac{\sin 3t}{3}+\frac{\sin 5t}{5}+\cdots\right)
$$

项数越多，越接近方波；但在跳变处会出现“吉布斯现象”的振荡。

## 2. 傅里叶变换：非周期信号

周期信号用离散频率叠加；非周期信号可看成周期趋于无穷，频率变成连续谱，于是有傅里叶变换。

常用角频率形式：

$$
F(\omega)=\int_{-\infty}^{\infty}f(t)e^{-i\omega t}\,dt
$$

逆变换：

$$
f(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}F(\omega)e^{i\omega t}\,d\omega
$$

也有频率形式：

$$
\hat f(\xi)=\int_{-\infty}^{\infty}f(t)e^{-i2\pi \xi t}\,dt,
\quad
f(t)=\int_{-\infty}^{\infty}\hat f(\xi)e^{i2\pi \xi t}\,d\xi
$$

$F(\omega)$ 或 $\hat f(\xi)$ 是**频谱**，一般复数：模表示该频率成分的幅度，辐角表示相位。

## 3. 几个重要性质

- **线性**：$\mathcal F(af+bg)=a\mathcal F(f)+b\mathcal F(g)$。
- **时移**：$f(t-t_0)$ 的频谱乘 $e^{-i\omega t_0}$，只改相位。
- **频移**：乘 $e^{i\omega_0 t}$ 会把频谱平移。
- **微分**：傅里叶变换把求导变成乘 $i\omega$，所以微分方程常变代数方程。
- **卷积定理**：

$$
\mathcal F(f*g)=\mathcal F(f)\cdot\mathcal F(g)
$$

时域卷积对应频域相乘。这是滤波、信号处理、概率论中极重要的工具。

- **帕塞瓦尔定理**：能量在时域和频域守恒：

$$
\int |f(t)|^2dt=\frac1{2\pi}\int |F(\omega)|^2d\omega
$$

## 4. 离散傅里叶变换与 FFT

计算机处理的是离散采样。对长度 $N$ 的序列 $x_0,\dots,x_{N-1}$，定义 DFT：

$$
X_k=\sum_{n=0}^{N-1}x_n e^{-i2\pi kn/N},
\quad k=0,\dots,N-1
$$

逆变换：

$$
x_n=\frac1N\sum_{k=0}^{N-1}X_k e^{i2\pi kn/N}
$$

直接算 DFT 约 $O(N^2)$，快速傅里叶变换 FFT 可做到 $O(N\log N)$，使音频、图像、通信、数值计算中的频域分析变得实用。

## 5. 怎么直观理解

- 时域：信号随时间怎么变。
- 频域：信号由哪些频率组成，各占多少。
- 傅里叶分析：提供一座“时域—频域”的桥。
- 低通滤波：保留低频，去掉高频，使信号变平滑。
- 高通滤波：保留高频，突出边缘或突变。
- 音频均衡器：调整不同频段的强弱，本质就是频域处理。

## 6. 初学路线建议

1. 先掌握三角函数、复指数 $e^{i\theta}=\cos\theta+i\sin\theta$。
2. 学周期函数的傅里叶级数，理解正交性和系数公式。
3. 再学傅里叶变换，记清正变换和逆变换的符号与常数。
4. 熟悉线性、时移、频移、卷积、帕塞瓦尔等性质。
5. 最后看 DFT/FFT，并动手用 Python/MATLAB 做频谱图。

一句话总结：**傅里叶级数处理周期信号，傅里叶变换处理一般信号，DFT/FFT 让计算机做频域分析；本质都是“用不同频率的波去表示函数”。**