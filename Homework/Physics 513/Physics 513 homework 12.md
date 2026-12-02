# Problem 1

It suffices to compute:
$$\begin{align}
 & \epsilon ^{*}_{\mu}(k^{'})k_{\nu}\bar{u}(p^{'})\left(  \frac{\gamma^{\mu}\rlap{/}k \gamma^{\nu}+2 \gamma^{\mu }p^{\nu}}{2p\cdot k}+ \frac{\gamma^{\nu} \rlap{/}k^{'}\gamma^{\mu}-2\rlap{/}kp^{\mu}}{2p\cdot k^{'}}  \right)u(p) \\
= &  \epsilon ^{*}_{\mu} \bar{u}\left(  \frac{\gamma^{\mu}\rlap{/}k\rlap{/}k+ 2\gamma^{\mu}p\cdot k  }{2p\cdot k }+ \frac{\rlap{/}k\rlap{/}k^{'}\gamma^{\mu}-2\rlap{/}kp^{\mu}}{2p\cdot k^{'}}  \right)u(p)
\end{align}$$
Observe that:
$$\begin{align}
\rlap{/}k\rlap{/}k &  = k_{\mu}k_{\nu}\gamma^{\mu}\gamma^{\nu} \\
 & = \frac{1}{2}k_{\mu}k_{\nu}\gamma^{\mu}\gamma^{\nu}+ \frac{1}{2}k_{\nu}k_{\mu}\gamma^{\nu}\gamma^{\mu}  \\
 & = k_{\mu}k_{\nu}g^{\mu \nu} \\
 & = k\cdot k \\
 & = 0
\end{align}$$
So:
$$\begin{align}
\frac{\gamma^{\mu}\rlap{/}k\rlap{/}k+ 2\gamma^{\mu}p\cdot k  }{2p\cdot k } & = \gamma^{\mu}
\end{align}$$
Next we compute:
$$\begin{align}
\rlap{/}k\rlap{/}k^{'}\gamma^{\mu} & = \rlap{/}k(p+k-p^{'})_{\nu}\gamma^{\nu}\gamma^{\mu} \\
 & = \rlap{/}k\rlap{/}p\gamma^{\mu}+ \rlap{/}k\rlap{/}k \gamma^{\mu}-\rlap{/}k\rlap{/}p^{'}\gamma^{\mu} \\
 & = \rlap{/}k\rlap{/}p\gamma^{\mu}-\rlap{/}k\rlap{/}p^{'}\gamma^{\mu} 
 
\end{align}$$
We further compute:
$$\begin{align}
\rlap{/}k\rlap{/}p \gamma^{\mu} & = \rlap{/}kp_{\nu}\gamma^{\nu}\gamma^{\mu} \\
 & = \rlap{/}kp_{\nu}(2g^{\mu \nu}-\gamma^{\mu}\gamma^{\nu}) \\
 & = 2\rlap{/}kp^{\mu}-\rlap{/}k\gamma^{\mu}\rlap{/}p
\end{align}$$
$$\begin{align}
\rlap{/}k\rlap{/}p^{'}\gamma^{\mu} & = k_{\rho}p^{'}_{\nu}\gamma^{\rho}\gamma^{\nu}\gamma^{\mu} \\
 & = k_{\rho}p^{'}_{\nu}(2g^{\rho \nu}-\gamma^{\nu}\gamma^{\rho})\gamma^{\mu} \\
 & = 2k\cdot p^{'}\gamma^{\mu}-\rlap{/}p^{'}\rlap{/}k \gamma^{\mu}
\end{align}$$
Then:
$$\begin{align}
\rlap{/}k\rlap{/}k^{'}\gamma^{\mu}-2\rlap{/}kp^{\mu} & = -\rlap{/}k\gamma^{\mu}\rlap{/}p -2k\cdot p^{'}\gamma^{\mu}+ \rlap{/}p^{'}\rlap{/}k\gamma^{\mu}
\end{align}$$
We know from Dirac's equation that:
$$\begin{align}
 & (i\rlap{/}\partial-m)ue^{-ip\cdot x}=0 \\
\implies & \rlap{/}p u =m u
\end{align}$$
Then:
$$\begin{align}
 & u^{\dagger} (\rlap{/}p)^{\dagger}= m u^{\dagger} \\
\implies & u^{\dagger}\gamma^{0}\gamma^{0}(\rlap{/}p)^{\dagger}\gamma^{0}=m \bar{u} \\
\implies & \bar{u} \rlap{/}p=m \bar{u}
\end{align}$$
Therefore:
$$\begin{align}
\bar{u}(p^{'})(\rlap{/}k\rlap{/}k^{'}\gamma^{\mu}-2\rlap{/}kp^{\mu})u(p) & = \bar{u}(p^{'})(-\rlap{/}k\gamma^{\mu}m-2k\cdot p^{'}\gamma^{\mu}+m \rlap{/}k\gamma^{\mu})u(p) \\
 & = -2k\cdot p^{'}\bar{u}\gamma^{\mu}u
\end{align}$$
Then:
$$\begin{align}
 & \epsilon ^{*}_{\mu}(k^{'})k_{\nu}\bar{u}(p^{'})\left(  \frac{\gamma^{\mu}\rlap{/}k \gamma^{\nu}+2 \gamma^{\mu }p^{\nu}}{2p\cdot k}+ \frac{\gamma^{\nu} \rlap{/}k^{'}\gamma^{\mu}-2\rlap{/}kp^{\mu}}{2p\cdot k^{'}}  \right)u(p)  \\
= & \epsilon ^{*}_{\mu}\bar{u}(\gamma^{\mu}-\gamma^{\mu})u \\
 = & 0
\end{align}$$
Then:
$$\begin{align}
k_{\nu}\mathcal{M}^{\nu}=0
\end{align}$$

