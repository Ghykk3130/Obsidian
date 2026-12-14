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
\implies & (-p_{\mu}p_{\nu}+p^{2}g_{\mu \nu}) \tilde{D}^{\nu \lambda}_{F}=-i\delta^{\lambda}_{\mu} \\
\implies & i(-p_{\mu}p_{\nu}+p^{2}g_{\mu \nu})\tilde{D}^{\nu \lambda}_{F}=\delta^{\lambda}_{\mu}
\end{align}$$
Then clearly:
$$\begin{align}
\tilde{D}^{-1}_{F \mu \nu}=i(p^{2}g_{\mu \nu}-p_{\mu}p_{\nu})
\end{align}$$
## (d)

Clearly, we observe:
$$\begin{align}
(p^{2}g_{\mu \nu}-p_{\mu}p_{\nu})p^{\nu} & = p^{2}p_{\mu}-p_{\mu}p^{2} \\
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
\left[ -\left( 1- \frac{1}{\xi} \right)p_{\mu}p_{\nu}+p^{2} g_{\mu \nu}\right]\tilde{D}^{\nu \lambda}_{F}=-i\delta^{\lambda}_{\mu}
\end{align}$$
So clearly, the inverse is:
$$\begin{align}
\tilde{D}^{-1}_{F\mu \nu} & = i\left(  \frac{1}{\xi}-1 \right)p_{\mu }p_{\nu}+ip^{2}g_{\mu \nu}
\end{align}$$
## (g)

We have:
$$\begin{align}
(\tilde{D}^{-1}_{F})^{\mu}{}_{\nu} & = i\left( \frac{1}{\xi}-1 \right)p^{\mu}p_{\nu}+ip^{2}\delta^{\mu}_{\nu} \\
 & = i\left( \frac{1}{\xi}-1 \right)p^{2} \frac{p^{\mu}p_{\nu}}{p^{2}}+ip^{2}\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right)+ ip^{2} \cdot \frac{p^{\mu}p_{\nu}}{p^{2}} \\
 & = \frac{i}{\xi} p^{2} \frac{p^{\mu}p_{\nu}}{p^{2}}+ip^{2}\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right)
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
(\tilde{D}_{F})^{\mu}{}_{\nu} & = \frac{\xi}{ip^{2}} \frac{p^{\mu}p_{\nu}}{p^{2}}+ \frac{1}{ip^{2}}\left( \delta^{\mu}_{\nu}- \frac{p^{\mu}p_{\nu}}{p^{2}} \right) \\ & = -i(\xi-1) \frac{p^{\mu}p_{\nu}}{p^{4}}- \frac{i}{p^{2}}\delta^{\mu}_{\nu} \\
\implies \tilde{D}^{\mu \nu}_{F} & = \frac{-i}{p^{2}}\left[ g^{\mu \nu}-(1-\xi)\frac{p^{\mu}p^{\nu}}{p^{2}} \right]
\end{align}$$
In Feynman gauge ($\xi=1$), this reduces to $\tilde{D}^{\mu \nu}_{F} = \frac{-ig^{\mu \nu}}{p^{2}}$, which is the standard QED photon propagator.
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

Since $|\mathcal{M}|^{2}$ is invariant, we can choose any frame. We choose the COM frame for the ease of calculation. 

We first approximate. Say $m_{\mu}$ is much larger than $E_{\mathbf{p}},|\mathbf{p}|$ . Denote $E_{\mathbf{p}}=E$. We ignore the second-order small terms. Then we have:
$$\begin{align}
p^{'}\cdot k^{'} & = E_{\mathbf{p}^{'}}E_{\mathbf{k}^{'}}-\mathbf{p}^{'}\cdot \mathbf{k}^{'} \\
 & = E_{\mathbf{p}}E_{\mathbf{k}}+|\mathbf{p}^{} |^{2}    \\
 & = E \sqrt{ m_{\mu}^{2}+|\mathbf{p}|^{2} }+|\mathbf{p}|^{2} \\
 & \approx Em_{\mu}
\end{align}$$
$$\begin{align}
p\cdot k & = E_{\mathbf{p}}E_{\mathbf{k}}-\mathbf{p}\cdot \mathbf{k} \\
 & = E\sqrt{ m_{\mu}^{2}+|\mathbf{p}|^{2} }+|\mathbf{p}|^{2} \\
 & \approx Em_{\mu}
