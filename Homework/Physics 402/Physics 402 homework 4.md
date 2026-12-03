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
Then the $d_{\text{min}}= \frac{\lambda_{0}}{2n_{2}}$, which is two times larger than the $d$ we found in part (d). But the answer could also be that $n=0$, and you do not need the second film. 

# Question 2
## (a)

Say the field is propagating along z, and there is a reflected wave going opposite. Suppress the time-dependence $e^{i\omega t}$, we have:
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

On the extended source, the first issue is that the light from different spots are not coherent. They might be emitted with random phase. But even if when they are emitted, their phases are equal, spatial decoherence is still a problem.  There is already a phase accumulation difference as the light from two spots propagate to the slits. Because the light are emitted from different spots, the distances between those spots and the slits are different. This produce a phase difference that might destroy the coherence. 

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
 & =L\sqrt{ 1+ \frac{dy}{L^{2}} }- L\sqrt{ 1- \frac{dy}{L^{2}} } \\
 & \approx \frac{dy}{L}
\end{align}$$
So on the two ends of the source, the pathlength difference is at most:
$$\begin{align}
\frac{2a \frac{d}{2}}{L}= \frac{da}{L}
\end{align}$$
If this gives a destructive interference, then we get the coherent length:
$$\begin{align}
 & \frac{da}{L}= \frac{\lambda}{2} \\
\implies & l_{\text{coh}}\sim  d \sim \frac{L \lambda }{a}
\end{align}$$
## (d)

To have high visibility, we demand that the blurring effect from spatial decoherence must be weak. Therefore, the separation between the slits must be small. We must have:
$$d\ll l_{\text{coh}}\sim \frac{L\lambda}{a}$$
## (e)

$$\begin{align}
l_{\text{coh}} & \sim \frac{2 \times 600}{0.5} \\
 & = 2400\ \mu\text{m} \\
 & = 2.4mm
\end{align}$$
Since $1\text{ mm}< 2.4\text{ mm}$, we would observe relatively clear interference.
# Question 4
## (a)

We have:
$$\begin{align}
 & \nu= \frac{c}{\lambda} \\
\implies & \Delta \nu \approx \left|\frac{d}{d\lambda}\left(  \frac{c}{\lambda} \right)\right|\Delta  \lambda= \frac{c}{\lambda_{0}^{2}}\Delta \lambda
\end{align}$$
## (b)

We first compute:
$$\begin{align}
\tau_{c} & \sim \frac{1}{\Delta \nu} \\
 & = \frac{\lambda_{0}^{2}}{c \Delta \lambda} \\
 & = 60\text{ ps}
\end{align}$$
## (c)

We have:
$$\begin{align}
L_{c} & = c\tau_{c} \\
 & = 18\text{ mm}
\end{align}$$
## (d)

If the optical pathlength difference become $L_{c}$, then the temporal decoherence would destroy any pattern. So that the critical case is when $\Delta\text{OPL}=L_{c}=18\text{ mm}$.
## (e)

From the formula above, we know that $\tau_{c}\propto \frac{1}{\Delta \lambda}$. So it is easy to conclude that the lower $\Delta \lambda$ is, the larger $\tau_{c}$ would be. From a quantum mechanical point of view, know that $\tau_{c}\Delta E \geq \hbar$, then the more precise we know about the spectrum, the longer $\tau_{c}$ would be.
# Question 5
## (a)

