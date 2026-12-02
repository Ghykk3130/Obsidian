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
$$
|\Psi_{\text{BCS}}\rangle=\prod_{\mathbf{k}}(u_{\mathbf{k}}+v_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow})|0\rangle
$$
where $u_{\mathbf{k}}\in\mathbb{R}_{\ge0}$, $v_{\mathbf{k}}=|v_{\mathbf{k}}|e^{i\theta_{\mathbf{k}}}$, $u^{2}_{\mathbf{k}}+|v_{\mathbf{k}}|^{2}=1$. This is the most general state in which each pair independently sits in a superposition of $|0\rangle$ and $|pair\rangle$; the price is that $N$ is not conserved.

The pairing term is written with a minus sign below. With the problem's $+\Delta c^{\dagger}c^{\dagger}$ convention, the phase locking below gives $\theta_{\mathbf{k}}=\phi+\pi$ instead, so $v_{\mathbf{k}}=-|v_{\mathbf{k}}|e^{i\phi}$ and $u_{\mathbf{k}}v_{\mathbf{k}}=-\Delta/2E_{\mathbf{k}}$, while $E_{\mathbf{k}}$ and the spectrum are unchanged.

We first compute:
$$
\begin{align}
\langle n_{\mathbf{k},\uparrow}\rangle & =\langle n_{-\mathbf{k},\downarrow}\rangle=|v_{\mathbf{k}}|^{2} \\
\langle c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}\rangle & =u_{\mathbf{k}}v_{\mathbf{k}} \\
\langle c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\rangle & =u_{\mathbf{k}}v^{*}_{\mathbf{k}}
\end{align}
$$
where $c^{\dagger}c^{\dagger}$ keeps only the $u_{\mathbf{k}}|0\rangle$ term, which then contracts with $\langle pair|$.

We have:
$$
K=H-\mu N=\sum_{\mathbf{k},\sigma}\xi_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\sigma}c_{\mathbf{k},\sigma}-\sum_{\mathbf{k}}\left(\Delta c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}+\Delta^{*}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}\right)
$$
Then:
$$
\begin{align}
\mathcal{E}(\{u,v\}) & =\langle K\rangle \\
 & =\sum_{\mathbf{k}}\left[2\xi_{\mathbf{k}}|v_{\mathbf{k}}|^{2}-\Delta u_{\mathbf{k}}v^{*}_{\mathbf{k}}-\Delta^{*}u_{\mathbf{k}}v_{\mathbf{k}}\right]
\end{align}
$$
Write $\Delta=|\Delta|e^{i\phi}$ and $v_{\mathbf{k}}=|v_{\mathbf{k}}|e^{i\theta_{\mathbf{k}}}$, then
$$
-\Delta uv^{*}-\Delta^{*}uv=-2|\Delta|u|v|\cos(\phi-\theta_{\mathbf{k}})
$$
The phase $\theta_{\mathbf{k}}$ appears only in this term, so each $\mathbf{k}$ locks its phase independently. We enforce $\cos(\phi-\theta_{\mathbf{k}})=1$:
$$
\begin{align}
\implies & \theta_{\mathbf{k}}=\phi,\qquad v_{\mathbf{k}}=|v_{\mathbf{k}}|e^{i\phi}
\end{align}
$$
Nothing else fixes this phase; without the pairing term it would be free. Then:
$$
\mathcal{E}=\sum_{\mathbf{k}}\left[2\xi_{\mathbf{k}}|v_{\mathbf{k}}|^{2}-2|\Delta|u_{\mathbf{k}}|v_{\mathbf{k}}|\right]
$$
Set $u_{\mathbf{k}}=\cos\alpha_{\mathbf{k}}$, $|v_{\mathbf{k}}|=\sin\alpha_{\mathbf{k}}$, $\alpha_{\mathbf{k}}\in[0,\pi/2]$, then
$$
\mathcal{E}=\sum_{\mathbf{k}}\left[\xi_{\mathbf{k}}(1-\cos2\alpha_{\mathbf{k}})-|\Delta|\sin2\alpha_{\mathbf{k}}\right]
$$
We enforce:
$$
\begin{align}
\frac{\partial\mathcal{E}}{\partial\alpha_{\mathbf{k}}} & =2\xi_{\mathbf{k}}\sin2\alpha_{\mathbf{k}}-2|\Delta|\cos2\alpha_{\mathbf{k}}=0 \\
\implies & \tan2\alpha_{\mathbf{k}}=\frac{|\Delta|}{\xi_{\mathbf{k}}}
\end{align}
$$
The second derivative is $4(\xi_{\mathbf{k}}\cos2\alpha_{\mathbf{k}}+|\Delta|\sin2\alpha_{\mathbf{k}})=4E_{\mathbf{k}}>0$, so this is a minimum. Then:
$$
\begin{align}
 & \sin2\alpha_{\mathbf{k}}=\frac{|\Delta|}{E_{\mathbf{k}}},\qquad \cos2\alpha_{\mathbf{k}}=\frac{\xi_{\mathbf{k}}}{E_{\mathbf{k}}},\qquad E_{\mathbf{k}}=\sqrt{\xi^{2}_{\mathbf{k}}+|\Delta|^{2}} \\
