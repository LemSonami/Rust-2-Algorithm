# [初等数论] 模运算

## 同余具有传递性：

![mod](figure/mod.png)

***
<br>

## 加减法与乘法

**若 $a_1\equiv a_2\pmod m,\ b_1\equiv b_2\pmod m$**，<br>
则有 $a_1-a_2=k_1m$，$b_1-b_2=k_2m$，$(a_1+b_1)-(a_2+b_2)=(k_1+k_2)m$，即

$$a_1+b_1\equiv a_2+b_2\pmod m;$$
<br>

$a_1\cdot b_1=(k_1m+a_2)\cdot(k_2m+b_2)=k_1k_2m^2+(k_1b_2+k_2a_2)m+a_2b_2$，

即 $a_1\cdot b_1\equiv a_2\cdot b_2\pmod m$。

***
<br>

## 除法性质

若 $ax\equiv b\pmod m$，则 $ax=b+km$，$x=\dfrac ba+\dfrac ka m$，只要 $a$ 与 $k$ 互质，$\dfrac ka$ 便不可约化，故令 $k'=-2a,-a,0,a,2a\ldots$，使得 $\dfrac{k'}a\in Z$，则有

$$
x=\frac ba\pmod m.
$$

* 特别地，**若 $\dfrac ba\notin Z$，则考虑逆元（见下）。**

若 $a$ 与 $m$ 不互质，$m$ 也要被除。例：$3x\equiv12\pmod9\to x\equiv4\pmod3$，$x=4+3k$。

***
<br>

## 指数性质

若 $a_1\equiv a_2\pmod m$，则 $a_1=a_2+km$，$a_1^n=(a_2+km)^n=a_2^n+m(\ldots)$，故

$$
a_1^n\equiv a_2^n\pmod m.
$$

***
<br>

## 周期性

若 $a_1\equiv a_2\pmod m$，则 $a_1\equiv a_2+km\pmod m$。

***
<br>

## 逆元

考虑 $4x\equiv1\pmod7$，一种解法是 $4x\equiv1\pmod7$，$0\equiv7\pmod7\Rightarrow4x\equiv8\pmod7$，$x\equiv2\pmod7$；

另一种方法是 $4^{-1}\cdot4x\equiv4^{-1}\cdot1\pmod7$，即 $x\equiv2\pmod7$。

定义：参考倒数，定义 $a\cdot a^{-1}\equiv1\pmod m$，

这样，假设 $ax\equiv n\pmod m$，则 $ax\cdot a^{-1}\equiv a^{-1}n\pmod m$，而 $a^{-1}a\equiv1\pmod m$，故 $x\equiv a^{-1}n\pmod m$。

***模逆元是整数！***

#### 模逆元的存在条件：

对 $a\cdot a^{-1}\equiv1\pmod m$，要求 $a$ 与 $m$ 互质，例：$3\cdot3^{-1}\equiv1\pmod6\Rightarrow3\cdot3^{-1}=1+6k\Rightarrow3^{-1}=\dfrac13+2k$，永不满足。
<br><br>

### 补充：*`贝组定理`*

对方程 $ax-by=1$（$a,b,x,y\in Z$），构造

$$
S=\{(ax-by)\mid ax-by>0\},
$$

由`良序定理`知存在 $\min S$，

**令 $d=\min S=ax_0-by_0$，接下来证 $d\mid a,d\mid b$**：令 $a=qd+r$（$0\le r<d$），则 $a=q(ax_0-by_0)+r$，$r=a(1-qx_0)-b(-qy_0)$，$r>0$ 则有 $r\in S$，又 $r<d$，与 $d$ 为 $\min S$ 矛盾，故 $r=0$，同理可证 $d\mid b$。

**接下来证 $d$ 是 $\gcd(a,m)$**：设 $c$ 是 $a,m$ 的一个公因数，则 $c\mid a,c\mid m$，则 $c\mid ax_0,c\mid my_0$，则 $c\mid(ax_0+by_0)$ 即 $c\mid d$，则 $c\le d$（$c>0$）。

