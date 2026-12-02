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

We guess:
$$\begin{align}
\ket{\Psi_{\text{BCS}}}  & = \prod_{\mathbf{k}}(u_{\mathbf{k}}+v_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow})\ket{0} 
\end{align}$$
We first compute:
$$\begin{align}
n_{\mathbf{k},\uparrow} \ket{\Psi_{\text{BCS}}} & =  
\end{align}$$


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
Take $\psi_{\mathbf{k}}=(c_{\mathbf{k},\uparrow},c_{\mathbf{k},\downarrow},c^{\dagger}_{-\mathbf{k},\uparrow},c^{\dagger}_{-\mathbf{k},\downarrow})^{T}$. Then $\psi_{\mathbf{k}}$ is still fermionic. (One can verify that $\{ (\psi_{\mathbf{k}})_{a},(\psi_{\mathbf{p}})^{\dagger}_{b} \}=\delta_{\mathbf{k},\mathbf{p}}\delta_{a,b}$.). Then we have:
$$\begin{align}
H-\mu N & = \sum_{\mathbf{k}}(\xi_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c_{\mathbf{k},\uparrow}+c^{\dagger}_{-\mathbf{k},\downarrow}c_{-\mathbf{k},\downarrow}))+\sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta+\Delta ^{*}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}),\ \xi_{\mathbf{k}}=\epsilon_{\mathbf{k}}-\mu  \\
 & = \sum_{\mathbf{k}}(\xi_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c_{\mathbf{k},\uparrow}-\xi_{\mathbf{k}}c_{-\mathbf{k},\downarrow}c^{\dagger}_{-\mathbf{k},\downarrow})+\sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta+\Delta ^{*}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}) \\
 & = \sum_{\mathbf{k}}\psi_{\mathbf{k}}^{\dagger} \begin{pmatrix}
\xi_{\mathbf{k}} & 0 & 0 & \Delta \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 &  \\
\Delta ^{*} & 0 & 0 & -\xi_{\mathbf{k}} 
\end{pmatrix} \psi_{\mathbf{k}}
\end{align}$$
We know that permuting the rows and columns does not change the spectrum. So we are effectively diagonalizing:
$$\begin{pmatrix}
\xi_{\mathbf{k}} & \Delta & 0 & 0 \\
\Delta ^{*} & -\xi_{\mathbf{k}} & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix}$$
Then we only need to diagonalize the block. The eigenequation is:
$$\begin{align}
 & (\xi_{\mathbf{k}}-E)(-\xi_{\mathbf{k}}-E)-|\Delta|^{2}=0 \\
\implies & E^{2}-\xi_{\mathbf{k}}^{2}-|\Delta|^{2}=0 \\
\implies & E= \pm \sqrt{ \xi_{\mathbf{k}}^{2}+|\Delta|^{2} }
\end{align}$$
The other two eigen values are just $E=0$. 
## (e)

Take $\Delta$ real. We have:
$$
\beta_{\mathbf{p}\uparrow}=u_{\mathbf{p}}c_{\mathbf{p}\uparrow}+v_{\mathbf{p}}c^{\dagger}_{-\mathbf{p}\downarrow},\qquad \beta_{-\mathbf{p}\downarrow}=u_{\mathbf{p}}c_{-\mathbf{p}\downarrow}-v_{\mathbf{p}}c^{\dagger}_{\mathbf{p}\uparrow}
$$
Then the fermionic anticommutation relations require:
$$
\begin{align}
 & \{ \beta_{\mathbf{p},\uparrow},\beta_{\mathbf{p},\uparrow}^{\dagger} \}=1 \\
