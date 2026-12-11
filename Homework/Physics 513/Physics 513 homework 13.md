# Problem 1
## (a)

The lagrangian is:
$$\begin{align}
\mathcal{L} & = - \frac{1}{4}F_{\mu \nu}F^{\mu \nu}+J_{\mu}A^{\mu} \\
 & = - \frac{1}{4}(\partial_{\mu}A_{\nu}-\partial_{\nu}A_{\mu})(\partial^{\mu}A^{\nu}-\partial^{\nu}A^{\mu})+J_{\mu}A^{\mu}
\end{align}$$
We have:
$$\begin{align}
\frac{\partial\mathcal{L}}{\partial(\partial_{\rho}A_{\sigma})} & = - \frac{1}{2}(\delta_{\rho \mu}\delta_{\nu \sigma}-\delta_{\nu \rho}\delta_{\mu \sigma})(\partial^{\mu}A^{\nu}-\partial^{\nu}A^{\mu}) \\
 & = - \frac{1}{2}(\partial^{\rho }A^{\sigma}- \partial^{\sigma}A^{\rho})+ \frac{1}{2}(\partial^{\sigma}A^{\rho}-\partial^{\rho}A^{\sigma} ) \\
 & = \partial^{\sigma}A^{\rho}-\partial^{\rho}A^{\sigma} \\
 & = F^{\sigma \rho}
\end{align}$$
And also:
$$\begin{align}
\frac{\partial\mathcal{L}}{\partial A_{\sigma} }=J^{\sigma}
\end{align}$$
So the equation of motion is:
$$\begin{align}
 & \partial_{\rho}F^{\sigma \rho}-J^{\sigma}=0 \\
\implies & (\partial^{2})_{\mu \nu}A^{\nu}=J_{\mu},\ (\partial^{2})_{\mu \nu}=\partial_{\mu}\partial_{\nu}-\partial^{2}g_{\mu \nu}
\end{align}$$
## (b)

We have:
$$\begin{align}
F_{\mu \nu} & = \partial_{\mu}A_{\nu}-\partial_{\nu}A_{\mu} \\
 & \rightarrow \partial_{\mu}(A_{\nu}+ \partial_{\nu}\alpha)-\partial_{\nu}(A_{\mu}+\partial_{\mu}\alpha) \\
 & = F_{\mu \nu}
\end{align}$$
So the EM field is unchanged. Then:
$$\begin{align}
S & \rightarrow \int d^{4}x\left( - \frac{1}{4}F_{\mu \nu}F^{\mu \nu}+J_{\mu}(A^{\mu}+\partial^{\mu}\alpha) \right) \\
 & = \int d^{4}x\left( - \frac{1}{4}F_{\mu \nu}F^{\mu \nu}+J_{\mu}A^{\mu} \right)+ \int d^{4}x \partial^{\mu}(J_{\mu}\alpha)
\end{align}$$
Since the second term is just a surface term, and it must vanish, we then conclude that $S$ is unchanged.
## (c)

Consider the Fourier transformation $D_{F}^{\nu \lambda}= \int \frac{d^{4}p}{(2\pi)^{4}}\tilde{D}^{\nu \lambda}_{F}e^{-ip\cdot(x-y)}$. Then we have:
$$\begin{align}
 & (\partial_{\mu}\partial_{\nu}-\partial^{2}g_{\mu \nu} )D_{F}^{\nu \lambda}=-i\delta(x-y)\delta^{\lambda}_{\mu} \\
\implies & (p_{\mu}p_{\nu}-p^{2}g_{\mu \nu}) \tilde{D}^{\nu \lambda}_{F}=-i\delta^{\lambda}_{\mu} \\
\implies & i(p_{\mu}p_{\nu}-p^{2}g_{\mu \nu})\tilde{D}^{\nu \lambda}_{F}=\delta^{\lambda}_{\mu}
\end{align}$$
Then clearly:
$$\begin{align}
\tilde{D}^{-1}_{F \mu \nu}=i(p_{\mu}p_{\nu}-p^{2}g_{\mu \nu})
\end{align}$$
## (d)

Clearly, we observe:
$$\begin{align}
(p_{\mu}p_{\nu}-p^{2}g_{\mu \nu})p^{\nu} & = p_{\mu}p^{2}-p^{2}p_{\mu} \\
 & = 0
