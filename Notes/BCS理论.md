# 1. BCS hamiltonian

考虑声子hamiltonian：
$$H= \sum_{\mathbf{q},s}\hbar \omega_{\mathbf{q},s}\left( a^{\dagger}_{\mathbf{q},s}a_{\mathbf{q},s}+ \frac{1}{2} \right)$$
令真空态为$\ket{0}$，那么$\ket{n}= \frac{1}{\sqrt{ n! }}(a^{\dagger})^{n}\ket{0}$。

>[!Quote]
>注意到，量子多体的normalization和QFT不一样。量子多体的normalization是$\ket{\mathbf{k}}=a_{\mathbf{k}}^{\dagger}\ket{0}$。QFT的normalization是$\ket{\mathbf{k}}=\sqrt{ 2E_{\mathbf{k}} }a^{\dagger}_{\mathbf{k}}\ket{0}$。

回忆起位移：
$$x= \sqrt{ \frac{\hbar}{2M \omega_{}} }(a+a^{\dagger})$$
# 2. Bogoliubov变换

考虑BCS hamiltonian：
$$\begin{align}
H & = \sum_{\mathbf{p},\sigma}\epsilon_{\mathbf{p}}c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma}- \frac{U_{}}{2V} \sum_{\mathbf{p},\mathbf{k},\sigma, |E_{\mathbf{p}}-E_{F} |,|E_{\mathbf{k}}-E_{F} |\leq \hbar \omega_{D}} c_{\mathbf{k},\sigma}^{\dagger}c_{-\mathbf{k},-\sigma}^{\dagger}c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma}
\end{align}$$
令：
$$\Delta_{\sigma}= \frac{U}{V}\sum_{\mathbf{k},|E_{\mathbf{k}}-E_{F}|\leq\hbar \omega_{D}} \langle c_{-\mathbf{k},-\sigma }c_{\mathbf{k},\sigma}\rangle $$
我们希望用平均场消掉两个算子，只保留$c_{\mathbf{p},\uparrow},\ c_{-\mathbf{p},\downarrow}$两个算子。我们做BCS近似：
$$\begin{align}
\langle c_{1}^{\dagger}c_{2}^{\dagger}c_{3}c_{4}\rangle= c_{1}^{\dagger}c_{2}^{\dagger} \langle c_{3}c_{4}\rangle+ \langle c_{1}^{\dagger}c_{2}^{\dagger}\rangle c_{3}c_{4} 
\end{align}$$
考虑：
$$\begin{align}
 \frac{U}{2V}\sum_{\mathbf{p},\mathbf{k},\sigma}c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma} & = \frac{U}{2V}\sum [c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\langle c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma}\rangle+ \langle c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\rangle c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma}] \\
 & = \frac{1}{2}\sum_{\mathbf{k},\sigma}[c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\Delta_{\sigma}+ \Delta ^{*}_{\sigma}c_{-\mathbf{k},-\sigma}c_{\mathbf{k},\sigma}]
\end{align}$$

注意到：
$$\begin{align}
\Delta_{\uparrow} & = \frac{U}{V}\sum_{\mathbf{p}}\langle c_{-\mathbf{p},\downarrow}c_{\mathbf{p},\uparrow}\rangle \\
 & = \frac{U}{V}\sum\langle c_{\mathbf{p},\downarrow} c_{-\mathbf{p},\uparrow}\rangle \\
 & = -\frac{U}{V}\sum \langle c_{-\mathbf{p},\uparrow}c_{\mathbf{p},\downarrow}\rangle \\
 & = -\Delta_{\downarrow}
\end{align}$$
于是：
$$\begin{align}
\sum_{\mathbf{k},\sigma}c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\Delta_{\sigma} & = \sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta_{\uparrow}+ c^{\dagger}_{\mathbf{k},\downarrow}c^{\dagger}_{-\mathbf{k},\uparrow}\Delta_{\downarrow}) \\
 & = \sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta_{\uparrow}-c^{\dagger}_{\mathbf{k},\downarrow}c^{\dagger}_{-\mathbf{k},\uparrow}\Delta_{\uparrow}) \\
 & = \sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta_{\uparrow}-c^{\dagger}_{-\mathbf{k},\downarrow}c^{\dagger}_{\mathbf{k},\uparrow}\Delta_{\uparrow}) \\
 & = \sum_{\mathbf{k}}(c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta_{\uparrow}+c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}\Delta_{\uparrow}) \\
 & = 2\Delta_{\uparrow}\sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}
