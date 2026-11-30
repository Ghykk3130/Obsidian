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