\implies & \{ uc-vc^{\dagger},u^{*}c^{\dagger}-v^{*}c \}=1 \\
\implies & |u_{\mathbf{p}} |^{2}+|{v}_{\mathbf{p}}|^{2}=1
\end{align}
$$
$$
\{\beta_{\mathbf{p}\uparrow},\beta_{-\mathbf{p}\downarrow}\}=-u_{\mathbf{p}}v_{\mathbf{p}}\{c_{\mathbf{p}\uparrow},c^{\dagger}_{\mathbf{p}\uparrow}\}+u_{\mathbf{p}}v_{\mathbf{p}}\{c^{\dagger}_{-\mathbf{p}\downarrow},c_{-\mathbf{p}\downarrow}\}=0
$$
Take $u$, $v$ real and set $u=\cos\theta$, $v=\sin\theta$. We can invert the transformation:
$$
c_{\mathbf{p}\uparrow}=u\beta_{\mathbf{p}\uparrow}-v\beta^{\dagger}_{-\mathbf{p}\downarrow},\qquad c^{\dagger}_{-\mathbf{p}\downarrow}=v\beta_{\mathbf{p}\uparrow}+u\beta^{\dagger}_{-\mathbf{p}\downarrow}
$$
Write $\beta_{1}\equiv\beta_{\mathbf{p}\uparrow}$ and $\beta_{2}\equiv\beta_{-\mathbf{p}\downarrow}$, we have:
$$
\begin{aligned}
c^{\dagger}_{\mathbf{p}\uparrow}c_{\mathbf{p}\uparrow}+c^{\dagger}_{-\mathbf{p}\downarrow}c_{-\mathbf{p}\downarrow}
&=\left(u\beta^{\dagger}_{1}-v\beta_{2}\right)\left(u\beta_{1}-v\beta^{\dagger}_{2}\right)+\left(v\beta_{1}+u\beta^{\dagger}_{2}\right)\left(v\beta^{\dagger}_{1}+u\beta_{2}\right)\\
&=(u^{2}-v^{2})\left(\beta^{\dagger}_{1}\beta_{1}+\beta^{\dagger}_{2}\beta_{2}\right)-2uv\left(\beta^{\dagger}_{1}\beta^{\dagger}_{2}+\beta_{2}\beta_{1}\right)+2v^{2}
\end{aligned}
$$
and:
$$
-\Delta\left(c^{\dagger}_{\mathbf{p}\uparrow}c^{\dagger}_{-\mathbf{p}\downarrow}+c_{-\mathbf{p}\downarrow}c_{\mathbf{p}\uparrow}\right)=-2\Delta uv\left(\beta^{\dagger}_{1}\beta_{1}+\beta^{\dagger}_{2}\beta_{2}\right)-\Delta(u^{2}-v^{2})\left(\beta^{\dagger}_{1}\beta^{\dagger}_{2}+\beta_{2}\beta_{1}\right)+\text{const}
$$
Hence
$$
H=\sum_{\mathbf{p}}\left[\lambda_{\mathbf{p}}\left(\beta^{\dagger}_{\mathbf{p}\uparrow}\beta_{\mathbf{p}\uparrow}+\beta^{\dagger}_{-\mathbf{p}\downarrow}\beta_{-\mathbf{p}\downarrow}\right)+\eta_{\mathbf{p}}\left(\beta^{\dagger}_{\mathbf{p}\uparrow}\beta^{\dagger}_{-\mathbf{p}\downarrow}+\beta_{-\mathbf{p}\downarrow}\beta_{\mathbf{p}\uparrow}\right)\right]+\text{const}
$$
where:
$$
\lambda_{\mathbf{p}}=\xi_{\mathbf{p}}(u^{2}-v^{2})-2\Delta uv,\qquad \eta_{\mathbf{p}}=-2\xi_{\mathbf{p}}uv-\Delta(u^{2}-v^{2})
$$
We want the hamiltonian to be diagonal. So we set:
$$
2\xi_{\mathbf{p}}uv+\Delta(u^{2}-v^{2})=0\quad\Longrightarrow\quad \xi_{\mathbf{p}}\sin2\theta+\Delta\cos2\theta=0\quad\Longrightarrow\quad \tan2\theta=-\frac{\Delta}{\xi_{\mathbf{p}}}
$$
We choose:
$$
\sin2\theta=-\frac{\Delta}{E_{\mathbf{p}}},\qquad \cos2\theta=\frac{\xi_{\mathbf{p}}}{E_{\mathbf{p}}},\qquad E_{\mathbf{p}}=\sqrt{\xi^{2}_{\mathbf{p}}+\Delta^{2}}
$$
(we can obtain the negative branch by observing that $\sin 2\theta= \frac{\Delta}{E_{\mathbf{p}}},\ \cos 2\theta= - \frac{\xi_{\mathbf{p}}}{E_{\mathbf{p}}}$ satisfies $\tan 2\theta=- \frac{\Delta}{\xi_{\mathbf{p}}}$ as well). Then we have:
$$
\lambda_{\mathbf{p}}=\xi_{\mathbf{p}}\cos2\theta-\Delta\sin2\theta=E_{\mathbf{p}}=\pm\sqrt{\xi^{2}_{\mathbf{p}}+\Delta^{2}}
$$
Next, if we are in the positive branch, we have:
$$\begin{align}
 & \cos 2\theta= 2\cos ^{2}\theta-1 = \frac{\xi_{\mathbf{p}}}{E_{\mathbf{p}}} \\
