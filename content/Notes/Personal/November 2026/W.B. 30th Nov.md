
Last week : [[W.B. 23rd Nov]]

# Mon 30th

Carry-forward:
- [x] Check on sims
- [x] Run the ramp-compensated one
- [x] Explain the clock issue

Done:

- [[Simulating the Synchro-Loop Regime|Ramp sims]] look fine
	 - It does seem like it takes a while for the momentum deviation from the radial-synchro switch to be cancelled out, but ultimately if the momentum is correct and all the particles are acounted for at FT, it doesn't matter. Might have an effect when hysteresis is introduced though.
 - Wrote a bit about that clock issue [[XSuite Clock Issue|here]]. Put it in the new miscellanea directory which I will use to keep things clean.
 - The 'compensated' ramp also looks fine. I haven't run it to completion, but it has survived well past transition.
	 - Note that the compensation is just an extra +3.5 G linear ramp from 1960 ms (10ms after radial loop off).
	 - Seems to have centered better than the uncompensated version. I wonder if the extra field pushed it to r=0 and it was somehow captured there by the synchro-loop centring.
	 - Results in the new results directory, [[XSuite - Synchro-loop Centring - 3.5 G Ramp - 30th Nov 26|here]].
 - Struggled with some new simulations, comparing cycles before/after the interface, then with compensation. The next thing to do is to find better cycles to use, since the current ones apparently didn't have a proper programmed RF.
	 - There's also an issue where pjlsa doesn't work on the VPC and Claude can't figure out why 
 - Studied 'Constitutive Equations and Evolution Laws' in [[Hysteresis in Functional Materials - From Physical Models to Numerical Simulation|Kaltenbacher]]

# Tues 1st

(Off - signing lease for Geneva flat) --- Success!!!

# Wed 2nd

Carry-forward:
- [x] Find better cycles for those sims, run them
- [ ] Implement user sources into the Btrain Hystory project

Done:
- I fixed the RF issue by using the programmed RF, which was different from the logged RF in that case, for whatever reason.
- However, turns out that the field was downloading from LSA (makes sense) so the hysteretic and ideal cases (after/before the SC interface) are actually exactly the same.
	- [x] Use the hysteretic field from B-train; get the difference of the two cycles and apply this to the hysteretic one.
	- Ran these
- Made the slides for the meeting tomorrow except for the B-train Hystory ones
- Fixed a lot of figures and some pjlsa problems

# Thurs 3rd

Carry-forward:
- [x] Check on sims
- [x] Finish the B-train hystory slides
- [ ] Run sims showing RL action all the way to FT. Extend further into FT to show centring

Done:
- Comparison of ideal, hysteretic, compensated cycles [[XSuite - Comparison of Ideal, Hysteric and Compensated cycles|here]].
- Meeting was cancelled, but still had the pre-meeting. I will have to polish the slides and add them to the indico
- Did some more analysis of the [[Noise Observations|LHC injection noise]]. Main subject of interest now are the two RF feedback loops (see [[Beam-Loading of RF Cavities]]). Look for cycles which save different settings for these and see if e.g. a certain setting causes the noise.
- Quickly studied the 'inflection point' at which the hysteretic field appears.
![[Pasted image 20261203175816.png]]

# Fri 4th

Carry-forward:
- [ ] Write up the initial studies of the inflection point
- [ ] Finish slides and upload to indico
- [ ] Study some Kaltenbacher



# Next Week

Carry-forward:
- [ ] Keep analysing the noise and try to find the origin of the drift
- [ ] Work out why hysteresis is suddenly applied at 15000G 