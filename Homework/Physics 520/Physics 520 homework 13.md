# Problem 1
## (a)

We know from DC Josephson effect that:
$$\begin{align}
J_{s} & = J_{c}\sin\left( \theta_{L}-\theta_{R}- \frac{2\pi}{\phi_{0}}\int_{R}^{L} d\mathbf{r}\cdot \mathbf{A} \right)
\end{align}$$
Here the integral should be taken across the penetration depth, into where the phase has become a constant, so that $\theta_{L}-\theta_{R}=\Delta \theta$ is a constant. We compute:
$$\begin{align}
\int d\mathbf{r}\cdot \mathbf{A} & = \int_{ \frac{d}{2}+\lambda}^{- \frac{d}{2}- \lambda}dx (-By) & = By(d+2\lambda)
\end{align}$$
So we have:
$$\begin{align}
J_{s} & = J_{c}\sin\left( \theta_{L}-\theta_{R}- \frac{2\pi}{\phi_{0}}By(d+2\lambda) \right) \\
 & = J_{c}\sin(\Delta \phi-ky),\ k= \frac{2\pi B(d+2\lambda)}{\phi_{0}}
\end{align}$$
By setting $d^{'}=d+2\lambda$, we obtain the expression in the prblem.
## (b)

We integrate:
$$\begin{align}
I_{s} & = \int d^{2}r J_{s} \\
 & = J_{c}L \int_{-\frac{L}{2}}^{\frac{L}{2}} dy \sin(\Delta \phi-ky) \\
 & = \frac{J_{c}L}{k }\left[ \cos\left(  \frac{\pi Bd^{'}L}{\phi_{0}}-\Delta \phi \right) - \cos\left(  \frac{\pi Bd^{'}L}{\phi_{0}}+\Delta \phi \right)\right] \\
 & = \frac{J_{c}L}{k}\left[ \cos\left(  \frac{\pi \phi}{\phi_{0}}-\Delta \phi \right)-\cos\left(  \frac{\pi \phi}{\phi_{0}}+\Delta \phi \right) \right] \\
 & = \frac{J_{c}L^{2}\phi_{0}}{2\pi Bd^{'}L}\left[  \cos \frac{\pi \phi }{\phi_{0} }\cos \Delta \phi+\sin \frac{\pi \phi}{\phi_{0}}\sin \Delta \phi-\cos \frac{\pi \phi}{\phi_{0}}\cos \Delta \phi+\sin \frac{\pi \phi}{\phi_{0}}\sin \Delta \phi  \right] \\
 & = \sin \Delta \phi \frac{J_{c}L^{2}}{\pi \phi /\phi_{0}} \sin\left(  \frac{\pi \phi}{\phi_{0}} \right) \\
 & = I_{\text{max}} \frac{\sin( \pi \phi /\phi_{0})}{\pi \phi /\phi_{0}},\ I_{\text{max}}=  J_{c}L^{2} \sin \Delta \phi
\end{align}$$
Notice that this is just a sinc function. So the pattern should look like:
![[9d463c81ee183d474db751537d73f83b.jpg|centering|300]]
# Problem 2
## (a)

We have:
$$\begin{align}
[N,\theta]  & = \left[  \frac{1}{i} \frac{\partial}{\partial \theta},\theta \right] \\
 & =   \frac{1}{i} \frac{\partial}{\partial \theta}\theta-  \frac{1}{i}\theta \frac{\partial}{\partial \theta} \\
 & =  \frac{1}{i} \frac{\partial \theta}{\partial \theta}+ \frac{1}{i}\theta \frac{\partial}{\partial \theta}- \frac{1}{i} \theta \frac{\partial}{\partial \theta} \\
 & = \frac{1}{i} \frac{\partial \theta}{\partial \theta} \\
 & = -i
\end{align}$$
Here we just applied the chain rule. The derivation may look strange because we suppress the variable the operator should act on. 

Next we compute $[H,N]$. We assume that $H$ is some polynomial of $\theta$. Then we first study:
$$\begin{align}
[\theta^{n},N] & = \theta^{n}N-N\theta^{n} \\
 & = \theta^{n-1}(i+N\theta)-N\theta^{n} \\
 & = i\theta^{n-1}+\theta^{n-1}N\theta -N\theta^{n}
\end{align}$$
But:
$$\begin{align}
\theta^{n-1}N\theta &  = \theta^{n-2}(i+N\theta)\theta \\
 & = i\theta^{n-1}+\theta^{n-1}N\theta^{2} 
\end{align}$$
So we keep commuting $\theta$ through $N$ to the left, and finally we get:
$$\begin{align}
[\theta^{n},N] & = ni \theta^{n-1}+N\theta^{n}-N\theta^{n} \\
 & = i n \theta^{n-1} \\
 & = i \frac{\partial \theta^{n}}{\partial \theta}
\end{align}$$
So:
$$\begin{align}
[H,N] & = i \frac{\partial H}{\partial \theta}
\end{align}$$
Similarly, we can compute $[H,\theta]$. We get:
$$\begin{align}
[N^{n},\theta] & = -in N^{n-1} \\
 & = -i \frac{\partial N^{n}}{\partial N}
\end{align}$$
So:
$$\begin{align}
[H,\theta]=-i \frac{\partial H}{\partial N}
\end{align}$$
So the equations of motion are:
$$\begin{align}
 & i\hbar \frac{dN}{dt}=i \frac{\partial H}{\partial \theta} \\
 & i\hbar \frac{d\theta}{dt}=-i \frac{\partial H}{\partial N}
\end{align}$$
## (b)

Let $\ket{N_{L},N_{R}}$ be the state of the system, where $N_{L},N_{R}$ represent the number of cooper pairs. We observe that:
$$\begin{align}
[N_{L},e^{i\theta_{L}}] & = \sum_{n}\left[ N_{L}, \frac{(i\theta_{L})^{n}}{n!} \right] \\
 & = \sum_{n} \frac{1}{n!}(-in)i^{n}\theta_{L}^{n-1} \\
 & = \sum_{n} \frac{(i\theta_{L})^{n-1}}{(n-1)!} \\
 & = e^{i\theta_{L}} 
\end{align}$$
Know that $\ket{N_{L},N_{R}}$ is an eigenstate of $N_{L}$ with $N_{L}\ket{N_{L},N_{R}}=N_{L}\ket{N_{L},N_{R}}$. Then it is natural to compute:
$$\begin{align}
N_{L}(e^{i\theta_{L}}\ket{N_{L},N_{R}} ) & = ([N_{L},e^{i\theta_{L}}]+e^{i\theta_{L}}N_{L})\ket{N_{L},N_{R}}  \\
 & = (e^{i\theta_{L}}+e^{i\theta_{L}}N_{L})\ket{N_{L},N_{R}} \\
 & = e^{i\theta_{L}}(N_{L}+1)\ket{N_{L},N_{R}}  
\end{align}$$
Then we have $e^{i\theta_{L}}\ket{N_{L},N_{R}}=\ket{N_{L}+1,N_{R}}$. Similarly, we can show that:
$$\begin{align}
 & e^{-i\theta_{L}}\ket{N_{L},N_{R}}=\ket{N_{L}-1,N_{R}} \\
 & e^{i\theta_{R}}\ket{N_{L},N_{R}} =\ket{N_{L},N_{R}+1}  \\
 & e^{-i\theta_{R}}\ket{N_{L},N_{R}} =\ket{N_{L},N_{R}-1} 
\end{align}$$
Then by tight binding, we write down the tunelling hamiltonian:
$$\begin{align}
H_{\text{t}} & = -t \sum_{N_{L},N_{R}} (\ket{N_{L}+1,N_{R}-1}\bra{N_{L},N_{R}}+ \ket{N_{L}-1,N_{R}+1} \bra{N_{L},N_{R}}   ) \\
 & = -t \sum \left(e^{i(\theta_{L}-\theta_{R})} \ket{N_{L},N_{R}} \bra{N_{L},N_{R}} +e^{i(\theta_{R}-\theta_{L})}\ket{N_{L},N_{R}} \bra{N_{L},N_{R}} \right) \\
 & = -2t\cos(\theta_{L}-\theta_{R}) \sum \ket{N_{L},N_{R}} \bra{N_{L},N_{R}}  \\
 & = -2t \cos(\theta_{L}-\theta_{R})
\end{align}$$
And there is also an EM energy:
$$\begin{align}
H_{\text{EM}} & = \frac{Q^{2}}{2C} \\
 & = \frac{(2e)^{2}}{2C}N^{2} \\
 & = \frac{(2e)^{2}}{2C}\left(   \frac{N_{L}-N_{R}}{2}  \right)^{2} \\
 & = \frac{e^{2}}{2C}(N_{L}-N_{R})^{2}
\end{align}$$
Here $N$ is the number of Cooper pairs transferred from $R$ to $L$, and we take $e > 0$ as the elementary charge magnitude so that each Cooper pair carries charge $-2e$ (giving $Q = -2eN$). Then the hamiltonian is:
$$\begin{align}
H & = -2t\cos(\theta_{L}-\theta_{R})+ \frac{e^{2}}{2C}(N_{L}-N_{R})^{2} \\
 & = -2t\cos \theta+ \frac{2e^{2}}{C}N^{2}
\end{align}$$
where $\theta=\theta_{L}-\theta_{R},\ N= \frac{N_{L}-N_{R}}{2}$. We have:
$$\begin{align}
[ N,\theta ] & = \left[  \frac{N_{L}-N_{R}}{2},\theta_{L}-\theta_{R}  \right] \\
 & = \frac{1}{2}[N_{L},\theta_{L}]+ \frac{1}{2}[N_{R},\theta_{R}] \\
 & = -i
\end{align}$$
Then we have the equation of motion:
$$\begin{align}
i\hbar \frac{dN}{dt} & = [H,N] \\ & = i \frac{\partial H}{\partial \theta} \\

 & = i \frac{\partial}{\partial \theta}\left( -2t\cos \theta+ \frac{2e^{2}}{C}N^{2} \right) \\
 \implies \frac{dN}{dt} & = \frac{2t}{\hbar}\sin \theta
\end{align}$$
Then the current flowing from $L$ to $R$ is:
$$\begin{align}
I_{s} & = -\frac{dQ}{dt} = 2e \frac{dN}{dt} \\
 & = \frac{4et}{\hbar}\sin \theta \\
 & = I_{c}\sin \theta
\end{align}$$
We derived the DC Josephson effect. Next, we compute:
$$\begin{align}
i\hbar \frac{d\theta}{dt} & = [H,\theta] \\
 & = -i \frac{\partial H}{\partial N} \\
  & = -i \frac{\partial}{\partial N}\left( -2t\cos \theta+ \frac{2e^{2}}{C}N^{2} \right) \\
\implies \frac{d\theta}{dt} & = - \frac{4e^{2}}{C\hbar}N=  \frac{2eQ}{C\hbar}= \frac{2eV}{\hbar}
\end{align}$$
We can integrate to obtain:
$$\begin{align}
\theta & = \theta_{L}-\theta_{R}+ \frac{2eV}{\hbar}t
\end{align}$$
We substitute this phase shift into the DC Josephson effect to get:
$$\begin{align}
I_{s} & = I_{c}\sin\left( \theta_{L}-\theta_{R}+ \frac{2eV}{\hbar}t \right)
\end{align}$$
## (c)

We have the Kirchhoff's loop:
$$\begin{align}
V & = I_{s}R+V_{J}
\end{align}$$
Let $\varphi= \theta_{L}-\theta_{R}+ \frac{2eV_{J}}{\hbar }t$ be the phase of the Josephson current. Then $V_{J}= \frac{\partial \varphi}{\partial t} \frac{\hbar}{2e}$. Then we have:
$$\begin{align}
V & = I_{c}R\sin \varphi+ \frac{\hbar}{2e} \frac{\partial \varphi}{\partial t} 
\end{align}$$
We solve:
$$\begin{align}
 &  \frac{d\varphi}{V-I_{c}R \sin \varphi}= \frac{2e}{\hbar} dt \\
\implies &  \int \frac{d\varphi}{V-I_{c}R \sin \varphi}= \frac{2e}{\hbar}t
\end{align}$$
It suffices to evaluate the integral:
$$\begin{align}
\int \frac{dx}{c- \sin x} & = \int \frac{dx}{c\left( \sin ^{2} \frac{x}{2}+ \cos ^{2} \frac{x}{2} \right)-2 \sin \frac{x}{2}\cos \frac{x}{2}} \\
 & = \int \frac{\sec ^{2} \frac{x}{2} dx}{c\left( 1+ \tan ^{2} \frac{x}{2} \right)-2\tan \frac{x}{2} } \\
 & = 2\int \frac{d \left( \tan  \frac{x}{2} \right)}{c\left( 1+\tan ^{2} \frac{x}{2} \right)-2 \tan \frac{x}{2}},\ c>1
\end{align}$$
Let $u= \tan \frac{x}{2}- \frac{1}{c}$, then:
$$\begin{align}
\int \frac{dx}{c-\sin x} & = \frac{2}{c} \int \frac{du}{u^{2}+\left( 1- \frac{1}{c^{2}} \right)} \\
 & = \frac{2}{\sqrt{ c^{2}-1 }}\arctan\left(  \frac{u}{\sqrt{ 1- \frac{1}{c^{2}} }} \right)
\end{align}$$
Then:
$$\begin{align}
 & \int \frac{d\varphi}{V-I_{c}R\sin \varphi}   =  \frac{2}{\sqrt{ c^{2}-1 }}\arctan\left(  \frac{\tan \frac{\varphi}{2}- \frac{1}{c}}{\sqrt{ 1- \frac{1}{c^{2}} }} \right)= \frac{2e I_{c}R}{\hbar}t+B \\
\implies & \sqrt{ 1- \frac{1}{c^{2}} }\tan\left( \sqrt{ c^{2}-1 }  \frac{e I_{c}R}{\hbar}t+\frac{B}{2} \right)+ \frac{1}{c}= \tan \frac{\varphi }{2}
\end{align}$$
Next we compute:
$$\begin{align}
I_{c}\sin \varphi & = I_{c}\frac{2\tan \frac{\varphi}{2}}{1+ \tan ^{2} \frac{\varphi}{2}} 
\end{align}$$
Let $\psi=\sqrt{ c^{2}-1 } \frac{e I_{c}R}{\hbar}t+\frac{B}{2}$. Then we have:
$$\begin{align}
2 \tan \frac{\varphi}{2} & = 2 \sqrt{ 1- \frac{1}{c^{2}} }\tan \psi+ \frac{1}{c} \\
 & = \frac{\frac{1}{c}\cos \psi+ 2 \sqrt{ 1- \frac{1}{c^{2}} }\sin \psi}{\cos \psi}
\end{align}$$
$$\begin{align}
1+\tan ^{2} \frac{\varphi}{2} & = 1+ \left(  \frac{1}{c}+ \sqrt{ 1- \frac{1}{c^{2}} }\tan \psi \right)^{2} \\
 & = 1+ \frac{1}{c^{2}}+\left( 1- \frac{1}{c^{2}} \right)\tan ^{2} \psi+ \frac{2}{c}\sqrt{ 1- \frac{1}{c^{2}} }\tan \psi  \\
 & = \frac{\cos ^{2}\psi\left( 1+ \frac{1}{c^{2}} \right)+\left( 1- \frac{1}{c^{2}} \right)\sin ^{2}\psi+ \frac{2}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin \psi \cos \psi}{\cos ^{2}\psi } \\
 & = \frac{1+ \frac{1}{c^{2}}\cos 2 \psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin{2}\psi}{\cos ^{2}\psi} \\
 & = \frac{1+ \frac{1}{c^{2}} \cos{2} \psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi}{\cos ^{2}\psi}
\end{align}$$
Then:
$$\begin{align}
\frac{2\tan \frac{\varphi}{2}}{1+ \tan ^{2} \frac{\varphi}{2}} & = 2 \frac{\frac{1}{c}\cos \psi+\sqrt{ 1- \frac{1}{c^{2}} }\sin \psi}{\cos \psi }\cdot \frac{\cos ^{2}\psi}{1-\cos{2}\psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin{2\psi} } \\
 & = 2 \frac{\left[  \frac{1}{c}\cos \psi+\sqrt{ 1- \frac{1}{c^{2}} }\sin \psi \right]\cos \psi}{1-\cos 2\psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin 2 \psi} \\
 & = \frac{ \frac{2}{c}\cos ^{2} \psi+\sqrt{ 1- \frac{1}{c^{2}} }2 \sin \psi \cos \psi }{1- \cos 2 \psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin 2 \psi}  \\
 & = \frac{\frac{1}{c}(1+ \cos 2 \psi)+ \sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi}{1 + \frac{1}{c^{2}} \cos 2\psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi}
\end{align}$$
Then:
$$\begin{align}
I_{s} & = I_{c}  \frac{\frac{1}{c}(1+ \cos 2 \psi)+ \sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi}{1 + \frac{1}{c^{2}} \cos 2\psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi}
\end{align}$$
Under the limit that $R\rightarrow \infty$, then $c= \frac{V}{I_{c}R}\rightarrow 0$. Then let $\Omega= \sqrt{ 1-c^{2} } \frac{2eI_{c}R}{\hbar}$. Then:
$$\begin{align}
\cos(2\psi) & = \cos(2i\Omega t+B) \\
 & = \cosh(2\Omega t+iB) \\
\sin(2\psi) & = \sin(2i\Omega t+B) \\
 & = i \sinh(2\Omega t+iB)
\end{align}$$
Then:
$$\begin{align}
I_{s} & = I_{c} \frac{ \frac{1}{c}(1+\cosh(2\Omega t+iB))- \frac{1}{c}\sinh(2\Omega t+iB) }{1+ \frac{1}{c^{2}}\cosh(2\Omega t+iB)- \frac{1}{c^{2}}\sinh(2\Omega t+iB)}
\end{align}$$
Let $x= 2\Omega t+iB$. Then the numerator is:
$$\begin{align}
\frac{1}{c}+\left(  \frac{1}{2c}+ \frac{i}{2}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{x}+\left(  \frac{1}{2c}- \frac{i}{2}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{-x}
\end{align}$$
Then the denominator is:
$$\begin{align}
1+\left(  \frac{1}{2c^{2}}+ \frac{i}{2c}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{x}+\left(  \frac{1}{2c^{2}}- \frac{i}{2c}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{-x}
\end{align}$$
If we take $t\rightarrow \infty$, which means $x\rightarrow \infty$, then we have:
$$\begin{align}
I_{s} & \approx I_{c}\frac{\frac{1}{c}+\left(  \frac{1}{2c}+ \frac{i}{2}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{x} }{1+\left(  \frac{1}{2c^{2}}+ \frac{i}{2c}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{x} } \\
 &   \approx I_{c}\frac{\left( \frac{1}{2c}+ \frac{i}{2}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{x}}{\left( \frac{1}{2c^{2}}+ \frac{i}{2c}\sqrt{ 1- \frac{1}{c^{2}} } \right)e^{x}} \\
 & = cI_{c} \\
 & = \frac{V}{R}
\end{align}$$
This is as if the Josephson is superconductive. 

Next, if we take $R\rightarrow 0$, we have $c= \frac{V}{I_{c}R}\rightarrow \infty$. So:
$$\begin{align}
I_{s} & = I_{c}  \frac{\frac{1}{c}(1+ \cos 2 \psi)+ \sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi}{1 + \frac{1}{c^{2}} \cos 2\psi+ \frac{1}{c}\sqrt{ 1- \frac{1}{c^{2}} }\sin 2\psi} \\
 &  \approx I_{c} \frac{\sin 2\psi}{1} \\
 & = I_{c}\sin 2\psi
\end{align}$$
We know that:
$$\begin{align}
2 \psi & = \sqrt{ c^{2}-1 } \frac{2eI_{c}R}{\hbar}t+B  \\
 & \approx c \frac{2eI_{c}R}{\hbar}t+B \\
 & = \frac{2eV}{\hbar}t+B
\end{align}$$
And the condition to determine $B$ is:
$$\begin{align}
  & \sqrt{ 1- \frac{1}{c^{2}} }\tan\left( \sqrt{ c^{2}-1 }  \frac{e I_{c}R}{\hbar}t+\frac{B}{2} \right)+ \frac{1}{c}= \tan \frac{\varphi }{2} \\
\implies & \tan \left( c \frac{eI_{c}R}{\hbar}t+\frac{B}{2} \right)\approx \tan \frac{\varphi}{2} \\
\implies & \tan \frac{B}{2}= \tan \frac{\varphi(0)}{2} \\
\implies & B= \varphi(0)=\theta_{L}-\theta_{R}
\end{align}$$
So we restore the AC Josephson effect:
$$\begin{align}
I_{s} & = I_{c}\sin\left( \theta_{L}-\theta_{R}+ \frac{2eV}{\hbar}t \right)
\end{align}$$
## (d)

We already have these equations as we derived the AC Josephson effect. We have:
$$\begin{align}
\frac{d \varphi}{dt} & = - \frac{4e^{2}}{C\hbar}N \\
\frac{dN}{dt} & = \frac{2t}{\hbar}\sin \varphi \\
\implies \frac{d^{2}\varphi}{dt^{2}} & = - \frac{4e^{2}}{C\hbar}\cdot \frac{2t}{\hbar}\sin \varphi= -\frac{2eI_{c}}{C\hbar}\sin \varphi
\end{align}$$
Under small angle approximation, we have:
$$\begin{align}
 & \frac{d^{2}\varphi}{dt^{2}}= -\frac{2eI_{c}}{C\hbar}\varphi
\end{align}$$
So the oscillation frequency is clearly:
$$\begin{align}
\omega & = \sqrt{ \frac{2eI_{c}}{C\hbar} }
\end{align}$$
## (e)

Substitute in the values we obtain:
$$\begin{align}
\omega & \approx 2.31 \times 10^{10}\text{ rad/s}
\end{align}$$
Then:
$$\begin{align}
T & \sim \frac{\hbar \omega}{k_{B}} \\
 & \approx 177\text{ mK}
\end{align}$$
So to suppress the oscillating current, so that we can maintain a fixed cubit, we must cool down the system with  a dilution fridge to a temperature much lower than $177\text{ mK}$. 









