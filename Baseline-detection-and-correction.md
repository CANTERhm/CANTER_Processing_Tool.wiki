***
## Table of Content

1. [Introduction](#1-introduction)<br>
2. [Baseline Detection](#2-baseline-detection)<br>
   2.1. [Example 1](#21-example-1)<br>
   2.2. [Example 2](#22-example-2)<br>
   2.3. [Example 3](#23-example-3)<br>
3. [Baseline Correction](#3-baseline-correction)<br>
   3.1. [None](#31-none)<br>
   3.2. [Offset](#32-offset)<br>
   3.3. [Offset + Tilt](#33-offset--tilt)<br>
4. [What's next?](#4-whats-next)<br>

***

## 1. Introduction

The automatic detection and correction of the baseline of a force-indentation curve are one of the key features of our **Force Curve Analysis** application. Generally, the baseline correction is one of the most fundamental steps that have to be done for each force-indentation curve before a material model can be fitted to extract mechanical quantities.

The baseline of a force-indentation curve is the section of the curve where the probe is not in contact with the sample but moves toward its surface. Thus, the characteristic of a baseline is that the probe-sample distance (on the x-axis) decreases, while the force (on the y-axis) shows (in theory) no change. An example curve is shown in the figure below. Here, the baseline is highlighted in red.

![Image of exemplary force curve with highlighted baseline](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example_force_curve_not_corrected_baseline_red.png)

As in the above example, the baseline of a curve recorded using an AFM is usually tilted and has an offset with respect to the zero deflection line (black dashed line). Therefore, before the actual curve analysis, baseline corrections are done. In the following sections, the automatic [baseline detection](#baseline-detection) and the different options for the [baseline correction](#baseline-correction) are described in detail.

## 2. Baseline Detection

One of the most important convenience features of our **Force Curve Analysis** application is the algorithm for automatic baseline detection. It enables the automatic batch processing of all force-indentation curves of a force map without the need of readjusting the baseline range, even when the length and quality of the baseline vary greatly.

> **Note:** To always ensure an accurate baseline detection, the length of the baseline should be <u>equal to or greater than</u> 50% of the whole force curve.

In the following, we describe the algorithm logic behind the automatic baseline detection. The whole algorithm is implemented as the **BaselineFiner** function.<br>
The general steps are:

1. A definable percent fit window (default 20% of the force curve) is moved in 1% steps along the curve and the slope of each corresponding curve section is determined.
2. The window with the lowest absolute slope is determined. To get the first baseline estimation.
3. To refine the baseline estimation, now the force curve is fitted using polynomials with orders ranging from 3 to 50 with a stepsize of 1.
4. Of the polynomial giving the highest adjusted R² value, the second derivative is calculated.
5. The roots of the second derivative are calculated to obtain the deflection points of the force curve.
6. Starting from the previously determined baseline window (step 2), the left baseline edge is shifted to the deflection point closest to the contact point of the force curve.
7. The right edge is either the first recorded point of the force curve or the deflection point (if it exists) closest to the previously determined right window edge from step 2.
8. A linear function is fitted to the force curve between the determined left and right baseline edges and it is checked if the linear fit is in agreement with the force curve in the baseline range. If not, the range is slightly decreased until this criterion is fulfilled.
9. Finally, the determined left and right edges of the baseline range are returned, respectively, by the **BaselineFinder** function as an index of the x vector of the force curve.

### 2.1. Example 1

![Automatic baseline detection Example 1](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example1_force_curve_detected_Baseline.png)

This is the same force curve as already shown in the [Introduction](#introduction).<br>
The green solid points indicate the left and right edges of the baseline, automatically determined by our algorithm.

### 2.2. Example 2

![Automatic baseline detection example 2](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example2_force_curve.png)

This example shows a curve that can occasionally be seen on samples having a very fibrillar surface, like cryosectioned articular cartilage. Fibrils sticking to the tip during the recording of the previous curve, cause a negative deflection of the cantilever when they are fully stretched. When the next curve is recorded, the deflection starts first to increase until it reaches the real baseline (see right end of the curve).

The green dots and the red highlighted curve section, show the automatically detected baseline edges and the baseline, respectively.

### 2.3. Example 3

![Automatic baseline detection example 3](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example3_force_curve.png)

This example shows the automatic baseline detection for a comparably soft sample with a short baseline, which is one of the most challenging combinations for the automatic baseline detection algorithm. Here, the indentation depth is about 2&nbsp;µm at an applied force of about 5&nbsp;nN whereas the baseline is only about 1.5&nbsp;µm long. Even for this combination, the automatic baseline detection is successful (see red highlighted region).

> **Note:** To always ensure an accurate baseline detection, the length of the baseline should be <u>equal to or greater than</u> 50% of the whole force curve.

## 3. Baseline Correction

After the baseline has been detected, three options for the actual correction of the force curve are available:

* [None](#none)
* [Offset](#offset)
* [Offset + Tilt](#offset--tilt) (default)

### 3.1. None

When this option is selected, no correction is done. Thus, the resulting force curve ([Example 1](#example-1)) after the correction is:

![Example curve after 'none' correction](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example_force_curve_baseline_red_None.png)

### 3.2. Offset

When this option is selected, the y-mean value of all points belonging to the baseline is calculated. Subsequently, All points of the force curve are vertically shifted so the determined y-mean value is now at y&nbsp;=&nbsp;0&nbsp;V.

After this correction, the resulting [Example 1](#example-1) force curve looks like:

![Example curve after 'offset' baseline correction](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example_force_curve_baseline_red_Offset.png)

### 3.3. Offset + Tilt

This option corrects both, first the tilt and offset of the detected baseline. Therefore, the tilt is corrected by subtracting a first-order polynomial fitted on the detected baseline. Subsequently, the offset is corrected by shifting the whole curve, so the mean of the baseline is at 0&nbsp;N.

This is the default option for the baseline correction because in nearly all cases it is necessary to correct both, tilt and offset, to ensure a correct determination of sample properties like the Young's modulus from the force-indentation curve in the following processing steps.

The corrected force curve after these steps is the following:

![Example curve after 'offset + tilt' correction](https://github.com/CANTERhm/Wiki_images/blob/master/Baseline_detection_and_correction/Example_force_curve_baseline_red_Offset_and_Tilt.png)

## 4. What's next?

After the detection and correction of the baseline, the next step is to determine and correct the contact point of the force curve.
For more details about the contact point detection and correction, see [here](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Contact-point-correction).