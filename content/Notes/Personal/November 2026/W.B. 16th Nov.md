
# Mon, Tues

- Working on [[B-Train Hystory Project]]
		- Finalised basic structure of pipeline
		- Lots of work making locks and provenance more intuitive
		- Next step will be extending the producers list to populate all the basic fields of the draft [[Cycle Schema]]
		- Then pysparkx migration
		- Then user-defined sources; i.e. user can define sources with custom pysparkx logic, rather than downloading and doing processing client-side.
	- Hysteresis study
		- Kaltenbacher book, basics of thermodynamics; rational thermodynamics
	- B-train noise
		- Discussed this with Alberto and Abhishek
		- Possible ideas to try denoising/simulation of integrator noise
# Wednesday 18th

ToDo items:
- Continue study of Kaltenbacher
- XSuite work
- Investigate [[Noise Observations|de-noising]] with Alberto's data

Done:
- Forked sloex into sloex-hysteresis for my dedicated hysteresis studies. NB: this fork will not yet incorporate the COSE patch.
- Added a downloading.py which can easily download the hysteretic field from a series of cycles defined in a parameters.json
- Added a hashing system and a flexible parameters.json system which accepts an arbitrary number of reference times per query
- Fixed the issue with the COSE ramp-up (again) -- have to push this to the main sloex at some point

# Thursday 19th

Carry-forward:
- [x] Continue with xsuite; investigate full time-series simulation of the cycles. Goal: full cycle simulation of SFTPRO1 ready and working, including hysteresis effect.
- [x] Patch the COSE bug in the original sloex package (consult M Fraser and E Lamb)

Done:
- Created a branch fix/cose and implemented the p0c fix (and a few other minor things).
- Simulated the full FT of both SFTPRO1 and SHiP, including the hysteresis effect.
	- I could see the compensator ramp changing the tune
- Had meeting with Francesco and Alex
	- Explained orbit centring from the synchro-loop
	- Discussed [[B-Train Hystory Project]]
	- Got some action items:
		- Make a 3D FEM I->B model of the SPS dipoles (arose from discussion about NMR skipping)
		- Do a proper orbit analysis from BPMALPs data, by hand (use only BPMs from arcs)
		- Check LSA to see if we influenced the ramp during [[06-05-26 MD - Magnetic Calibration, Flat-top Studies]]
	- Discussed IPAC, CAS27

# Friday 20th

Carry-forward:
- [x] Check LSA, as above
- [ ] Continue with Kaltenbacher

Other tasks:
- [ ] Simulate full ramp on radial vs synchro-loop

Done:

- Checked LSA to see how the trims were applied on [[06-05-26 MD - Magnetic Calibration, Flat-top Studies|6th May]]. Indeed, the adjustments touched the ramp, seemingly all of it.
	- Transition happens so early here that it shouldn't be an issue at all. 
		- Spill quality was maintained. Transmission was very very slightly worse (0.003%) but this could easily be because of other hysteresis.
		- Therefore we could turn the [[Control Loops|Radial Loop]] off at 2000ms.
	- New action item: check the implications of switching loop so early using xsuite.
	 ![[Pasted image 20261120110710.png]]
- 70% towards getting the new xsuite simulations running. 

Carry-forward:
 - [ ] Get some reliable RF data (from Heiko?)
 - [ ] Find and apply other parameters needed for realistic ramp simulation =
 - [ ] Get the spill quality and transmission expected if we switch to SL at 2000ms.
	 - [ ] Make sure the orbits are okay!