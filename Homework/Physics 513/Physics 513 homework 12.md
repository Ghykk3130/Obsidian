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

>[!Success] Lemma
>$$p\cdot k=p^{'}\cdot k^{'},\ p\cdot p^{'}=k\cdot k^{'},\ k\cdot p^{'}=p\cdot k^{'}$$
## Proof of lemma.

Know that $p^{2}=k^{2}=p^{'2}=k^{'2}=m^{2}$. Then:
$$\begin{align}
 & (p+k)^{2}=(p^{'}+k^{'})^{2} \\
\implies & p^{2}+k^{2}+2p\cdot k =p^{'2}+k^{'2}+2p^{'}\cdot k^{'} \\
\implies & p\cdot k=p^{'}\cdot k^{'}
\end{align}$$
$$\begin{align}
 & (p-p^{'})^{2}=(k-k^{'})^{2} \\
\implies & p\cdot p^{'}=k\cdot k^{'} 
\end{align}$$
$$\begin{align}
 & (k-p^{'})^{2}=(p-k^{'})^{2} \\
\implies & k\cdot p^{'}=p\cdot k^{'}
\end{align}$$
>[!Right]
>$\blacksquare$

So:
$$\begin{align}
 & \frac{g_{\mu \nu}g_{\rho \sigma}}{s^{2}}\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\rho}(\rlap{/}p+m)]\text{Tr}[ \gamma^{\nu}(\rlap{/}p^{'}+m)\gamma^{\sigma}(\rlap{/}k^{'}-m)] \\
