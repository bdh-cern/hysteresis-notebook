Originated from [[Simulating the Synchro-Loop Regime]].

There was initially a clock issue which caused an RF/momentum lag. For the example below assume we only have a synchronous particle.

1. Using xt.EnergyProgram to set the energy only updates the particle energies (and thus $\beta$) at the turn boundary, but the time-dependent variables (such as the RF) are updated continuously.
2. The xsuite clock advances --- in princinple --- every time the particles return to s=0. The amount by which it advances is based on the average $\beta$  of the particles over the turn. 
3. However, this $\beta$ update is only applied to the particles themselves at the end of the turn. Therefore, the particles were actually slower than the average $\beta$ would have implied. They thus arrive late compared to what xsuite expects.
4. When the clock ticks, xsuite works out how far the particle is from s=0, calls this $\zeta$, and shifts the particle by this amount. In this manner, although the particle's real time isn't being used, xsuite makes sure the particle is at the correct place at the right time.
5. However, the RF cavities compute the particle phase from $\zeta$. Therefore, the boost of $\zeta$ introduces a phase error. The repeated phase error manifests in an RF frequency error ( $\frac{\Delta f}{f} = \frac{1}{2}\Delta\beta/\beta\approx10^{-7}$ )

This can be fixed by instead using xt.ReferenceEnergyIncrease, which only increments $\beta$ at s=0 by the appropriate amount. This keeps $\zeta=0$ and eliminates the frequency error.
