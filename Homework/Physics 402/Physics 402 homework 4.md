# Question 1
## (a)

The phase shift on the air-film interface would be $\pi$, since $n_{2}>n_{1}$. The phase shift on the film-glass interface would also be $\pi$, since $n_{3}>n_{2}$.
## (b)

The propagation phase accumulated is:
$$\begin{align}
\phi & = \frac{2\pi n_{2}}{\lambda_{0}} \cdot 2d
\end{align}$$
## (c)

The reflection phase accumulated is effectively zero, because the first beam gets a phase change of $\pi$, and the second beam also gets a phase change of $\pi$. The phase difference between the first and second reflected beams is:
$$\begin{align}
 & \frac{2\pi n_{2}}{\lambda_{0}}\cdot 2d=(1+2n)\pi \\
\implies  & d=  \frac{1+2n}{4} \frac{\lambda_{0}}{n_{2}}
\end{align}$$
## (d)

We set $n=0$. Then we get:
$$\begin{align}
d_{\text{min} } & = \frac{\lambda_{0}}{4n_{2}} \\
 & \approx 99.6\text{ nm}
\end{align}$$
## (e)

If $n_{2}>n_{3}$, then the second reflected beam would not get that phase shift of $\pi$. Then the destructive interference equation becomes:
$$\begin{align}
 &  \frac{2\pi n_{2}}{\lambda_{0}}\cdot 2d+\pi= (1+2n)\pi \\
\implies & d= \frac{n}{2} \frac{\lambda_{0}}{n_{2}}
\end{align}$$
Then the $d_{\text{min}}= \frac{\lambda_{0}}{2n_{2}}$, which is two times larger than the $d$ we found in part (d).
# Question 2
## (a)

Say the field is propagating along z. Suppress the time-dependence $e^{i\omega t}$, we have:
$$E=E_{1}e^{ikz}+E_{2}e^{-ikz}$$
where the field $E$ is in the x direction. By $\nabla \times \mathbf{E}=- \frac{\partial \mathbf{B}}{\partial t}=- \mu \frac{\partial \mathbf{H}}{\partial t}$, we have:
$$\begin{align}
\mathbf{k}\times \mathbf{E}=- \mu \omega \mathbf{H}
\end{align}$$
Then the $\mathbf{H}$ field is in the $y$ direction. And the magnitude factor is just $-\frac{k}{\mu \omega}=- \frac{1}{\mu v}=- \sqrt{ \frac{\epsilon}{\mu} }=-C$. Then:
$$\begin{align}
H= -CE_{1}e^{ikz}+CE_{2}e^{-ikz}
\end{align}$$
Then by inserting $z=0\text{ and }d$, we have:
$$\begin{align}
 & E_{0}=E_{1}+E_{2} \\
 & H_{0}=-CE_{1}+CE_{2} \\
 & CE_{d}=CE_{1}e^{ikd}+CE_{2}e^{-ikd} \\
 & H_{d}=-CE_{1}e^{ikd}+CE_{2}e^{-ikd}
\end{align}$$
We can solve:
$$\begin{align}
 & E_{1}=\frac{CE_{d}-H_{d}}{2C}e^{-ikd},\ E_{2}= \frac{CE_{d}+H_{d}}{2C}e^{ikd}
\end{align}$$
Then we have:
$$\begin{align}
 & E_{0}= E_{d}\cos kd+i \frac{H_{d}}{C}\sin kd \\
 & H_{0}= H_{d}\cos kd+iCE_{d}\sin kd
\end{align}$$
Then:
$$\begin{align}
\begin{pmatrix}
E_{0} \\
H_{0}
\end{pmatrix}=\begin{pmatrix}
\cos kd & \frac{i\sin kd}{C} \\
iC\sin kd & \cos kd
\end{pmatrix} \begin{pmatrix}
E_{d} \\
H_{d}
\end{pmatrix}
\end{align}$$
Recall that for non-magnetic materials, $\mu_{r}=1$. We know that:
$$\begin{align}
C & = \sqrt{ \frac{\epsilon}{\mu} } \\
 & = \sqrt{ \frac{\epsilon_{r}\epsilon_{0}}{\mu_{0}} } \\
 & = \sqrt{ \epsilon_{r}\mu_{r} } \frac{1}{\sqrt{ \epsilon_{0} /\mu_{0} }} \\
 & = \frac{n}{Z_{0}}
\end{align}$$
Then:
$$\begin{align}
 & \begin{pmatrix}