\implies & u_{\mathbf{p}}^{2}= \frac{1}{2}\left( 1+ \frac{\xi_{\mathbf{p}}}{E_{\mathbf{p}}} \right) \\
 & \sin ^{2} \theta= \frac{1-\cos 2\theta}{2}= \frac{1}{2}\left( 1- \frac{\xi_{\mathbf{p}}}{E_{\mathbf{p}}} \right) \\
\implies & v^{2}_{\mathbf{p}}= \frac{1}{2}\left( 1- \frac{\xi_{\mathbf{p}}}{E_{\mathbf{p}}} \right) 
\end{align}$$
If we are in the negative branch, we just flip the sign of $\xi_{\mathbf{p}}$. 
## (f)

We have $N= \sum_{\mathbf{k}}(\beta ^{\dagger}_{\mathbf{k},\uparrow}\beta_{\mathbf{k},\uparrow}+\beta ^{\dagger}_{-\mathbf{k},\downarrow}\beta_{-\mathbf{k},\downarrow})=\sum_{\mathbf{k}}N_{\mathbf{k}}$. Then:
$$\begin{align}
[N,H] & = \left[ \sum_{\mathbf{k}}N_{\mathbf{k}},\sum_{\mathbf{p}}\lambda_{\mathbf{p}}N_{\mathbf{p}} \right] \\
 & = \sum_{\mathbf{k},\mathbf{p}}\lambda_{\mathbf{p}}[N_{\mathbf{k}},N_{\mathbf{p}}]
\end{align}$$
We know:
$$\begin{align}
[N_{\mathbf{k}},N_{\mathbf{p}}] & = [\beta ^{\dagger}_{\mathbf{k},\uparrow}\beta_{\mathbf{k},\uparrow}+\beta ^{\dagger}_{-\mathbf{k},\downarrow}\beta_{-\mathbf{k},\downarrow},\beta ^{\dagger}_{\mathbf{p},\uparrow}\beta_{\mathbf{p},\uparrow}+\beta ^{\dagger}_{-\mathbf{p},\downarrow}\beta_{-\mathbf{p},\downarrow}] 
\end{align}$$
If $\mathbf{k}\neq \mathbf{p}$, then the labels for each term in the above expression are different. In general, we are computing terms of this form $(a\neq b)$:
$$\begin{align}
[\beta ^{\dagger}_{a}\beta_{a},\beta ^{\dagger}_{b}\beta_{b}] & = \beta ^{\dagger}_{a}\beta_{a} \beta ^{\dagger}_{b}\beta_{b}-\beta ^{\dagger}_{b}\beta_{b}\beta ^{\dagger}_{a}\beta_{a} \\
 & = \beta ^{\dagger}_{a}\beta_{a}\beta ^{\dagger}_{b}\beta_{b}-(-1)^{2}(-1)^{2} \beta ^{\dagger}_{a}\beta_{a}\beta ^{\dagger}_{b}\beta_{b} \\
 & = 0 
