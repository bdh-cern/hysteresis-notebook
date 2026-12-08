
This plot shows the various scenarios investigates in the studies of the synchro-loop: 

- [[15-07-2026 MD - Drift Corrector with Dwane]]
- [[13-08-2026 MD -  Radial Loop Tune Drifts]]
- [[20-08-26 MD - Synchro-Loop Studies]]

![[combined_tests.pdf]]


I then used the [[Sloex]] package to simulate a 'perfect' [[Constant-Optics Slow Extraction|COSE]] (i.e. one in which the field comes from $\frac{\delta^n B(t)}{\delta x^ n} = p(t) \cdot k_n$, which is to say the field ramp up perfectly with the momentum). 

On top of this, I downloaded the hysteretic contribution to the dipole field from NXCALS by choosing a reference cycle before SC change, and subtracting its field from that of every cycle after the change. Therefore I had a hysteretic field for every cycle (which looked like that seen in [[Hysteresis over a Cycle]]).

I then added these hysteretic dipole fields to the perfect COSE field (which was the same for each cycle). When I ran Xsuite on this, I got the following:

![[sims.pdf]]

One can see that the shapes of the tune drifts here are very similar to those in the actual MD.i Because these shapes were generated only with dipole hysteresis, and they match those in the actual machine, the implication is that this tune drift in the actual machine is primarly an effect of dipole hysteresis. Since this is the only type of hysteresis we can actually see, this is very good news.