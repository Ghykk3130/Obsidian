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
# Problem 2
## (a)

![[e34a0d3057431f9b6744f73e455cebcd.jpg|centering|500]]

For the first diagram, the amplitude is:
$$\begin{align}
-(-ie)^{2}\bar{v}(k) \gamma^{\mu}u(p) \frac{-ig_{\mu\nu}}{s+i\epsilon} \bar{u}(p^{'})\gamma^{\nu}v(k^{'}),\ s=(p+k)^{2}
\end{align}$$
For this term, since we are considering a contraction of this form:
$$\begin{align}
\wickcross{a_{k^{'} }}{a_{p^{'}}\bar{\psi}}{\psi }\phi \wick{\bar{\psi}\wick{\psi \phi a^{\dagger}_{p}} a^{\dagger}_{k}}
\end{align}$$
The fermion lines cross each other for odd number of times. So we get a minus sign. For the second diagram:
$$\begin{align}
(-ie)^{2} \bar{u}(p^{'})\gamma^{\mu}u(p) \frac{-ig_{\mu \nu}}{t+i\epsilon}\bar{v}(k)\gamma^{\nu}v(k^{'}), t=(p-p^{'})^{2}
\end{align}$$
Similarly, we are considering a contraction where the fermion lines cross each other for even number of times, so we get a plus sign.
## (b)

We first compute:
$$\begin{align}
\left|\bar{v}(k) \gamma^{\mu}u(p) \frac{-ig_{\mu\nu}}{s} \bar{u}(p^{'})\gamma^{\nu}v(k^{'})\right|^{2} & = \left(\bar{v}(k) \gamma^{\mu}u(p) \frac{-ig_{\mu\nu}}{s} \bar{u}(p^{'})\gamma^{\nu}v(k^{'})\right)^{\dagger}\left(\bar{v}(k) \gamma^{\rho}u(p) \frac{-ig_{\rho \sigma}}{s} \bar{u}(p^{'})\gamma^{\sigma}v(k^{'})\right) \\
 & = \bar{u}(p)\gamma^{\mu}v(k) \frac{ig_{\mu\nu}}{s} \bar{v}(k^{'})\gamma^{\nu}u(p^{'})\bar{v}(k) \gamma^{\rho}u(p) \frac{-ig_{\rho \sigma}}{s} \bar{u}(p^{'})\gamma^{\sigma}v(k^{'})
\end{align}$$
Take the spin sum:
$$\begin{align}
\frac{g_{\mu \nu}g_{\rho \sigma}}{s^{2}}\sum_{s,r,s^{'},r^{'} }  \bar{u}^{s}\gamma^{\mu}v^{r} \bar{v}^{r^{'}}\gamma^{\nu}u^{s ^{'}}  \bar{v}^{r}\gamma^{\rho}v^{s}\bar{u}^{s ^{'}}  \gamma^{\sigma}v^{r^{'}}  & =  \frac{g_{\mu \nu}g_{\rho \sigma}}{s^{2}}\sum \bar{u}^{s}_{a} \gamma^{\mu}_{ab}v^{r}_{b}\bar{v}^{r ^{'}}_{c}\gamma^{\nu}_{cd} u^{s ^{'}}_{d}\bar{v}^{r}_{e}\gamma^{\rho}_{ef}u^{s}_{f}\gamma^{\sigma}_{gh}v^{ r ^{'} }_{h} \\
 & = \frac{g_{\mu \nu }g_{\rho \sigma}}{s^{2}}(\rlap{/}p+m)_{fa}(\rlap{/}p^{'}+m)_{dg}(\rlap{/}k-m)_{be}(\rlap{/}k^{'}-m)_{hc} \gamma^{\mu}_{ab}\gamma^{\nu}_{cd}\gamma^{\rho_{}}_{ef}\gamma^{\sigma}_{gh}\\
 & = \frac{g_{\mu \nu}g_{\rho \sigma}}{s^{2}}\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\rho}(\rlap{/}p+m)]\text{Tr}[ \gamma^{\nu}(\rlap{/}p^{'}+m)\gamma^{\sigma}(\rlap{/}k^{'}-m)]
\end{align}$$
Know that:
$$\begin{align}
\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\rho}(\rlap{/}p+m)] & = \text{Tr}(\rlap{/}p\gamma^{\mu}\rlap{/}k\gamma^{\rho}-\rlap{/}p\gamma^{\mu}m\gamma^{\rho}+m\gamma^{\mu}\rlap{/}k\gamma^{\rho}-m^{2}\gamma^{\mu }\gamma^{\rho}) \\
 & = \text{Tr}(\rlap{/}p\gamma^{\mu}\rlap{/}k\gamma^{\rho} )-m^{2}\text{Tr}(\gamma^{\mu}\gamma^{\rho})
\end{align}$$
We compute:
$$\begin{align}
\text{Tr}(\rlap{/}p\gamma^{\mu}\rlap{/}k\gamma^{\rho}) & = p_{\alpha }k_{\beta}\text{Tr}(\gamma^{\alpha}\gamma^{\mu}\gamma^{\beta}\gamma^{\rho}) \\
 & = p_{\alpha}k_{\beta} 4(g^{\alpha \mu}g^{\beta \rho}-g^{\alpha \beta}g^{\mu \rho}+g^{\mu \beta}g^{\alpha \rho}) \\
 & = 4(p^{\mu}k^{\rho}-p\cdot kg^{\mu \rho}+p^{\rho}k^{\mu})