\end{align}$$
So $D^{-1}_{F\mu \nu} p^{\nu}=0$. 
## (e)

We differentiate:
$$\begin{align}
\frac{\partial\mathcal{L}}{\partial(\partial_{\rho}A_{\sigma})} & = F^{\sigma \rho}- \frac{1}{\xi} \frac{\partial(\partial_{\mu}A^{\nu})}{\partial(\partial_{\rho}A_{\sigma})} \\
 & = F^{\sigma \rho}- \frac{1}{\xi}\partial_{\mu}A^{\mu}g^{\rho \sigma}
\end{align}$$
Then the equation of motion becomes:
$$\begin{align}
 & \partial_{\rho}\left( F^{\sigma \rho}- \frac{1}{\xi}\partial_{\mu}A^{\mu}g^{\rho \sigma} \right)- J^{\sigma}=0 \\
\implies & \partial_{\rho}\left( F_{\sigma}{}^{\rho}- \frac{1}{\xi}\partial_{\mu}A^{\mu}\delta^{\rho}_{\sigma} \right)=J_{\sigma}
\end{align}$$
The left hand side is simply:
$$\begin{align}
\partial_{\rho}\left( g_{\sigma \nu}(\partial^{\nu}A^{\rho}-\partial^{\rho}A^{\nu})- \frac{1}{\xi}\partial_{\mu}A^{\mu}\delta^{\rho}_{\sigma} \right) & =  \partial_{\rho}(g_{\sigma \nu}\partial^{\nu}\delta^{\rho}_{\alpha}- g_{\sigma \nu}\partial^{\rho}\delta^{\nu}_{\alpha})A^{\alpha} - \frac{1}{\xi} \partial_{\sigma}\partial_{\mu}\delta^{\mu}_{\alpha}A^{\alpha} \\
 & = \partial_{\alpha}(g_{\sigma \nu}\partial^{\nu})A^{\alpha}- g_{\sigma \nu}\partial^{2}\delta^{\nu}_{\alpha}A^{\alpha}- \frac{1}{\xi}\partial_{\sigma}\partial_{\alpha}A^{\alpha} \\
 & = \left( \partial_{\alpha}\partial_{\sigma}- g_{\sigma \alpha}\partial^{2}- \frac{1}{\xi}\partial_{\sigma}\partial_{\alpha} \right) A^{\alpha} \\
 & = \left[ \left(  1- \frac{1}{\xi} \right) \partial_{\sigma}\partial_{\alpha}-g_{\sigma \alpha}\partial^{2} \right] A^{\alpha }
\end{align}$$
So:
$$\begin{align}
(\partial^{2})_{\mu \nu} & = \left( 1- \frac{1}{\xi} \right)\partial_{\mu}\partial_{\nu}-g_{\mu \nu}\partial^{2}
\end{align}$$
## (f)

Obviously, we just need to replace the factor in front of the $p_{\mu}p_{\nu}$ to $1\leadsto 1- \frac{1}{\xi}$. So the equation is:
$$\begin{align}
\left[ \left( 1- \frac{1}{\xi} \right)p_{\mu}p_{\nu}-p^{2} g_{\mu \nu}\right]\tilde{D}^{\nu \lambda}_{F}=-i\delta^{\lambda}_{\mu}
\end{align}$$
So clearly, the inverse is:
$$\begin{align}
\tilde{D}^{-1}_{F\mu \nu} & = i\left( 1- \frac{1}{\xi} \right)p_{\mu }p_{\nu}-ip^{2}g_{\mu \nu}
\end{align}$$
## (g)

We have:
$$\begin{align}
(\tilde{D}^{-1}_{F})^{\mu}{}_{\nu} & = i\left( 1- \frac{1}{\xi} \right)p^{\mu}p_{\nu}-ip^{2}\delta^{\mu}_{\nu} \\
 & = i\left( 1-\frac{1}{\xi}  \right)p^{2} \frac{p^{\mu}p_{\nu}}{p^{2}}-ip^{2}\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right)- ip^{2} \cdot \frac{p^{\mu}p_{\nu}}{p^{2}} \\
 & = - \frac{i}{\xi} p^{2} \frac{p^{\mu}p_{\nu}}{p^{2}}-ip^{2}\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right)
