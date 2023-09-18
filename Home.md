# Brief summary :

*We analyze below the Pareto optimal allocations starting with the framework of OO apart the techonology observability.*

We start with [JP file 's](https://github.com/Arnold7829/SRI/files/12206702/green-parametersJP-18-06.pdf) notations, in the case $\beta=1$.  We take as granted

- the value of the parameter $\beta=1$
- the frontier $\Psi^D$ above the frontier $\Psi^C$ 
- $\gamma^E+\gamma^{SR}=1$

## Analysis of the entrepreneur 's behavior, contingent on $\gamma^E$

We show below that in any case, the $(I,R)$ space is divided in two areas. We notice first that  $\psi_{HH}$ and  $\psi_{LL}$ does not exist, from which the statements of the division in two areas follows.

Plus précisément, on montre (dans ce cas $\beta=1$ qui est exactement celui d'OEHKE) que $\psi_{LL}$ does not exist, except in the non generic case $\gamma^E=\pi_L(\alpha-1)G$ et que $\psi_{HH}$ does not exist, except in the non generic case $\gamma^E=\pi_H(\alpha-1)G$.

### The choice of the technology depends only of the  level of effort ($e\in\{H,L\}$ : the *technology contingency*

Characterization of $\psi_{HH}$

$$
\begin{array}{l}
U(I,R,C,H) < U (I,R,D,H)\\
\Leftrightarrow\pi_H (G(I+A) - R) <   \pi_H (\alpha G (I + A) - R) - \gamma^E (I + A)\\
\Leftrightarrow (\pi_H G (\alpha -1  ) - \gamma^E)(I + A) > 0\\
\Leftrightarrow (\pi_H G (\alpha -1  ) - \gamma^E) > 0
\end{array}
$$

Characterization of $\psi_{LL}$

$$
\begin{array}{l}
U(I,R,C,L) < U(I,R,D,L)\\
\Leftrightarrow \pi_L (G (I + A) - R) + B(I + A) <  \pi_L (\alpha G (I + A) - R) + B(I+A)- \gamma^E (I + A)\\
\Leftrightarrow (\pi_L(\alpha-1)G - \gamma^E) (I + A) > 0\\
\Leftrightarrow (\pi_L(\alpha-1)G - \gamma^E)  > 0
\end{array}
$$

On a donc une typologie différente en fonction du paramètre $\gamma^E$. When $\gamma^E$ is small, the dirty technology is chosen, when $\gamma^E$ is large, only the clean technology is chosen ; in between, the clean technology is chosen with the low effort and the dirty technology is chosen with the high effort. More formally : 

$\gamma^E<\pi_LG(\alpha-1)$ | $\gamma^E$ in between | $\gamma^E>\pi_HG(\alpha-1)$
--- | --- | --- 
$U(DL)>U(CL)$ | $U(DL) < U(CL)$ | $U(DL) < U(CL)$ 
$U(DH)>U(CH)$ | $U(DH)>U(CH)$ |  $U(DH) < U(CH)$ 

Dans le cas de non observabilité de Clean et Dirty, il apparaît que le paramètre $\gamma^E$ est déjà un paramètre essentiel, et que lorsque ce paramètre est petit, il n'y a pas vraiment d'analyse à réaliser, puisque soit le paramètre est grand, et tout le monde s'accorde à choisir CLEAN, soit le paramètre est petit, et tout le monde choisirait naturellement DIRTY.

On peut même rajouter que dans ce cas, lorsque $\gamma^E$ est petit, aucun mécanisme de type OEHMKE ne peut fonctionner dans le cas d'alea moral. Ceci veut dire deux choses : 

- Il y a un problème de robustesse du modèle d'OEHKME
- les mécanismes de transfert ne peuvent pas être considérés avec $\gamma^E$, et **en particulier avec $\gamma^E=0$**
- Pour que le modèle d'OEMKE fonctionne, il faut par avance qu'il y ait une externalité de Dirty sur l'entrepreneur, ce qui est une très grosse hypothèse.

Autrement dit, si on repart de l'analyse de OEHKME, il y a un certain seuil en dessous duquel, il y a intervention possible par transfert pour que l'économie se cale sur CLEAN. On dit nous que cela n'est pas vrai lorsque le paramètre $\gamma^E$ est petit et qu'il y a non observabilité de la technologie. 

### The entrepreneur preferences whenever $\gamma^E\in ]\pi_LG(\alpha-1), \pi_HG(\alpha-1)[$

La seule frontière qui compte est $\Psi_{LH}$, car $\Psi_{LL}$ et $\Psi_{HH}$ n'existent pas.
Cf. La remarque au début du file, lorsque $\beta=1$.

We show that the frontier $\Psi_{LH}$ defined by $U(I,R,C,L) = U(I,R,D,H)$ is relevant for the model : below the entrepreneur chooses dirty and high effort, above, the entrepreneur chooses clean and low effort.

- We first show that the space $\{U(C_L) \le U(D_H)\}$ contains the $(I,R)$ space below $\Psi_C$. Indeed, when you considering $(I,R)$ below $\Psi_C$, then, it is always true that

$$ U(D_L)< U(C_L)\le U(C_H) < U(D_H)$$

the first and third inequality coming from the technology contigencies, and the second one being part of the definition of $\Psi_C$. Then, that implies that $ U(C_L)< U(D_H)$.

- Moreover show that the space $\{U(C_L) \ge U(D_H)\}$ contains the $(I,R)$ space above $\Psi_D$. Indeed, when you considering $(I,R)$ above $\Psi_D$, then, it is always true that

$$ U(C_H)< U(D_H)\le U(C_L) < U(D_L)$$

the first and third inequality coming from the technology contigencies, and the second one being part of the definition of $\Psi_D$. Then, that implies that $ U(D_H)< U(C_L)$.

>Those two remarks implies consequently that :
>  
1. $\Psi_{LH}$ is in between $\Psi_C$ and $\Psi_D$, 
2. That below $\Psi_{LH}$ Dirty and High effort is chosen,
3. That above $\Psi_{LH}$ Clean and Low effort is chosen.

The picture is then similar to the HT model, except that the relevant frontier is $\Psi_{LH}$, that below that frontier DH is chosen while above that frontier CL is chosen.

### Toward a complete representation of the Model in that intermediary case.

We first compute the total surplus of the economy depending on the choice DH or CL

1. When D and H are chosen

Who | utility (or profit)
--- | ---
Entrepreneur | $U=\pi_H(\alpha G(I+A) -R)-\gamma^E(I+A)-A$
Financial I | $V^{FI}=\pi_HR-I$
SRI | $V^{SR}= -\gamma^{SR}(I+A)$
Total surplus | $T^{DH}=(\pi_H\alpha G -2)(I+A)$

2. When C and C are chosen

Who | utility (or profit)
--- | ---
Entrepreneur | $U=\pi_L( G(I+A) -R)+B(I+A)-A$
Financial I | $V^{FI}=\pi_L R-I$
SRI | $V^{SR}= 0$
Total surplus | $T^{CL}=(\pi_H\alpha G -2)(I+A)$

3. Comparison

Let remember that $G\Delta\pi\ge B$. Then

It turns out that $\dfrac{T^{DH}-T^{CL}}{I+A}\ge \pi_HG(\alpha-1)-1= (\pi_HG(\alpha-1)-\gamma^E)-\gamma^{SR}$, the first term being positive, and the second one negative. 

_**SO basically, it could be the case that the total surplus is greater by doing dirty than by doing clean (when $\gamma^SR$ relatively low) or the contrary  (when $\gamma^SR$ relatively high)**_


We start looking at Pareto-optimal allocations. In particular, we focus on efficient allocations such that:

1. $(C,L)$ is chosen
1. U is maximal and financial investors earn a profit of zero


Let $(I^\*, R^\*)\in\Psi_{LH}$ be the investment-repayment pair such that $R^\* = \dfrac{I^\*}{\pi_H}$.
We now evaluate whether this allocation is optimal.

Observe first that the subsidy that SR investors are willing to pay is $\gamma^{SR}(I^\*+A)$. To guarantee the optimality of $(I^\*, R^\*)$ it should be that 

$$(1/\pi_L-1/\pi_H)(I^{\*}+A - A) < \gamma^{SR}(I^{\*} + A)$$

A sufficient condition for the above inequality to hold is

$$(1/\pi_L-1/\pi_H) < \gamma^{SR}$$,

which is satisfied if $\Delta\pi$ is sufficiently close to zero.

Notre question : quel est l'optimum dans ce cas là ?


Prenons un contrat sur $Ψ_{LH}$, on veut faire faire $L$ plutôt que dirty, et donc, du point du SR, il y a une externalité de $-\gamma^{SR}(I^*+A)$ auquel il échappe. Et donc, il est prêt à subventionner les pertes de l'investeur financier à hauteur de cette externalité. 

Finalement, on a deux contrats à construire, sur $\Psi_{LH}$

- le contrat DH, qui fait zéro profit pour les financial investor, 

- le contrat CL, qui fait zéro profit pour les SR investors.

Peut-on dire qu'il y aura toujours un contrat parmi ces deux contrats qui sera préféré par l'investissuer. Le contrat préféré sera l'optimum de PARETO



###### Caractérisation du contrat qui fait zéro profit sur $\Psi_{LH}$ avec le choix DH


On sait que sur $\Psi_{LH}$
, on a l'égalité

$(\alpha G(I+A) -R) = \dfrac{B+\gamma^E+(\alpha-1) \pi_L}{\Delta\pi} (I+A)$

On en déduit que pour tout contrat $(I,R)$ sur $\Psi_{LH}$

$A+U(I,R,D,H)=\left(\dfrac{\pi_H(B+(\alpha-1)\pi_L)}{\Delta\pi} - \dfrac{\pi_L\gamma^E}{\Delta\pi}\right)(I+A)$


It turns out that when $V(I,R,D,H)=0$, i.e. $R=\dfrac{1}{\pi_H}$, then first, 

$(I+A)=\frac{1/\pi_H}{\frac{1}{\pi_H}-f}A$ where $f$ is the slope of $\Psi_{LH}$, 

and then : 

$A+U(I,R,D,H) = =\left(\dfrac{\pi_H(B+(\alpha-1)\pi_L)}{\Delta\pi} - \dfrac{\pi_L\gamma^E}{\Delta\pi}\right)\frac{1/\pi_H}{\frac{1}{\pi_H}-f}A$






<!--

##### Does SR investor can finance dirty projects, for instance when they assign to the entrepreneur their reservation utility ?


##### Reprise des calculs spécifiques dans le cas $\beta=1$

On commence par regarder les trois frontières $\psi_{HH}$, $\psi_{LH}$ et $\psi_{HH}$.


$\psi_{HH}$

$$
\begin{array}{l}
U(I,R,C,H) < U (I,R,D,H)\\
\Leftrightarrow\pi_H (G(I+A) - R) <   \pi_H (\alpha G (I + A) - R) - \gamma^E (I + A)\\
\Leftrightarrow (\pi_H G (\alpha -1  ) - \gamma^E)(I + A) > 0
\end{array}
$$

$\psi_{LH}$

$$
\begin{array}{l}
U(I,R,C,L) < U(I,R,D,H)\\
\Leftrightarrow \pi_L (G (I + A) - R) + B(I + A) <  \pi_H (\alpha G (I + A) - R) - \gamma^E (I + A)\\
\Leftrightarrow (\frac{\alpha \pi_H - \pi_L}{\pi_H-\pi_L}G - \frac{B + \gamma^E}{\Delta\pi})(I + A) >  R
\end{array}
$$

$\psi_{LL}$

$$
\begin{array}{l}
U(I,R,C,L) < U(I,R,D,L)\\
\Leftrightarrow \pi_L (G (I + A) - R) + B(I + A) <  \pi_L (\alpha G (I + A) - R) + B(I+A)- \gamma^E (I + A)\\
\Leftrightarrow (\pi_L(\alpha-1)G - \gamma^E) (I + A) > 0
\end{array}
$$

On a donc une typologie différente en fonction du paramètre $\gamma^E$

$\gamma^E<\pi_LG(\alpha-1)$ | $\gamma^E$ in between | $\gamma^E>\pi_HG(\alpha-1)$
--- | --- | --- 
$U(DL)>U(CL)$ | $U(DL) < U(CL)$ | $U(DL) < U(CL)$ 
$U(DH)>U(CH)$ | $U(DH)>U(CH)$ |  $U(DH) < U(CH)$ 