综上，**$d$ 是 $a,m$ 的最大公因数**。$\gcd(a,m)=d$ 的本质是 $a\equiv m\pmod d$，故可通过辗转相减得出。
<br><br>

#### 用`扩展欧几里得法`求逆元：

例：求 $5x\equiv1\pmod{14}$，$x$ 即为 $5^{-1}\pmod{14}$，$14-5\times2=4$，$5-4=1$，故 $1=5-(14-5\times2)=3\times5-1\times14$，即 $5^{-1}\pmod{14}=3$。

***
<br>

## `中国剩余定理`

典中典问题之

$$
\begin{cases}
n\equiv2\pmod3\\
n\equiv4\pmod5\\
n\equiv6\pmod7
\end{cases}
$$

求 $n=?$ 可根据**周期性**得

$$
\begin{cases}
n\equiv-1\pmod3\\
n\equiv-1\pmod5\\
n\equiv-1\pmod7
\end{cases}
$$

故 $3,5,7\mid n+1\to n+1=105k$，$n=105k-1$，另一种方法：

试求 $x,y,z$：

$$
\begin{cases}
x\equiv1\pmod3\\
x\equiv0\pmod5\\
x\equiv0\pmod7
\end{cases},\qquad
\begin{cases}
y\equiv0\pmod3\\
y\equiv1\pmod5\\
y\equiv0\pmod7
\end{cases},\qquad
\begin{cases}
z\equiv0\pmod3\\
z\equiv0\pmod5\\
z\equiv1\pmod7
\end{cases},
$$

则 $n\equiv2x+4y+6z\pmod{\operatorname{lcm}(3,5,7)}$。

对 $x$：由 $\begin{cases}x\equiv0\pmod5\\x\equiv0\pmod7\end{cases}$ 得 $5,7\mid x\to x=35t=\dfrac{\operatorname{lcm}(3,5,7)}3t$，又由 $x\equiv1\pmod3$ 得 $35t=1+3s$，由于 $3\perp35$ 得 $(s,t)$ 存在；

对一般情况，即 $x\begin{cases}x\equiv1\pmod{n_i}\\\vdots\\x\equiv0\pmod{n_i}\end{cases}$ 有

$$
\frac N{n_i}\underbrace{t_i}_{\text{逆元}}\equiv1\pmod N,
$$

故

$$
c_i\frac N{n_i}t_i\equiv c_i\pmod N
\quad\to\quad
n\equiv\sum_{i=1}^k\underbrace{c_i}_{\text{系数}}\underbrace{\frac N{n_i}}_{\operatorname{lcm}}\underbrace{t_i}_{\text{逆元}}\pmod N,
\qquad N=\prod_{i=1}^k n_i.
$$

***
<br>

## `欧拉函数`

**定义：对于正整数 $n$，*统计所有小于 $n$ 的正整数中与 $n$ 互质的数的个数。***

例如，$\varphi(8)=4$，因为在 $1,2,3\ldots7$ 中有 $1,3,5,7$ 与 $8$ 互质。则对 $n$，$\varphi(n)$ 有以下几种情况：

1. **$n$ 为质数**，易知 $\varphi(n)=n-1$；

2. **$n$ 为某一质数 $p$ 的 $k$ 次方，即 $n=p^k$**，则所有非互质数为

   $$
   p\times\begin{cases}1\\2\\\vdots\\p^{k-1}\text{（舍）}\end{cases}
   $$

   共 $p^{k-1}-1$ 个，故 $\varphi(p^k)=(p^k-1)-(p^{k-1}-1)=p^k-p^{k-1}$；

3. **$n$ 为互质数 $p\perp q$ 的乘积，即 $n=pq$**，运用上面的思想，所有非互质数为

   $$
   p\times\begin{cases}1\\2\\\vdots\\q\text{（舍）}\end{cases}
   \quad\text{共 }(q-1)\text{ 个，}\qquad
   q\times\begin{cases}1\\2\\\vdots\\p\text{（舍）}\end{cases}
   \quad\text{共 }(p-1)\text{ 个，}
   $$

   故 $\varphi(pq)=(pq-1)-(p-1)-(q-1)=pq-(p+q)+1=(p-1)(q-1)$；特别特，若 $p,q$ 为质数，则 $\varphi(pq)=\varphi(p)\varphi(q)$。

