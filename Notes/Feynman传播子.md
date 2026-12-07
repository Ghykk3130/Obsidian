我们先计算：
$$\begin{align}
\bra{0} \phi(x)\phi(y)\ket{0}  & = \bra{0}  \int \frac{d^{3}pd^{3}q}{(2\pi)^{6}} \frac{1}{2\sqrt{ E_{\mathbf{p}}E_{\mathbf{q}} }} a^{}_{\mathbf{p}}e^{-ip\cdot x}a^{\dagger}_{\mathbf{q}}e^{iq\cdot y}\ket{0}  \\
 & = \int \frac{d^{3}pd^{3}q }{(2\pi)^{3} } \frac{1}{2\sqrt{ E_{\mathbf{p}}E_{\mathbf{q}} }}\delta^{3}(\mathbf{p}-\mathbf{q}) e^{-ip\cdot x +iq\cdot y}  \\
 & = \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}}e^{-iE_{\mathbf{p}}(x^{0}-y^{0})}e^{i \mathbf{p}\cdot(\mathbf{x}-\mathbf{y})} \\
 & = \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}}e^{-ip\cdot(x-y)}
\end{align}$$
将它定义为Wightman函数：
$$\begin{align}
\boxed{D_{W}(x-y)=\bra{0} \phi(x)\phi(y)\ket{0} = \int_{\mathbb{R}^{3}} \frac{d^{3}p}{(2\pi)^{3}} \frac{e^{-ip\cdot(x-y)}}{2E_{\mathbf{p}}}}
\end{align}$$
显然，由于测度$\frac{d^{3}p}{E_{\mathbf{p}}}$是Lorentz不变的，并且$e^{-ip\cdot(x-y)}$也是Lorentz不变的，Wightman函数就是Lorentz不变的。