\end{align}$$
$$\begin{align}
p^{'}\cdot k & =E_{\mathbf{p}^{'}}E_{\mathbf{k}}-\mathbf{p}^{'}\cdot \mathbf{k} \\
 & \approx E \sqrt{ m_{\mu}^{2}+|\mathbf{p}|^{2} } \\
 & \approx Em_{\mu}
\end{align}$$
$$\begin{align}
p\cdot k^{'} & = E_{\mathbf{p}}E_{\mathbf{k}^{'}}-\mathbf{p}\cdot \mathbf{k}^{'} \\
 & \approx E \sqrt{ m_{\mu}^{2}+|\mathbf{p}|^{2} } \\
 & \approx Em_{\mu}
\end{align}$$
$$\begin{align}
m_{\mu}^{2}p^{'}\cdot p & = m_{\mu}^{2} (E^{2}-|\mathbf{p}|^{2} \cos \theta) \\
 & = m_{\mu}^{2}\left(E^{2}-|\mathbf{p}|^{2}\left( 1- 2 \sin ^{2} \frac{\theta}{2} \right) \right) \\
 & = m_{\mu}^{2}m_{e}^{2}+ 2m_{\mu}^{2}|\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2}\end{align}$$
$$\begin{align}
m_{e}^{2}k^{'}\cdot k &  = m_{e}^{2} (E_{k}^{2}-\mathbf{k}^{'}\cdot \mathbf{k}) \\
 & \approx m_{e}^{2}E_{k}^{2} \\
 & = m_{e}^{2}(|\mathbf{k}|^{2}+m_{\mu}^{2}) \\
 & \approx m_{e}^{2}m_{\mu}^{2}
\end{align}$$
Then we have:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & \approx \frac{8e^{4}}{t^{2}}\left[ 2E^{2}m_{\mu}^{2}- m_{\mu}^{2}m_{e}^{2}-2m_{\mu}^{2}|\mathbf{p}|^{2}  \sin ^{2} \frac{\theta}{2} -m_{e}^{2}m_{\mu}^{2}+2m_{e}^{2}m_{\mu}^{2} \right] \\
 & = \frac{16e^{4}}{t^{2}}m_{\mu}^{2}\left( E^{2}-|\mathbf{p}|^{2}\sin ^{2} \frac{\theta}{2} \right)
\end{align}$$
We further approximate:
$$\begin{align}
t & = (p-p^{'})^{2} \\
 & =- |\mathbf{p}-\mathbf{p}^{'} |^{2} \\
 & = -4 |\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2}
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}}\approx \frac{e^{4}}{|\mathbf{p}|^{4}\sin ^{4} \frac{\theta}{2}}m_{\mu}^{2}\left[ E^{2}-|\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2} \right]
\end{align}$$
## (c)

We have:
$$\begin{align}
\frac{d\sigma}{d \Omega} & = \frac{1}{64\pi^{2}(E+E_{\mathbf{k}})^{2}} \overline{|\mathcal{M}|^{2}} \\  & = \frac{e^{4} m^{2}_{\mu}}{64\pi^{2}|\mathbf{p}|^{4} \sin ^{4} \frac{\theta}{2} (E+E_{\mathbf{k}})^{2}}\left( E^{2}- |\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2} \right) 
 
\end{align}$$
Know that:
$$\begin{align}
E+E_{\mathbf{k}} & = E+\sqrt{ m_{\mu}^{2}+|\mathbf{p}|^{2} } \\
 & \approx E+ m_{\mu}+ \frac{|\mathbf{p}|^{2}}{m_{\mu} } \\
 & \approx E+m_{\mu} \\
 & \approx m_{\mu}
\end{align}$$
So:
$$\begin{align}
\frac{d\sigma}{d\Omega} & \approx \frac{e^{4}}{64 \pi^{2}|\mathbf{p}|^{4}\sin ^{4} \frac{\theta}{2}}\left( E^{2}- |\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2} \right) \\ & = \frac{e^{4}}{64\pi^{2}|\mathbf{p}|^{2}v^{2} \sin ^{4} \frac{\theta}{2}}\left( 1- v^{2}\sin ^{2} \frac{\theta}{2} \right)
\end{align}$$
# Problem 3
## (a)

The leading order is order two, because we need two vertices to connect to the outgoing photons. And we have both the t-channel and the u-channel:

![[92713d35966c30634b2f0aab2d8a3ec2.jpg|centering|600]]
## (b)

