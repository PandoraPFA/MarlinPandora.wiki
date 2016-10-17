# Validation of Pandora from 14-10-16 

***

Reconstruction information used for validation:   
* ilcsoft v01-17-09.
* 100 ns timing cut in the ECal and HCal.
* Realistic digitsation in ILDCaloDigi.
* Semi-infinite hadronic energy truncation.
* Calibration done using PandoraAnalysis toolkit v01-02-01.
* Pandora settings default used from ilcsoft v01-17-09.

| Jet Energy / GeV | JER Default [%] | JER Error Default [%] |
| --- | --- | --- |
| 91 | 3.8445 | 0.0494064 |
| 200 | 3.09666 | 0.0396909 |
| 360 | 3.05078 | 0.0388579 |
| 500 | 3.20443 | 0.0409447 |

| Jet Energy / GeV | JER Default [%] | JER Error Default [%] | JER PerfectPhoton [%] | JER Error PerfectPhoton [%] | JER PerfectPhotonNeutronK0L [%] | JER Error PerfectPhotonNeutronK0L [%] | JER PerfectPFA [%] | JER Error PerfectPFA [%] |
| --- |  --- | --- |  --- | --- |  --- | --- |  --- | --- |
| 91 | 3.8445 | 0.0494064 | 3.79954 | 0.0488286 | 3.53147 | 0.0453835 | 3.11923 | 0.0400858 |
| 200 | 3.09666 | 0.0396909 | 3.00979 | 0.0385776 | 2.60186 | 0.033349 | 2.17047 | 0.0278197 |
| 360 | 3.05078 | 0.0388579 | 2.91423 | 0.0371186 | 2.376 | 0.0302633 | 1.87971 | 0.023942 |
| 500 | 3.20443 | 0.0409447 | 2.97435 | 0.0380048 | 2.41176 | 0.0308163 | 1.80624 | 0.0230793 |

***

Reconstruction information used for validation: 
* ilcsoft v01-17-09, but with master branches of PandoraPFA, MarlinPandora and PandoraAnalysis as of 14-10-16.
* 100 ns timing cut in the ECal and HCal.
* Realistic digitsation in ILDCaloDigi.
* Semi-infinite hadronic energy truncation.
* Calibration done using PandoraAnalysis toolkit v01-02-01.
* Pandora settings default used from master branch of MarlinPandora as of 14-10-16.

| Jet Energy / GeV | JER Default [%] | JER Error Default [%] |
| --- | --- | --- |
| 91 | 3.5708 | 0.045889 |
| 200 | 2.81241 | 0.0360476 |
| 360 | 2.73942 | 0.0348921 |
| 500 | 2.8228 | 0.0360684 |

| Jet Energy / GeV | JER Default [%] | JER Error Default [%] | JER PerfectPhoton [%] | JER Error PerfectPhoton [%] | JER PerfectPhotonNeutronK0L [%] | JER Error PerfectPhotonNeutronK0L [%] | JER PerfectPFA [%] | JER Error PerfectPFA [%] |
| --- |  --- | --- |  --- | --- |  --- | --- |  --- | --- |
| 91 | 3.5708 | 0.045889 | 3.53454 | 0.045423 | 3.28031 | 0.0421559 | 2.81805 | 0.0362153 |
| 200 | 2.81241 | 0.0360476 | 2.73865 | 0.0351022 | 2.3468 | 0.0300798 | 1.92553 | 0.0246802 |
| 360 | 2.73942 | 0.0348921 | 2.60928 | 0.0332345 | 2.05848 | 0.026219 | 1.60424 | 0.0204333 |
| 500 | 2.8228 | 0.0360684 | 2.66108 | 0.034002 | 2.10152 | 0.0268522 | 1.53069 | 0.0195584 |

***