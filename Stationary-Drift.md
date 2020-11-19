## Stationary Response
### History
Tests using version 4.2 of the fusion library showed intermittent drifting away from the known heading, even when the sensor is held stationary. It's believed this is caused by a change in the magnetic environment **after** calibration, such that the calibration is no longer correct. If/when the environment is restored, or the sensor recalibrated, the drifting ceases.

The following testing has been performed using version 7.2 of the fusion code. which includes run-time magnetic calibration. On startup, the code loads any existing calibration from non-volatile memory. Then periodically during operation, it compares the actual magnetometer readings to expected readings and recalculates new calibration coefficients. This should give it more immunity from changes in the magnetic environment.

## Procedure
An ESP32 loaded with the current fusion code was streaming readings via WiFi to the NXP Sensor Fusion Toolbox software running on a laptop. The sensor system had previously been rotated in the location of the test, until the Toolbox reported completion of magnetic calibration. Accelerometer and gyroscope calibration had **not** been performed.


Several trials in which the sensor was held steady for several minutes were conducted. Data was logged by the Toolbox to a file, and the reported magnetic heading was later graphed.

A trial of slightly over 10 hours was also conducted, with the heading recorded every 1.0 seconds. This test took place overnight with no known disturbances (magnetic or mechanical) in the room.

## Results
The reported heading varied by about +/- 1 degree over several minutes. A typical plot from one of the trials is shown below.
![Heading Drift while sensor stationary](./images/HeadingDrift.png?raw=true "Heading Drift while sensor stationary")

Over the longer term, the reported heading varied by about +/- 3 degrees in 10 hours, with a standard deviation of 0.76 degrees. I speculate that the increase in average reading by about 2 degrees around the 20 minute mark might be related to the system warming up (it had not been running for several hours previous to the start of the test), or an unnoticed disturbance in the room. The plot is shown below.
![Long-term Heading Drift while sensor stationary](./images/2020-11-19_LongtermStability.png?raw=true "Long-term Heading Drift while sensor stationary")

The histogram of readings appears approximately Gaussian and is shown here:
![Histogram of readings during 10 hours](./images/2020-11-19_HeadingHistogram.png?raw=true "Histogram of Readings during 10 hours")