\implies & u^{2}_{\mathbf{k}}=\frac{1+\cos2\alpha_{\mathbf{k}}}{2}=\frac{1}{2}\left(1+\frac{\xi_{\mathbf{k}}}{E_{\mathbf{k}}}\right),\qquad v^{2}_{\mathbf{k}}=\frac{1-\cos2\alpha_{\mathbf{k}}}{2}=\frac{1}{2}\left(1-\frac{\xi_{\mathbf{k}}}{E_{\mathbf{k}}}\right)
\end{align}
$$
Substitute back:
$$
\mathcal{E}_{\min}=\sum_{\mathbf{k}}\left[\xi_{\mathbf{k}}\left(1-\frac{\xi_{\mathbf{k}}}{E_{\mathbf{k}}}\right)-\frac{|\Delta|^{2}}{E_{\mathbf{k}}}\right]=\sum_{\mathbf{k}}(\xi_{\mathbf{k}}-E_{\mathbf{k}})
$$
We have $u_{\mathbf{k}}v_{\mathbf{k}}=\frac{1}{2}\sin2\alpha_{\mathbf{k}}=\frac{\Delta}{2E_{\mathbf{k}}}$. Substitute into the definition of $\Delta$:
$$
\begin{align}
\Delta & =\frac{U}{V}\sum_{\mathbf{k}}u_{\mathbf{k}}v_{\mathbf{k}}=\frac{U}{V}\sum_{\mathbf{k}}\frac{\Delta}{2E_{\mathbf{k}}} \\
\implies & 1=\frac{U}{2V}\sum_{\mathbf{k}}\frac{1}{E_{\mathbf{k}}}
\end{align}
$$
For fixed $\mathbf{k}$, the two modes span a 4-dimensional space, and the fermion parity splits it into
$$
\{|0\rangle,\ c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}|0\rangle\},\qquad \{c^{\dagger}_{\mathbf{k},\uparrow}|0\rangle,\ c^{\dagger}_{-\mathbf{k},\downarrow}|0\rangle\}
$$
$K$ is quadratic and conserves parity, so the two sectors do not mix. The BCS factor is in the even sector, and the state orthogonal to it is $(-v^{*}+uc^{\dagger}c^{\dagger})|0\rangle$. The odd sector is the two single-occupation states.

For the single quasiparticle, we replace the $\mathbf{k}$ factor by a single electron:
$$
|\Psi_{\mathbf{k},\uparrow}\rangle=c^{\dagger}_{\mathbf{k},\uparrow}\prod_{\mathbf{q}\neq\mathbf{k}}\left(u_{\mathbf{q}}+v_{\mathbf{q}}c^{\dagger}_{\mathbf{q},\uparrow}c^{\dagger}_{-\mathbf{q},\downarrow}\right)|0\rangle
$$
There is only one electron in the $\mathbf{k}$ pair, so the pairing expectation vanishes and only $\xi_{\mathbf{k}}$ remains. Then:
$$
E=\sum_{\mathbf{q}\neq\mathbf{k}}(\xi_{\mathbf{q}}-E_{\mathbf{q}})+\xi_{\mathbf{k}}=E_{g}+E_{\mathbf{k}}
$$
For the orthogonal pair state, we take
$$
|\phi_{\mathbf{k}}\rangle=\left(-v^{*}_{\mathbf{k}}+u_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\right)|0\rangle
$$
Its occupation is $u^{2}$ and its pairing expectation is $\langle c^{\dagger}c^{\dagger}\rangle=-uv^{*}$. Then:
$$
\langle\phi_{\mathbf{k}}|K_{\mathbf{k}}|\phi_{\mathbf{k}}\rangle=2\xi_{\mathbf{k}}u^{2}_{\mathbf{k}}+\Delta u_{\mathbf{k}}v^{*}_{\mathbf{k}}+\Delta^{*}u_{\mathbf{k}}v_{\mathbf{k}}=\xi_{\mathbf{k}}+E_{\mathbf{k}}
$$
which is $2E_{\mathbf{k}}$ above the $\xi_{\mathbf{k}}-E_{\mathbf{k}}$ of the ground-state pair. So the spectrum is $0$, $E_{\mathbf{k}}$, $2E_{\mathbf{k}}$.

Collecting the four states of each pair, the many-body eigenstates and energies are
$$
|\Psi_{\{n\}}\rangle=\bigotimes_{\mathbf{k}}|\psi_{\mathbf{k}}(n_{\mathbf{k},\uparrow},n_{-\mathbf{k},\downarrow})\rangle,\qquad E_{\text{tot}}-\mu N=\sum_{\mathbf{k}}(\xi_{\mathbf{k}}-E_{\mathbf{k}})+\sum_{\mathbf{k}}E_{\mathbf{k}}(n_{\mathbf{k},\uparrow}+n_{-\mathbf{k},\downarrow})
$$
where $(n_{\mathbf{k},\uparrow},n_{-\mathbf{k},\downarrow})\in\{(0,0),(1,0),(0,1),(1,1)\}$ are the quasiparticle occupations, i.e. the BCS factor, the two single-occupation states, and the orthogonal pair state, with energies $\xi_{\mathbf{k}}-E_{\mathbf{k}}$, $\xi_{\mathbf{k}}$, and $\xi_{\mathbf{k}}+E_{\mathbf{k}}$.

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
Here $\gamma$ is just a number that we substitute in later. Set the expression equal to one to obtain:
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
\implies & 2\Delta=  3.52 k_{B}T_{c}
\end{align}$$