Let $p_{1},p_{2}$ be the momenta of the electron and the positron, $k_{1},k_{2}$ be the momenta of the photons.

Clearly the relative sign is plus, because the topology of the fermionic lines is unchanged. We have:
$$Let $p_{1},p_{2}$ be the momenta of the electron and the positron, $k_{1},k_{2}$ be the momenta of the photons.

Clearly the relative sign is plus, because the topology of the fermionic lines is unchanged. We have:
$$\begin{align}
i\mathcal{M} & = (-ie)^{2} \epsilon ^{*}_{\mu} \epsilon ^{*}_{\nu} \bar{v}(p_{2}) \gamma^{\nu} \frac{i(\rlap{/}q+m)}{t-m^{2}}\gamma^{\mu}u(p_{1}) + (-ie)^{2} \epsilon ^{*}_{\mu}\epsilon ^{*}_{\nu} \bar{v}(p_{2}) \gamma^{\mu} \frac{i(\rlap{/}q+m)}{u-m^{2}}\gamma^{\nu} u(p_{1}) \\
 & = (-ie)^{2} \epsilon ^{*}_{\mu}\epsilon ^{*}_{\nu} \bar{v}(p_{2})\left[  \gamma^{\nu} \frac{i((\rlap{/}p_{1}-\rlap{/}k_{1}+m)}{t-m^{2}} \gamma^{\mu}+ \gamma^{\mu} \frac{i(\rlap{/}p_{1}-\rlap{/}k_{2}+m)}{u-m^{2}} \gamma^{\nu}  \right] u(p_{1})
\end{align}$$$$
## (c)

In the derivation above, we suppress the polarizations. Now we add back the polarizations and rewrite. We first write:
$$\begin{align}
\mathcal{M} & = (\epsilon_{\mu}^{r})^{*}(\epsilon_{\nu}^{s})^{*} \mathcal{M}^{\mu \nu}
\end{align}$$
where $r,s$ are the polarizations of the outgoing photons respectively. Now we compute:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & =  \frac{1}{4} \sum_{\text{polarizations}} \sum_{\text{spins}}[\epsilon^{r}_{\mu}\epsilon^{s}_{\nu}(\mathcal{M}^{\mu \nu})^{*}][(\epsilon^{r}_{\rho})^{*}( \epsilon^{s}_{\sigma})^{*}\mathcal{M}^{\rho \sigma}] \\
 & = \frac{1}{4}\sum_{\text{polarizations}} \epsilon^{r}_{\mu}(\epsilon^{r}_{\rho})^{*} \epsilon^{s}_{\nu}(\epsilon^{s}_{\sigma})^{*} \sum_{\text{spins}} (\mathcal{M}^{\mu \nu})^{*} \mathcal{M}^{\rho \sigma} \\
 & = \frac{1}{4} g_{\mu \rho}g_{\nu \sigma}\sum_{\text{spins}} (\mathcal{M}^{\mu \nu})^{*}\mathcal{M}^{\rho \sigma} \\
 & = \frac{1}{4} \sum_{\text{spins}} (\mathcal{M}^{\mu \nu} )^{*}\mathcal{M}_{\mu \nu}
\end{align}$$
We have:
$$\begin{align}
\mathcal{M}_{\mu \nu} & = -e^{2} \bar{v}(p_{2})\left[  \gamma_{\nu} \frac{\rlap{/}p_{1}-\rlap{/}k_{1}+m}{t-m^{2}} \gamma_{\mu}+ \gamma_{\mu} \frac{\rlap{/}p_{1}-\rlap{/}k_{2}+m}{u-m^{2}}\gamma_{\nu} \right]u(p_{1})
\end{align}$$
$$\begin{align}
(\mathcal{M}^{\mu \nu} )^{*} & = -e^{2} \bar{u}(p_{1})\left[  \gamma^{\mu} \frac{\rlap{/}p_{1}-\rlap{/}k_{1}+m}{t-m^{2} }\gamma^{\nu}+ \gamma^{\nu} \frac{\rlap{/}p_{1}-\rlap{/}k_{2}+m}{u-m^{2}}\gamma^{\mu}   \right] v(p_{2})
\end{align}$$
Let $A= \frac{\rlap{/}p_{1}-\rlap{/}k_{1}+m}{t-m^{2}},\ B= \frac{\rlap{/}p_{1}-\rlap{/}k_{2}+m}{u-m^{2}}$, we have:
$$\begin{align}
\sum_{\text{spins}} (\mathcal{M}^{\mu \nu})^{*}\mathcal{M}_{\mu \nu} & = e^{4}\sum [\bar{u}^{r}(\gamma^{\mu}A \gamma^{\nu}+\gamma^{\nu}B\gamma^{\mu})v^{s}][\bar{v}^{s}(\gamma_{\nu}A\gamma_{\mu}+\gamma_{\mu}B\gamma_{\nu})u^{r}]
\end{align}$$
It suffices to compute:
$$\begin{align}
\sum_{\text{spins}} \bar{u}^{r}\gamma^{\mu}A \gamma^{\nu}v^{s}\bar{v}^{s}\gamma_{\nu}A\gamma_{\mu}u^{r} & = \sum \bar{u}^{r}_{a}\gamma^{\mu}_{ab}A_{bc}\gamma^{\nu}_{cd}v^{s}_{d} \bar{v}^{s}_{e}(\gamma_{\nu})_{ef}A_{fg}(\gamma_{\mu})_{gh}u^{r}_{h} \\
 & = \text{Tr}[\gamma^{\mu}A\gamma^{\nu}(\rlap{/}p_{2}-m)\gamma_{\nu}A\gamma_{\mu}(\rlap{/}p_{1}+m)] \\
 & = \text{Tr}[\gamma^{\mu}A(-2\rlap{/}p_{2}-4m)A \gamma_{\mu}(\rlap{/}p_{1}+m)] \\
 & = \text{Tr}[A(-2\rlap{/}p_{2}-4m)A \gamma_{\mu}(\rlap{/}p_{1}+m)\gamma^{\mu}] \\
 & = \text{Tr}[A(-2\rlap{/}p_{2}-4m)A (-2\rlap{/}p_{1}+4m)] \\
 & = \frac{4}{(t-m^{2})^{2}}\text{Tr}[(\rlap{/}q+m)(-\rlap{/}p_{2}-2m)(\rlap{/}q+m)(-\rlap{/}p_{1}+2m)]
\end{align}$$
Observe that:
$$\begin{align}
(\rlap{/}q+m)(-2m)(\rlap{/}q+m) & = (-2m)((\rlap{/}q)^{2}+m^{2}+2m\rlap{/}q) \\
 & = -2m q^{2}-2m^{3}-4m^{2}\rlap{/}q
\end{align}$$
$$\begin{align}
(\rlap{/}q+m)(-\rlap{/}p_{2})(\rlap{/}q+m) & = (-\rlap{/}q\rlap{/}p_{2}-m\rlap{/}p_{2})(\rlap{/}q+m) \\
 & = -\rlap{/}q\rlap{/}p_{2}\rlap{/}q-m \rlap{/}q\rlap{/}p_{2}-m\rlap{/}p_{2}\rlap{/}q-m^{2}\rlap{/}p_{2} \\
 & = -\rlap{/}q\rlap{/}p_{2}\rlap{/}q- 2m q\cdot p_{2}-m^{2}\rlap{/}p_{2}
\end{align}$$
We have that:
$$\begin{align}
\rlap{/}q\rlap{/}p_{2}\rlap{/}q & = q_{\mu}\gamma^{\mu}(p_{2})_{\nu}\gamma^{\nu}q_{\sigma}\gamma^{\sigma} \\
 & = q_{\mu}\gamma^{\mu}(p_{2})_{\nu}q_{\sigma}(2g^{\nu \sigma}-\gamma^{\sigma}\gamma^{\nu}) \\
 & = 2\rlap{/}q p_{2}\cdot q-  q_{\mu}q_{\sigma}\gamma^{\mu}\gamma^{\sigma}(p_{2})_{\nu}\gamma^{\nu} \\
 & = 2\rlap{/}q p_{2}\cdot q - q^{2} \rlap{/}p_{2}
\end{align}$$
So:
$$\begin{align}
(\rlap{/}q+m)(-\rlap{/}p_{2})(\rlap{/}q+m) & =-2 p_{2}\cdot q\rlap{/}q-2m q\cdot p_{2}+(q^{2}-m^{2})\rlap{/}p_{2}
\end{align}$$
So:
$$\begin{align}
(\rlap{/}q+m)(-\rlap{/}p_{2}-2m)(\rlap{/}q+m) & = -2(\rlap{/}q+m)q\cdot p_{2}+(q^{2}-m^{2})\rlap{/}p_{2}-2mq^{2}-2m^{3}-4m^{2}\rlap{/}q \\
 & = -2(q\cdot p_{2}+2m^{2})\rlap{/}q+(q^{2}-m^{2})\rlap{/}p_{2}-2mq\cdot p_{2}-2mq^{2}-2m^{3}
\end{align}$$
So:
$$\begin{align}
\text{Tr}[(\rlap{/}q+m)(-\rlap{/}p_{2}-2m)(\rlap{/}q+m)(-\rlap{/}p_{1}+2m)] & = 2(q\cdot p_{2}+2m^{2})\text{Tr}(\rlap{/}q\rlap{/}p_{1})+(m^{2}-q^{2})\text{Tr}(\rlap{/}p_{2}\rlap{/}p_{2}) +(-2mq\cdot p_{2}-2mq^{2}-2m^{3})(2m)4 \\
 & = 8(q\cdot p_{2}+2m^{2})q\cdot p_{1}+4(m^{2}-q^{2})p_{2}\cdot p_{1}-16m^{2}(q\cdot p_{2}+q^{2}+m^{2})
\end{align}$$
We then compute:
$$\begin{align}
q\cdot p_{2}+2m^{2} & = (p_{1}-k_{1})\cdot p_{2}+2m^{2} \\
 & = (k_{2}-p_{2})\cdot p_{2}+2m^{2} \\
 & = k_{2}\cdot p_{2}+m^{2} \\
 & = k_{1}\cdot p_{1}+m^{2}
\end{align}$$
Here we have $p_{1}-k_{1}=k_{2}-p_{2}$ due to momentum conservation.  We have $k_{2}\cdot p_{2}=k_{1}\cdot p_{1}$ because we can equating $t=(p_{1}-k_{1})^{2}=(p_{2}-k_{2})^{2}$. Next:
$$\begin{align}
q\cdot p_{1} & = (p_{1}-k_{1})\cdot p_{1} \\
 & = m^{2}-p_{1}\cdot k_{1}
\end{align}$$
Next:
$$\begin{align}
p_{2}\cdot p_{1} & = (k_{1}+k_{2}-p_{1})\cdot p_{1} \\
 & = k_{1}\cdot p_{1}+k_{2}\cdot p_{1}-m^{2}
\end{align}$$
Next:
$$\begin{align}
m^{2}-q^{2} & = m^{2}-(p_{1}-k_{1})^{2} \\
 & = m^{2}-p_{1}^{2}+2p_{1}\cdot k_{1} \\
 & = 2p_{1}\cdot k_{1}
\end{align}$$
Next:
$$\begin{align}
q\cdot p_{2}+q^{2}+m^{2} & = (p_{1}-k_{1})\cdot p_{2}+(p_{1}-k_{1})^{2}+m^{2} \\
 & = (k_{2}-p_{2})\cdot p_{2}+m^{2}-2p_{1}\cdot k_{1}+m^{2} \\
 & = p_{2}\cdot k_{2}-2p_{1}\cdot k_{1}+m^{2} \\
 & = p_{1}\cdot k_{1}-2p_{1}\cdot k_{1}+m^{2} \\
 & = -p_{1}\cdot k_{1}+m^{2}
\end{align}$$
Then:
$$\begin{align}
\text{Tr}[(\rlap{/}q+m)(-\rlap{/}p_{2}-2m)(\rlap{/}q+m)(-\rlap{/}p_{1}+2m)] & =8(p_{1}\cdot k_{1})(p_{1}\cdot k_{2})+ 8m^{2}p_{1}\cdot k_{1} -8m^{4}
\end{align}$$
And we also have:
$$\begin{align}
t-m^{2} & = (p_{1}-k_{1})^{2}-m^{2} \\
 & = -2p_{1}\cdot k_{1}
\end{align}$$
So:
$$\begin{align}
\sum_{\text{spins}} \bar{u}^{r}\gamma^{\mu}A \gamma^{\nu}v^{s}\bar{v}^{s}\gamma_{\nu}A\gamma_{\mu}u^{r} & = \frac{8}{(p_{1}\cdot k_{1})^{2}}[(p_{1}\cdot k_{1})(p_{1}\cdot k_{2})+m^{2}p_{1}\cdot k_{1}-m^{4}] \\
 & = 8\left[  \frac{p_{1}\cdot k_{2}}{p_{1}\cdot k_{1}}+ \frac{m^{2}}{p_{1}\cdot k_{1}} - \frac{m^{4}}{(p_{1}\cdot k_{1})^{2}} \right]
\end{align}$$
Obviously, by replacing $k_{1} \leftrightarrow k_{2}$, we can write down:
$$\begin{align}
\sum_{\text{spins}}\bar{u}^{r}\gamma^{\mu}B \gamma^{\nu}v^{s}\bar{v}^{s}\gamma_{\nu}B\gamma_{\mu}u^{r} & = 8\left[  \frac{p_{1}\cdot k_{1}}{p_{1}\cdot k_{2}}+ \frac{m^{2}}{p_{1}\cdot k_{2}}- \frac{m^{4}}{(p_{1}\cdot k_{2})^{2}} \right]
\end{align}$$
For the interference terms, it suffices to compute:
$$\begin{align}
\sum_{\text{spins}} \bar{u}^{r}\gamma^{\mu}A \gamma^{\nu}v^{s}\bar{v}^{s}\gamma_{\mu}B\gamma_{\nu}u^{r} & = \text{Tr}[\gamma^{\mu}A\gamma^{\nu}(\rlap{/}p_{2}-m)\gamma_{\mu}B\gamma_{\nu}(\rlap{/}p_{1}+m)] \\
 & = \frac{1}{(t-m^{2})(u-m^{2})}\text{Tr}[\gamma^{\mu}(\rlap{/}q_{A}+m)\gamma^{\nu}(\rlap{/}p_{2}-m)\gamma_{\mu}(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)]
\end{align}$$
Observe that:
$$\begin{align}
\gamma^{\mu}(\rlap{/}q_{A}+m)\gamma^{\nu}(\rlap{/}p_{2}-m)\gamma_{\mu} & = \gamma^{\mu}\rlap{/}q_{A}\gamma^{\nu}\rlap{/}p_{2}\gamma_{\mu}+m\gamma^{\mu}\gamma^{\nu}\rlap{/}p_{2}\gamma_{\mu}-m\gamma^{\mu}\rlap{/}q_{A}\gamma^{\nu}\gamma_{\mu}-m^{2}\gamma^{\mu}\gamma^{\nu}\gamma_{\mu} \\
 & = -2\rlap{/}p_{2}\gamma^{\nu}\rlap{/}q_{A}+2m^{2}\gamma^{\nu}+4m(p_{2}^{\nu}-q_{A}^{\nu})
\end{align}$$
So we first evaluate:
$$\begin{align}
\text{Tr}[(-2\rlap{/}p_{2}\gamma^{\nu}\rlap{/}q_{A})(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)] & = -2\text{Tr}(\rlap{/}p_{2}\gamma^{\nu}\rlap{/}q_{A}\rlap{/}q_{B}\gamma_{\nu}\rlap{/}p_{1})-2m^{2}\text{Tr}(\rlap{/}p_{2}\gamma^{\nu}\rlap{/}q_{A}\gamma_{\nu}) \\
 & = -8\text{Tr}(q_{A}\cdot q_{B}\rlap{/}p_{1}\rlap{/}p_{2})+4m^{2}\text{Tr}(\rlap{/}p_{2}\rlap{/}q_{A}) \\
 & = -32(q_{A}\cdot q_{B})(p_{1}\cdot p_{2})+16m^{2} p_{2}\cdot q_{A}
\end{align}$$

Then we evaluate:
$$\begin{align}
\text{Tr}[2m^{2}\gamma^{\nu}(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)] & = 2m^{2}\text{Tr}[(-2\rlap{/}q_{B}+4m)(\rlap{/}p_{1}+m)] \\
 & = 4m^{2}[\text{Tr}(-\rlap{/}q_{B}\rlap{/}p_{1})+\text{Tr}(2m^{2})] \\
 & = 16 m^{2}(-p_{1}\cdot q_{B}+2m^{2})
\end{align}$$
Then we evaluate:
$$\begin{align}
\text{Tr}[4m(p_{2}^{\nu}-q_{A}^{\nu})(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)] & = 4m(p_{2}^{\nu}-q_{A}^{\nu})[Tr(\rlap{/}q_{B}\gamma_{\nu}m)+\text{Tr}(m\gamma_{\nu}\rlap{/}p_{1})] \\
 & = 16m^{2}(p_{2}^{\nu}-q_{A}^{\nu})(q_{B\nu}+p_{1\nu}) \\
 & = 16 m^{2} (p_{2}-q_{A})\cdot(p_{1}+q_{B})
\end{align}$$
To simplify, we compute:
$$\begin{align}
q_{A}\cdot q_{B} & = (p_{1}-k_{1})\cdot(p_{1}-k_{2}) \\
 & = m^{2}-k_{2}\cdot p_{1}-k_{1}\cdot p_{1}+k_{1}\cdot k_{2} \\
 & = m^{2}-k_{1}\cdot p_{1}-k_{1}\cdot p_{1}+k_{1}\cdot(p_{1}+p_{2}-k_{1}) \\
 & = m^{2}-k_{2}\cdot p_{1}+k_{1}\cdot p_{2} \\
 & = m^{2}-k_{2}\cdot p_{1}+k_{2}\cdot p_{1} \\
 & = m^{2}
\end{align}$$
$$\begin{align}
p_{1}\cdot p_{2} & = p_{1}\cdot(k_{1}+k_{2}-p_{1}) \\
 & = p_{1}\cdot k_{1}+p_{1}\cdot k_{2}-m^{2}
\end{align}$$
$$\begin{align}
p_{2}\cdot q_{A} & = p_{2}\cdot(p_{1}-k_{1}) \\
 & = p_{1}\cdot p_{2}-k_{1}\cdot p_{2} \\
 & = p_{1}\cdot k_{1}+p_{1}\cdot k_{2}-m^{2}-p_{1}\cdot k_{2} \\
 & = p_{1}\cdot k_{1}-m^{2}
\end{align}$$
$$\begin{align}
p_{1}\cdot q_{B} & = p_{1}\cdot(p_{1}-k_{2}) \\
 & = m^{2}-p_{1}\cdot k_{2}
\end{align}$$
$$\begin{align}
(p_{2}-q_{A})\cdot(p_{1}+q_{B}) & = p_{1}\cdot p_{2}+p_{2}\cdot q_{B}- p_{1}\cdot q_{A}-q_{A}\cdot q_{B} \\
 & = p_{1}\cdot k_{1}+p_{1}\cdot k_{2}-m^{2}+p_{2}\cdot(p_{1}-k_{2})-p_{1}\cdot(p_{1}-k_{1})-m^{2} \\
 & = 2p_{1}\cdot k_{1}+2p_{1}\cdot k_{2}-2m^{2}-p_{2}\cdot k_{2}-m^{2}+p_{1}\cdot k_{1}-m^{2} \\
 & = 3p_{1}\cdot k_{1}+2p_{1}\cdot k_{2}-4m^{2}-k_{1}\cdot k_{2}+p_{1}\cdot k_{2} \\
 & = 3p_{1}\cdot k_{1}+2p_{1}\cdot k_{2}-4m^{2}-k_{1}\cdot(p_{1}+p_{2}-k_{1})+p_{1}\cdot k_{2} \\
 & = 2p_{1}\cdot k_{1}+2p_{1}\cdot k_{2}-4m^{2}
\end{align}$$
So:
$$\begin{align}
\text{Tr}[(-2\rlap{/}p_{2}\gamma^{\nu}\rlap{/}q_{A})(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)] & = 16m^{2}(-p_{1}\cdot k_{1}-2p_{1}\cdot k_{2}+m^{2})
\end{align}$$
$$\begin{align}
\text{Tr}[2m^{2}\gamma^{\nu}(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)] & = 16m^{2}(p_{1}\cdot k_{2}+m^{2})
\end{align}$$
$$\begin{align}
\text{Tr}[4m(p_{2}^{\nu}-q_{A}^{\nu})(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)]  & = 32m^{2}(p_{1}\cdot k_{1}+p_{1}\cdot k_{2}-2m^{2})
\end{align}$$
So:
$$\begin{align}
\text{Tr}[\gamma^{\mu}(\rlap{/}q_{A}+m)\gamma^{\nu}(\rlap{/}p_{2}-m)\gamma_{\mu}(\rlap{/}q_{B}+m)\gamma_{\nu}(\rlap{/}p_{1}+m)] & = 16m^{2}(p_{1}\cdot k_{1}+p_{1}\cdot k_{2}-2m^{2})
\end{align}$$
Next it is easy to find $u-m^{2}=(p_{1}-k_{2})^{2}-m^{2}=m^{2}-2p_{1}\cdot k_{2}-m^{2}=-2p_{1}\cdot k_{2}$. So:
$$\begin{align}
\sum_{\text{spins}} \bar{u}^{r}\gamma^{\mu}A \gamma^{\nu}v^{s}\bar{v}^{s}\gamma_{\mu}B\gamma_{\nu}u^{r}  & = \frac{4m^{2}}{(p_{1}\cdot k_{1})(p_{1}\cdot k_{2})}(p_{1}\cdot k_{1}+p_{1}\cdot k_{2}-2m^{2}) \\
 & = 4m^{2}\left[  \frac{1}{p_{1}\cdot k_{2}}+ \frac{1}{p_{1}\cdot k_{1}} - \frac{2m^{2}}{(p_{1}\cdot k_{1})(p_{1}\cdot k_{2})} \right]
\end{align}$$
Observe that the interference term is real. So:
$$\begin{align}
\sum_{\text{spins}}|\mathcal{M} |^{2} & = e^{4}( \text{A term}+\text{B term}+ 2\cdot\text{interference term} )\\
 & = 8e^{4}\left[  \frac{p_{1}\cdot k_{2}+2m^{2}}{p_{1}\cdot k_{1}}+ \frac{p_{1}\cdot k_{1}+2m^{2}}{p_{1}\cdot k_{2}}- \frac{m^{4}}{(p_{1}\cdot k_{1})^{2}}- \frac{m^{4}}{(p_{1}\cdot k_{2})^{2}}^{}- \frac{2m^{4}}{(p_{1}\cdot k_{1})(p_{1}\cdot k_{2})} \right]
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & = \frac{1}{4}\sum_{\text{spins}}|\mathcal{M}|^{2} \\
 & = 2e^{4}\left[  \frac{p_{1}\cdot k_{2}+2m^{2}}{p_{1}\cdot k_{1}}+ \frac{p_{1}\cdot k_{1}+2m^{2}}{p_{1}\cdot k_{2}}- \frac{m^{4}}{(p_{1}\cdot k_{1})^{2}}- \frac{m^{4}}{(p_{1}\cdot k_{2})^{2}}^{}- \frac{2m^{4}}{(p_{1}\cdot k_{1})(p_{1}\cdot k_{2})} \right]
\end{align}$$

In the massless limit, we have:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & = 2e^{4}\left(  \frac{p_{1}\cdot k_{2}}{p_{1}\cdot k_{1}}+ \frac{p_{1}\cdot k_{1}}{p_{1}\cdot k_{2}} \right)
\end{align}$$
## (d)

Choose the COM frame. Let $|\mathbf{p}_{1}|=|\mathbf{p}_{2}|=|\mathbf{k}_{1}|=|\mathbf{k}_{2}|=|\mathbf{p}|$. Then we have:
$$\begin{align}
p_{1}\cdot k_{1} & = |\mathbf{p}|^{2}- |\mathbf{p}|^{2} \cos \theta \\
 & = 2|\mathbf{p}|^{2} \sin ^{2} \frac{\theta}{2} \\
p_{1}\cdot k_{2} & = |\mathbf{p}|^{2}+|\mathbf{p}|^{2}\cos \theta \\
 & = 2|\mathbf{p}|^{2} \cos ^{2} \frac{\theta}{2}
\end{align}$$
Then:
$$\begin{align}
\overline{|\mathcal{M}|^{2}} & = 2e^{4}\left(  \cot ^{2} \frac{\theta}{2}+ \tan ^{2} \frac{\theta}{2} \right) \\
 & = 2e^{4} \frac{\cos ^{4} \frac{\theta}{2}+ \sin ^{4} \frac{\theta}{2}}{\sin ^{2} \frac{\theta}{2}\cos ^{2} \frac{\theta}{2}} \\
 & = 2e^{4} \frac{\left(  \frac{1+\cos \theta}{2} \right)^{2}+ \left(  \frac{1-\cos \theta}{2} \right)^{2}}{\left(  \frac{1}{2}\sin \theta \right)^{2}} \\
 & = 4e^{4} \frac{1+ \cos ^{2}\theta}{\sin ^{2} \theta} \\
\end{align}$$
So:
$$\begin{align}
\frac{d\sigma}{d\Omega} & = \frac{1}{64\pi^{2}E_{\text{cm}}^{2}}\overline{|\mathcal{M}|^{2}} \\
 & = \frac{e^{4}}{16\pi^{2}E_{\text{cm}}^{2}} \frac{1+\cos ^{2}\theta}{\sin ^{2}\theta}
\end{align}$$