***
<br>

## `费马小定理`

设想总共有 $p$ 个圆盘，总共有 $a$ 种颜色（$a>1$）。易知所有上色方式有

$$
\underbrace{a\times a\times\cdots\times a}_{p\text{ 个}}=a^p
$$

种，这其中只用一种上色方式的情况有 $a$ 种，**至少用了 $2$ 种上色方式的情况有 $(a^p-a)$ 种**，假设它们能以 $p$ 个分为一组，例如：

任取一种上色方式，将其旋转一周得到 $p$ 种情况：

![Euler](figure/euler.png)

可以看成一个 color-order 的循环取模函数，

如果这 $p$ 个一组的组内出现重复，则 $p$ 一定可约化，即 $p$ 一定不是素数；**若 $p$ 为素数，则周期性重复的情况不会发生。**

由此 $a^p-a=kp$ 即 $a^p\equiv a\pmod p$，特别地，**若 $a\perp p$**，则

$$
a^{-1}\cdot a^p\equiv a^{-1}\cdot(a^{p-1}\cdot a)
\equiv a^{p-1}\equiv a\cdot a^{-1}=1\pmod p,
$$

即 $a^{p-1}\equiv1\pmod p$，

**更进一步**，$(a^{p-1})^n\equiv1^n\equiv1\pmod p$。
<br><br>

## `费马小定理`的更一般推论：`欧拉定理`与`欧拉降幂`

**若 $a\perp n$，即 $\gcd(a,n)=1$**，则 $a^{\varphi(n)}\equiv1\pmod n$；对大指数 $b$，可用 $a^b\equiv a^{b\bmod\varphi(n)}\pmod n$ **降幂**。

### `欧拉定理`证明

对于 $n$，取其简化剩余系（从 $1$ 到 $n-1$ 与 $n$ 互质的数的集合）$\{r_1,r_2,\ldots,r_{\varphi(n)}\}$，每个元素乘 $a$ 得 $\{ar_1,ar_2,\ldots,ar_{\varphi(n)}\}$，

由于 $\begin{cases}a\perp n\\r_i\perp n\end{cases}$，故新集合中所有元素与 $n$ 互质，即 $\gcd(ar_i,n)=1$，故 $ar_i\bmod n\in\{r_1,r_2,\ldots,r_{\varphi(n)}\}$；

**单射性**：设 $ar_i\equiv ar_j\pmod n$，即 $r_i\equiv r_j\pmod n\to r_i=r_j$，故**不同元素映射到不同结果**，而由**集合有限**，故推出**满射**，仅顺序改变，

故

$$
r_1\cdot r_2\cdots r_{\varphi(n)}
\equiv(ar_1)(ar_2)\cdots(ar_{\varphi(n)})\pmod n
\quad\to\quad R\equiv Ra^{\varphi(n)}\pmod n,
$$

其中 $R=r_1r_2\cdots r_{\varphi(n)}$\*，由于

$$
\begin{cases}
r_1\perp n\\
r_2\perp n\\
\vdots\\
r_{\varphi(n)}\perp n
\end{cases}
$$

故 $R\perp n$，故 $R^{-1}\pmod n$ 存在，

\* 式两边同乘 $R^{-1}\pmod n$ 得 $a^{\varphi(n)}\equiv1\pmod n$。

### `欧拉降幂`证明

设 $b$ 很大，设 $b=k\varphi(n)+r$ 即 $b\equiv r\pmod{\varphi(n)}$，则

$$
a^b=a^{k\varphi(n)+r}
\equiv(a^{\varphi(n)})^k\cdot a^r
\equiv a^r
\equiv a^{b\bmod\varphi(n)}\pmod n.
$$
