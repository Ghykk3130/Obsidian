# 1. QED顶点

我们提出QED lagrangian：
$$\begin{align}
\mathcal{L} & = \bar{\psi}(i \rlap{/}\partial-m)\psi- \frac{1}{4}F_{\mu \nu}F^{\mu \nu}- e \bar{\psi} \gamma^{\mu}\psi A_{\mu} \\
 & = \bar{\psi}(i\rlap{/}\partial-e \gamma^{\mu}A_{\mu} )\psi- \frac{1}{4}F_{\mu \nu}F^{\mu \nu}-m\bar{\psi}\psi \\
 & = i \bar{\psi}(\rlap{/}\partial+ie \rlap{/}A)\psi- \frac{1}{4}F_{\mu \nu}F^{\mu \nu}-m\bar{\psi}\psi \\
 & = i\bar{\psi} \rlap{/}D\psi- \frac{1}{4}F_{\mu \nu}F^{\mu \nu}-m\bar{\psi}\psi
\end{align}$$
这是自由费米子场和自由电磁场lagrangian直接相加，加上一个coupling $-e \bar{\psi}\gamma^{\mu}\psi A_{\mu}$。可以证明，这个lagrangian保有$U(1)$对称性。相应的Noether荷为电荷。

我们可以首先定义Dirac propagator。我们考虑时序缩并$\wick{\psi \bar{\psi}}$。那么：
$$\begin{align}
\wick{\psi \bar{\psi}} & = T\psi \bar{\psi}-N\psi \bar{\psi}
\end{align}$$
由于$\wick{\psi \bar{\psi}}$是一个c-number，所以：
$$\begin{align}
\wick{\psi \bar{\psi}} & = \bra{0} \wick{\psi \bar{\psi}}\ket{0}  \\
 & = \bra{0} T\psi \bar{\psi}\ket{0} 
\end{align}$$
为了保持极化矢量乘积的顺序，我们用分量写开：
$$\begin{align}
T\psi_{\alpha}\bar{\psi}_{\beta} & = \theta(x^{0}-y^{0}) \psi_{\alpha}\bar{\psi}_{\beta}-\theta(y^{0}-x^{0})\bar{\psi}_{\beta}\psi_{\alpha} 
\end{align}$$
其中负号是以为费米子交换。接下来由于只有$\psi_{\alpha}$中的$a$项和$\psi_{\beta}$中的$a^{\dagger}$项相乘不是正规序，所以只有$a u e^{-ip\cdot x},\ a^{\dagger}\bar{u} e^{-ik\cdot y}$贡献。那么：
$$\begin{align}
\bra{0} \psi_{\alpha}\bar{\psi}_{\beta}\ket{0}  & = \sum_{r,s} \int \frac{d^{3}p^{}}{(2\pi)^{3} } \frac{d^{3}k}{(2\pi)^{3}} \frac{1}{\sqrt{ 2E_{\mathbf{p}} }\sqrt{ 2E_{\mathbf{k}} }} \bra{0} a^{r}_{\mathbf{p}}a^{s\dagger}_{\mathbf{k}}\ket{0} e^{-ip\cdot x +ik\cdot y} u^{r}_{\alpha}\bar{u}^{s}_{\beta}   \\  & = \sum_{r,s}\int \frac{d^{3}p}{(2\pi)^{3}} \frac{d^{3}k}{(2\pi)^{3}} \frac{1}{\sqrt{ 2E_{\mathbf{p}} }\sqrt{ 2E_{\mathbf{k}} }}\{ a_{\mathbf{p}}^{r},a^{s\dagger}_{\mathbf{k}} \}e^{-ip\cdot x+ik\cdot y}u^{r}_{\alpha}\bar{u}^{s}_{\beta}\\

 & = \sum_{r} \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{2E_{\mathbf{p}}}e^{-ip\cdot(x-y)} u^{r}_{\alpha}\bar{u}^{s}_{\beta} \\
 & = \int \frac{d^{3}p}{(2\pi)^{3}} \frac{(\rlap{/}p+m)_{\alpha \beta}}{2E_{\mathbf{p}}} e^{-ip\cdot(x-y)}