>[!Quote]
>如何理解这里的Lorentz不变性？考虑$p\in \mathbb{R}^{1,3}$。作Lorentz变换变为$p^{'}$。那么这两点上的测度是不变的：
>$$\frac{d^{3}p}{E_{\mathbf{p}}}= \frac{d^{3}p^{'}}{E_{\mathbf{p}}^{'}}$$
>并且这两点上的被积函数值也是相等的：
>$$e^{-ip^{'}\cdot(x^{'}-y^{'})}=e^{-ip\cdot(x-y)}$$
>所以将测度乘以被积函数在相应Lorentz变换连接的区域内积分就是一样的。

我们定义时序乘积算符：
$$\begin{align}
T[\phi(x),\phi(y)]= \theta(x^{0}-y^{0})\phi(x)\phi(y) +\theta(y^{0}-x^{0})\phi(y)\phi(x)
\end{align}$$
它的作用就是看$\phi(x),\phi(y)$哪个时间大，并且把时间大的放在前面。

那么我们可以计算：
$$\begin{align}
\bra{0} T[\phi(x),\phi(y)]\ket{0}  & = \theta(x^{0}-y^{0})\bra{0} \phi(x)\phi(y)\ket{0} +\theta(y^{0}-x^{0})\bra{0} \phi(y)\phi(x)\ket{0} \\
 & = \theta(x^{0}-y^{0})D_{W}(x-y)+\theta(y^{0}-x^{0})D_{W}(y-x) 
\end{align}$$
我们先来看Heaviside函数的Fourier表达式：

>[!Success] Proposition 1
>$$\theta(t)=  i\lim_{ \epsilon \to 0^{+} } \int_{-\infty}^{\infty}  \frac{d \omega}{2\pi}  \frac{e^{-i\omega t}}{\omega+i\epsilon}$$
## Proof.

注意到有一个一阶极点在$\omega=-i\epsilon$。若$t<0$，我们可以把积分拓展到上半平面。则：
$$\begin{align}
\int_{-\infty}^{\infty}d  \omega \frac{e^{-i\omega t}}{\omega+i\epsilon} & = \oint d\omega \frac{e^{-i\omega t}}{\omega+i\epsilon} \\
 & = 0
\end{align}$$
这是因为上半平面不包含极点。若$t\geq 0$，我们可以把积分拓展到下半平面。则：
$$\begin{align}
\int_{-\infty}^{\infty} \frac{e^{-i\omega t}}{\omega+i\epsilon} & = \oint d\omega \frac{e^{-i\omega t}}{\omega+i\epsilon} \\
 & = (-1)2\pi i e^{-\epsilon t} \\
 & = - 2\pi i\text{ as }\epsilon\rightarrow 0^{+}
\end{align}$$
而$i\frac{-2\pi i}{ 2\pi }= 1$。Then done.
>[!Right]
>$\blacksquare$


那么，我们有：
$$\begin{align}
\bra{0} T[\phi(x),\phi(y)]\ket{0}  & = \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}}( \theta(x^{0}-y^{0})e^{-ip\cdot(x-y)}+\theta(y^{0}-x^{0})e^{-ip\cdot(y-x)}) \\
\end{align}$$
对于第一项，我们做：
$$\begin{align}
\int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}}\theta(x^{0}-y^{0})e^{-ip\cdot(x-y)} & = i \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}} \int  \frac{d\omega}{2\pi} \frac{e^{-i\omega(x^{0}-y^{0})}}{\omega+i\epsilon}e^{-ip\cdot(x-y)} \\
 & = i \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}} \int \frac{d\omega}{2\pi} \frac{e^{-i(\omega+p^{0})(x^{0}-y^{0})}e^{i\mathbf{p}\cdot(\mathbf{x}-\mathbf{y})}}{\omega+i\epsilon} \\
 & = i \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}} \int \frac{p^{'0}}{2\pi} \frac{e^{-ip^{'0}(x^{0}-y^{0})}e^{i\mathbf{p}\cdot(\mathbf{x}-\mathbf{y})}}{p^{'0}-E_{\mathbf{p}}+i\epsilon},\ p^{'0}=\omega+p^{0} \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{1}{2E_{\mathbf{p}}} \frac{i}{p^{0}-E_{\mathbf{p}}+i\epsilon}e^{-ip\cdot(x-y)}
\end{align}$$
同理，对于第二项，我们有：
$$\begin{align}
\int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}}\theta(y^{0}-x^{0})e^{-ip\cdot(y-x)} & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{1}{2E_{\mathbf{p}}} \frac{i}{p^{0}-E_{\mathbf{p}}+i\epsilon}e^{-ip\cdot(y-x)} \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{1}{2E_{-\mathbf{p}}} \frac{i}{-p^{0}-E_{-\mathbf{p}}+i\epsilon }e^{-ip\cdot(x-y)} \\
 & = - \int \frac{d^{4}p}{(2\pi)^{4}} \frac{1}{2E_{\mathbf{p}}} \frac{i}{p^{0}+E_{\mathbf{p}}-i\epsilon}e^{-ip\cdot(x-y)}
\end{align}$$
故：
$$\begin{align}
\bra{0} T\phi(x)\phi(y)\ket{0}  & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{e^{-ip\cdot(x-y)}}{2E_{\mathbf{p}}}\left[  \frac{i}{p^{0}-E_{\mathbf{p}}+i\epsilon}- \frac{i}{p^{0}+E_{\mathbf{p}}-i\epsilon} \right] \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}} e^{-ip\cdot(x-y)} \frac{i}{(p^{0})^{2}-E_{\mathbf{p}}+i\epsilon} \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}}e^{-ip\cdot(x-y)} \frac{i}{p^{2}-m^{2}+i\epsilon}
\end{align}$$
于是我们可以定义Feynman传播子：
$$\begin{align}
\boxed{D_{F}(x-y)=\bra{0} T[\phi(x),\phi(y)]\ket{0} = \int \frac{d^{4}p}{(2\pi)^{4} } \frac{i}{p^{2}-m^{2}+i\epsilon}e^{-ip\cdot(x-y)}}
\end{align}$$
注意，这里的$p$是无需符合质壳条件的。四个分量全部都是自由的，可以取$(-\infty,\infty)$。



