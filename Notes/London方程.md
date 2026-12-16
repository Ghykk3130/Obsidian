我们知道，超导体中不存在磁场。那么超流为：
$$\begin{align}
 & \mathbf{j}_{s}=-en_{s}\mathbf{v}_{s} \\
\implies & \frac{\partial}{\partial t}\mathbf{j}_{s}=-en_{s} \frac{\partial \mathbf{v}_{s}}{\partial t} \\
\implies &  \boxed{\frac{\partial}{\partial t}\mathbf{j}_{s}=  \frac{n_{s}e^{2}}{m}\mathbf{E}}
\end{align}$$
这称为第一London方程。其中没有考虑$\frac{\partial n_{s}}{\partial t}$是因为假设输运已经稳定，不存在$n_{s}$的变化。

>[!Quote]
>为什么不是$\frac{\partial \mathbf{v}_{s}}{\partial t}= \frac{-e}{m}(\mathbf{E}+\mathbf{v}_{s}\times \mathbf{B})$？这是因为，我们选择了London gauge $\nabla \cdot \mathbf{A}=0,\ \phi=0$。这会导致正则动量$\mathbf{p}=0$。从而有：
>$$\begin{align}
 & \mathbf{p}=m\mathbf{v}_{s}-e\mathbf{A}=0 \\
\implies & \frac{\partial \mathbf{v}_{s}}{\partial t}= \frac{e}{m}(-\mathbf{E})
\end{align}$$

接下来，我们试图获得超导体的磁场。于是：
$$\begin{align}
 & \nabla \times \frac{\partial \mathbf{j}_{s}}{\partial t}= \frac{n_{s}e^{2}}{m}\nabla \times \mathbf{E} \\
\implies & \frac{\partial}{\partial t}\nabla \times(\nabla \times\mathbf{B})=- \frac{\mu_{0}n_{s}e^{2}}{m} \frac{\partial \mathbf{B}}{\partial t} \\
\implies &  \frac{\partial}{\partial t}\left[  \nabla \times(\nabla \times \mathbf{B})+ \frac{\mathbf{B}}{\lambda^{2}} \right]=0,\ \lambda^{2}= \frac{m}{\mu_{0}n_{s}e^{2}}
\end{align}$$
所以$\nabla \times(\nabla \times \mathbf{B})+ \frac{\mathbf{B}}{\lambda^{2}}$是守恒量。我们假设它的初始值是零。那么解得：
$$\begin{align}
 & \nabla \times(\nabla \times \mathbf{B})=- \frac{\mathbf{B}}{\lambda^{2}} \\
\implies & \nabla^{2}\mathbf{B}= \frac{\mathbf{B}}{\lambda^{2}}
\end{align}$$
同样地，我们还可以获得超导电流：
$$\begin{align}
 & \nabla \times(\nabla \times \mathbf{B})=- \frac{\mathbf{B}}{\lambda^{2}} \\
\implies & \nabla \times \mathbf{j}_{s}= - \frac{n_{s}e^{2}}{m}\nabla \times \mathbf{A} \\
\implies & \nabla \times\left( \mathbf{j}_{s}+ \frac{n_{s}e^{2}}{m}\mathbf{A} \right) =0
\end{align}$$
接下来令$\mathbf{u}=\mathbf{j}_{s}+ \frac{n_{s}e^{2}}{m}\mathbf{A}$。我们试图证明$\mathbf{u}=0$。既然$\nabla \times \mathbf{u}=0$，那么令$\mathbf{u}=\nabla \chi$。我们发现：
$$\begin{align}
 & \nabla \cdot \mathbf{u}= \nabla \cdot \mathbf{j}_{s}+ \frac{n_{s}e^{2}}{m}\nabla \cdot \mathbf{A}=0
\end{align}$$
其中，$\nabla \cdot \mathbf{j}_{s}=0$是因为系统平衡，而$\frac{\partial \rho}{\partial t}=-\nabla \cdot \mathbf{j}_{s}=0$。$\nabla \cdot \mathbf{A}=0$是因为London规范。于是我们得到：
$$\begin{align}
\nabla^{2}\chi=0
\end{align}$$
而显然当$\mathbf{x}=\infty$在超导体无穷深内部，$u(\mathbf{x})=0$。所以由唯一性得到$\chi=0$。那么：
$$\begin{align}
 
  & \boxed{ \mathbf{j}_{s}=- \frac{n_{s}e^{2}}{m}\mathbf{A} }
\end{align}$$
这称为第二London方程。

