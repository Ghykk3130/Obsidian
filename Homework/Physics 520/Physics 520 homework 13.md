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
Here $N$ is the number of Cooper pairs. Note that each pair carries charge of $-2e$. Then the hamiltonian is:
$$\begin{align}
H & = -2t\cos(\theta_{L}-\theta_{R})+ \frac{e^{2}}{8C}(N_{L}-N_{R})^{2} \\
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
Then:
$$\begin{align}
I_{s} & = -2e \frac{dN}{dt} \\
 & = \frac{-4et}{\hbar}\sin \theta \\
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





