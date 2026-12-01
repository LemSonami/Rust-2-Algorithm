# 数值计算

## 估计函数积分
### 过三点确定一条抛物线——自适应 Simpson 公式：

抛物线函数 $y=Ax^2+Bx+C$ 中，共有三个未知数 $A$ $B$ $C$，因此由三个等式（三点）便可确定拟合的抛物线。

**假设给定 $a, b, \frac{a+b}{2}$ ，$f(a), f(b), f\left(\frac{a+b}{2}\right)$ ，则可证 $\int_a^b (Ax^2+Bx+C)\,dx=\frac{b-a}{6}\left[f(a)+4f\left(\frac{a+b}{2}\right)+f(b)\right]$。**
<br><br><br>

*例：计算 $\int_0^1 f(x)\,dx$ ，其中 $f(x)$：*

![fx](figure/fx.png)

![Simpson](figure/simpson.png)