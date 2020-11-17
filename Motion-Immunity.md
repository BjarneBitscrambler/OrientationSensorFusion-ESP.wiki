# Immunity to Motion in other axes

The heading sensor should not vary its output when it is rotated in axes other than the vertical (Z) axis. In other words, it should be immune to heading errors caused by pitch and roll. Note that pitch and roll changes can be permanent (stationary) or dynamic, though on a vessel it is most likely both pitch and roll occur in a periodic manner at a frequency in the range 1 Hz - 0.1 Hz.  The amplitude of the pitch and roll can be reasonably assumed to stay within +/- 30 degrees; further excursions are possible (but uncomfortable).

## Tolerance to pitch and roll changes
Aim for less than +/- 2 degrees variation in heading in response to pitch and heading changes of up to +/- 30 degrees.

## Test Method
The sensor was attached to the *wheel* test fixture, which was constrained manually to pointing at an arbitrary magnetic bearing. The fixture was pitched and rolled through about 20 degrees while maintaining the X-axis of the sensor on a constant bearing.

## Results
The magnetic bearing varied about +/- 3 degrees during the pitching and rolling. Some of the variation was caused by the manual method of constraining the test fixture, which did allow some unintentional movement.  Results are shown here:
![Change in Heading during pitch and roll perturbations](./images/HeadingDuringPitchAndRoll.png?raw=true "Change in Heading during pitch and roll perturbations")

## Further Testing
It's desirable to create a test fixture that would better isolate motions along the 3 axes. Some thoughts are:
Place the sensor on a rotatable test fixture, such that sensor's Z axis (the one about which heading is measured) is orthogonal to the axis of rotation of the fixture, and either the X or Y axis of the sensor aligns with the axis of the fixture. Align the sensor's Z-axis with magnetic north, as determined, for example, using Polaris and the known magnetic variation in the region of the test. Rotate the fixture to various angles and compare the measured heading with the actual. 

Then rotate the sensor on the test fixture to swap the X & Y axes (whichever one was previously not aligned with the test fixture's rotation axis should now be).  Rotate the fixture to various angles and compare the measured heading with the actual. 