For a single slit, we imagine that each point on the slit is emitting a spherical wave. Then We have:
$$\begin{align}
E(\mathbf{r}) & = \int_{\text{slit}} dy^{'} E_{0} \frac{e^{i\mathbf{k}\cdot(\mathbf{r}-\mathbf{r}^{'})}}{|\mathbf{r}-\mathbf{r}^{'}|} 
\end{align}$$
Under paraxial approximation, we have $|\mathbf{r}-\mathbf{r}^{'}|\approx L$, where $L$ is the distance between the slit and the screen. Also:
$$\begin{align}
\mathbf{k}\cdot(\mathbf{r}-\mathbf{r}^{'})\approx -k y^{'}\sin \theta+kL
\end{align}$$
The minus sign is due to when we are above the central axis, then the optical pathlength are all smaller than the optical pathlength of beams emitting from the center of the slit. Then:
$$\begin{align}
 E(\mathbf{r}) & \approx \frac{e^{ikL}}{L}E_{0}\int_{-a /2}^{a /2} dy^{'} e^{-iky^{'}\sin \theta} \\
 & = \frac{e^{ikL}}{L}E_{0} i \frac{1}{k\sin \theta} \left( e^{-ik \frac{a}{2}\sin \theta}- e^{ik \frac{a}{2}\sin \theta} \right) \\
 & = \frac{e^{ikL}}{L} \frac{2E_{0}}{k\sin \theta} \sin\left(   \frac{1}{2}ka \sin \theta \right) \\
 & = \frac{aE_{0}}{L}e^{ikL} \text{sinc}\left(  \frac{1}{2}ka\sin \theta \right)
\end{align}$$
Let $\frac{1}{2}ka \sin \theta=\frac{\pi a}{\lambda}\sin \theta=\beta$. Then:
$$\begin{align}
I(\theta) & \propto \left| \frac{aE_{0}}{L} \right|^{2} \text{sinc}^{2}( \beta)
\end{align}$$
Obviously, $| \frac{aE_{0}}{L} |^{2}\propto I_{0}$, with the correct proportionality constant for intensity. Since it is just what we get when we take $\theta=0$. Then:
$$\begin{align}
I(\theta)=I_{0}\text{sinc}^{2} \beta= I_{0}\left(  \frac{\sin \beta}{\beta} \right)^{2}
\end{align}$$
## (b)

Know that the minimum must corresponds to $\beta=n\pi,\ n\neq 0$. We must have:
$$\begin{align}
 & \beta_{1}= \pi\implies \sin\theta_{1}= \frac{\lambda}{a} \\
 & \beta_{2}= 2\pi \implies \sin \theta_{2}= \frac{2\lambda}{a}
\end{align}$$
Then:
$$\begin{align}
\Delta \theta & = \theta_{2}-\theta_{1} \\
 & \approx \sin \theta_{2}-\sin \theta_{1} \\
 & = \frac{\lambda}{a}
\end{align}$$
## (c)

Similar to part (a), we derive the double slit field:
$$\begin{align}
E(Y) & \approx \frac{e^{ikL}}{L}E_{0} \left(\int_{\text{slit1}} dy^{'}e^{-iky^{'}\sin \theta}+\int_{\text{slit2}} dy^{'}e^{-iky^{'}\sin \theta}\right) \\
 & = \frac{e^{ikL}}{L}E_{0}i \frac{1}{k\sin \theta}\left[  e^{-ik \frac{d}{2}\sin \theta}\left( e^{-ik \frac{a}{2}\sin \theta}- e^{ik \frac{a}{2}\sin \theta} \right)+ e^{ik \frac{d}{2}\sin \theta}\left( e^{-ik \frac{a}{2}\sin \theta}-e^{ik \frac{a}{2}\sin \theta} \right)  \right] \\
 & = \frac{e^{ikL}} {L} \frac{4E_{0}}{k\sin \theta}\sin\left(  \frac{1}{2}ka\sin \theta \right)\cos\left(  \frac{1}{2}kd\sin \theta \right) \\
 & = 2E_{0} \frac{ae^{ikL}}{L} \left(  \frac{\sin \beta}{\beta} \right)\cos \alpha,\ \alpha= \frac{1}{2}kd\sin \theta= \frac{\pi d}{\lambda}\sin \theta
\end{align}$$
Then:
$$\begin{align}
I_{} & \propto \left|  \frac{2E_{0}a}{L}  \right|^{2} \left(  \frac{\sin \beta}{\beta} \right)^{2}\cos ^{2}\alpha
\end{align}$$
Obviously, when $\theta=0$, we get $I_{0}\propto \left| \frac{2E_{0}a}{L} \right|^{2}$ with the correct proportionality constant for intensity. Then:
$$\begin{align}
I= I_{0}\left(  \frac{\sin \beta}{\beta} \right)^{2}\cos ^{2}\alpha
\end{align}$$
## (d)

Know that $a\ll d$. So $\left(  \frac{\sin \beta}{\beta} \right)^{2}$ is the envelope.  Then the maxima are given by the fast oscillation part. We have:
$$\begin{align}
 & \alpha= n\pi \\
\implies & \sin \theta= \frac{n\lambda}{d}
\end{align}$$
Then the angular spacing is:
$$\begin{align}
 & \Delta \theta = \frac{\lambda}{d} =1.25 \times 10^{-3}\text{ rad}
\end{align}$$
## (e)

Single slit minima are given by:
$$\begin{align}
 & \beta= n\pi,\ n\neq 0 \\
\implies & \theta= \frac{n\lambda}{a}
\end{align}$$
Double slit maxima are given by:
$$\theta= \frac{m\lambda}{d}$$
Set:
$$\begin{align}
 & \frac{m\lambda}{d}= \frac{n\lambda}{a} \\
\implies & m= \frac{d}{a}n=4n
\end{align}$$
So the $n$th single slit minimum coincide with the $4n$th double slit maximum.
# Question 6
## (a)

We have:
$$\begin{align}
\theta_{\text{min}} & = \frac{1.22\lambda}{D} \\
 & = 3.355 \times 10^{-6}\text{ rad}
\end{align}$$
## (b)

We set:
$$\begin{align}
 & \theta_{\text{min}}= \frac{\Delta L}{R} \\
\implies & \Delta L= R \theta_{\text{min}} = 3.355 \times 10^{-5}\text{ ly}
\end{align}$$
## (a)

We calculate:
$$\begin{align}
\text{NA} & = n\sin \alpha \\
 & \approx 1.299
\end{align}$$
## (b)

We compute:
$$\begin{align}
y_{\text{min}} & = \frac{0.61\lambda}{\text{NA}} \\
 & \approx 258.27\text{ nm}
\end{align}$$
## (c)

We know that in microscope, the object should be around the focal point of the objective lens. We know that the objective has angular resolution $\theta_{\text{min}}$. So this restricts the spatial resolution to:
$$\begin{align}
y_{\text{min}} & = f \theta_{\text{min}} \\
 & = \frac{1.22 f\lambda}{nD}
\end{align}$$
Here I add $n$ in the denominator, because we assume that the lens is submerges in a medium with refraction index $n$. Then:
$$\begin{align}
y_{\text{min}} & = \frac{1.22f\lambda}{n 2f\sin \alpha} \\
 & = \frac{0.61\lambda}{n\sin \alpha} \\
 & = \frac{0.61\lambda}{\text{NA}}
\end{align}$$
# Question 7
## (a)

We calculate:
$$\begin{align}
 & n_{2} \sin \theta_{t}=n_{1} \sin \theta_{i} \\
\implies & \theta_{t} = \text{arcsin}\left(  \frac{n_{1}}{n_{2}}\sin \theta_{i} \right) = \text{arcsin}\left(  \frac{\sqrt{ 2 }}{3} \right)\approx 28.1^{\circ}
\end{align}$$
## (b)

The boundary conditions we are using are:
$$\begin{align}
 & \nabla \times \mathbf{E}=- \frac{\partial \mathbf{B}}{\partial t},\ \nabla \times \mathbf{B}=0
\end{align}$$
with the assumption that the material is an insulator. 

Assume TE incidence. Then the first boundary condition gives continuity of transverse part of the $E$ field:
$$E_{i}+E_{r}=E_{t}$$
The second boundary condition gives the continuity of the transverse part of the $B$ field:
$$\begin{align}
B_{r}\cos \theta_{i}-B_{i}\cos\theta_{i}=-B_{t}\cos \theta_{t}
\end{align}$$
Know that $B= \frac{E}{v}\propto nE$. Then:
$$\begin{align}
n_{1}E_{r}\cos \theta_{i}-n_{1}E_{i} \cos \theta_{i}=-n_{2}E_{t}\cos \theta_{t}
\end{align}$$
Then we solve:
$$\begin{align}
r_{s} & = \frac{E_{r}}{E_{i}} \\
 & = \frac{n_{1}\cos \theta_{i}-n_{2}\cos \theta_{t}}{n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t}}
