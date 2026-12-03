
| Source          | Name                                                                   | Desc.                                 |
| --------------- | ---------------------------------------------------------------------- | ------------------------------------- |
| NXCALS          | `SA.TWC200_VcavAmp.C1-ACQ` … `C6-ACQ` / `ClockSyncAcquisition#data`    | Logged voltages                       |
| NXCALS          | `SA.TWC200_VcavPhase.C1-ACQ` … `C6-ACQ` / `ClockSyncAcquisition#data`  | Logged phases                         |
| LSA             | `TWC200/TotalVoltage#totalVoltage`                                     | Programmed total 'integrated' voltage |
| LSA             | `SA.TWC200_Voltage.C1` … `C6/Function#functionData`                    | Individual programmed voltages        |
| LSA             | `SA.TWC200_Phase.C1` … `C6/Function#functionData`                      | Individual programmed phases          |



I saw a strange discrepency between the LSA-programmed RF voltages and that the logged voltages in NXCALS.

This was using TWC200/TotalVoltage#totalVoltage from LSA and the sum of SA.TWC200_VcavAmp.\[C1-C6\]-ACQ / ClockSyncAcquisition#data (the individual 200MHz cavity voltages) from NSCALs.

![[Pasted image 20261124102844.png]]


This turned out to be because of RF counter-phasing. Each cavity has some minimum voltage at which it can run, so to get to the lower voltages that LSA demands, some of the cavities have to be run in counter-phase. The NXCALs sum doesn't take this into account. To get the actual total voltage the particle sees (the one in LSA) one has to incorporate SA.TWC200_VcavPhase.\[C1-C6\]-ACQ / ClockSyncAcquisition#data.

The correct plot then comes out:

![[Pasted image 20261124103759.png]]

NB the drop in RF and diversification of phase after the plateau is what provides the debunching. It's not clear what does this as it's not represented in this LSA variable.