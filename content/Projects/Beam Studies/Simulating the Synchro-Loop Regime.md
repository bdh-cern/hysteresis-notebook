
The main repo for the hysteresis sims is currently [sloex-hysteresis](https://gitlab.cern.ch/brendana/sloex-hysteresis).

# Simulating the Ramp with Synchro-Loop

I've set up a scheme to simulate the ramping of SFTPRO1, using the radial loop around transition but switching to the synchro-loop shortly after (about 1950ms CT).

Bear in mind that during [[20-08-26 MD - Radial Loop Tune Drifts]] we switched to the synchro-loop at 4460ms CT. This is at the start of the FT beam-process. On SFTPRO, debunching would have started here, but we used SHiP, which didn't have this.

# Simulating Loops

Note that 'simulating the synchro-loop' is just the base-case of xsuite. As the synchro-loop holds the RF to a reference, if no perturbation or drift is applied to the RF in the sim, one is effectively 'simulating the synchro-loop' without doing anything.

The radial loop actually must be simulated. In this case, it works by looking at the bunch's mean momentum deviation and turning an RF phase knob accordingly:

```
def track():
	# ...
	slip_factor = 1 / gamma**2 - 1 / self.gamma_transition**2
	phase_step = self.phase_step_per_delta_p * np.sign(slip_factor) * mean_delta_p
	self.line.vars[self.phase_knob] = self.line.vars[self.phase_knob]._value - phase_step
```

Although this is not exactly how the radial loop actually works, the momentum is linked to the position by the dispersion, and the phase step is equivalent to a frequency step, so I believe it has the same effect.
# Data

All actual data for these simulations are from:

```
"lsa_cycle": "SFT_PRO_MTE_East_extraction_L4780_2026_V1",
"selector": "SPS.USER.SFTPRO1",
"cycle_time": "2026-06-17 12:00:20"
```

From here, I downloaded the logged momentum and 200MHz RF voltage (not the 800MHz) in order to simulate the ramp.

The parameters of the simulation were:

```
{
"programmes_parameters_file": "inputs/17_jun_sftpro1.json",
"lattice_file": "../../database/lattice/SPS_ft_q26_extr_debunched.json",
"start_time_ms": 1400.0
"end_time_ms": 4460.0,
"programme_step_ms": 1.0,
"num_particles": 1000,
"geometric_emittance_m": 2.5e-09,
"sigma_z_m": 0.01,
"single_particle_offset_m": 0.0001,
"single_particle_delta": 0.0001,
"radial_loop_start_ms": 1490.0,
"radial_loop_end_ms": 1950.0,
"radial_loop_slip_factor": 0.001,
"stop_loss_fraction": 0.2
}
```

# Plots

The finished sims look about right:

![[Pasted image 20261130115924.png|926]]

# Tune Shape

The tune changes which have naturally arisen from the ramping are the same shape as those programmed in LSA. Note that the below is all in 'correction'. 'Target' is completely flat. Therefore I'm unsure how/if I could/should implement the programmed tune into the simulations. Maybe this LSA setting is somehow represented in the the simulation.

![[Pasted image 20261126102701.png|999]]

...that setting and SPSBEAM/MOMENTUM are all that generate QH/IREF in the hierarchy, which looks like:

![[Pasted image 20261126103213.png|1027]]

Given that I downloaded SPSBEAM/MOMENTUM to make the ramp momentum program, maybe this is enough to set the tune programme?

Overall I'm guessing that the actual numbers attached to the tune programme are not that important, considering the programmed and actual tune are never presumed to be the same in practice.

---

Miscellanea: 

[[XSuite Clock Issue]]