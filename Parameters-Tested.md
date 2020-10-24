# Parameters Important to Boaters
Following are the parameters that appear to be important for marine use. Each link leads to more details and test results.
- [[Heading Accuracy and Repeatability|Accuracy]]
- [[Immunity to changes in pitch, roll, and acceleration|Motion-Immunity]]
- [[Timely Response to turns|Step-Response]]
- [[Drift-free Reading while Stationary|Stationary-Drift]]

Somewhat important is immunity to external magnetic interference. Vessels using a traditional compass already take measures to minimize interference (e.g. by separating electrical wires from compass, removing ferromagnetic metals from the vicinity). Once installed, and the sensor is calibrated, one should be able to rely on the magnetic environment remaining similar and the reported heading correct.  No testing of this characteristic has been contemplated.

## Thoughts for Further Investigation
- TODO: test at max sensor rate (800 Hz)
- TODO: test filter using synthetic data
- TODO: test other filters if available (e.g. version 7.00 of NXP Fusion)
- TODO: test with sensor coaxial with rotation axis
- TODO: see if there is a rate-dependence on the error
- TODO: the filter file `Adafruit_AHRS_NXPFusion.cpp` contains a lot of constants for parameters like sensor noise and drift. Are these set to optimum numbers for the FXAS21002C?