\end{align}$$
Observe that:
$$\begin{align}
\frac{p^{\rho}p_{\nu}}{p^{2}} \frac{p^{\nu}p_{\sigma}}{p^{2}} & = \frac{p^{\rho}p_{\sigma}}{p^{2}} \\
\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right)\left( \delta^{\nu}_{\sigma}- \frac{p^{\nu}p_{\sigma}}{p^{2}} \right) & = \delta^{\mu}_{\sigma}- \frac{p^{\mu}p_{\sigma}}{p^{2}}- \frac{p^{\mu}p_{\sigma}}{p^{2}}+ \frac{p^{\mu}p_{\sigma}}{p^{2}} \\
 & = \delta^{\mu}_{\sigma}- \frac{p^{\mu}p_{\sigma}}{p^{2}} \\
\frac{p^{\mu}p_{\nu}}{p^{2}}\left( \delta^{\nu}_{\sigma}- \frac{p^{\nu}p_{\sigma}}{p^{2}} \right) & = \frac{p^{\mu}p_{\sigma}}{p^{2}}- \frac{p^{\mu}p_{\sigma }}{p^{2}}=0
\end{align}$$
So $\frac{p^{\mu}p_{\nu}}{p^{2}}, \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}}$ are projection operators. So:
$$\begin{align}
(\tilde{D}_{F})^{\mu}{}_{\nu} & = - \frac{\xi}{ip^{2}} \frac{p^{\mu}p_{\nu}}{p^{2}}- \frac{1}{ip^{2}}\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right) \\ & = i(\xi-1) \frac{p^{\mu}p_{\nu}}{p^{4}}+ \frac{i}{p^{2}}\delta^{\mu}_{\nu} \\
\implies \tilde{D}^{\mu \nu}_{F} & = i(\xi-1) \frac{p^{\mu}p^{\nu}}{p^{4}}+ \frac{i}{p^{2}}g^{\mu \nu}
\end{align}$$
# Problem 2
## (a)

The interaction term is $\bar{\psi}_{e} \gamma^{\nu}\psi_{e}A_{\nu}+ \bar{\psi}_{\mu}\gamma^{\nu}\psi_{\mu}A_{\nu}$. Then in the lowest order, we need to consider an electron vertex and a muon vertex. It's not possible that there are two electron vertices or two muon vertices, because we require the incoming and outgoing particles to be one electron and one muon.

Obviously, we can only have the t. Let the incoming momenta be $p,k$ and the outgoing momenta be $p^{'},k^{'}$, for $e^{-},\mu^{-}$. Then:
$$\begin{align}
i\mathcal{M} & = (-ie)^{2} \bar{u}(p^{'})\gamma^{\mu}u(p) \frac{-ig_{\mu \nu}}{t} \bar{u}(k^{'})\gamma^{\nu}u(k)
\end{align}$$
We compute:
$$\begin{align}
\frac{1}{4}\sum_{\text{spins}} |\mathcal{M} |^{2} & = \frac{e^{4}}{4t^{2}}g_{\mu \nu}g_{\rho \sigma}\sum_{\text{spins}}\bar{u}^{s}\gamma^{\mu} u ^{s ^{'}} \bar{u}^{r}\gamma^{\nu}u^{r ^{'}} \bar{u}^{s ^{'}}\gamma^{\rho}u^{s} \bar{u}^{r ^{'}} \gamma^{\sigma}u^{r} \\
 & =  \frac{e^{4}}{4t^{2}}g_{\mu \nu}g_{\rho \sigma} \sum (\bar{u}^{s})_{a}(\gamma^{\mu})_{ab}(u^{s ^{'}})_{b} (\bar{u}^{r})_{c}(\gamma^{\nu})_{cd} (u^{r ^{'}})_{d}(\bar{u}^{s ^{'}})_{e} (\gamma^{\rho})_{ef}(u^{s})_{f}(\bar{u}^{r ^{'}})_{g}(\gamma^{\sigma}_{gh})(u^{r})_{h} \\
 & = \frac{e^{4}}{4t^{2}}g_{\mu \nu}g_{\rho \sigma} \text{Tr}(\gamma^{\mu}(\rlap{/}p^{'}+m_{e})\gamma^{\rho}(\rlap{/}p+m_{e}))\text{Tr}(\gamma^{\nu}(\rlap{/}k^{'}+m_{\mu})\gamma^{\sigma}(\rlap{/}k+m_{\mu})) \\
 
