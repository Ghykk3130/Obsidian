# Problem 1
## (a)

We have:
$$\begin{align}
 & \{ a,a^{\dagger} \}=1 \\
\implies & \{ u\alpha-v\beta ^{\dagger},u\alpha ^{\dagger}-v\beta \}=1 \\
\implies & u^{2}\{ \alpha,\alpha ^{\dagger} \}-uv\{ \alpha,\beta \}-uv\{ \beta ^{\dagger},\alpha ^{\dagger} \}+v^{2}\{ \beta ^{\dagger},\beta \}=1 \\
\implies & u^{2}+v^{2}=1
\end{align}$$
## (b)

We have:
$$\begin{align}
a^{\dagger}a & = (u\alpha ^{\dagger}-v\beta)(u\alpha-v\beta ^{\dagger}) \\
 & = u^{2}\alpha ^{\dagger}\alpha+v^{2}\beta \beta ^{\dagger}-uv(\beta \alpha+\alpha ^{\dagger}\beta ^{\dagger}) \\
 & = u^{2}\alpha ^{\dagger}\alpha-v^{2}\beta ^{\dagger}\beta+uv(\alpha \beta-\alpha ^{\dagger}\beta ^{\dagger})
\end{align}$$
By replacing $\alpha\leftrightarrow \beta$, $v\leftrightarrow -v$, we have:
$$\begin{align}
b^{\dagger}b & = u^{2}\beta ^{\dagger}\beta+v^{2}\alpha \alpha ^{\dagger}+uv(\alpha \beta+\beta ^{\dagger}\alpha ^{\dagger}) \\
 & = u^{2}\beta ^{\dagger}\beta-v^{2}\alpha ^{\dagger}\alpha+uv(\alpha \beta-\alpha ^{\dagger}\beta ^{\dagger})
\end{align}$$
Similarly, we can compute:
$$\begin{align}
a^{\dagger}b^{\dagger} & = (u\alpha ^{\dagger}-v\beta)(u\beta ^{\dagger}+v\alpha) \\
 & = u^{2}\alpha ^{\dagger}\beta ^{\dagger}-v^{2}\beta \alpha-uv(\beta \beta ^{\dagger}-\alpha ^{\dagger}\alpha) \\
 & = u^{2}\alpha ^{\dagger}\beta ^{\dagger}+v^{2}\alpha \beta+uv(\alpha ^{\dagger}\alpha+\beta ^{\dagger}\beta)
\end{align}$$
$$\begin{align}
ba & = (u\beta+v\alpha ^{\dagger})(u\alpha-v\beta ^{\dagger}) \\
 & = u^{2}\beta \alpha-v^{2}\alpha ^{\dagger}\beta ^{\dagger}+uv(\alpha ^{\dagger}\alpha-\beta \beta ^{\dagger}) \\
 & = -v^{2}\alpha ^{\dagger}\beta ^{\dagger}-u^{2}\alpha \beta+uv(\alpha ^{\dagger}\alpha+\beta ^{\dagger}\beta)
\end{align}$$
where we adopt normal ordering and discard the constants terms. Then we have:
$$\begin{align}
H & = E_{0}(u^{2}-v^{2})(\alpha ^{\dagger}\alpha+\beta ^{\dagger}\beta)+2E_{0}uv(\alpha \beta-\alpha ^{\dagger}\beta ^{\dagger})+2E_{1}uv(\alpha ^{\dagger}\alpha+\beta ^{\dagger}\beta)+E_{1}(u^{2}-v^{2})(\alpha ^{\dagger}\beta ^{\dagger}-\alpha \beta) \\
 & = (E_{0}(u^{2}-v^{2})+2E_{1}uv)(\alpha ^{\dagger}\alpha+\beta ^{\dagger}\beta)+(2E_{0}uv-E_{1}(u^{2}-v^{2}))(\alpha \beta-\alpha ^{\dagger}\beta ^{\dagger})
\end{align}$$

