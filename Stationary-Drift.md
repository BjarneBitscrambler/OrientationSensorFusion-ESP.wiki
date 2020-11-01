## Stationary Response
Intermittently the output from the filter function will drift steadily and continuously away from the known heading, even when the sensor is held stationary.

Example as observed by tedenda: 
![alt-text](https://user-images.githubusercontent.com/4216986/96929437-68397280-14ba-11eb-851c-1f752c096e8b.png "as observed by tedenda")

It seems to be caused by a change in the magnetic environment **after** calibration, such that the calibration is no longer correct. If/when the environment is restored, or the sensor recalibrated, the drifting ceases.

Some comments by @DanielG86 from his testing:
`First impressions: when I move the USB line (from the ESP) close to the sensor, it does interfere. I've observed a small deviation (10 degrees or so), coming back to original values after removal, but then a constant number, even when the sensor was turned. In other words: it doesn't give correct measures anymore, it froze.. I've also seen a sawtooth behavior after bringing the USB line close. A reset of the ESP solves the problem, and brings the sensor back to normal behavior. Another try showed shifting heading with a close USB line, but steady and correct numbers after removing the USB line. 'Close' is like 1-2 centimeter, so fairly close. I guess if you enclose the sensor in a fairly large enclosure, you shouldn't suffer from this anymore. All tests were done on my desk, with all kinds of other electronics, but no observable interference. Sensor only moved around the heading axis, so no pitch and roll.
A non-current bearing USB line did nothing to the readings.`

It may be that fusion algorithm version 7.20 will perform better than version 4.2 (which was what has been tested so far). Version 7 works with NXP's Sensor Fusion Toolbox application to display many performance parameters and will make it easier to characterize how much magnetic intereference is perturbing the sensor. Version 7 also is able to run magnetic calibration in parallel with the main fusion algorithm, so one may be able to null out even temporary perturbations in real time.


