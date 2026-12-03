
# Description 

When the beam is on the synchro-loop, it is still naturally centred in the machine, even with the presence of hysteresis (under specific circumstances). This comes with a change in energy which influences the tune, even without the action of the radial loop.

# Mechanism

The mechanism works like this:

1. The beam comes off-orbit because of dipolar hysteresis.
2. The path length of the bunch changes (say the field is too low, so the path length increases).
3. Because the path length has increased, the bunch arrives late to the synchronous phase of the RF.
4. Because the bunch has arrived late, its energy decreases[^1].
5. Because the energy decreases, the path length decreases.

**Result:** the energy of the beam has changed so that the beam is centred for our hysteric dipole field. We are on-energy for the dipole field. However, we will be off-energy for the other magnets, such as the quadrupole. The tune thus changes due to chromaticity.

The time-scale of the synchro-loop centring depends on magnitude of the slip factor $\eta$, as the effect relies on the change of the frequency of revolution (and thus the RF phase offset) with momentum. If the synchro-loop were hypothetically on at transition, it would have no effect on the orbit, because $\eta=0$, meaning that off-momentum particles would not change their phase wrt the RF, thus not have their energy adjusted, and thus not come back on-momentum.

Because of this, we can't enable the synchro-loop too quickly after transition. Rather, we need to accelerate the beam enough that $\eta$ is once again high enough to provide drift correction at the proper scale. 

# Synchrotron Oscillations

One might expect that a shifting path length / revolution time may induce synchrotron oscillations and longitudinal filamentation of the bunch, but this is not the case as long as the centring is not too sudden.

## Changing Synchronous Phase

As the dipoles are causing the beam to be slightly off-phase with the RF, the synchronous phase effectively moves. Logically:

1. Consider only the synchronous particle before the hysteresis kicks in.
2. Now apply the hysteresis (or, generically, some other cause of orbit error). The synchronous particle is now off-phase.
3. As the particle used to be synchronous, and now is not, we can say that the synchronous phase is now different.
4. Alternatively, we can say that all particles in the bunch have experienced an equal phase shift.

This is the picture for one turn. Shifting the phase of all particles may be expected to induce synchrotron motion, as would be the case e.g. with injection mismatches.

## Lack of Synchrotron Oscillation in Slow Scenarios

However, as long as the phase shift is applied slowly enough, the bunch will still follow the new synchronous phase without oscillating. Consider the synchronous particle again:

1. Again, consider only the synchronous particle before the hysteresis kicks in.
2. The dipole hysteresis comes on gradually. The time-scale of the phase change is thus much greater than that of the synchrotron motion.
3. When the particle returns to the RF cavity, it is off-phase. It receives a kick which changes its energy and thus its period. Presume that this kick is enough to perfectly correct the phase such that on the next return it will be on the synchronous phase, but with a different energy.
4. As the dipole hysteresis is still coming on, the particle receives the same phase change as it did on turn 1.
5. When the particle returns to the RF cavity, it is off-phase by the same amount as after turn 1, although with a different energy. Thus, it receives the same kick which changes its energy and thus its period in exactly the same way as before.
6. The particle keeps returning to the cavity at exactly the same phase. Thus, this is the new synchronous phase. 

In the long-term, we can see that the synchronous phase will be restored, but the energy left changed:

7. As the turns continue, the energy of the particle continues to shift towards that expected by the dipoles. Thus the dipoles bend it perfectly. It is becomes centred and the phase change per turn goes to zero over very many turns. 
8. As the phase change per turn lessens, the magnitude of the perfect kick lessens also. 
9. The energy of the particle thus levels off and becomes static over very many turns.
10. We still presume that the cavity gives perfect kicks. Over very many turns, the phase change from the dipoles lessens. Thus the beam slowly returns to the synchronous phase.

# Synchrotron Oscillation in Fast Scenarios

Conversely, synchrotron motion occurs when the phase shift is too fast:

1. The dipole hysteresis comes on in one cycle. The time-scale of the phase change is much less than that of the synchrotron motion.
2. When the particle returns to the RF cavity, it is off-phase. It receives a kick which changes its energy and thus its period. We assume again that this is a 'perfect' apply the energy change required to have it return perfectly to the correct phase next turn.
3. The dipole hysteresis is static and applies no new phase difference in the next turn.
4. The particle returns to the RF cavity, perfectly on phase. However, its energy is still different. It receives no kick.
5. The particle completes another turn. Because it was off-energy, it is now off-phase again. It receives a kick again.
6. Thus the cycle continues as synchrotron oscillations. 
---

![[Pasted image 20261127180911.png]]

---

$a_C = \frac{\delta L / L}{\delta p/p}$ (constant of lattice)
$\eta = \frac{\delta f/ f}{\delta p/p} = \frac{1}{\gamma} - \alpha_C$ (changes with energy)


[^1]: It decreases because we're after transition. We presume that this mechanism is only relevant after transition because the radial loop must be on instead to pass transition.
