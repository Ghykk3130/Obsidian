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
\implies & (\partial^{2})_{\mu \nu}A^{\nu}=J_{\mu},\ (\partial^{2})_{\mu \nu}=\partial_{\nu}\partial_{\mu}-\partial^{2}g_{\mu \nu}
\end{align}$$

