Previous: [[W.B. 16th Nov]]
Next: [[W.B. 30th Nov]]
# Mon 23

Carry-forward:
 - [ ] Get some reliable RF data (from Heiko?)
 - [ ] Find and apply other parameters needed for realistic ramp simulation
 - [ ] Get the spill quality and transmission expected if we switch to SL at 2000ms.
	 - [ ] Make sure the orbits are okay!

- Trying to work out what the RF voltage is on the injection plateau. It's 1.5MV ish in LSA, 3MV on NXCALs, 2MV in [this](https://cds.cern.ch/record/2640827/files/tup2wa03.pdf) paper.
- [This](https://cds.cern.ch/record/2640827/files/tup2wa03.pdf) paper would imply a plateau voltage of about 3MV (0.5 * 6 in Fig 3) and/or 4.5MV 'nominal' in Fig 7.
- [This](https://cds.cern.ch/record/2696107/files/mopgw091.pdf) one mentions 3.5MV regime (amongst others)
- [This](https://cds.cern.ch/record/2693533/files/wepts049.pdf) notes $V_{800}/V_{200}=0.1$ 
- [This](https://cds.cern.ch/record/2958030/files/document.pdf) (submitted Sept 2025) gives $V_{200}$=9MV at FT, which is a fair bit off the 7MV seen in both the measured and programmed V of ~7MV
	 ![[Pasted image 20261123112842.png]]
	- ~4.5MV noted for injection plateau and  $V_{800}/V_{200}=0.1$ which matches above
	- [x] Check when the RF voltage was last updated in LSA
		- Voltage in 2026 ranges from 2.2MV in Feb to 0.8MV in May
		- Similar range in 2025

NB: not sure what cycle the above are referring to. Maybe they meant an LHC plateau (would make more sense probably)

Done:
- Worked out the RF mystery.
	- The RF voltage I was looking at from NXCALs was the sum of all cavity voltages
	- However, some cavities are run at different phases. The LSA parameter takes this into account and thus shows the lower (effective) voltage. This is the voltage as seen by the particle
	- The reason this counter-phasing is in place is that each cavity must run at some minimum voltage (approx 0.5MV). There are 6 cavities, so whilst in phase they may not output less than 3MV. Therefore counter-phasing is used to get to the lower voltage as set in LSA (about 1.5MV). ![[Pasted image 20261123181118.png|506]]
- Attended medical acclerator seminar
- Meeting with Abhishek and Alberto on noise
	- No action items for me here as we did not talk about the clean-up project
- Also discussed AI slide for 3rd Dec meeting
	- I reassured them that we have a solid point of discussion alread
- Studied [[Hysteresis in Functional Materials - From Physical Models to Numerical Simulation|Kaltenbacher]]: Potenials and Internal Variables

# Tues 24

Carry-forward:
- [x] Plot the effective voltage from NXCALs, bearing in mind the counter-phasing
	- [x] Document this all
- [x] Finish the Kaltenbacher chapter, working through maths
- [x] Attend BE plenary

Done:

- Worked out the RF voltage issue and documented it in [[RF Counter-Phasing]]
- Finished the Kaltenbacher chapter with the derivation of the dissipation density and the corrollary that the magnetisation necessarily contributes to an increase in dissipation (and thus entropy if the temperature is constant)

# Wed 25

Carry-forward:
- [x] Full simulation of the SFTPRO1 ramp
- [ ] Investigate FEM codes (Console? ROXY? Opera?)

Done: 
- Attended (remotely) Francesco's talk regarding AI-based hardware design
- Adapted the xsuite sims to simulate the ramp. Explanation [[Simulating the Synchro-Loop Regime|here]]. Currently running, will take ~5-8hrs on vpc.
	- Discovered that the radial loop requires a little bit of time at least after transition. The logic is that the synchro-loop centering only works if the slip fatcor $\eta$ is sufficiently high, because it the 'slip' that recentres the beam
	- The simulations output partial results as they run, which can be used to see their progress
- Wrote up the theory behind the synchro-loop centring [[Synchro-Loop Centring|here]].


# Thurs 26

Carry-forward:
- [x] Check on xsuite results
- [ ] Run them again with dipole hysteresis, including on the ramp
- [ ] Derive some sort of ramp correction scheme, then run again with this on
- [x] Develop theory on the hysteresis-eta-loop interactions.
	- We have already seen that compensating at FT seems to undo the tune change accumulated through the ramp, which is positive
	- How do changing eta etc affect this?

Done: 

- Checked the results, recorded [[Simulating the Synchro-Loop Regime|here]]. They look about right.
- Theory: the action of $\eta$ will always (eventually) centre the beam, because the bunch will be off-momentum for the dipoles. The RF brings it back on-momentum (although then it will be off-momentum for quadrupoles, hence the tune change). The magnitude of $\eta$ sets the time-frame of the RF correction, but this is hopefully vanishingly small compared to the time of the ramp anyway. Therefore, changing $\eta$ shouldn't matter. The action is the same in any case: the beam energy follows that set/implied by the dipole field, and thus correcting the dipoles will always give the correct energy.
- Worked out a frequency error issue, although the fix hasn't been implemented

# Fri 27

Carry-forward:
- [x] Correct the frequency error in the simulations by changing the clock scheme
- [ ] Write up the explanation of this issue
- [ ] Run more sims, now comparing:
	- [x] an uncompensated cycle,
	- [ ] ramp-compensated cycle.
- [ ] Study another chapter/section of Kaltenbacher

Done:
- Checked on the sims, but they had crashed due to an issue with the new clock 
- Wrote a lot of theory about why the synchro-loop centring doesn't cause synchrotron oscillations [[Synchro-Loop Centring#Synchrotron Oscillations|here]].
- Fixed the new clock scheme
- Ran a new sim with the fixed clock scheme, although not the hysteretic version yet.