= &  \frac{32}{s^{2}}[(k\cdot p^{'})^{2}+(p\cdot p^{'})^{2}+2m^{2}p\cdot k+2m^{4}]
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
= &  \frac{1}{t^{2}}32[ (p\cdot k^{'})(p^{'}\cdot k)+(p^{'}\cdot k^{'})(p\cdot k)-m^{2}p\cdot p^{'}-m^{2}k\cdot k^{'}+2m^{4}] \\
= & \frac{32}{t^{2}}[(p\cdot k^{'})^{2}+(p\cdot k)^{2}-2m^{2}p\cdot p^{'}+2m^{4}]

\end{align}$$

Next we compute the interference term. We compute:
$$\begin{align}
 & \sum_{s,r,s ^{'},r^{'}}\left(\bar{v}(k) \gamma^{\mu}u(p) \frac{-ig_{\mu\nu}}{s} \bar{u}(p^{'})\gamma^{\nu}v(k^{'})\right)^{*}\left(\bar{u}(p^{'})\gamma^{\mu}u(p) \frac{-ig_{\mu \nu}}{t}\bar{v}(k)\gamma^{\nu}v(k^{'})\right) \\
= &  \frac{g_{\mu \nu}g_{\rho \sigma}}{st}\sum\bar{u}^{s}\gamma^{\mu}u^{r}\bar{v}^{r ^{'}}\gamma^{\nu}u^{s ^{'}}\bar{u}^{s ^{'}}\gamma^{\rho}u^{s}\bar{v}^{r}\gamma^{\sigma}v^{r^{'}} \\
 = &  \frac{g_{\mu \nu}g_{\rho \sigma}}{st}\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma^{\sigma}(\rlap{/}k^{'}-m)\gamma^{\nu}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)] \\
 = &  \frac{1}{st}\text{Tr}[\gamma^{\mu}(\rlap{/}k-m)\gamma_{\rho}(\rlap{/}k^{'}-m)\gamma_{\mu}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)]
\end{align}$$
Borrow the identities we derived in the previous homework. We have:
$$\begin{align}
\gamma^{\mu}(\rlap{/}k-m)\gamma_{\rho}(\rlap{/}k^{'}-m)\gamma_{\mu} & = \gamma^{\mu}\rlap{/}k\gamma_{\rho}\rlap{/}k^{'}\gamma_{\mu}-m(\gamma^{\mu}\gamma_{\rho}\rlap{/}k^{'}\gamma_{\mu}+\gamma^{\mu}\rlap{/}k\gamma_{\rho}\gamma_{\mu})+m^{2}\gamma^{\mu}\gamma_{\rho}\gamma_{\mu}  \\
 & = -2\rlap{/}k^{'}\gamma_{\rho}\rlap{/}k  -4m(k^{'}_{\rho}+k_{\rho})-2m^{2}\gamma_{\rho}
\end{align}$$
Then we want to compute:
$$\begin{align}
 & \frac{1}{st}\text{Tr}[(-2\rlap{/}k^{'}\gamma_{\rho}\rlap{/}k  -4m(k^{'}_{\rho}+k_{\rho})-2m^{2}\gamma_{\rho})(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)] 
\end{align}$$
We find:
$$\begin{align}
\text{Tr}(-2\rlap{/}k^{'}\gamma_{\rho}\rlap{/}k(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m) ) & = -2\text{Tr}(\rlap{/}k(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)\rlap{/}k^{'}\gamma_{\rho} ) \\
 & = -2\text{Tr}(\rlap{/}k(\rlap{/}p^{'}+m)(4p\cdot k^{'}-2m\rlap{/}k^{'})) \\
 & = -2\text{Tr}(\rlap{/}k\rlap{/}p^{'}4p\cdot k^{'})-2\text{Tr}(-2m^{2}\rlap{/}k\rlap{/}k^{'}) \\
 & = -32 (k\cdot p^{'})(p\cdot k^{'})+16m^{2}(k\cdot k^{'})
\end{align}$$
$$\begin{align}
\text{Tr}(-4m(k^{'}_{\rho}+k_{\rho})(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)) & = \text{Tr}(-4m^{2}(k^{'}_{\rho}+k_{\rho})\rlap{/}p^{'}\gamma^{\rho})+\text{Tr}(-4m^{2}(k^{'}_{\rho}+k_{\rho})\gamma^{\rho}\rlap{/}p)  \\
 & = \text{Tr}(-4m^{2}\rlap{/}p^{'}(\rlap{/}k^{'}+\rlap{/}k))+\text{Tr}(-4m^{2}(\rlap{/}k^{'}+\rlap{/}k)\rlap{/}p) \\
 & = -16m^{2}(k^{'}+k)\cdot(p^{'}+p)
\end{align}$$
$$\begin{align}
\text{Tr}(-2m^{2}\gamma_{\rho}(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)) & = (-2m^{2})\text{Tr}[\gamma^{\rho}(\rlap{/}p+m)\gamma_{\rho}(\rlap{/}p^{'}+m)] \\
 & = (-2m^{2})\text{Tr}[(-2\rlap{/}p+4m)(\rlap{/}p^{'}+m)] \\
 & = (-2m^{2})[\text{Tr}(-2\rlap{/}p\rlap{/}p^{'})+Tr(4m^{2})] \\
 & = 16m^{2}p\cdot p^{'}-32m^{4}
\end{align}$$
Then:
$$\begin{align}
 & \frac{1}{st}\text{Tr}[(-2\rlap{/}k^{'}\gamma_{\rho}\rlap{/}k  -4m(k^{'}_{\rho}+k_{\rho})-2m^{2}\gamma_{\rho})(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)] \\
= & - \frac{16}{st}[2(k\cdot p^{'})(p\cdot k^{'})-m^{2}k\cdot k^{'}+m^{2}(k^{'}+k)\cdot(p^{'}+p)-m^{2}p\cdot p^{'}+2m^{4}]
\end{align}$$

Then:
$$\begin{align}
 & \frac{1}{st}\text{Tr}[(-2\rlap{/}k^{'}\gamma_{\rho}\rlap{/}k  -4m(k^{'}_{\rho}+k_{\rho})-2m^{2}\gamma_{\rho})(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)] \\
= & - \frac{16}{st}[2(k\cdot p^{'})^{2}-2m^{2}p\cdot p^{'}+2m^{2}(k\cdot p+k\cdot p^{'})+2m^{4}] 
\end{align}$$
Notice that:
$$\begin{align}
-2m^{2}p\cdot p^{'}+2m^{2}(k\cdot p+k\cdot p^{'}) & = -2m^{2}(p\cdot p^{'}-k\cdot p-k\cdot p^{'}) \\
 & = -2m^{2}(p\cdot(p^{'}-k)-k\cdot p^{'}) \\
 & = -2m^{2}(p\cdot(p-k^{'})-k\cdot p^{'}) \\
 & = -2m^{2}(p^{2}-2k\cdot p^{'}) \\
 & = -2m^{4}+4m^{2}k\cdot p^{'}
\end{align}$$
So: 
$$\begin{align}
 & \frac{1}{st}\text{Tr}[(-2\rlap{/}k^{'}\gamma_{\rho}\rlap{/}k  -4m(k^{'}_{\rho}+k_{\rho})-2m^{2}\gamma_{\rho})(\rlap{/}p^{'}+m)\gamma^{\rho}(\rlap{/}p+m)]  \\
= &  - \frac{32}{st}k\cdot p^{'}(k\cdot p^{'}+2m^{2}) 
\end{align}$$
We have:
$$\begin{align}
|\mathcal{M} |^{2} & = e^{4}\frac{32}{s^{2}}[(k\cdot p^{'})^{2}+(p\cdot p^{'})^{2}+2m^{2}p\cdot k+2m^{4}] \\
 & + e^{4}\frac{32}{t^{2}}[(p\cdot k^{'})^{2}+(p\cdot k)^{2}-2m^{2}p\cdot p^{'}+2m^{4}] \\
 & - 2e^{4}\mathrm{Re}\left[- \frac{32}{st}k\cdot p^{'}(k\cdot p^{'}+2m^{2})\right]
\end{align}$$
We add back the spin average factor, which is $\frac{1}{4}$:
$$\begin{align}
\overline{|\mathcal{M} |^{2} }& = \frac{8e^{4}}{s^{2}}[(k\cdot p^{'})^{2}+(p\cdot p^{'})^{2}+2m^{2}p\cdot k+2m^{4}] \\
 & +\frac{8e^{4}}{t^{2}}[(k\cdot p^{'})^{2}+(p\cdot k)^{2}-2m^{2}p\cdot p^{'}+2m^{4}]  \\
 & + \frac{16e^{4}}{st}(k\cdot p^{'})(k\cdot p^{'}+2m^{2})
\end{align}$$
The differential cross-section is:
$$\begin{align}
\frac{d\sigma}{d\Omega} & = \frac{e^{4}}{8\pi^{2}E^{2}_{\text{cm}}}\left[ \frac{1}{s^{2}} \left[ (k\cdot p^{'})^{2}+(p\cdot p^{'})^{2}+2m^{2}p\cdot k+2m^{4}   \right] + \frac{1}{t^{2}} \left[(k\cdot p^{'})^{2}+(p\cdot k)^{2}-2m^{2}p\cdot p^{'}+2m^{4}\right]+ \frac{2}{st}(k\cdot p^{'})(k\cdot p^{'}+2m^{2}) \right]
\end{align}$$
## (c)

We solve:
$$\begin{align}
 & u=(p-k^{'})^{2} \\
\implies & u=p^{2}+k^{'2}-2p\cdot k^{'}=2m^{2}-2k\cdot p^{'}  \\
\implies & k\cdot p^{'}= \frac{2m^{2}-u}{2}
\end{align}$$
$$\begin{align}
 & t=(p-p^{'})^{2} \\
\implies & p\cdot p^{'}= \frac{2m^{2}-t}{2}
\end{align}$$
$$\begin{align}
 & s=(p+k)^{2} \\
\implies & p\cdot k= \frac{s-2m^{2}}{2}
\end{align}$$
Then it's easy to compute:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & = \frac{2e^{4}}{s^{2}}[(2m^{2}-u)^{2}+(2m^{2}-t)^{2}+4m^{2}s] \\
 & + \frac{2e^{4}}{t^{2}}[(2m^{2}-u)^{2}+(2m^{2}-s)^{2}+4m^{2}t] \\
 & + \frac{4e^{4}}{st}(2m^{2}-u)^{}(6m^{2}-u)
\end{align}$$
We can write the Mandelstam variables in terms of $E_{\text{cm}},\ \theta$. We have:
$$\begin{align}
 u & = (p-k^{'})^{2} \\
 & = (E_{\mathbf{p}}-E_{\mathbf{k}^{'}})^{2}-|\mathbf{p}-\mathbf{k}^{'} |^{2} \\
 & = -4|\mathbf{p}|^{2} \cos ^{2} \frac{\theta}{2} \\
 & =(4m^{2}-E_{\text{cm}}^{2})\cos ^{2} \frac{\theta}{2}
\end{align}$$
$$\begin{align}
t & = (p-p^{'})^{2} \\
 & = (E_{\mathbf{p}}-E_{\mathbf{p}^{'}})^{2}-|\mathbf{p}-\mathbf{p}^{'} |^{2} \\
 & = -4|\mathbf{p}|^{2}\sin ^{2} \frac{\theta}{2} \\
 & = (4m^{2}-E^{2}_{\text{cm}})\sin ^{2} \frac{\theta}{2}
\end{align}$$
$$\begin{align}
s & = (p+k)^{2} \\
 & = E_{\text{cm}}^{2}
\end{align}$$
Then:
$$\begin{align}
 2m^{2}-u & = -2m^{2}\cos \theta+E^{2}_{\text{cm}} \cos ^{2} \frac{\theta}{2} \\
2m^{2}-t & = 2m^{2}\cos \theta+E^{2}_{\text{cm}}\sin ^{2} \frac{\theta}{2}
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & = \frac{2e^{4}}{E^{4}_{\text{cm}}}\left[ \left( -2m^{2}\cos \theta+E^{2}_{\text{cm} }\cos ^{2} \frac{\theta}{2} \right)^{2}+\left( 2m^{2}\cos \theta+E^{2}_{\text{cm}}\sin ^{2} \frac{\theta}{2} \right)^{2}+4m^{2}E^{2}_{\text{cm}} \right] \\
 & + \frac{2e^{4}}{(4m^{2}-E^{2}_{\text{cm}})^{2}\sin ^{4} \frac{\theta}{2}}\left[\left( -2m^{2}\cos \theta+E^{2}_{\text{cm} }\cos ^{2} \frac{\theta}{2} \right)^{2} +(2m^{2}-E^{2}_{\text{cm}})^{2}+4m^{2}(4m^{2}-E^{2}_{\text{cm}})\sin ^{2} \frac{\theta}{2}  \right] \\
 & + \frac{4e^{4}}{E^{2}_{\text{cm}}(4m^{2}-E^{2}_{\text{cm}})\sin ^{2} \frac{\theta}{2} }\left( -2m^{2}\cos \theta+E^{2}_{\text{cm}}\cos ^{2} \frac{\theta}{2}  \right)\left( 4m^{2}-2m^{2}\cos \theta+E^{2}_{\text{cm}}\cos ^{2} \frac{\theta}{2} \right)
\end{align}$$
Then:
$$\begin{align}
\frac{d\sigma}{d\Omega} & = \frac{e^{4}}{32\pi^{2}E^{6}_{\text{cm}}}\left[ \left( -2m^{2}\cos \theta+E^{2}_{\text{cm} }\cos ^{2} \frac{\theta}{2} \right)^{2}+\left( 2m^{2}\cos \theta+E^{2}_{\text{cm}}\sin ^{2} \frac{\theta}{2} \right)^{2}+4m^{2}E^{2}_{\text{cm}} \right] \\
 & + \frac{e^{4}}{32 \pi^{2}E^{2}_{\text{cm}}(4m^{2}-E^{2}_{\text{cm}})^{2}\sin ^{4} \frac{\theta}{2}}\left[\left( -2m^{2}\cos \theta+E^{2}_{\text{cm} }\cos ^{2} \frac{\theta}{2} \right)^{2} +(2m^{2}-E^{2}_{\text{cm}})^{2}+4m^{2}(4m^{2}-E^{2}_{\text{cm}})\sin ^{2} \frac{\theta}{2}  \right] \\
 & + \frac{e^{4}}{16\pi^{2}E^{4}_{\text{cm}}(4m^{2}-E^{2}_{\text{cm}})\sin ^{2} \frac{\theta}{2}}\left( -2m^{2}\cos \theta+E^{2}_{\text{cm}}\cos ^{2} \frac{\theta}{2}  \right)\left( 4m^{2}-2m^{2}\cos \theta+E^{2}_{\text{cm}}\cos ^{2} \frac{\theta}{2} \right)
\end{align}$$
# Problem 3
## (a)

We have:
$$\begin{align}
 & \partial_{\mu} \frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi_{A})}- \frac{\partial\mathcal{L}}{\partial \phi_{A}}= \Box \phi_{A}+m^{2}\phi_{A}+2g\phi_{C}\phi_{A}=0 \\
 & \partial_{\mu} \frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi_{B})}- \frac{\partial\mathcal{L}}{\partial \phi_{B}}= \Box \phi_{B}+m^{2}\phi_{B}+2g\phi_{C}\phi_{B}=0 \\
 &  \partial_{\mu} \frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi_{C})}- \frac{\partial\mathcal{L}}{\partial \phi_{C}}=  \Box\phi_{C} +M^{2}\phi_{C}+g\phi_{A}^{2}+g\phi_{B}^{2}=0
\end{align}$$
## (b)

Observe that:
$$\begin{align}
\frac{1}{2}(\partial(\phi_{A}+\lambda \phi_{B}))^{2}+ \frac{1}{2}(\partial(\phi_{B}-\lambda \phi_{A}))^{2} & = \frac{1}{2}(\partial \phi_{A}+\lambda \partial \phi_{B})^{2}+ \frac{1}{2}(\partial \phi_{B}-\lambda \partial \phi_{A})^{2} \\
 & = \frac{1}{2}(\partial \phi_{A})^{2}+\lambda \partial \phi_{A}\cdot \partial \phi_{B} + \frac{1}{2}(\partial \phi_{B})^{2}-\lambda \partial \phi_{B} \cdot \partial \phi_{A} \\
 & = \frac{1}{2}(\partial \phi_{A})^{2}+ \frac{1}{2}(\partial \phi_{B})^{2}
\end{align}$$
And also:
$$\begin{align}
(\phi_{A}+\lambda \phi_{B})^{2}+(\phi_{B}-\lambda \phi_{A})^{2} & = \phi_{A}^{2}+2\lambda \phi_{A}\phi_{B}+\phi_{B}^{2}-2\lambda \phi_{A}\phi_{B} \\
 & = \phi_{A}^{2}+\phi_{B}^{2}
\end{align}$$
Therefore after make the infinitesimal transformation, the lagrangian is unchanged.

For the $SO(2)$ infinitesimal transformation, obviously we have:
$$\begin{align}
\begin{pmatrix}
\phi_{A} \\
\phi_{B} \\
\phi_{C}
\end{pmatrix} \rightarrow \begin{pmatrix}
1 & \lambda & 0 \\
-\lambda & 1 & 0 \\
0 & 0 & 1
\end{pmatrix} \begin{pmatrix}
\phi_{A} \\
\phi_{B} \\
\phi_{C}
\end{pmatrix}
\end{align}$$
Obviously, this corresponds to a finite transformation:
$$\begin{align}
\begin{pmatrix}
\phi_{A} \\
\phi_{B} \\
\phi_{C}
\end{pmatrix}_{\lambda}=\begin{pmatrix}
\cos \lambda & \sin \lambda & 0 \\
-\sin \lambda & \cos \lambda & 0 \\
0 & 0 & 1
\end{pmatrix} \begin{pmatrix}
\phi_{A} \\
\phi_{B} \\
\phi_{C}
\end{pmatrix}_{0}
\end{align}$$
## (c)

We compute:
$$\begin{align}
\frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi_{A})}\delta \phi_{A} & = \lambda \phi_{B}\partial^{\mu}\phi_{A}
\end{align}$$
$$\frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi_{B})}\delta \phi_{B}=-\lambda \phi_{A}\partial^{\mu}\phi_{B}$$
We know that $\mathcal{J}^{\mu}=0$ since the lagrangian is not changing. So:
$$\begin{align}
j^{\mu} & = \phi_{B}\partial^{\mu}\phi_{A}-\phi_{A}\partial^{\mu}\phi_{B}
\end{align}$$
Then we compute:
$$\begin{align}
\partial_{\mu}j^{\mu} & = \partial \phi_{B}\cdot \partial \phi_{A}+\phi_{B}\Box \phi_{A}-\partial \phi_{A}\cdot \partial \phi_{B}-\phi_{A}\Box\phi_{B} \\
 & = \phi_{B}(-m^{2}\phi_{A}-2g\phi_{C}\phi_{A})-\phi_{A}(-m^{2}\phi_{B}-2g\phi_{C}\phi_{B}) \\
 & = 0
\end{align}$$
So the Noether current is indeed conserved. 
## (d)

We know that there are two vertices corresponding to $\phi_{C}\phi_{A}^{2}$ and $\phi_{C}\phi_{B}^{2}$. In $\phi_{C}\phi_{A}^{2}$, we can permute $\phi_{A}$ to get a factor of $2$. This is the same for $\phi_{C}\phi_{B}^{2}$.  So each vertex carries $-2ig$. The vertices are:
![[5bb271d31fb3e1224c802e95c25d39cd.jpg|centering|400]]
The propagators are just Feynman propagators.
## (e)

Clearly, for the $AA\rightarrow AA$ scattering, we have s,t,u channels. We add their amplitudes:
$$\begin{align}
i \mathcal{M} & = (-2ig)^{2}\left[  \frac{i}{(p+k)^{2}-M^{2}}+ \frac{i}{(p-p^{'})^{2}-M^{2}}+ \frac{i}{(k-p^{'})^{2}-M^{2}} \right] \\
 & = (-2ig)^{2}\left[  \frac{i}{s-M^{2}}+ \frac{i}{t-M^{2}}+ \frac{i}{u-M^{2}} \right]
\end{align}$$
In the limit of $M\rightarrow \infty$, we write:
$$\begin{align}
i\mathcal{M} & = i \frac{12g^{2}}{M^{2}}
\end{align}$$
For the $BB\rightarrow BB$ scattering, we also have the s,t,u channels. The amplitude is:
$$\begin{align}
i \mathcal{M} & = (-2ig)^{2}\left[  \frac{i}{(p+k)^{2}-M^{2}}+ \frac{i}{(p-p^{'})^{2}-M^{2}}+ \frac{i}{(k-p^{'})^{2}-M^{2}} \right] \\
 & = (-2ig)^{2}\left[  \frac{i}{s-M^{2}}+ \frac{i}{t-M^{2}}+ \frac{i}{u-M^{2}} \right]
\end{align}$$
In the limit of $M\rightarrow \infty$, we write:
$$i\mathcal{M}=i \frac{12g^{2}}{M^{2}}$$
For the $BB\rightarrow AA$ scattering, we only have the s channel:
$$\begin{align}
i\mathcal{M} & = (-2ig)^{2} \frac{i}{(p+k)^{2}-M^{2}}=(-2ig)^{2} \frac{i}{s-M^{2}}
\end{align}$$
In the limit of $M\rightarrow \infty$, we write:
$$i\mathcal{M}= i \frac{4g^{2}}{M^{2}}$$
For the $AB\rightarrow AB$ scattering, we only have the t channel:
$$i\mathcal{M}=(-2ig)^{2} \frac{i}{(p-p^{'})^{2}-M^{2}}=(-2ig)^{2} \frac{i}{t-M^{2}}$$
In the limit of $M\rightarrow \infty$, we write:
$$i\mathcal{M}= i \frac{4g^{2}}{M^{2}}$$
## (f)

The vertex of $\phi_{A}^{4}$ carries a factor of $24i \lambda_{A}$. The vertex of $\phi_{B}^{4}$ carries a factor of $24 i \lambda_{B}$. The vertex of $\phi_{A}^{2}\phi_{B}^{2}$ carries a factor of $\lambda i\cdot 2! \cdot 2! = 4\lambda i$. 

Then in the effective theory, the lowest order $AA\rightarrow AA$ process is just:
$$\begin{align}
i\mathcal{M} & = 24 i \lambda_{A}
\end{align}$$
The $BB\rightarrow BB$ process is just:
$$i\mathcal{M}=24 i \lambda_{B}$$
The $BB\rightarrow AA$ process is just:
$$i\mathcal{M}= 4\lambda i$$
The $AB\rightarrow AB$ process is just:
$$i\mathcal{M}=4 \lambda i$$
Then we must have:
$$\begin{align}
 & \frac{12g^{2}}{M^{2}}=24\lambda_{A}\implies \lambda_{A}=\frac{g^{2}}{2M^{2}} \\
 & \frac{12g^{2}}{M^{2}}=24 \lambda_{B} \implies \lambda_{B}= \frac{g^{2}}{2M^{2}} \\
 & \frac{4g^{2}}{M^{2}}=4 \lambda \implies \lambda= \frac{g^{2}}{M^{2}}
\end{align}$$
Know that $[\phi]=M^{}$, $[\mathcal{L}]=M^{4}$. So$[g]=M^{1}$. Then $\left[  \frac{g^{2}}{M^{2}}  \right]=M^{0}$. Know that we must have $[\lambda_{A}]=[\lambda_{B}]=[\lambda]=M^{0}$. This is consistent with the our dimensional analysis. 

We calculate:
$$\begin{align}
\phi_{A}^{4}+\phi_{B}^{4} & \rightarrow (\phi_{A}+\lambda \phi_{B})^{4}+(\phi_{B}-\lambda \phi_{A})^{4} \\
 & = (\phi_{A}^{2}+2\lambda \phi_{A}\phi_{B})^{2}+(\phi_{B}^{2}-2\lambda \phi_{A}\phi_{B})^{2} \\
 & = \phi_{A}^{4}+\phi_{B}^{4}+4\lambda \phi_{A}^{3}\phi_{B}-4\lambda \phi_{B}^{3}\phi_{A}
\end{align}$$
And:
$$\begin{align}
\phi_{A}^{2}\phi_{B}^{2} & \rightarrow  (\phi_{A}+\lambda \phi_{B})^{2}(\phi_{B}-\lambda \phi_{A})^{2} \\
 & = (\phi_{A}^{2}+2\lambda \phi_{A}\phi_{B})(\phi_{B}^{2}-2\lambda \phi_{A}\phi_{B}) \\
 & = \phi_{A}^{2}\phi_{B}^{2}+2\lambda \phi_{A}\phi_{B}^{3}-2\lambda \phi_{A}^{3}\phi_{B}
\end{align}$$
So:
$$\begin{align}
\lambda_{A}\phi_{A}^{4}+\lambda_{B}\phi_{B}^{4}+\lambda \phi_{A}^{2}\phi_{B}^{2} & \rightarrow \lambda_{A}\phi_{A}^{4}+\lambda_{B}\phi_{B}^{4}+\lambda \phi_{A}^{2}\phi_{B}^{2} + \frac{g^{2}}{2M^{2}}(4\lambda\phi_{A}^{3}\phi_{B}-4\lambda \phi_{B}^{3}\phi_{A})+\frac{g^{2}}{M^{2}}(2\lambda \phi_{A}\phi_{B}^{3}-2\lambda \phi_{A}^{3}\phi_{B}) \\
 & = \lambda_{A}\phi_{A}^{4}+\lambda_{B}\phi_{B}^{4}+\lambda \phi_{A}^{2}\phi_{B}^{2}
\end{align}$$
Then $\mathcal{L}_{\text{eff}}$ preserves the $SO(2)$ symmetry.

