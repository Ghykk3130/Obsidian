# 1. BCS hamiltonian

考虑声子hamiltonian：
$$H= \sum_{\mathbf{q},s}\hbar \omega_{\mathbf{q},s}\left( a^{\dagger}_{\mathbf{q},s}a_{\mathbf{q},s}+ \frac{1}{2} \right)$$
令真空态为$\ket{0}$，那么$\ket{n}= \frac{1}{\sqrt{ n! }}(a^{\dagger})^{n}\ket{0}$。

>[!Quote]
>注意到，量子多体的normalization和QFT不一样。量子多体的normalization是$\ket{\mathbf{k}}=a_{\mathbf{k}}^{\dagger}\ket{0}$。QFT的normalization是$\ket{\mathbf{k}}=\sqrt{ 2E_{\mathbf{k}} }a^{\dagger}_{\mathbf{k}}\ket{0}$。

回忆起位移：
$$x= \sqrt{ \frac{\hbar}{2M \omega_{}} }(a+a^{\dagger})$$
# 2. 平均场解

考虑BCS hamiltonian：
$$\begin{align}
H & = \sum_{\mathbf{p},\sigma}\epsilon_{\mathbf{p}}c^{\dagger}_{\mathbf{p},\sigma}c_{\mathbf{p},\sigma}- \frac{U_{}}{2V} \sum_{\mathbf{p},\mathbf{k},\sigma, |E_{\mathbf{p}}-E_{F} |,|E_{\mathbf{k}}-E_{F} |\leq \hbar \omega_{D}} c_{\mathbf{k},\sigma}^{\dagger}c_{-\mathbf{k},-\sigma}^{\dagger}c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma}
\end{align}$$
令：
$$\Delta_{\sigma}= \frac{U}{V}\sum_{\mathbf{k},|E_{\mathbf{k}}-E_{F}|\leq\hbar \omega_{D}} \langle c_{-\mathbf{k},-\sigma }c_{\mathbf{k},\sigma}\rangle $$
我们希望用平均场消掉两个算子，只保留$c_{\mathbf{p},\uparrow},\ c_{-\mathbf{p},\downarrow}$两个算子。考虑：
$$\begin{align}
 \frac{U}{2V}\sum_{\mathbf{p},\mathbf{k},\sigma}c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma} & = \frac{U}{2V}\sum [c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\langle c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma}\rangle+ \langle c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\rangle c_{-\mathbf{p},-\sigma}c_{\mathbf{p},\sigma}] \\
 & = \frac{1}{2}\sum_{\mathbf{k},\sigma}[c^{\dagger}_{\mathbf{k},\sigma}c^{\dagger}_{-\mathbf{k},-\sigma}\Delta_{\sigma}+ \Delta ^{*}_{\sigma}c_{-\mathbf{k},-\sigma}c_{\mathbf{k},\sigma}]
\end{align}$$
>[!Quote]
>这是因为，对于任意两个算子$A=\langle A \rangle+\delta A,\ B=\langle B \rangle+\delta B$，若涨落很小，那么：
>$$AB\approx \langle A \rangle B+ A \langle B \rangle- \langle A \rangle \langle B \rangle$$
>然后我们扔掉常数项。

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
 & = \sum_{\mathbf{p}}[(|u_{\mathbf{p}}|^{2}-|v_{\mathbf{p}}|^{2}) (\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{\mathbf{p},\uparrow}+\gamma ^{\dagger}_{-\mathbf{p},\downarrow}\gamma_{-\mathbf{p},\downarrow})+2u_{\mathbf{p}}v_{\mathbf{p}}\gamma ^{\dagger}_{\mathbf{p},\uparrow}\gamma_{-\mathbf{p},\downarrow}-2u^{*}_{\mathbf{p}}v^{*}_{\mathbf{p}}\gamma_{\mathbf{p},\uparrow}\gamma_{-\mathbf{p},\downarrow}]
\end{align}$$
$$\begin{align}
\sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow} & = \sum(-v^{*}_{-\mathbf{k}}\gamma_{-\mathbf{k},\uparrow}+u_{-\mathbf{k}}\gamma ^{\dagger}_{\mathbf{k},\downarrow})(-v_{\mathbf{k}}\gamma_{\mathbf{k},\downarrow}+u_{\mathbf{k}}\gamma ^{\dagger}_{-\mathbf{k},\uparrow}) \\
 & = \sum(-v^{*}_{\mathbf{k}}\gamma_{\mathbf{k},\uparrow}+u_{\mathbf{k}}\gamma ^{\dagger}_{-\mathbf{k},\downarrow})(-v^{*}_{-\mathbf{k}}\gamma_{-\mathbf{k},\downarrow}+u_{-\mathbf{k}}\gamma ^{\dagger}_{\mathbf{k},\uparrow}) \\
 & = \sum(-u_{\mathbf{k}}v^{*}_{-\mathbf{k}}\gamma ^{\dagger}_{-\mathbf{k},\downarrow}\gamma_{-\mathbf{k},\downarrow}+u_{-\mathbf{k}}v^{*}_{\mathbf{k}}\gamma ^{\dagger}_{\mathbf{k},\uparrow}\gamma_{\mathbf{k},\uparrow}+v^{*}_{\mathbf{k}}v^{*}_{-\mathbf{k}}\gamma_{\mathbf{k},\uparrow}\gamma_{-\mathbf{k},\downarrow}+u_{\mathbf{k}}u_{-\mathbf{k}}\gamma ^{\dagger}_{-\mathbf{k},\downarrow}\gamma ^{\dagger}_{\mathbf{k},\uparrow}) \\
 
\end{align}$$
$$\begin{align}
\sum_{\mathbf{k}}c_{-\mathbf{k},\downarrow}c_{\mathbf{k},\uparrow} & =\left( \sum_{\mathbf{k}}c^{\dagger}_{\mathbf{k},\uparrow}c^{\dagger}_{-\mathbf{k},\downarrow} \right)^{\dagger} \\
 & = \sum(-u^{*}_{\mathbf{k}}v_{-\mathbf{k}}\gamma_{-\mathbf{k},\downarrow}^{\dagger}\gamma_{-\mathbf{k},\downarrow}+u^{*}_{-\mathbf{k}}v_{\mathbf{k}}\gamma_{\mathbf{k},\uparrow}\gamma_{\mathbf{k},\uparrow}+c_{\mathbf{k}}c_{-\mathbf{k}}\gamma_{-\mathbf{k},\downarrow}^{\dagger}\gamma_{\mathbf{k},\uparrow}^{\dagger}+u^{*}_{\mathbf{k}}u_{-\mathbf{k}}\gamma_{\mathbf{k},\uparrow}\gamma_{-\mathbf{k},\downarrow}) 
\end{align}$$

