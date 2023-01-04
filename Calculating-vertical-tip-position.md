***
## Table of content

1. [Introduction](#introduction)<br>
2. [Determining the vertical deflection](#determining-the-vertical-deflection)<br>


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

