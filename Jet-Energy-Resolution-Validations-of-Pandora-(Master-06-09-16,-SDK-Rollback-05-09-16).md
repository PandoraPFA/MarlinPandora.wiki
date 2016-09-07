# Validation of Pandora from 06-09-16 and SDK from 05-09-16

***

Reconstruction information used for validation:   
* ilcsoft v01-17-09.
* 100 ns timing cut in the ECal and HCal.
* Realistic digitsation in ILDCaloDigi.
* Semi-infinite hadronic energy truncation.
* Calibration done using PandoraAnalysis toolkit v01-02-01.
* Pandora settings default used from ilcsoft v01-17-09.

| Jet Energy / GeV | Jet Energy Resolution [%] | Jet Energy Resolution Error [%] | 
| --- | --- | --- | 
| 91  | 3.85258 | 0.0495101 |
| 200 | 3.10493 | 0.0397969 |
| 360 | 3.05863 | 0.0389579 |
| 500 | 3.21044 | 0.0410215 |

***

Reconstruction information used for validation: 
* ilcsoft v01-17-09, but with master branches of PandoraPFA (except PandoraSDK), MarlinPandora and PandoraAnalysis as of 06-09-16, master branch of PandoraSDK from 05-09-16
* 100 ns timing cut in the ECal and HCal.
* Realistic digitsation in ILDCaloDigi.
* Semi-infinite hadronic energy truncation.
* Calibration done using PandoraAnalysis toolkit v01-02-01.
* Pandora settings default used from master branch of MarlinPandora as of 06-09-16.

| Jet Energy / GeV | Jet Energy Resolution [%] | Jet Energy Resolution Error [%] | 
| --- | --- | --- | 
| 91  | 3.58758 | 0.0461046 |
| 200 | 2.80087 | 0.0358997 |
| 360 | 2.75364 | 0.0350733 |
| 500 | 2.82839 | 0.0361399 |

The degradation in performance in comparison to the master branch of 05-08-16 is due to the restriction on applying software compensation at energies above those which were used for training i.e. 100GeV in this case.

***