# Magnetic Calibration

Magnetic Calibration is a fairly involved process. It is process by which corrections to the magnetometer data are determined, which minimize the errors in the final calculated magnetic field vector.  These correction values are stored in EEPROM and referred to as the current calibration.  Both static and dynamic environmental magnetic disturbances affect the magnetometer; a given calibration remains valid until the magnetic environment of the sensor changes.  The present fusion algorithm has automated the calibration process, allowing calibration to run continuously during use of the orientation sensor. Following is an overview of the process.

## Running magnetic calibration

Calibration is done in time-slices, to avoid excessive CPU load during each fusion cycle. Three versions of calibration exist, differing in
complexity and referred to as 4, 7, and 10 element solvers. The higher the order of solver, the more data used to produce the calibration values and theoretically the greater the accuracy.

The firmware runs an in-progress calibration to completion using the same solver. If a calibration is not in progress and has not been done recently (at CAL_INTERVAL_SECS) then one is started using the most complex solver suited to the number of measurements available in the buffer. 

A new calibration replaces an existing calibration IF: 
- mag field strength is within reasonable limits; AND 
- the fit error is less than 15%; AND 
- the fit error is better than existing cal OR (is from a higher-order solver AND fit error less than 3.5%).

If (the mag field strength is outside reasonable limits OR the fit error is greater than 15%) AND the 10-order solver was used, then it is assumed some readings were corrupted so the buffer is cleared and the cal process restarts.

The fit error of the existing calibration is 'aged' slowly, increasing by 1% every 24 hours. The intention is to account for the magnetic environment changing over time.  This causes a new calibration to be favoured over the old one after sufficient time elapses. I am unsure whether this is desirable in a nautical application where it is conceivable for the vessel to be on a consistent heading for long periods.

## Magnetic Calibration Parameters

### Goodness-of-fit of Current Calibration, and
### Goodness-of-fit of Candidate Calibration
The firmware uses recent magnetometer readings to evaluate the goodness of fit of both the currently-used calibration values, and the new candidate (trial) calibration values. Units are in % and a value less than 3.5% is considered good. A value of 0 is returned
briefly during program startup, indicating that insufficient data are available to calculate a fit.

### Geomagnetic field magnitude
This value is the current best-estimate of the B field in uT using recent magnetometer readings. It updates with each new sensor reading added to the buffer. The B field magnitude in effect at the time of an accepted calibration is also stored with that calibration set. This parameter provides an indication of magnetic interference; if the current B value differs widely from the B value of the calibration in use then one can conclude that the calibration is not valid for the present magnetic environment.

### Geomagnetic field inclination from horizontal
This is the _a posteriori_ value from the Kalman filter output and updates with each sensor reading. It can be used as an indication of magnetic interference; if its value changes by more than, say, 10 degrees from recent previous values then it indicates a disturbance in the magnetic environment. Magnetic inclination values vary over the earth's surface and are available from sources such as NOAA.

### Measurement noise covariance
This parameter is unitless and is proportional to how heavily the magnetic readings are weighted in calculating the _a posteriori_ orientation. This is a good measure of magnetic interference; when the noise covariance value rises above about 0.00056 it indicates the current magnetic reading does not lie close to the surface of the calibrated geomagnetic sphere.

## More Details
Further details can be seen in files `sensor_fusion/magnetic.c` and `sensor_fusion_class.cc`