\end{align}$$
We compute:
$$\begin{align}
\text{Tr}(\gamma^{\mu}(\rlap{/}p^{'}+m_{e})\gamma^{\rho}(\rlap{/}p+m_{e})) & = \text{Tr}(\gamma^{\mu}\rlap{/}p^{'}\gamma^{\rho}\rlap{/}p)+\text{Tr}(\gamma^{\mu}\gamma^{\rho})m^{2} \\
 & = p^{'}_{\alpha}p_{\beta}\text{Tr}(\gamma^{\mu}\gamma^{\alpha}\gamma^{\rho}\gamma^{\beta})+m^{2} 4g^{\mu \rho} \\
 & = 4 p^{'}_{\alpha}p_{\beta}(g^{\mu \alpha}g^{\rho \beta}-g^{\mu \rho}g^{\alpha \beta}+g^{\alpha \rho}g^{\mu \beta})+m^{2}4 g^{\mu \rho} \\
 & = 4(p^{'\mu}p^{\rho}+(m^{2}-p^{'}\cdot p)g^{\mu \rho}+p^{'\rho}p^{\mu})
\end{align}$$
Similarly, we know:
$$\begin{align}
\text{Tr}(\gamma^{\nu}(\rlap{/}k^{'}+m_{\mu})\gamma^{\sigma}(\rlap{/}k+m_{\mu})) & = 4(k^{'\nu}k^{\sigma}+(m^{2}-k^{'\cdot }k)g^{\nu \sigma}+k^{'\sigma }k^{\nu})
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & = \frac{e^{4}}{4t^{2}} \cdot 16 (p^{'}_{\nu}p_{\sigma}+(m^{2}-p^{'}\cdot p)g_{\rho \sigma}+p^{'}_{\sigma}p_{\nu})(k^{'\nu}k^{\sigma}+(m^{2}-k^{'}\cdot k)g^{\nu \sigma}+k^{'\sigma}k^{\nu}) \\
 & = \frac{e^{4}}{4t^{2}}\cdot{1}6 [(p^{'}\cdot k^{'})(p\cdot k)+(m^{2}-k^{'}\cdot k)p^{'}\cdot p+(p^{'}\cdot k)(p\cdot k^{'})+(m^{2}-p^{'}\cdot p )k^{'}\cdot k+(m^{2}-p^{'}\cdot p)(m^{2}-k^{'}\cdot k)4 \\
 & +(m^{2}-p^{'}\cdot p)k^{'}\cdot k+(p^{'}\cdot k)(k^{'}\cdot p)+(m^{2}-k^{'}\cdot k)p^{'}\cdot p+(p^{'}\cdot k^{'})(p\cdot k)] \\
 &   =  \frac{e^{4}}{4 t^{2} } \cdot 16 [2(p^{'}\cdot k^{'})(p\cdot k)+2(p^{'}\cdot k)(p\cdot k^{'})+2(m^{2}-k^{'}\cdot k)p^{'}\cdot p+2(m^{2}-p^{'}\cdot p)k^{'}\cdot k+m^{2}(m^{2}-k^{'}\cdot k)4-p^{'}\cdot p(m^{2}-k^{'}\cdot k)4] \\
 & = \frac{e^{4}}{4t^{2}}\cdot 16[2(p^{'}\cdot k^{'})(p\cdot k)+2(p^{'}\cdot k)(p\cdot k^{'})-2m^{2}p^{'}\cdot p-2m^{2}k^{'}\cdot k+4m^{4}] \\
 & = \frac{8e^{4}}{t^{2}}[(p^{'}\cdot k^{'})(p\cdot k)+(p^{'}\cdot k)(p\cdot k^{'})-m^{2}p^{'}\cdot p-m^{2}k^{'}\cdot k+2m^{4}] \\
 & = \frac{8e ^{4}}{t^{2}}[(p^{'}\cdot k^{'})(p\cdot k)+(p^{'}\cdot k)(p\cdot k^{'})-m^{2}_{\mu}p^{'}\cdot p-m^{2}_{e}k^{'}\cdot k+2m^{2}_{e}m^{2}_{\mu}]
\end{align}$$
Here in the last step I restore the masses. 
## (b)

We first approximate. Say $m_{\mu}$ is much larger than $E_{\mathbf{p}},\ |\mathbf{p}|,\ |\mathbf{p}^{'}|$. Denote $E_{\mathbf{p}}=E$. Since $|\mathcal{M}|^{2}$ is invariant, we can choose any frame. Choose the frame such that $\mathbf{k}=0$. Then:
$$\begin{align}
p\cdot k & = E_{\mathbf{p}}E_{\mathbf{k}}-\mathbf{p}\cdot \mathbf{k} \\
 & = E_{\mathbf{p}}E_{\mathbf{k}} \\
 & = E m_{\mu}
\end{align}$$
$$\begin{align}
p^{'}\cdot k & = E_{\mathbf{p}^{'}}E_{\mathbf{k}}-\mathbf{p}^{'} \cdot \mathbf{k} \\
 & = (E_{\mathbf{p}}+E_{\mathbf{k}}-E_{\mathbf{k}^{'}})m_{\mu} \\
 & = ( E+m_{\mu}-\sqrt{ m_{\mu}^{2}+|\mathbf{k}^{'}|^{2} } )m_{\mu} \\
 & = (E+m_{\mu}-\sqrt{ m^{2}_{\mu}+|\mathbf{p}-\mathbf{p}^{'}|^{2} })m_{\mu} \\
 & \approx \left( E+m_{\mu}-m_{\mu}\left( 1+ \frac{|\mathbf{p}-\mathbf{p}^{'}|^{2}}{2m_{\mu}^{2}} \right) \right)m_{\mu} \\
 & \approx E m_{\mu}
\end{align}$$
where we throw away any second-order small term. Similarly:
$$\begin{align}
p\cdot k^{'} & = E_{\mathbf{p}}E_{\mathbf{k}^{'}}-\mathbf{p}\cdot \mathbf{k}^{'}  \\
 & = E \sqrt{ m_{\mu}^{2}+|\mathbf{p}-\mathbf{p}^{'}|^{2} } -\mathbf{p}\cdot(\mathbf{p}-\mathbf{p}^{'}) \\
 & \approx Em_{\mu}
\end{align}$$
$$\begin{align}
p^{'}\cdot k^{'} & = E_{\mathbf{p}^{'}}E_{\mathbf{k}^{'}}-\mathbf{p}^{'}\cdot \mathbf{k}^{'} \\
 & = (E+m_{\mu}-\sqrt{ m_{\mu}^{2}+|\mathbf{p}-\mathbf{p}^{'}|^{2} })\sqrt{ m_{\mu}^{2}+|\mathbf{p}-\mathbf{p}^{'}|^{2} }-\mathbf{p}^{'}\cdot(\mathbf{p}-\mathbf{p}^{'}) \\
 & \approx Em_{\mu}
\end{align}$$
$$\begin{align}
m_{\mu}^{2}p^{'}\cdot p & = m_{\mu}^{2}(E_{\mathbf{p}^{'}}E_{\mathbf{p}}-\mathbf{p}^{'}\cdot \mathbf{p}) \\
 & = m_{\mu}^{2}( E(E+m_{\mu}-\sqrt{ m_{\mu}^{2}+|\mathbf{p}-\mathbf{p}^{'}|^{2} }) -\mathbf{p}\cdot \mathbf{p}^{'} ) \\
 & \approx m_{\mu}^{2}\left( E\left( E- \frac{|\mathbf{p}-\mathbf{p}^{'}|^{2}}{m_{\mu}} \right)-\mathbf{p}\cdot \mathbf{p}^{'} \right) \\
 & \approx m_{\mu}^{2}E^{2}-m_{\mu}^{2}\mathbf{p}\cdot \mathbf{p}^{'}
\end{align}$$
$$\begin{align}
m_{e}^{2}\mathbf{k}^{'}\cdot \mathbf{k} & = m_{e}^{2}(E_{\mathbf{k}^{'}}E_{\mathbf{k}}-\mathbf{k}^{'}\cdot \mathbf{k}) \\
 & = m_{e}^{2}(\sqrt{ m_{\mu}^{2}+|\mathbf{p}-\mathbf{p}^{'}|^{2} }m_{\mu} ) \\
 & \approx m_{e}^{2}\left( m_{\mu}^{2}\left( 1+ \frac{|\mathbf{p}-\mathbf{p}^{'}|^{2}}{2m_{\mu}^{2}} \right) \right) \\
 &  \approx m_{e}^{2}m_{\mu}^{2}
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & \approx \frac{8e^{4}}{t^{2}}[E^{2}m_{\mu}^{2}+E^{2}m_{\mu}^{2}-m_{\mu}^{2}E^{2}+m_{\mu}^{2}\mathbf{p}\cdot \mathbf{p}^{'}-m_{e}^{2}m_{\mu}^{2}+2m_{e}^{2}m_{\mu}^{2} ] \\
 & = \frac{8e^{4}}{t^{2}}[E^{2}m_{\mu}^{2}+m_{\mu}^{2}\mathbf{p}\cdot \mathbf{p}^{'}+m_{e}^{2}m_{\mu}^{2}]
\end{align}$$
Next:
$$\begin{align}
\mathbf{p}\cdot \mathbf{p}^{'} & = |\mathbf{p}||\mathbf{p}^{'} |\cos \theta \\
 & = |\mathbf{p}|\sqrt{ E_{\mathbf{p}^{'}}-m_{\mu}^{2} }\cos \theta \\
 & = |\mathbf{p}|\sqrt{ E+m_{\mu}-\sqrt{ m_{\mu}^{2}+|\mathbf{p}-\mathbf{p}^{'}|^{2} } -m_{\mu}^{2} }\cos \theta \\
 & \approx |\mathbf{p}| \sqrt{ E- \frac{|\mathbf{p}-\mathbf{p}^{'}|^{2}}{2m_{\mu}}-m_{\mu}^{2} }\cos \theta \\
 & \approx |\mathbf{p}|\sqrt{ E-m_{\mu}^{2} }\cos \theta \\
 & = |\mathbf{p}|^{2} \cos \theta \\
 & \approx |\mathbf{p}|^{2}\left( 1 - 2 \sin ^{2} \frac{\theta}{2} \right)
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & \approx \frac{8e^{4}}{t^{2}}m_{\mu}^{2}\left[ E^{2}+ |\mathbf{p}|^{2}\left( 1 - 2 \sin ^{2} \frac{\theta}{2} \right)+m_{e^{}}^{2} \right] \\
 & = \frac{8e^{4}}{t^{2}}m^{2}_{\mu}\left[ E^{2}+|\mathbf{p}|^{2}\left( 1- 2 \sin ^{2} \frac{\theta}{2} \right)+E^{2}-|\mathbf{p}|^{2} \right] \\
 & = \frac{16e^{4}}{t^{2}}m_{\mu}^{2}\left[ E^{2}-|\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2} \right]
\end{align}$$
We further approximate:
$$\begin{align}
t & = (p-p^{'})^{2} \\
 & =(E_{\mathbf{p}}-E_{\mathbf{p}^{'}})^{2}- |\mathbf{p}-\mathbf{p}^{'} |^{2} \\
 & \approx \left( E-\left( E- \frac{|\mathbf{p}-\mathbf{p}^{'}|^{2}}{2m_{\mu}} \right) \right)^{2}-|\mathbf{p}-\mathbf{p}^{'} |^{2} \\
 &  \approx -|\mathbf{p}-\mathbf{p}^{ '}|^{2} \\

\end{align}$$
From the approximation of $\mathbf{p}\cdot \mathbf{p}^{'}$, we can easily see that $|\mathbf{p}^{'}|\approx |\mathbf{p}|$. So:
$$\begin{align}
t & \approx -4|\mathbf{p}|^{2}\sin ^{2 } \frac{\theta}{2}
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}}\approx \frac{e^{4}}{|\mathbf{p}|^{4}\sin ^{4} \frac{\theta}{2}}m_{\mu}^{2}\left[ E^{2}-|\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2} \right]
\end{align}$$
## (c)