\end{align}$$
## (c)

Assume TM incidence. Then the first boundary condition gives:
$$\begin{align}
E_{i}\cos \theta_{i}-E_{r}\cos \theta_{i}=E_{t}\cos \theta_{t}
\end{align}$$
The second boundary condition gives:
$$\begin{align}
 & B_{i}+B_{r}=B_{t} \\
\implies & n_{1}(E_{i}+E_{r})=n_{2}E_{t}
\end{align}$$
Then we solve:
$$\begin{align}
r_{p} & = \frac{E_{r}}{E_{i}} \\
 & = \frac{n_{2}\cos \theta_{i}-n_{1}\cos \theta_{t}}{n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t}}
\end{align}$$
## (d)

We calculate:
$$\begin{align}
\cos \theta_{t}= \sqrt{ 1- \frac{2}{9} }= \frac{\sqrt{ 7 }}{3}
\end{align}$$
Then:
$$\begin{align}
r_{s} & = \frac{\frac{\sqrt{ 2 }}{2}- 1.5 \times \frac{\sqrt{ 7 }}{3}}{ \frac{\sqrt{ 2 }}{2}+ 1.5 \times \frac{\sqrt{ 7 }}{3}} \\
 & \approx -0.303
\end{align}$$
$$\begin{align}
r_{p} & = \frac{1.5 \times \frac{\sqrt{ 2 }}{2}- \frac{\sqrt{ 7 }}{3}}{1.5\times \frac{\sqrt{ 2 }}{2}+ \frac{\sqrt{ 7 }}{3}} \\
 & \approx 0.092
