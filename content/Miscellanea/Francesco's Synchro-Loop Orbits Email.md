Hi Brendan,

I sent this to Alex and Kevin a few minutes ago and meant to include you as well, since it builds on your synchro-loop test.

I looked at what the supercycle change does to the flat-top orbit when the compensator and the synchro loop are on. This is the test Brendan showed this morning (slide 7). The logbook puts it on 20 August: MD5 (MD_SHiP_L1230_Q26_S33_2026_LowInt) ran in SFTION1-MD5-LHC50NS-MD1 from about 20:20, LHC50NS was removed at 20:36 (SFT-like), and it came back at 20:57.

I took the start-of-flat-top orbit from the BPMALPS logging in NXCALS and averaged it over the BPMs for each MD5 cycle. I left out four monitors that jitter on their own (BPH.31808, BPH.32008, BPH.63408, BPH.63608). The mean horizontal position is:

- LHC-like before the switch: −0.2375 ± 0.0041 mm (14 cycles)
- SFT-like: −0.2505 ± 0.0015 mm (31 cycles), so −13 ± 4 µm
- LHC-like again: −0.2303 ± 0.0032 mm (18 cycles), so +20 µm relative to the SFT-like phase

The cycle-to-cycle scatter is 10 to 15 µm, so the step is real but small. Part of the drop already starts around 20:31, a few minutes before the logged switch. In the vertical plane the change is +4 µm, which is within the noise.

With the synchro loop fixing the RF frequency, the mean horizontal orbit is 〈Dx〉·δ.[^1]〈Dx〉 at these BPMs is 2.46 m in the Q26 optics, so the 13 µm step corresponds to δ ≈ −5×10−6, or about 10 µT on 1.814 T. Without compensation, [[Comparison of Synchro-Loop MD to Simulations|Brendan's plot]] shows the flat-top field moving by about 2×10−4 T (1×10−4 relative), which with the synchro loop would shift the mean orbit by about 0.25 mm. So the compensator removes almost all of the SC-dependent orbit shift at flat top.

Caveats: MD5 logged only about one flat-top orbit per minute, so the reference before the switch is just 14 cycles. The dispersion comes from the acc-models ft_q26 optics rather than the exact MD settings.

The plot and the per-cycle means are attached. \[NB: the latter are not in this notebook.\]

Cheers,  
Francesco

![[Pasted image 20261208131014.png]]

[^1]: i.e. $\bar{x}=\bar{D_x} \cdot \frac{\delta p}{p}$, the orbit deviation is the mean dispersion around the machine times dp/p.

# Comments

After compensation, the field is off by about 0.01 G which results in an orbit offset of 13e-6m.  

In the uncompensated case, the fractional field difference is about 1x10-4, which would cause an orbit offset of 0.25mm. So the compensator is undoing 94.8% of the orbit difference that the hysteresis causes. 

# Response

cc: Alex Huschauer;Kevin Shing Bruce Li

Hi Francesco,

  

This all looks good and makes sense to me. I also realise now that we were talking about two different things this morning (or the same thing from a different starting-point).

Recently I have been looking at the ramp in Xsuite and trying to work out if the synchro-loop can keep the beam centred after transition. I was concerned that if we switched to the SL earlier than the flat-top, then the beam may be lost during the ramp.  However, it turns out the SL constitutes a natural orbit control-loop based on what I was talking about with the RF and the time-of-return (proper explanation here: [[Synchro-Loop Centring]].

Long story short, if the SL is on, the beam will be restrained to a certain orbit based on the integrated field seen by the particles. If the field is perfect, then the beam will be properly centred at x=0  (and e.g. won't drift away during the ramp). Obviously in our case the compensation isn't perfect, which results in this 13e-6 m offset that you see. So this was my miscommunication when I said 'the orbit doesn't change' --- I meant that the orbit will not change before/after an SC change if you run on the synchro-loop and fully compensate the dipoles, due to this centring effect.

  

Best,

  

Brendan