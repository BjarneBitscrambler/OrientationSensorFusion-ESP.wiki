# Parameters Important to Boaters
Following are the parameters that appear to be important for marine use. Each link leads to more details and test results.
- [[Heading Accuracy and Repeatability|Accuracy]]
- [[Immunity to changes in pitch, roll, and acceleration|Motion-Immunity]]
- [[Timely Response to turns|Step-Response]]
- [[Drift-free Reading while Stationary|Stationary-Drift]]

Somewhat important is immunity to external magnetic interference. Vessels using a traditional compass already take measures to minimize interference (e.g. by separating electrical wires from compass, removing ferromagnetic metals from the vicinity). Once installed, and the sensor is calibrated, one should be able to rely on the magnetic environment remaining similar and the reported heading correct. Version 7 of the sensor fusion software has the ability to self-calibrate the magnetometer while in use, and initial impressions are that this feature should be able to compensate for at least some transient perturbations in the magnetic environment. 

## Version 7 vs 4
With version 7.2 of NXP's sensor fusion ported to the ESP32, and having observed it's performance using the Sensor Toolbox, I am convinced that it is a marked improvement over the version 4.2 fusion code. Improvements include:
- better code structure. It is amenable to adapting for other applications by having separate files for functions like control, sensor IO, calibration storage, fusion algorithm, status, etc.
- magnetic calibration while in regular operation
- fast execution. The fusion algorithm operates with a cycle time of less than 900 us on data from sensors sampled at 200 Hz, giving position updates at 40 Hz.
- improved balance between gyro, accelerometer, and magnetometer inputs during rapid jerky motion. Subjectively, this algorithm settles faster than version 4.2.

## Other Tested Parameters
While not essential to providing vessel orientatation, some other parameters that have been or will be tested are:
- [[Temperature Of IC Die|Temperature]]
- [[Calibration Process|Calibration]]
- [[Magnetic Interference|Magnetic-Interference]]