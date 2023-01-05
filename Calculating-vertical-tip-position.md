***
## Table of content

1. [Introduction](#introduction)<br>
2. [Determining the vertical deflection](#determining-the-vertical-deflection)<br>
3. [Transforming the x-axis](#transforming-the-x-axis)<br>
4. [What's next?](#whats-next)<br>
5. [References](#references)<br>

***

## Introduction

This is the last processing step, before quantitative sample parameters can be extracted from a force curve. Preceding, already the following corrections have been made on the force curve.

1. Using the AFM, curves has been recorded. The curve data consists of the travel distance of the z-piezo in meters (x-axis) and the vertical deflection signal of the segmented photo diode in volts (y-axis).
2. [The deflection was converted to a force in newton](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Converting-deflection-to-force)
3. [The baseline has been detected and corrected](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Baseline-detection-and-correction)
4. [The contact point has been detected and corrected](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Contact-point-correction)

After these steps, an exemplary force curve (blue solid line) looks like the following.

![Figure of initial force curve](https://github.com/CANTERhm/Wiki_images/blob/master/Calculating_vertical_tip_position/PiezoTravelCurve.png)

Before a material model like the [Hertz model](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Hertz-Fit-model) can be used to extract quantitative results from a force curve, the x-axis has to be transformed to the real indentation depth of the probe. The recorded z-piezo travel is not equal to the indentation depth, because the cantilever shows an upwards deflection. Thus, the total z-piezo travel $z$ is a combination of the indentation depth $d$ and the vertical deflection $VDefl$ of the cantilever (see figure below).

![Schema of the z-piezo travel while indentation](https://github.com/CANTERhm/Wiki_images/blob/master/Calculating_vertical_tip_position/CantileverSchema.png)

As illustrated in the figure above, the z-piezo travel $z$ is the sum of the indentation depth $d$ and the vertical cantilever deflection $VDefl$:

$$ z=d+VDefl $$

It follows directly that to transform the x-axis to the so-called "Vertical Tip Position", we have to subtract the cantilever deflection from the piezo travel:

$$ d=z-VDefl $$

## Determining the vertical deflection

To determine the vertical deflection of the cantilever in dependency of the current z-piezo position, we divide the applied force (y-axis) by the spring constant of the cantilever.

$$VDefl=\frac{F}{k}$$

> Note: The spring constant has to be determined for the used cantilever in each AFM experiment!

The spring constant of the cantilever used to record the exemplary curve was determined to be $k = 0.1947\ \frac{\text{N}}{\text{m}}$ using the thermal noise method [[1]](#references).

By dividing the force values of your exemplary curve by the spring constant, we obtain the following values for the cantilever deflection:

![Curve - vertical deflection vs. piezo travel](https://github.com/CANTERhm/Wiki_images/blob/master/Calculating_vertical_tip_position/DeflectionCurve.png)

This curve visualizes the upwards bending of the cantilever at each piezo position. Thus, before the contact point, no cantilever deflection occurs. At the lowest piezo position, the cantilever deflection was about $75\ \text{nm}$

## Transforming the x-axis

To transform the x-axis from z-piezo travel to the vertical tip position, we subtract the individual $VDefl$ values from the corresponding $z$ values for each data point $i$ of the force curve.

$$ \text{Vertical Tip Position}(i) = z(i) - VDefl(i) $$

The figure below shows the force curve with the corrected x values. Additionally, the original curve (Force vs. z-piezoe travel) is drawn as a red dashed line. This shows the reduction of the indentation depth compared to the original z-piezo position due to the subtraction of the cantilever deflection.

![Force curve after the transformation of the x-axis](https://github.com/CANTERhm/Wiki_images/blob/master/Calculating_vertical_tip_position/VerticalTipCurve.png)

## What's next?

Now the force-indentation curve processing is finished. The next step is to fit a material model to the curve - like the [Hertz model](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Hertz-Fit-model) - to the force-indentation curve to determine sample properties like the Young's modulus.

All of this (corrections and Hertz model fitting) can be done with our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application.

## References

<table>
  <tr>
    <td>[1]</td>
    <td>  Jeffrey L. Hutter and John Bechhoefer (1993), Calibration of atomic‐force microscope tips, Review of Scientific Instruments, 64, 1868-1873, DOI: <a href=https://doi.org/10.1063/1.1143970>10.1063/1.1143970</a></td>
  </tr>
</table>