\end{align}$$
## (e)

$r_{s}<0$, meaning that for the TE component, there would be a $\pi$ phase shift. $r_{p}>0$, meaning that for the TM component, there is no phase shift.
# Question 8
## (a)

This is because the reflectance and transmittance are defined in terms of the power ratio. To calculate them, we take account of the effective surface area. The effective surface area for the incident and reflected beams are the same because $\theta_{i}=\theta_{r}$. But the effective surface area for the incident and transmitted beams are different because $\theta_{i}\neq \theta_{t}$.
## (b)

Know that:
$$\begin{align}
\mathbf{S} & = \mathbf{E}\times \mathbf{H}
\end{align}$$
So after dotting with the normal surface, we obtain $P=\mathbf{S}\cdot \mathbf{A}\propto \cos \theta$. After studying the angle, we also study the magnitude. Know that $H\sim \frac{B}{\mu}\sim \frac{k}{\mu \omega}E\sim \frac{n}{\mu c}E$ in magnitude. So $P\propto |E|^{2}n$. Therefore:
$$\begin{align}
T & = \frac{P_{t}}{P_{i}} \\
 & = \frac{|E_{t}|^{2}}{|E_{i} |^{2}} \frac{\cos ^{}\theta_{t}}{\cos ^{}\theta_{i}} \frac{n_{2}}{n_{1}} \\
 & = \frac{n_{2}\cos \theta_{t}}{n_{1}\cos \theta_{i}}|t|^{2}
\end{align}$$
## (c)

For TE, we have:
$$\begin{align}
t_{s} & = \frac{2n_{1}\cos \theta_{i}}{n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t}}
\end{align}$$
Then:
$$\begin{align}
T_{s} & = \frac{4n_{1}n_{2}\cos \theta_{i}\cos \theta_{t}}{(n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t})^{2}} \\
 & \approx 0.908
\end{align}$$
## (d)

