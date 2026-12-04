---
aliases:
  - LHC injection noise
---
During LHC cycles, and only when the beam is injected, there is an obvious change in the B-train drift, leading to a discrepency on the order of about a few $\mu T$ (0.01G) some seconds after the injection. This must be because of some change in the noise profile caused by the beam injection process.

# Possibilities

[[Laslett Mechanism]] - I thought that this was a smoking gun, as it usually only happens when the LHC beam is injected, but by comparing corrected, beam-in cycles to exceptional corrected, no-beam cycles shows that there is still a drift difference.

[[Beam Loading Noise]] - This is when the beam induces a voltage in the RF cavity, so the RF voltage has to be adjusted to make up for it's influence. This would be an obvious mechanism because it only occurs on beam injection.

In general, it seems to be some sort of reaction to the beam, which would probably be one of:

- TWC200 one-turn-delay feedback plus feedforward: compensates beam loading in the six 200 MHz cavities.
- Transverse damper: damps coupled-bunch instabilities and injection oscillations.
- Longitudinal damper: in LSA and timing, set to dipole mode at gain 0.4 on LHC25NS, with quadrupole-mode gain 0.
- Synchro- or radial loop

# Plots

LHC drifting:

![[Pasted image 20261022105314.png]]

No such drift for SFTPRO1:

![[Pasted image 20261022105416.png]]