\end{align}$$
Then:
$$\begin{align}
\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\rho}(\rlap{/}p+m)] & = 4(p^{\mu}k^{\rho}-p\cdot kg^{\mu \rho}+p^{\rho}k^{\mu}-m^{2}g^{\mu \rho})\end{align}$$
Then clearly:
$$\begin{align}
\text{Tr}(\gamma^{\nu}(\rlap{/}p^{'}+m)\gamma^{\sigma}(\rlap{/}k^{'}-m))= 4(k^{'\nu}p^{'\sigma}-p^{'}\cdot k^{'}g^{\nu \sigma}+k^{'\sigma}p^{'\nu}-m^{2}g^{\nu \sigma})
\end{align}$$
Then:
$$\begin{align}
 & \frac{g_{\mu \nu}g_{\rho \sigma}}{s^{2}}\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\rho}(\rlap{/}p+m)]\text{Tr}[ \gamma^{\nu}(\rlap{/}p^{'}+m)\gamma^{\sigma}(\rlap{/}k^{'}-m)] \\= &  \frac{16}{s^{2}}[ (p\cdot k^{'})(k\cdot p^{'})-(p^{'}\cdot k^{'}+m^{2})(p\cdot k)+(k\cdot k^{'})(p\cdot p^{'}) \\
 & -(p\cdot k+m^{2})(p^{'}\cdot k^{'})+(p\cdot k+m^{2})(p^{'}\cdot k^{'}+m^{2})4-(p\cdot k+m^{2})(p^{'}\cdot k^{'}) \\
 & +(p\cdot p^{'})(k\cdot k^{'})-(p^{'}\cdot k^{'}+m^{2})(p\cdot k)+(p\cdot k^{'})(k\cdot p^{'})] \\

= & \frac{1}{s^{2}} 32 [((p\cdot k^{'})(k\cdot p^{'})+(k\cdot k^{'})(p\cdot p^{'})+m^{2}p\cdot k+m^{2}p^{'}\cdot k^{'}+2m^{4}]
\end{align}$$
Similarly, it is easy to compute:
$$\begin{align}
\left|\bar{u}(p^{'})\gamma^{\mu}u(p) \frac{-ig_{\mu \nu}}{t}\bar{v}(k)\gamma^{\nu}v(k^{'})\right|^{2} & = \frac{g_{\mu \nu}g_{\rho \sigma}}{t^{2}}\text{Tr}(\gamma^{\mu}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m))\text{Tr}(\gamma^{\nu}(\rlap{/}k-m)\gamma^{\sigma}(\rlap{/}k^{'}-m))
\end{align}$$
We know clearly that:
$$\begin{align}
\text{Tr}(\gamma^{\mu}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m) ) & = 4(p^{\mu}p^{'\rho}-p\cdot p^{'}g^{\mu \rho}+p^{\rho}p^{'\mu}+m^{2}g^{\mu \rho}) \\
\text{Tr}(\gamma^{\nu}(\rlap{/}k-m)\gamma^{\sigma}(\rlap{/}k^{'}-m)) & = 4(k^{'\nu}k^{\sigma}-k\cdot k^{'}g^{\nu \sigma}+k^{'\sigma}k^{\nu}+m^{2}g^{\nu \sigma})
\end{align}$$
Then:
$$\begin{align}
 & \frac{g_{\mu \nu}g_{\rho \sigma}}{t^{2}}\text{Tr}(\gamma^{\mu}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m))\text{Tr}(\gamma^{\nu}(\rlap{/}k-m)\gamma^{\sigma}(\rlap{/}k^{'}-m)) \\
= &  \frac{1}{t^{2}}32[ (p\cdot k^{'})(p^{'}\cdot k)+(p^{'}\cdot k^{'})(p\cdot k)-m^{2}p\cdot p^{'}-m^{2}k\cdot k^{'}+2m^{4}]

\end{align}$$

Next we compute the interference term. We compute:
$$\begin{align}
 & \sum_{s,r,s ^{'},r^{'}}\left(\bar{v}(k) \gamma^{\mu}u(p) \frac{-ig_{\mu\nu}}{s} \bar{u}(p^{'})\gamma^{\nu}v(k^{'})\right)^{*}\left(\bar{u}(p^{'})\gamma^{\mu}u(p) \frac{-ig_{\mu \nu}}{t}\bar{v}(k)\gamma^{\nu}v(k^{'})\right) \\
= &  \frac{g_{\mu \nu}g_{\rho \sigma}}{st}\sum\bar{u}^{s}\gamma^{\mu}u^{r}\bar{v}^{r ^{'}}\gamma^{\nu}u^{s ^{'}}\bar{u}^{s ^{'}}\gamma^{\rho}u^{s}\bar{v}^{r}\gamma^{\sigma}v^{r^{'}} \\
 = &  \frac{g_{\mu \nu}g_{\rho \sigma}}{st}\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\sigma}(\rlap{/}k^{'}-m)\gamma^{\nu}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)]
\end{align}$$
