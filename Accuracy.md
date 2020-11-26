# Accuracy, Repeatability and Linearity

For use as an electronic compass, feeding data to instruments such as a radar, an accuracy on the order of +/- 2 degrees seems acceptable. Returning to the same heading at a later time should produce the same reading, within +/- 2 degrees. Heading readings over a full 360-degree rotation should vary linearly and be within about +/- 2 degrees of the actual heading.

## Test Method - Linearity
Place the sensor on a rotating test fixture. Step the test fixture through a full 360-degree rotation, pausing at known positions (corresponding to the spokes on the test fixture) to record the measured heading. Calculate the differences between headings, which is the measured step size, and compare them to the actual step size of 11.25 degrees.

## Results - Linearity
The measured steps were generally within 2 degrees of the actual step size. The deviation varies approximately sinusoidally over the full 360 degrees, suggesting that a large component of the error is systematic rather than random. A plot follows:
 ![Linearity over 360 degrees](./images/2020-11-26_Linearity.png?raw=true "Deviation from Expected Heading During 11.25 Degree Steps")


## Test Method - Accuracy
Place the sensor on a rotating test fixture. Align the fixture with magnetic north, as determined, for example, using Polaris and the known magnetic variation in the region of the test. Rotate the fixture to various angles and compare the measured heading with the actual. Initial tests could be performed with the sensor oriented horizontally and allowing the reading to settle at each new rotation, to isolate the effects of motion and tilt from the test.

It will be challenging to confirm accuracy better than about +/- 2 degrees.