\end{align}$$
由于$\theta(t)=i \int \frac{d\omega}{2\pi} \frac{e^{-i\omega t}}{\omega+i\epsilon}$，所以：
$$\begin{align}
\bra{0} \theta(x^{0}-y^{0})\psi_{\alpha}\bar{\psi}_{\beta}\ket{0}  & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{i(\rlap{/}p+m)_{\alpha \beta}}{(\omega+i\epsilon)2E_{\mathbf{p}} }e^{-ip\cdot(x-y)} \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{i(\gamma^{0}E_{\mathbf{p}}-\gamma^{i}p_{i}+m )_{\alpha \beta}}{(p^{0}-E_{\mathbf{p}}+i\epsilon)2E_{\mathbf{p}} }e^{-ip\cdot(x-y)}  
\end{align}$$
类似地：
$$\begin{align}
\bra{0}  \bar{\psi}_{\beta}\psi_{\alpha}\ket{0}  & = \int \frac{d^{3}p}{(2\pi)^{3}}  \frac{(\rlap{/}p-m)_{\alpha \beta}}{2E_{\mathbf{p}}}e^{ip\cdot(x-y)}
\end{align}$$
所以：
$$\begin{align}
\bra{0} \theta(y^{0}-x^{0})\bar{\psi}_{\beta}\psi_{\alpha}\ket{0}  & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{i(\gamma^{0}E_{\mathbf{p}}-\gamma^{i}p_{i}-m)_{\alpha \beta}}{(p^{0}-E_{\mathbf{p}}+i\epsilon)2E_{\mathbf{p}}}e^{ip\cdot(x-y)} \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{i(\gamma^{0}E_{\mathbf{p}}+\gamma^{i}p_{i}-m)_{\alpha \beta} }{(-p^{0}-E_{\mathbf{p}}+i\epsilon)2E_{\mathbf{p}}} e^{-ip\cdot(x-y)} \\
 & = \int \frac{d^{4}p}{(2\pi)^{4}} \frac{i(-\gamma^{0}E_{\mathbf{p}}-\gamma^{i}p_{i}+m)_{\alpha \beta}}{(p^{0}+E_{\mathbf{p}}-i\epsilon)2E_{\mathbf{p}}}e^{-ip\cdot(x-y)}
\end{align}$$
所以：
$$\begin{align}
\wick{\psi_{} \bar{\psi}_{}} & = \int \frac{d^{4}p}{(2\pi)^{4}}  \frac{i(\rlap{/}p+m )}{p^{2}-m^{2}+i\epsilon }e^{-ip\cdot(x-y)}
\end{align}$$
将其定义为Dirac propagator：
$$\begin{align}
\boxed{S_{F}(x-y)  = \int \frac{d^{4}p}{(2\pi)^{4}}  \frac{i(\rlap{/}p+m )}{p^{2}-m^{2}+i\epsilon }e^{-ip\cdot(x-y)}}
\end{align}$$
我们将四维势量子化：
$$\begin{align}
A_{\mu} & = \int \frac{d^{3}p}{(2\pi)^{3}} \frac{1}{\sqrt{ 2E_{\mathbf{p}} }}\sum_{r=0}^{3}( a_{\mathbf{p}}\epsilon^{r}_{\mu}e^{-ip\cdot x}+a^{\dagger}_{\mathbf{p}}(\epsilon^{r}_{\mu})^{*}e^{ip\cdot x})
\end{align}$$
我们提出polarization的正交关系：
$$\begin{align}
\sum_{r} \epsilon^{r}_{\mu}(\epsilon^{r}_{\nu})^{*}=-g_{\mu \nu}
\end{align}$$
那么光子场之间也可以时序缩并$\wick{A_{\mu}A_{\nu}}$。同样地，$\wick{A_{\mu}A_{\nu}}= TA_{\mu}A_{\nu}-NA_{\mu}A_{\nu}$，并且由于它是c-number，可以计算$\wick{A_{\mu}A_{\nu}}=\bra{0} TA_{\mu}A_{\nu}\ket{0}$。展开计算可得光子propagator：
$$\begin{align}
\boxed{\bra{0} TA_{\mu}(x)A_{\nu}(y)\ket{0} = \int \frac{d^{4}p}{(2\pi)^{4} } \frac{-ig_{\mu \nu}}{p^{2}+i\epsilon}e^{-ip\cdot(x-y)}}
\end{align}$$
可以证明如下Feynman规则：
![[Pasted image 20261121003036.png|centering|500]]