\end{align}$$
Then:
$$\begin{align}
[N_{\mathbf{k}},N_{\mathbf{p}}]=0
\end{align}$$
If $\mathbf{k}=\mathbf{p}$, then the non-vanishing commutators would be:
$$\begin{align}
[N_{\mathbf{k}},N_{\mathbf{p}}] & = [\beta ^{\dagger}_{\mathbf{k},\uparrow}\beta_{\mathbf{k},\uparrow},\beta ^{\dagger}_{\mathbf{k},\uparrow}\beta_{\mathbf{k},\uparrow}]+ [\beta ^{\dagger}_{-\mathbf{k},\downarrow}\beta_{-\mathbf{k},\downarrow},\beta ^{\dagger}_{-\mathbf{k},\downarrow}\beta_{-\mathbf{k},\downarrow}] \\
 & = 0
\end{align}$$
Therefore $[N,H]=0$. So the number of quasiparticles is conserved.

To compute the particle number commutator, we first try:
$$\begin{align}
\left[ \sum_{\mathbf{k},s}c^{\dagger}_{\mathbf{k},s}c_{\mathbf{k},s},c^{\dagger}_{\mathbf{p},\sigma} \right] & = [c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma},c^{\dagger}_{\mathbf{p},\sigma}] \\
 & = c^{\dagger}cc^{\dagger}-c^{\dagger}c^{\dagger}c \\
 & = c^{\dagger}cc^{\dagger} \\
 & = c^{\dagger}(1-c^{\dagger}c) \\
 & = c^{\dagger}_{\mathbf{p},\sigma}
\end{align}$$
Similarly:
$$\begin{align}
\left[ \sum_{\mathbf{k},s}c^{\dagger}_{\mathbf{k},s}c_{\mathbf{k},s},c_{\mathbf{p},\sigma} \right] &= [c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma},c_{\mathbf{p},\sigma}] \\
 & = c^{\dagger}cc-cc^{\dagger}c \\
 & = -cc^{\dagger}c \\
 & = -(1-c^{\dagger}c)c \\
 & = -c_{\mathbf{p},\sigma}
\end{align}$$
Therefore:
$$\begin{align}
\left[ \sum_{\mathbf{k},\sigma}c^{\dagger}_{\mathbf{k},s}c_{\mathbf{k},s},\sum_{\mathbf{k}}\xi_{\mathbf{p}} (n_{\mathbf{k},\uparrow}+n_{-\mathbf{k},\downarrow})+\sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow }\Delta+\sum_{\mathbf{k}}\Delta ^{*}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow} \right] & = \sum_{\mathbf{k}}\left[ \sum_{\mathbf{p},\sigma}c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma},c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta \right]+ \sum_{\mathbf{k}}\left[ \sum_{\mathbf{p},\sigma}c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma},c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}\Delta ^{*} \right]  \\
 & = 2\Delta\sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}-2\Delta ^{*}\sum_{\mathbf{k}}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}
\end{align}$$
This is non-zero. 

## (g)

We have:
$$\begin{align}
\langle c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}\rangle & = \langle (v^{*}\beta ^{\dagger}_{\mathbf{k},\uparrow}+u^{*}\beta_{-\mathbf{k},\downarrow})(u\beta_{\mathbf{k},\uparrow}-v\beta ^{\dagger}_{-\mathbf{k},\downarrow})\rangle \\
 & = v^{*}u \langle \beta ^{\dagger}_{\mathbf{k},\uparrow}\beta_{\mathbf{k},\uparrow}\rangle- u^{*}v \langle \beta_{-\mathbf{k},\downarrow}\beta ^{\dagger}_{-\mathbf{k},\downarrow}\rangle \\
 & = v^{*} u n_{\mathbf{k},\uparrow}-u^{*}v(1- n_{-\mathbf{k},\downarrow})
