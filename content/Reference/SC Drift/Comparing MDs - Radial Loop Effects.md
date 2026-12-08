See: [[Control Loops|Radial Loop]]

The dipoles were well-compensated in all cases.

***Uncomp/comp are measured before/after the compensator ramp, so they are actually different parts of the FT.*** Orbit variation over the FT will be convoluted with whatever effect/lack of effect the compensator has.

The orbits were from SPSQC:Orbits in all cases.

| Scenario | MD                                                              | cycle  | orbit (before comp)         | orbit (comp)                                                 | typical orbit variation on FT | steering | spill | radial loop on | tune change (no compensation) | tune change (compensation) |
| -------- | --------------------------------------------------------------- | ------ | --------------------------- | ------------------------------------------------------------ | ----------------------------- | -------- | ----- | -------------- | ----------------------------- | -------------------------- |
| A        | [[15-07-2026 MD - Drift Corrector with Dwane\|15th July Test ]] | SFTPRO | very steady (<0.05mm range) | +0.2mm jump when compensated, steady                         | ~0.4mm                        | good     | bad   | yes            | drift, -0.005 max             | UNKNOWN                    |
| B        | [[13-08-2026 MD -  Radial Loop Tune Drifts\|13th Aug]]          | SHiP   | drifting in 0.3mm range     | Identical drift                                              | ~0.05mm                       | -/-      | -/-   | yes            | drift, +0.005 max             | steady,  -0.002 max        |
| C        | [[20-08-26 MD - Synchro-Loop Studies\|20th Aug]]                | SHiP   | very steady (<0.04mm range) | drifting even without compensator action (tiny 0.08mm range) | ~0.08mm                       | -/-      | -/-   | no             | drift, +0.005 max             | none/small                 |

# Thoughts:

- The synchro-loop seems to allow the latter end of the FT to drift independently of the start, but only to a very small degree (C's 0.08mm drift, compared to B's identical drift)
- The drifting during B should not be read into too much.
- The orbit variation on the FT seems to be lower for SHiP cycles in general (less time for eddies to decay?)