E_{0} \\
H_{0}
\end{pmatrix}= \begin{pmatrix}
\cos kd &  Z_{0} \frac{i}{n}\sin kd \\
  \frac{in}{Z_{0}}\sin kd & \cos kd
\end{pmatrix} \begin{pmatrix}
E_{d} \\
H_{d}
\end{pmatrix} \\
\implies & \begin{pmatrix}
E_{0} \\
Z_{0}H_{0}
\end{pmatrix}= \begin{pmatrix}
\cos kd & \frac{i}{n}\sin kd \\
in \sin kd & \cos kd
\end{pmatrix} \begin{pmatrix}
E_{d} \\
Z_{0}H_{d}
\end{pmatrix}
\end{align}$$
If we ignore the normalization factor $Z_{0}$, and let $\delta=kd$, then we have:
$$\begin{align}
 & \begin{pmatrix}
E \\
H
\end{pmatrix}_{z=0}= \begin{pmatrix}
\cos\delta & \frac{i}{n}\sin\delta \\
in \sin\delta & \cos\delta
\end{pmatrix} \begin{pmatrix}
E \\
H
\end{pmatrix}_{z=d}
\end{align}$$
## (b)

Set $\delta= \frac{\pi}{2}$. Then the transfer matrix:
$$\begin{align}
\begin{pmatrix}
0 & \frac{i}{n} \\
in & 0
\end{pmatrix}
\end{align}$$
## (c)

We know that $E,H$ should be continuous since the material is an insulator and non-magnetic. Then the overall transfer matrix is:
$$\begin{align}
\begin{pmatrix}
0 & \frac{i}{n_{L}} \\
in_{L} & 0
\end{pmatrix} \begin{pmatrix}
0 & \frac{i}{n_{H}} \\
in_{H} & 0
\end{pmatrix} & = \begin{pmatrix}
- \frac{n_{H}}{n_{L}} & 0 \\
0 & - \frac{n_{L}}{n_{H}}
\end{pmatrix} \\
 & = \begin{pmatrix}
-1.517 & 0 \\
0 & -0.659
\end{pmatrix}
\end{align}$$
## (d)

For N HL pairs, we have:
$$\begin{align}
\begin{pmatrix}
- \frac{n_{H}}{n_{L}} & 0 \\
0 & - \frac{n_{L}}{n_{H}}
\end{pmatrix}^{N} & = \begin{pmatrix}
\left( - \frac{n_{H}}{n_{L}} \right)^{N } & 0 \\
0 & \left( - \frac{n_{L}}{n_{H}} \right)^{N}
\end{pmatrix}
\end{align}$$
## (e)

This is because for each HL pair, as the beam is going into H, then we get a $\pi$ phase shift in the reflection. The beam then go into L, which does not have the reflection phase shift. But as this beam reflects back, the optical path length is $\frac{\lambda_{0}}{2}$, which gives a $\pi$ phase shift. Then these two beams just constructively interfere to enhance reflection. The more HL pairs you have, the more enhancement you will get.
# Question 3
## (a)

The first reason could be that on the extended source, there is already a phase accumulation difference as the light propagate to the slits. Because the light are emitted from different spots, the distances between those spots and the slits are different. 

The second reason could be that the light from different spots are not coherent. 
## (b)

We now that the distance from the source to the plane of slits is $L$. The source has linear extension of $a$. Therefore under paraxial approximation, we have:
$$\begin{align}
\Delta \theta_{S}= \frac{a}{L}
\end{align}$$
## (c)

Pick a point on the extended source with height $y$. Then the pathlength difference to the two slits is:
$$\begin{align}
\Delta L & = \sqrt{ L^{2}+ \left( \frac{d}{2}+y \right)^{2} }- \sqrt{ L^{2}+\left(  \frac{d}{2}-y \right)^{2} } \\
 & \approx \sqrt{ L^{2}+ dy }- \sqrt{ L^{2}-dy } \\
 & =L\sqrt{ 1+ \frac{dy}{L^{2}} }- L\sqrt{ 1- \frac{dy}{L} } \\
 & \approx \frac{dy}{L}
\end{align}$$
So on the two ends of the source, the pathlength difference is at most:
$$\begin{align}
\frac{2d \frac{a}{2}}{L}= \frac{da}{L}
\end{align}$$
If this gives a destructive interference, then we get the coherent length:
$$\begin{align}
 & \frac{das}{}
\end{align}$$