\end{align}$$
类似地，可以得到：
$$\begin{align}
\sum_{\mathbf{k},\sigma}\Delta ^{*}_{\sigma}c_{-\mathbf{k},-\sigma}c_{\mathbf{k},\sigma} & = 2\Delta_{\uparrow}^{*}\sum_{\mathbf{k}}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow}
\end{align}$$
记$\Delta_{\uparrow}=\Delta$，那么：
$$\begin{align}
H & = \sum_{\mathbf{p},\sigma}\epsilon_{\mathbf{p}}c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma}-\sum_{\mathbf{k}}(\Delta_{}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow}+ \Delta ^{*} c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow})
\end{align}$$
现在算符被成功消减为两个。但是hamiltonian还不是对角的。为了使hamiltonian对角，引入Bogoliubov变换。

考虑费米子算符$\gamma_{\mathbf{p},\sigma}$满足：
$$\begin{align}
 & \gamma_{\mathbf{p},\uparrow}= u^{}_{\mathbf{p}}c_{\mathbf{p},\uparrow}-v_{\mathbf{p}}c^{\dagger}_{-\mathbf{p},\downarrow} \\
 & \gamma_{-\mathbf{p},\downarrow}=u^{}_{\mathbf{p}}c_{-\mathbf{p},\downarrow}+v_{\mathbf{p}}c^{\dagger}_{\mathbf{p},\uparrow}
\end{align}$$
>[!Quote]
>可以看出，Bogoliubov费米子$\gamma_{\mathbf{p},\uparrow}^{\dagger}$是裸费电子$c^{\dagger}_{\mathbf{p},\uparrow}$与裸空穴$c_{-\mathbf{p},\downarrow}$的叠加。（消灭一个负动量，负角动量的电子等价于生成一个正动量，角动量的空穴。）

那么：
$$\begin{align}
 & \{ \gamma_{\mathbf{p},\uparrow},\gamma_{\mathbf{p},\uparrow}^{\dagger} \}=1 \\
\implies & \{ uc-vc^{\dagger},u^{*}c^{\dagger}-v^{*}c \}=1 \\
\implies & |u_{\mathbf{p}} |^{2}+|{v}_{\mathbf{p}}|^{2}=1
\end{align}$$
求逆变换容易得到：
$$\begin{align}
 & c_{\mathbf{p},\uparrow}= u^{*}_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}+v_{\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\downarrow} \\
 & c^{\dagger}_{-\mathbf{p},\downarrow}= -v^{*}_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}+u_{\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\downarrow}
\end{align}$$
那么：
$$\begin{align}
\sum_{\mathbf{p}}c^{\dagger}_{\mathbf{p},\uparrow}c_{\mathbf{p},\uparrow}+c^{\dagger}_{\mathbf{p},\downarrow}c_{\mathbf{p},\downarrow} & = \sum_{\mathbf{p}}(u_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}^{\dagger}+v_{\mathbf{p}}^{*}\gamma_{-\mathbf{p},\downarrow})(u_{\mathbf{p}}^{*}\gamma_{\mathbf{p},\uparrow}+v_{\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\downarrow})+\sum_{\mathbf{p}}(-v^{*}_{-\mathbf{p}}\gamma_{-\mathbf{p},\uparrow}+u_{-\mathbf{p}}\gamma ^{\dagger}_{\mathbf{p},\downarrow} )(-v_{-\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\uparrow}+u^{*}_{-\mathbf{p}}\gamma_{\mathbf{p},\downarrow}) \\
 & = \sum_{\mathbf{p}}[(u_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}^{\dagger}+v_{\mathbf{p}}^{*}\gamma_{-\mathbf{p},\downarrow})(u_{\mathbf{p}}^{*}\gamma_{\mathbf{p},\uparrow}+v_{\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\downarrow})+(-v^{*}_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}+u_{\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\downarrow} )(-v_{\mathbf{p}}\gamma ^{\dagger}_{\mathbf{p},\uparrow}+u^{*}_{\mathbf{p}}\gamma_{-\mathbf{p},\downarrow})] \\
 & = \sum_{\mathbf{p}}[(|u_{\mathbf{p}}|^{2}-|v_{\mathbf{p}}|^{2}) (\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{\mathbf{p},\uparrow}+\gamma ^{\dagger}_{-\mathbf{p},\downarrow}\gamma_{-\mathbf{p},\downarrow})+2u_{\mathbf{p}}v_{\mathbf{p}}\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma ^{\dagger}_{-\mathbf{p},\downarrow}-2u^{*}_{\mathbf{p}}v^{*}_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}\gamma_{-\mathbf{p},\downarrow}]
