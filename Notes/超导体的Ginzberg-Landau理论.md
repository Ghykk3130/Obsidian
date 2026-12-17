# 1. Ginzberg-Landau方程

我们假设超导体自由能泛函为：
$$\begin{align}
 F(\psi,\psi ^{*},\mathbf{A})= \int d^{3}r\left[ \frac{\hbar^{2}}{2m^{*}} \left|\left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi\right|^{2} +a|\psi|^{2}+ \frac{b}{2}|\psi |^{4}+ \frac{B^{2}}{2\mu_{0}} \right]
\end{align}$$
我们推导Euler-Lagrange方程。将$\psi,\psi ^{*}$视为独立的复标量场。考虑变分$\delta \psi ^{*}$。注意到：
$$\begin{align}
\delta \int d^{3}r\left| \left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi  \right|^{2} & = \int d^{3}r\left( i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\delta\psi ^{*} \cdot\left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right) \psi \\
 & = \int d^{3}r i\nabla\delta \psi ^{*}\cdot\left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi- \int d^{3}r \frac{e^{*}\mathbf{A}}{\hbar}\delta \psi ^{*}\cdot\left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi \\
 & =- \int d^{3}r i\delta \psi ^{*} \nabla \cdot\left(- i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi ^{}- \int d^{3}r \frac{e^{*}\mathbf{A}}{\hbar}\delta \psi ^{*}\cdot\left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi\\
 & = \int d^{3}r \delta \psi ^{*}\left( i\nabla+ \frac{e^{*}\mathbf{A}}{\hbar} \right)^{2} \psi ^{}
\end{align}$$
其中我们利用了$\mathbf{v}\cdot \nabla f=\nabla \cdot(f\mathbf{v})-f\nabla \cdot \mathbf{v}$，并且让边界项$\nabla \cdot(f\mathbf{v})$的积分为零。然后：
$$\begin{align}
\delta \int d^{3}r|\psi|^{2}= \int d^{3}r\delta\psi ^{*} \psi
\end{align}$$
然后：
$$\begin{align}
\delta \int d^{3}r |\psi|^{4} & = \delta \int d^{3}r(\psi ^{*}\psi)^{2} \\
 & = \int d^{3}r((\psi ^{*}+\delta \psi ^{*})\psi)^{2}-\int d^{3}r (\psi ^{*}\psi)^{2} \\
 & =2 \int d^{3}r |\psi|^{2}\delta\psi ^{*} \psi
\end{align}$$
于是：
$$\begin{align}
\delta F & = \int d^{3}r \left[ \frac{\hbar^{2}}{2m^{*}} \left( i\nabla+ \frac{e^{*}\mathbf{A}}{\hbar}  \right)^{2}\psi ^{}+a\psi ^{}+b|\psi|^{2}\psi ^{} \right]\delta \psi ^{*}=0
\end{align}$$
我们得到：
$$\begin{align}
\boxed{\frac{\hbar^{2}}{2m^{*}}\left( i\nabla+ \frac{e^{*}\mathbf{A}}{\hbar} \right)^{2}\psi+a\psi+b|\psi|^{2}\psi=0}
\end{align}$$
这称为第一Ginzberg-Landau方程。

接下来考虑变分$\delta \mathbf{A}$。那么：
$$\begin{align}
\delta \int d^{3}r \left| \left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi  \right|^{2} & = \int d^{3}r \left( i\nabla- \frac{e^{*}(\mathbf{A}+\delta \mathbf{A})}{\hbar} \right)\psi ^{*}\cdot\left( -i\nabla- \frac{e^{*}(\mathbf{A}+\delta \mathbf{A})}{\hbar} \right)\psi- \int d^{3}r \left| \left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi  \right|^{2} \\
 & = \int d^{3}r\left( - \frac{e^{*}\delta \mathbf{A}}{\hbar} \right)\psi ^{*}\cdot\left( -i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi+\int d^{3}r\left( i\nabla- \frac{e^{*}\mathbf{A}}{\hbar} \right)\psi ^{*}\cdot\left( - \frac{e^{*}\delta \mathbf{A}}{\hbar} \right)\psi \\
 & = \int d^{3}r\frac{e^{*}\delta \mathbf{A}}{\hbar}\cdot i \psi ^{*} \overset{\leftrightarrow}{\nabla}\psi+ \int d^{3}r \frac{2(e^{*})^{2}}{\hbar^{2}} \mathbf{A}|\psi |^{2}\cdot\delta \mathbf{A}
\end{align}$$
然后：
$$\begin{align}
\delta \int d^{3}r \frac{B^{2}}{2\mu_{0}} & = \int d^{3}r \frac{1}{2\mu_{0}}(\nabla \times(\mathbf{A}+\delta \mathbf{A}))^{2}- \int d^{3}r \frac{1}{2\mu_{0}}(\nabla \times \mathbf{A})^{2} \\
 & = \int d^{3}r \frac{1}{\mu_{0}}(\nabla \times \mathbf{A})\cdot(\nabla \times\delta \mathbf{A}) \\
 & = \int d^{3}r \frac{1}{\mu_{0}}\mathbf{B}\cdot(\nabla \times\delta \mathbf{A}) \\
 & = \int d^{3}r \frac{1}{\mu_{0}}\epsilon_{ijk}B_{i}\partial_{j}\delta A_{k} \\
 & = \int d^{3}r \frac{1}{\mu_{0}}\partial_{j}(\epsilon_{ijk}B_{i}\delta A_{k})- \int d^{3}r \frac{1}{\mu_{0}}\delta A_{k}\partial_{j}B_{i} \\
 & = \int d^{3}r \frac{1}{\mu_{0}}\nabla \cdot(-\mathbf{B}\times\delta \mathbf{A})+\int d^{3}r \frac{1}{\mu_{0}}\delta \mathbf{A}\cdot(\nabla \times \mathbf{B}) \\
 & = \int d^{3}r \frac{1}{\mu_{0}}\delta \mathbf{A}\cdot(\nabla \times \mathbf{B}) \\
 & = \int d^{3}r \delta \mathbf{A}\cdot \mathbf{j}_{s}
\end{align}$$
于是：
$$\begin{align}
\delta F & =  \frac{\hbar^{2}}{2m^{*}}\left( \int d^{3}r\frac{e^{*}\delta \mathbf{A}}{\hbar}\cdot i \psi ^{*} \overset{\leftrightarrow}{\nabla}\psi+ \int d^{3}r \frac{2(e^{*})^{2}}{\hbar^{2}} \mathbf{A}|\psi |^{2}\cdot\delta \mathbf{A}\right)+\int d^{3}r \delta \mathbf{A}\cdot \mathbf{j}_{s}=0 \\
\implies  & \boxed{\mathbf{j}_{s}=\frac{\hbar e^{*}}{2m^{*}}i \psi ^{}  \overset{\leftrightarrow}{\nabla}\psi ^{*}- \frac{(e^{*})^{2}}{m^{*}}\mathbf{A}|\psi |^{2}}
\end{align}$$
这称为第二Ginzberg-Landau方程。
# 2. 超导序参量

假设在超导体内部无穷深处，无磁场。那么自然$\nabla \times \mathbf{B}=0\implies \mathbf{j}_{s}=0\implies \mathbf{A}=0$。并且假设此时序参量$\psi$变得均匀。那么第一GL方程得到：
$$\begin{align}
 & a+b|\psi|^{2}=0 \\
\implies & \psi_{0}=\sqrt{ - \frac{a}{b} }
\end{align}$$
这是无论有没有外场都成立的。现在假设无磁场超导体系。假设超导体占据$x>0$的区域。由对称性可知$\psi=\psi(x)$。那么第一GL方程变成：
$$\begin{align}
 & - \frac{\hbar^{2}}{2m^{*}} \frac{\partial^{2}}{\partial x^{2}} \psi+ a\psi+b\psi^{3}=0  \\
\implies & \xi^{2} \frac{d^{2}}{dx^{2}}f=-f+f^{3},\ f= \frac{\psi}{\psi_{0}}
\end{align}$$
其中$\xi=\sqrt{ - \frac{\hbar^{2}}{2m^{*}a} }$为GL coherence length。为了求解，我们先将方程正规化为：
$$\begin{align}
 & \frac{d^{2}f}{dX^{2}}=-f+f^{3},\ X= \frac{x}{\xi} \\
\implies & \frac{df}{dX} \frac{d^{2}f}{dX^{2}}=\frac{df}{dX}(-f+f^{3}) \\
\implies & \frac{1}{2} \frac{d}{dX}\left(  \left(  \frac{df}{dX} \right)^{2} \right) = \frac{d}{dX}\left( - \frac{1}{2}f^{2}+ \frac{1}{4}f^{4} \right) \\
\implies & \left(  \frac{df}{dX} \right)^{2}=-f^{2}+ \frac{1}{2}f^{4}+C
\end{align}$$
通过$f(x=\infty)=1,\ f^{'}(x=\infty)=0$的条件得到$C= \frac{1}{2}$。注意到可以配方，我们得到：
$$\begin{align}
 & \left(  \frac{df}{dX} \right)^{2}= \frac{1}{2}(f^{2}-1)^{2}
\end{align}$$
接下来决定开根号后的正负。由于在超导体外没有超导相，唯象地讲$f(x<0)=0$。而由于$\psi$必须连续，所以$f(x=0)=0$。

>[!Quote]
>如果$\psi$在某处跳变，那么$\nabla \psi$将是delta函数。那么$|\nabla \psi|^{2}$将是delta函数的平方，自由能积分后得到$\sim \int d^{3}r |\nabla \psi|^{2}\sim \delta(0)=\infty$。无限大的能量在物理上是不可能的。所以$\psi$必须连续。

而我们需要从$f=0$增长到$f=1$。显然取负支是不可能的。而且正是因为这种增长，超导体内部$f\leq 1$。故：
$$\begin{align}
 & \frac{df}{dX}= \frac{1}{\sqrt{ 2 }}(1-f^{2}) \\
\implies & \frac{df}{1-f^{2}}= \frac{dX}{\sqrt{ 2 }} \\
\implies &  \int \frac{df}{1-f^{2}}= \frac{X}{\sqrt{ 2 }}+C
\end{align}$$
注意到：
$$\begin{align}
\int \frac{df}{1-f^{2}} & =  \frac{1}{2}\int df\left(  \frac{1}{1-f}+ \frac{1}{1+f} \right) \\
 & = \frac{1}{2}( -\ln|1-f|+ \ln|1+f|) \\
 & = \frac{1}{2}\ln \left| \frac{1+f}{1-f} \right| \\
 & = \frac{1}{2}\ln\left(  \frac{1+f}{1-f} \right)
\end{align}$$
然后根据$X=0,\ f=0$的边界条件得到$C=0$。于是：
$$\begin{align}
 & \frac{1}{2}\ln\left(  \frac{1+f}{1-f} \right)= \frac{X}{\sqrt{ 2 }} \\
\implies & f= \tanh\left(  \frac{X}{\sqrt{ 2 }} \right) \\
\implies & \psi(x)=\psi_{0}\tanh\left(  \frac{x}{\sqrt{ 2 }\xi} \right)
\end{align}$$