\end{align}$$
Take $u,v\in \mathbb{R}$. Then:
$$\begin{align}
\langle c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}\rangle  & = vu f_{\mathbf{k}}-uv(1-f_{\mathbf{k}}) \\
 &  = uv(2f_{\mathbf{k}}-1)
\end{align}$$
Then:
$$\begin{align}
\Delta & = \frac{U}{V}\sum_{\mathbf{k}} uv(2f_{\mathbf{k}}-1) \\
 & = \frac{U}{2V}\sum_{\mathbf{k}}\sin 2\theta(2f_{\mathbf{k}}-1) \\
 & = -\frac{U}{2V}\sum_{\mathbf{k}}  \frac{\Delta}{\sqrt{ \xi_{\mathbf{k}}^{2}+\Delta^{2} }}\left(  \frac{2}{e^{\beta E_{\mathbf{k}} }+1}-1 \right) \\
 \implies 1 & = \frac{U}{2V}\sum_{\mathbf{k}} \frac{1}{\sqrt{ \xi^{2}_{\mathbf{k}}+\Delta^{2} }} \frac{e^{\beta E_{\mathbf{k}}}-1}{e^{\beta E_{\mathbf{k}}}+1}= \frac{U}{2}\int_{|\xi_{\mathbf{k}}|\leq \hbar \omega_{D}}  \frac{d^{3}k}{(2\pi)^{3}} \frac{1}{\sqrt{ \xi^{2}_{\mathbf{k}}+\Delta^{2} }} \tanh\left( \frac{\beta E_{\mathbf{k}}}{2} \right) \\
\implies & 1= \frac{U}{2}\int_{|\xi_{\mathbf{k}}|\leq \hbar \omega_{D} } \frac{d^{3}k}{(2\pi)^{3}} \frac{1}{E_{\mathbf{k}}}\tanh\left(  \frac{\beta E_{\mathbf{k}}}{2} \right)= \frac{U}{2}\int_{|\xi_{\mathbf{k}}|\leq \hbar \omega_{D}} d\xi N(\xi) \frac{1}{E}\tanh\left(  \frac{\beta E}{2} \right)
\end{align}$$
If we assume that the k-space is isotropic, then:
$$\begin{align}
 & 1= \frac{U}{2}\cdot 2 \int_{0}^{\hbar \omega_{D}}d\xi N(\xi) \frac{1}{E} \tanh\left(  \frac{\beta E}{2} \right) \\
\implies & 1 \approx U N(0)\int _{0}^{\hbar \omega_{D}}d\xi \frac{1}{E}\tanh\left(  \frac{\beta E}{2} \right)
\end{align}$$
Set $F(\Delta,T)=UN(0)\int_{0}^{\hbar \omega_{D}}d\xi \frac{1}{E}\tanh\left(  \frac{\beta E}{2} \right)$. Obviously, $\tanh$'s slope is at most $1$ at the origin. Then the slope is always smaller. But the slope of $E$ is always $1$. Therefore, $E$ grows faster than $\tanh \left(  \frac{\beta E}{2} \right)$. Then $F(\Delta,T)$ is a decreasing function of $E$, which means that it is also a decreasing function of $\Delta$. 

Know that $F(\Delta,T)$ takes maximum at $\Delta=0$, so if $F_{\text{max}}>1$, then there must be solutions $\Delta\neq 0$. However, once $F_{\text{max}}<1$, the gap closes. Obviously for $F_{\text{max}}=1$, the only self-consistent solution is $\Delta=0$. 

