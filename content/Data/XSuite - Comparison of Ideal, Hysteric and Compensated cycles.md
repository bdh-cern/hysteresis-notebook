

Done: 3rd Dec 2026
Relevant to: [[W.B. 30th Nov]], [[Synchro-Loop Centring]],

The results show that compensating from the end of the RL is probably overkill, considering that most of the hysteretic field appears only at the end of the ramp (see [[Hysteresis over a Cycle]]).

Ultimately the best approach for the compensator will probably be to simply subtract the current cycle from a pre-interface reference cycle, get the hysteretic field, multiply this by -1, and add this to BHYS. Otherwise we can start the compensation as a linear ramp from about 3700 ms (or 1.5e4 G). Will have to check that this timing is consistent, however.

Regardless, even with the ramp so disturbed, the momentum deviation returns to near-zero, and the orbit is fine throughout.


![[Pasted image 20261203171504.png]]