We have:
$$\begin{align}
R_{s} & = |r_{s}|^{2} \\
 & = \frac{(n_{1}\cos \theta_{i}-n_{2}\cos \theta_{t})^{2}}{(n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t})^{2}} \\
 & \approx 0.0920
\end{align}$$
Clearly if we add them, we get $1$. Or in a formal way:
$$\begin{align}
R_{s}+T_{s} & = \frac{4n_{1}n_{2}\cos \theta_{t}\cos \theta_{i}+(n_{1}\cos \theta_{i}-n_{2}\cos \theta_{t})^{2}}{(n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t})^{2}} \\
 & = \frac{(n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t})^{2}}{(n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t})^{2} } \\
 & = 1
\end{align}$$
## (e)

For TM, we have:
$$\begin{align}
t_{p} & = \frac{n_{1}}{n_{2}}(1+r_{p}) \\
 & = \frac{n_{1}}{n_{2}} \frac{2n_{2}\cos \theta_{i}}{n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t}} \\
 & = \frac{2n_{1}\cos \theta_{i}}{n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t}}
\end{align}$$
Then:
$$\begin{align}
T_{p} & = \frac{n_{2}\cos \theta_{t}}{n_{1}\cos \theta_{i}} \frac{4n_{1}^{2}\cos ^{2} \theta_{i}}{(n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t})^{2}} \\
 & = \frac{4n_{1}n_{2}\cos \theta_{i}\cos \theta_{t} }{(n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t})^{2}}
\end{align}$$
We also have:
$$\begin{align}
R_{p} & = |r_{p} |^{2} \\
 & = \frac{(n_{2}\cos \theta_{i}-n_{1}\cos \theta_{t})^{2}}{(n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t})^{2}}
\end{align}$$
Then it is easy to see that:
$$\begin{align}
T_{p}+R_{p} & = \frac{4n_{1}n_{2}\cos \theta_{i}\cos \theta_{t}+(n_{2}\cos \theta_{i}-n_{1}\cos \theta_{t})^{2}}{(n_{2}\cos \theta_{i}+n_{1}\cos \theta_{t})^{2}} \\
 & = 1
\end{align}$$
The refractive index $n$ enters because the irradiance scales as $I = \frac{1}{2}n\epsilon_0 c \vert{}E\vert{}^2$ due to the medium's wave admittance ($H \propto nE$), while $\cos\theta$ accounts for the projection of the beam cross-sectional area ($A_{\text{beam}} = A_{\text{int}}\cos\theta$) onto the same illuminated interface area $A_{\text{int}}$.
# Question 9
## (a)

For TM mode, we set:
$$\begin{align}
 & r_{p}=0 \\
\implies & n_{2}\cos \theta_{i}=n_{1}\cos \theta_{t}
\end{align}$$
On the other hand, we have:
$$\begin{align}
n_{2}\sin \theta_{t}=n_{1}\sin \theta_{i}
\end{align}$$
The only possible solution for $\theta_{i},\theta_{t}\in\left[ 0, \frac{\pi}{2} \right]$ is $\theta_{t}+\theta_{i}= \frac{\pi}{2}$. Then:
$$\begin{align}
 & n_{2} \sin \left( \frac{\pi}{2}- \theta_{i} \right)=n_{1}\sin \theta_{i} \\
\implies & \tan \theta_{i}=\tan \theta_{B}= \frac{n_{2}}{n_{1}}
\end{align}$$
## (b)

We calculate:
$$\begin{align}
\theta_{B} & = \arctan\left(  \frac{n_{g}}{n_{a}} \right)= \arctan\left(  \frac{3}{2} \right)= 56.3^{\circ}
\end{align}$$
## (c)

In the derivation above, we have just shown that $\theta_{B}+\theta_{t}=90^{\circ}$.
## (d)

If we are in TE mode, we set:
$$\begin{align}
 & r_{s}=0 \\