\end{align}$$
$$\begin{align}
\sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow} & = \sum(u_{\mathbf{p}}\gamma ^{\dagger}_{\mathbf{p},\uparrow}+v^{*}_{\mathbf{p}}\gamma_{-\mathbf{p},\downarrow})(-v^{*}_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}+u_{\mathbf{p}}\gamma ^{\dagger}_{-\mathbf{p},\downarrow}) \\
 & = \sum(-u_{\mathbf{p}}v^{*}_{\mathbf{p}}(\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{\mathbf{p},\uparrow}+\gamma ^{\dagger}_{-\mathbf{p},\downarrow}\gamma_{-\mathbf{p},\downarrow})-(v^{*}_{\mathbf{p}})^{2}\gamma_{-\mathbf{p},\downarrow}\gamma_{\mathbf{p},\uparrow}+(u_{\mathbf{p}})^{2}\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma ^{\dagger}_{-\mathbf{p},\downarrow})
 
\end{align}$$
$$\begin{align}
\sum_{\mathbf{k}}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow} & =\left( \sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow} \right)^{\dagger} \\
 & = \sum(-u^{*}_{\mathbf{p}}v_{\mathbf{p}}(\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{\mathbf{p},\uparrow}+\gamma ^{\dagger}_{-\mathbf{p},\downarrow}\gamma_{-\mathbf{p},\downarrow})-v_{\mathbf{p}}^{2}\gamma_{\mathbf{p},\uparrow}^{\dagger}\gamma_{-\mathbf{p},\downarrow}^{\dagger}+(u^{*}_{\mathbf{p}})^{2}\gamma ^{}_{-\mathbf{p},\downarrow}\gamma_{\mathbf{p},\uparrow})
\end{align}$$
代入hamiltonian可得：
$$\begin{align}
H & = \sum_{\mathbf{p}}(\epsilon_{\mathbf{p}}(|u|^{2}-|v|^{2})+\Delta uv^{*}+\Delta ^{*}u^{*}v) (\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{\mathbf{p},\uparrow}+\gamma ^{\dagger}_{-\mathbf{p},\downarrow}\gamma_{-\mathbf{p},\downarrow})+ \sum_{\mathbf{p}}(2uv\epsilon_{\mathbf{p}}-\Delta u^{2}+\Delta v^{2})\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma ^{\dagger}_{-\mathbf{p},\downarrow}+\sum_{\mathbf{p}}(-2u^{*}v^{*}\epsilon_{\mathbf{p}}-\Delta ^{*}(v^{*})^{2}+\Delta ^{*}(u^{*})^{2})\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{-\mathbf{p},\downarrow}
\end{align}$$
令$u_{\mathbf{p}}=\cos \theta_{\mathbf{p}},\ v_{\mathbf{p}}=\sin \theta_{\mathbf{p}}$。为了使得非对角项为零，不妨令：
$$\begin{align}
 & 2uv\epsilon_{\mathbf{p}}-\Delta u^{2}+\Delta v^{2}=0 \\
\implies & \epsilon_{\mathbf{p}}\sin 2\theta -\Delta \cos 2\theta=0 \\
\implies & \tan 2\theta= \frac{\Delta}{\epsilon_{\mathbf{p}}}
\end{align}$$
那么hamiltonian变成Bogoliubov准粒子的自由hamiltonian。假设$\Delta\in \mathbb{R}$。于是本征能谱为：
$$\begin{align}
E_{\mathbf{p}} & = \epsilon_{\mathbf{p}}(|u|^{2}-|v|^{2})+\Delta uv^{*}+\Delta ^{*}u^{*}v \\
 & = \epsilon_{\mathbf{p}}\cos 2\theta + \Delta \sin 2 \theta \\
 
\end{align}$$
有$\tan 2\theta= \frac{\Delta}{\epsilon_{\mathbf{p}}}$可以得到两支解$\sin 2\theta= \frac{\Delta}{\sqrt{ \epsilon_{\mathbf{p}}^{2}+\Delta^{2} }},\ \cos 2\theta= \frac{\epsilon_{\mathbf{p}}}{\sqrt{ \epsilon_{\mathbf{p}}^{2}+\Delta^{2} }}$或者$\sin 2\theta= -\frac{\Delta}{\sqrt{ \epsilon_{\mathbf{p}}^{2}+\Delta^{2} }},\ \cos 2\theta= -\frac{\epsilon_{\mathbf{p}}}{\sqrt{ \epsilon_{\mathbf{p}}^{2}+\Delta^{2} }}$。于是：
$$\begin{align}
E_{\mathbf{p}} & = \pm \sqrt{ \epsilon_{\mathbf{p}}^{2}+\Delta^{2} }
\end{align}$$
超导能隙为$2\Delta$。

# 3. BCS基态

构造BCS基态：
$$\begin{align}
\ket{\Psi_{\text{BCS}}}=\text{const.}\exp\left( \sum_{k}\alpha_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow} \right) 
\end{align}$$
可以证明$\ket{\Psi_{\text{BCS}}}$是$H$本征态。我们在$\ket{\Psi_{\text{BCS}}}$下通过最小化$\langle H\rangle$来找到基态。

