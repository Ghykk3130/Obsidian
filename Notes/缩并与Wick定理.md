# 1. 缩并

先考虑生成湮灭算符的缩并。对于同种粒子的生成湮灭算符，将双算符缩并定义为两个算符的原顺序减去正规序。

## Ex:

对于费米子算符$a_{1}, a_{2}$：
$$\begin{align}
\wick{a_{1}a^{\dagger}_{2} } & = a_{1}a^{\dagger}_{2}-Na_{1}a_{2}^{\dagger} \\
 & = a_{1}a^{\dagger}_{2}+a^{\dagger}_{2}a_{1} \\ & = \{ a_{1},a^{\dagger}_{2} \}
\end{align}$$
其中$N$对费米子排序时会调整符号。得到一个c-number。

对于玻色子算符$c_{1},c_{2}$：
$$\begin{align}
\wick{c_{1}c_{2}^{\dagger}} & = c_{1}c_{2}^{\dagger}-Nc_{1}c_{2}^{\dagger} \\
 & = c_{1}c_{2}^{\dagger}-c_{2}^{\dagger}c_{1} \\
 & = [c_{1},c_{2}^{\dagger}]
\end{align}$$
得到一个c-number。

由此可见，双算符缩并得到的都是c-number。那么我们可以定义多算符缩并为双算符缩并所得c-number的乘积。费米子交换顺序时，任意两个生成湮灭算符穿过对方都出一个负号。

## Ex:

例如对于费米子算符我们有：
$$\begin{align}
\wickcross{a_{1}}{a_{2}a^{\dagger}_{3}}{a^{\dagger}_{4}} & =- (\wick{a_{1}a_{3}^{\dagger}})(\wick{a_{2}a_{4}^{\dagger}}) \\
 & = -\{ a_{1},a_{3}^{\dagger} \} \{ a_{2},a_{4}^{\dagger} \}
\end{align}$$

那么接下来定义场算符的缩并。由于场算符只是生成湮灭算符的线性组合，所以双算符缩并定义为第一个场算符中所有的生成湮灭算符和第二个场算符中所有生成湮灭算符的两两缩并。
## Ex:

对于费米子场算符我们有：
$$\begin{align}
\wick{\bar{\psi}\psi} & \sim( a_{1}^{\dagger}\wick{+b_{2})(a_{2}+}b_{2}^{\dagger}) \\
 & = \wick{a_{1}^{\dagger}a_{2}}+\wick{a_{1}^{\dagger}b_{2}^{\dagger}}+ \wick{b_{2}a_{2}}+ \wick{b_{2} b_{2}^{\dagger}} \\
 & = \wick{b_{2}b_{2}^{\dagger}} \\
 & = \{ b_{2},b_{2}^{\dagger} \}
\end{align}$$

对于多场算符缩并，也类似定义。
## Ex:

$$\begin{align}
\wickcross{\bar{\psi}}{\bar{\psi} \psi}{\psi} & = -\wick{\bar{\psi} \psi} \wick{\bar{\psi}\psi}
\end{align}$$
这是因为，把中间的$\bar{\psi}, \psi$拆成生成湮灭算符后，移动过对方都会出一个负号。
# 2. 时序缩并

考虑另一种缩并，为时序缩并。符号和生成湮灭算符的缩并一样。具体定义为：
$$\wick{\phi_{x}\phi_{y}}=T\phi_{x}\phi_{y}-N\phi_{x}\phi_{y}$$
我们可以建立时序缩并与普通缩并的联系。我们有：
$$\begin{align}
\wick{\phi_{x}\phi_{y}} & = T\phi_{x}\phi_{y}-N\phi_{x}\phi_{y} \\
 & = \theta(x^{0}-y^{0})\phi_{x}\phi_{y}+\theta(y^{0}-x^{0})\phi_{y}\phi_{x}-(\theta(x^{0}-y^{0})+\theta(y^{0}-x^{0}))N\phi_{x}\phi_{y} \\
 & = \theta(x^{0}-y^{0})(\phi_{x}\phi_{y}-N\phi_{x}\phi_{y})+\theta(y^{0}-x^{0})(\phi_{y}\phi_{x}-N\phi_{y}\phi_{x}) \\
 & = \theta(x^{0}-y^{0}) \underline{\phi_{x}\phi_{y}}+\theta(y^{0}-x^{0})\underline{\phi_{y}\phi_{x}}
\end{align}$$
其中我用underline表示普通缩并。所以时序缩并得到的也一定是一个c-number。既然是一个c-number，那么：
$$\begin{align}
\wick{\phi_{x}\phi_{y}} & =  \bra{0} \wick{\phi_{x}\phi_{y}} \ket{0} \\
 & = \bra{0} T\phi_{x}\phi_{y}\ket{0}  
\end{align}$$
上面仅仅讨论了玻色子场。对于费米子场，定义排序算符的作用方式为，保持$u,v$极化矢量的相对顺序不变，而仅仅调换生成湮灭算符的顺序。
## Ex:

例如：
$$\begin{align}
(T\psi \bar{\psi})_{\alpha \beta} & = T\psi_{\alpha}\bar{\psi}_{\beta}
\end{align}$$
其中$\alpha,\beta$为极化矢量的指标。

# 3. Wick定理

对于时序乘积的Wick定理，可以证明，一堆场算符的时序乘积等于所有它们之间时序缩并的和加上正规序。

对于一堆生成湮灭算符的Wick定理，可以证明，一堆生成湮灭算符的乘积等于它们之间缩并的和加上正规序。

其中，不完全缩并定义为能缩并的先缩并，剩下的组成正规序乘在外面。

如果求真空期望，那么不完全缩并一定灭零。正规序灭零。只剩下完全缩并的和。


