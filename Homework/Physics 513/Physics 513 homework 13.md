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


