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
We enforce:
$$\begin{align}
 & 2E_{0}uv-E_{1}(u^{2}-v^{2})=0 \\
\implies & E_{0}\sin 2\theta-E_{1} \cos 2\theta=0 \\
\implies & \tan 2\theta= \frac{E_{1}}{E_{0}}
\end{align}$$
## (c)

From $\tan 2\theta= \frac{E_{1}}{E_{0}}$ we know that:
$$\begin{align}
 & \sin 2\theta = \frac{{ E_{1}  }}{\sqrt{ E_{1}^{2}+E_{0}^{2} }} \\
 & \cos 2\theta= \frac{E_{0}}{\sqrt{ E_{1}^{2}+E_{0}^{2} }}
\end{align}$$
Then:
$$\begin{align}
E_{0}(u^{2}-v^{2})+2E_{1}uv & = E_{0}\cos 2\theta+E_{1} \sin 2\theta \\
 & = \frac{E_{0}^{2}+E_{1}^{2}}{\sqrt{ E_{0}^{2}+E_{1} ^{2}}^{}} \\
 & = \sqrt{ E_{0}^{2}+E_{1}^{2} }
\end{align}$$
Then:
$$\lambda= \sqrt{ E_{0}^{2}+E_{1}^{2} }$$
## (d)

We have:
$$\begin{align}
H-\mu N & = \sum_{\mathbf{k}}(\xi_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c_{\mathbf{k},\uparrow}+c^{\dagger}_{-\mathbf{k},\downarrow}c_{-\mathbf{k},\downarrow}))+\sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta+\Delta ^{*}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}),\ \xi_{\mathbf{k}}=\epsilon_{\mathbf{k}}-\mu \\
 & = \sum_{\mathbf{k}}\psi_{\mathbf{k}}^{\dagger} \begin{pmatrix}
\xi_{\mathbf{k}} & 0 & 0 & \Delta \\
0 & 0 & 0 & 0 \\
0 & 0 & \xi_{\mathbf{k}} & 0 \\
\Delta ^{*} & 0 & 0 & 0
\end{pmatrix}\psi_{\mathbf{k}},\ \psi_{\mathbf{k}}=\begin{pmatrix} c_{\mathbf{k},\uparrow} & c^{\dagger}_{\mathbf{k},\uparrow} & c_{-\mathbf{k},\downarrow} & c^{\dagger}_{-\mathbf{k},\downarrow} 
\end{pmatrix}^{T}
\end{align}$$


