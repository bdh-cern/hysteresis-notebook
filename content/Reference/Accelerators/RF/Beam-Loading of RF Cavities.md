---
aliases:
  - beam-loading
---
# Description

In an RF context, beam-loading is when the passing charge of the beam induces an electric field in the RF cavity. Effectively, this leads to the beam providing its own RF voltage, independent of the externally-supplied RF, but dependent on the beam intensity (and presumably also energy).

I suspect that beam-loading is an element of the [[Noise Observations|LHC injection noise]].

# Ramifications for the Machines

There are two systems which mitigate the effect of beam-loading:

- One-Turn Feed Back (OFTB): This measures the error between the cavity voltage and its set-point, then corrects one turn later.
- Feed-forward: This predicts the extra beam-loading voltage based on the beam current and reduces the RF voltage accordingly (also one turn later).



# Relevant Settings

| Loop        | Role                             | Setting (C1)                                           |
| ----------- | -------------------------------- | ------------------------------------------------------ |
| OTFB        | On/off                           | `SA.TWC200_CavityLoops.C1/OtfbPPM#inputEnable`         |
| OTFB        | On/off                           | `SA.TWC200_CavityLoops.C1/OtfbPPM#outputEnable`        |
| OTFB        | Switch-on event                  | `SX.TWC200_RfOtfbOn.C1/Settings#enable`                |
| OTFB        | Switch-on reference event        | `SX.TWC200_RfOtfbOn.C1/Settings#reference`             |
| OTFB        | Switch-on delay after reference  | `SX.TWC200_RfOtfbOn.C1/Settings#delay`                 |
| OTFB        | Switch-off event                 | `SX.TWC200_RfOtfbOff.C1/Settings#enable`               |
| OTFB        | Switch-off reference event       | `SX.TWC200_RfOtfbOff.C1/Settings#reference`            |
| OTFB        | Switch-off delay after reference | `SX.TWC200_RfOtfbOff.C1/Settings#delay`                |
| OTFB        | Gain                             | `SA.TWC200_CavityLoops.C1/OtfbPPM#inputGain`           |
| OTFB        | Gain                             | `SA.TWC200_CavityLoops.C1/OtfbPPM#inputGainSource`     |
| OTFB        | Gain                             | `SA.TWC200_CavityLoops.C1/OtfbPPM#outputGain`          |
| Feedforward | On/off                           | `SA.TWC200_CavityLoops.C1/FeedforwardPPM#inputEnable`  |
| Feedforward | On/off                           | `SA.TWC200_CavityLoops.C1/FeedforwardPPM#outputEnable` |
| Feedforward | Switch-on event                  | `SX.TWC200_RfFfwdOn.C1/Settings#enable`                |
| Feedforward | Switch-on reference event        | `SX.TWC200_RfFfwdOn.C1/Settings#reference`             |
| Feedforward | Switch-on delay after reference  | `SX.TWC200_RfFfwdOn.C1/Settings#delay`                 |
| Feedforward | Switch-off event                 | `SX.TWC200_RfFfwdOff.C1/Settings#enable`               |
| Feedforward | Switch-off reference event       | `SX.TWC200_RfFfwdOff.C1/Settings#reference`            |
| Feedforward | Switch-off delay after reference | `SX.TWC200_RfFfwdOff.C1/Settings#delay`                |
| Feedforward | Gain                             | `SA.TWC200_CavityLoops.C1/Feedforward#inputGain`       |