\implies & n_{1}\cos \theta_{i}=n_{2}\cos \theta_{t} \\
\end{align}$$
We also have:
$$n_{1}\sin \theta_{i}=n_{2}\sin \theta_{t}$$
When $n_{1}\neq n_{2}$, squaring both equations and add them:
$$\begin{align}
 & n_{1}^{2}=n_{2}^{2} \rightarrow \leftarrow
\end{align}$$
which is impossible. 
## (a)

If the transmission angle is $90^{\circ}$, we have:
$$\begin{align}
 & n_{1}\sin \theta_{c}=n_{2} \sin 90^{\circ} \\
\implies & \sin \theta_{c}= \frac{n_{2}}{n_{1}}
\end{align}$$
## (b)

We have:
$$\begin{align}
\theta_{c} & = \arcsin\left(  \frac{n_{a}}{n_{g}} \right) =\arcsin\left(  \frac{2}{3} \right)\approx 41.8^{\circ}
\end{align}$$
This angle is identical for TE and TM polarizations because the derivation does not rely on laws involving polarization. We simply use Snell's law, which is the same for both TE and TM.
# Question 10
## (a)

For TE wave, we have:
$$\begin{align}
 & \hat{\mathbf{k}}_{i}= (\sin 50^{\circ}, 0, -\cos 50^{\circ}) \\
 & \hat{\mathbf{E}}_{i}= (0,-1,0) \\
 & \hat{ \mathbf{H}}_{i}=(-\cos 50^{\circ}, 0,-\sin 50^{\circ})
\end{align}$$
And also:
$$\begin{align}
 & \hat{\mathbf{k}}_{r}= (\sin 50^{\circ},0,\cos 50^{\circ}) \\
 & \hat{\mathbf{E}}_{r}= (0,-1,0) \\
 &  \hat{\mathbf{H}}_{r}= (\cos 50^{\circ},0,-\sin 50^{\circ})
\end{align}$$
## (b)

For TM wave, we have:
$$\begin{align}
 & \hat{\mathbf{E} }_{i}=(\cos 50^{\circ}, 0, \sin 50^{\circ}) \\
 & \mathbf{H}_{i}=(0,-1,0)
\end{align}$$
## (c)

We have:
$$\begin{align}
 & \nabla \times \mathbf{E}=- \mu_{0}\frac{\partial \mathbf{H} }{\partial t} \\
\implies & \nabla \times(\nabla \times \mathbf{E})=-\mu_{0} \frac{\partial^{2}}{\partial^{} t^{2}}\epsilon \mathbf{E} \\
\implies & -\nabla^{2}\mathbf{E}=- \mu_{0}\epsilon \frac{\partial^{2}}{\partial t^{2}}\mathbf{E} \\
\implies & \left(  \mu_{0}\epsilon \frac{\partial^{2}}{\partial t^{2}}-\nabla^{2} \right)\mathbf{E}=0
\end{align}$$
where we assume that there is no charge, so that $\nabla \cdot \mathbf{E}=0$. Let $\mathbf{E}\propto e^{i(\mathbf{k}\cdot \mathbf{r}-\omega t)}=e^{i(k^{x}x+k^{z}z-\omega t)}$. Substitute this into the equation above to obtain:
$$\begin{align}
 & \mu_{0}\epsilon \omega^{2}-(k^{x})^{2}-(k^{z})^{2}=0 \\
\implies & \mu_{0}\epsilon c^{2}k_{0}^{2}=(k^{x})^{2}+(k^{z})^{2} \\
\implies & \left(  \frac{c}{v} \right)^{2}k_{0}^{2}=(k^{x})^{2}+(k^{z})^{2} \\
\implies & n_{2}^{2}k_{0}^{2}=(k^{x}_{t})^{2}+(k^{z}_{t} )^{2}
\end{align}$$
Here we assume that $\mu_{r}=1$, and in the last step we substitute the transmission wave vector. By Snell's law we know that:
$$\begin{align}
k_{t}^{x}=k_{i}^{x}=k_{i} \sin \theta_{i}= n_{1}k_{0}\sin \theta_{i}
\end{align}$$
Then:
$$\begin{align}
  k_{t}^{z} & =\sqrt{ n_{2}^{2}k_{0}^{2}-n_{1}^{2}k_{0}^{2}\sin ^{2}\theta_{i} } 