If we are close to transition, we take $\Delta=0$. Then:
$$\begin{align}
 & 1= UN(0)\int_{0}^{\hbar \omega_{D}}d\xi \frac{1}{\xi} \tanh \frac{\beta \xi}{2} \\
\implies & 1=UN(0) \int_{0}^{\beta \hbar \omega_{D}/2}dx \frac{1}{x}\tanh x
\end{align}$$
We have:
$$\begin{align}
\int_{0}^{\beta \hbar \omega_{D}/2}dx \frac{1}{x}\tanh x & =  \ln \frac{\beta \hbar \omega_{D}}{2} \tanh \frac{\beta \hbar \omega_{D}}{2} - \int_{0}^{\beta \hbar \omega_{D}/2}dx \ln x \frac{1}{\cosh ^{2}x}
\end{align}$$
We know that for large $x$, the integrand $\frac{\ln x}{\cosh ^{2}x}\sim \frac{\ln x}{(e^{x})^{2}}$ would be very small. Therefore, the tail does not contribute too much. So we approximate by:
$$\begin{align}
\int_{0}^{\beta \hbar \omega_{D}/2}dx \frac{1}{x}\tanh x & =  \ln \frac{\beta \hbar \omega_{D}}{2} \tanh \frac{\beta \hbar \omega_{D}}{2} - \int_{0}^{\infty}dx \ln x \frac{1}{\cosh ^{2}x} \\
 & = \ln \frac{\beta \hbar \omega_{D}}{2}\tanh \frac{\beta \hbar \omega_{D}}{2}- \gamma \\
 & \approx \ln \frac{\beta \hbar \omega_{D}}{2}-\gamma \\
 & = \ln\left(  e^{-\gamma} \frac{\beta \hbar \omega_{D}}{2} \right)
\end{align}$$
Set this equal to one to obtain:
$$\begin{align}
 & k_{B}T_{c}= \frac{e^{-\gamma}}{2}\hbar \omega_{D}\exp\left( - \frac{1}{UN(0)} \right)=1.13 \hbar \omega_{D}\exp\left( - \frac{1}{UN(0)} \right)
\end{align}$$
At $T=0$, we have:
$$\begin{align}
1 & = UN(0)\int_{0}^{\hbar \omega_{D}}d\xi \frac{1}{\sqrt{ \xi^{2}+\Delta^{2} }} \\
 & = UN(0)\int_{0}^{\hbar \omega_{D}}d\xi \frac{1}{\sqrt{ \xi^{2}-(i\Delta )^{2} }} \\
  & = UN(0)  \frac{1}{i} \int \frac{d\xi}{i\Delta} \frac{1}{\sqrt{ 1-\left(  \frac{\xi}{i\Delta} \right)^{2} }} \\
 & = -iUN(0)\arcsin\left(  \frac{\hbar \omega_{D}}{i\Delta} \right)
\end{align}$$
Then:
$$\begin{align}
 & 1=-iUN(0)\arcsin\left(  \frac{\hbar \omega_{D}}{i\Delta} \right) \\
\implies & \frac{e^{ \frac{1}{UN(0)}}-e^{- \frac{1}{UN(0)}}}{2i}= \frac{\hbar \omega_{D}}{i\Delta} \\
\implies & \Delta= \hbar \omega_{D} \frac{2}{e^{\frac{1}{UN(0)}}-e^{ - \frac{1}{UN(0)}}}\approx 2\hbar \omega_{D} \exp\left( - \frac{1}{UN(0)} \right)
\end{align}$$
This approximation makes sense because $\Delta$ is small. So that $e^{ \frac{1}{UN(0)}}- e^{- \frac{1}{UN(0)}}$ must be large. Therefore the denominator is dominated by $e^{\frac{1}{UN(0)}}$. Combine with the $T_{c}$ found above, we get:
$$\begin{align}
 & \frac{T_{c}}{\Delta}= \frac{1.13}{2 k_{B}} \\
\implies & 2\Delta=  3.52 T_{c}
\end{align}$$

