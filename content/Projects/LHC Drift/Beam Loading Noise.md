
Project: [[Noise Observations]]

The RF has various feedback-control mechanism which keep it functioning normally. These control loops nay be compensating for '[[Beam-Loading of RF Cavities|beam-loading]]', which is when the passing beam induces a field in the RF cavity.

This would be an obvious mechanism to cause the LHC drift as it is something that is expected to change around injection without any visible timing signal.

# Evidence

There is some evidence to suggest that this is a major contributor. Higher TWC200 voltage (i.e. 200MHz RF voltage) corresponds to higher drift.

If I look at each segment (time between two injections), then work out the drift in those segments, then plot that against the 200MHz voltage, there's a nice trend.

Colouring by injection # one sees overlapping blotches. These blotches are separated by whether or not the beam was successfully injected. For example, below, the 'after injection 4' purple blotch around (1.940, 0.0) contains points from the *time* of the 4th injection, but when only one shot of the beam actually made it in. The fact that the purple, green, and orange blotches here overlap with one another implies that this really is a beam effect.

![[Pasted image 20261105143937.png]]

The drift rate correlates nicely to beam intensity. For a given intensity, the separate blobs are sorted by time. NB I plotted max. intensity here, but median looks just the same. So does drift vs intensity loss, but that's just because intensity loss scales with total intensity.

![[Pasted image 20261105153251.png]]

Higher beam intensity reduces the RF voltage, which fits with the above relationship that higher intensity gives lower noise:

![[Pasted image 20261105145148.png]]

The differing globs have no obvious explanation. Claude analysis shows no trims that might have caused the flat, top-most group. Colouring by how many Laslett corrections occured shows nothing interesting either:

![[Pasted image 20261105153026.png]]

Thankfully it also doesn't seem to be a hysteresis thing:

![[Pasted image 20261105154009.png]]

# Third Injection Anomaly

I was wondering if there was something particular about the third injection which placed it so far below the trend-line.

Not RF modulations:

![[Pasted image 20261105162558.png]]

![[Pasted image 20261202173740.png]]