\end{align}$$
If $\sin\theta_{i}> \frac{n_{2}}{n_{1}}$, then we have:
$$\begin{align}
k^{z}_{t} & = i k_{0}\sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }
\end{align}$$
If we switch to the notation in the problem, we have:
$$\begin{align}
k_{Z_{2}}= ik_{0}\sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }
\end{align}$$
Then the transmitted field decays as:
$$\begin{align}
E_{t}\propto e^{i(k_{t}^{x}x+k_{Z_{2}}z-\omega t)}=e^{i(k_{t}^{x}x-\omega t)}e^{-\kappa z}\propto \exp(-\kappa z),\qquad \kappa=k_{0}\sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }
\end{align}$$
## (d)

Know that $\mathbf{H}\propto \mathbf{k}\times \mathbf{E}$. If $\mathbf{E}\\ \propto \cos(\omega t)$. Since $\mathbf{k}=(k^{x}_{t},0,i\kappa)$. So $H_{z}\propto k_{i}^{x}\cos(\omega t)$, $H_{x}\propto \kappa \sin(\omega t)$. The reason why we are having a sin is because the $i$ carried by $\kappa$ gives a phase shift of $\frac{\pi}{2}$. So:
$$\begin{align}
 & \mathbf{S}=\mathbf{E}\times \mathbf{H}
\end{align}$$
Then:
$$\begin{align}
S_{z} & = E_{x}H_{y}-E_{y}H_{x} \\
 & = -E_{y}H_{x} \\
 & \propto \sin(\omega t)\cos(\omega t)\propto \sin(2\omega t)
\end{align}$$
Then the power transmitted is $\propto \langle \sin 2\omega t\rangle$. But $\int_{0}^{T}dt \sin(2\omega t)=0$. So we must have $S_{z}=0$. 
## (e)

Recall:
$$\begin{align}
\cos \theta_{t} & = \sqrt{ 1-\sin ^{2}\theta_{t} } \\
 & = \sqrt{ 1- \frac{n_{1}^{2}}{n_{2}^{2}}\sin ^{2}\theta_{i} } \\
 & = \frac{i}{n_{2}}\sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }
\end{align}$$
If we look at:
$$\begin{align}
r_{s} & = \frac{n_{1}\cos \theta_{i}-n_{2}\cos \theta_{t}}{n_{1}\cos \theta_{i}+n_{2}\cos \theta_{t}} \\
 & = \frac{n_{1}\cos \theta_{i}- i \sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }}{n_{1}\cos \theta_{i}+i \sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }}
\end{align}$$
Then the numerator and denominator are complex conjugate. So $|r_{s}|=1$. And:
$$\begin{align}
\text{arg}  (r_{s}) & = -2\arctan\left(  \frac{\sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }}{n_{1}\cos \theta_{i}} \right)
\end{align}$$
For the same reason, the denominator and numerator of $r_{p}$ are also complex conjugate. So $|r_{p}|=1$. By replacing $n_{1}\leftrightarrow n_{2}$, we get:
$$\begin{align}
\text{arg}(r_{p})=-2 \arctan\left(  \frac{n_{1}}{n_{2}^{2}} \frac{\sqrt{ n_{1}^{2}\sin ^{2}\theta_{i}-n_{2}^{2} }}{\cos \theta_{i}} \right)
\end{align}$$
The arguments are different in general.
## (f)

An incident linearly polarized wave with equal TE and TM components consists of two orthogonal field components of equal amplitude $E_0$ oscillating in phase. Upon total internal reflection, $\vert{}r_s\vert{} = \vert{}r_p\vert{} = 1$ preserves the equal amplitudes, while the unequal phase shifts are given by the unequal arguments. So the two orthogonal oscillations are out of step and the electric field traces an ellipse.







