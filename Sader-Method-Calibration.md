***

## Table of Content

1. [Introduction](#1-introduction)<br>
2. [GUI Elements](#2-gui-elements)<br>
3. [Recording Amplitude Sweep](#3-recording-amplitude-sweep)<br>
4. [Loading of Amplitude Sweep](#4-loading-of-amplitude-sweep)<br>
5. [Parameters](#5-parameters)<br>
6. [Calculation](#6-calculation)<br>
7. [Result Export](#7-result-export)<br>
8. [References](#8-references)<br>

* [Appendix A](#appendix-a)<br>

***

## 1. Introduction

The Sader method [[1](#8-references)] is a contactless calibration method to determine the spring constant of a rectangular <abbr title="Atomic Force Microscope">AFM</abbr> cantilever. Usually, the thermal noise method [[2](#8-references)] is more commonly used for contactless spring constant determination. Nevertheless, the Sader method offers an alternative for stiff cantilevers with a resonance frequency higher than the range of the thermal noise spectrum acquired by your AFM setup.

For example, the NanoWizard I AFM system from JPK Instruments can record the thermal noise power spectrum of a cantilever up to a maximum frequency of $f_{maxAFM} = 40\ \text{kHz}$. If one wants to use the tapping cantilever OMCL AC160TS with a nominal resonance frequency of $f_{resC} = 300\ kHz$ for indentation experiments, the cantilever's spring constant can not be determined with the thermal noise method because $f_{resC} > f_{maxAFM}$.

Therefore, we used the Sader method to determine the spring constant from the amplitude spectrum recorded in the cantilever tuning procedure of the intermittent contact imaging mode of the NanoWizard I using this **Sader Method Calibration** application.

<u>Note:</u> Newer <abbr title="Atomic Force Microscope">AFM</abbr>s like the NanoWizard 4 from JPK Instruments can record the thermal power spectrum up to a much higher frequency. Thus, this approach may only be interesting for users of older devices.

## 2. GUI Elements

<img alt="GUI elements of the 'Sader-Method Calibration' application" src="https://github.com/CANTERhm/Wiki_images/blob/master/Sader_method_calibration/GUI_elements.png"><br><br>

The <abbr title="Graphical User Interface">GUI</abbr> of the **Sader Method Calibration** application consists of five main elements:<br>
&#x2780; Load Button<br>
&#x2781; Parameters Panel<br>
&#x2782; Calculate Button<br>
&#x2783; Amplitude Sweep Axes<br>
&#x2784; Results Panel<br>

The following sections describe how the application can be used to determine the spring constant of a (more or less) rectangular cantilever using the <a href="https://probe.olympus-global.com/en/product/omcl_ac160ts_r3/spec.html">OMCL AC160TS</a> as an example.

The nominal specifications of this cantilever are [[3](#8-references)]:

<table>
  <tr>
    <th align="left">Specification</th>
    <th align="center">Unit</th>
    <th align="center">Nominal Value</th>
    <th align="center">Typical Range</th>
  </tr>
  <tr>
    <th align="left">Resonance Frequency</th>
    <td align="center">$\text{kHz}$</td>
    <td align="center">$300$</td>
    <td align="center">$200 - 400$</td>
  </tr>
  <tr>
    <th align="left">Spring Constant</th>
    <td align="center">$\text{N/m}$</td>
    <td align="center">$26$</td>
    <td align="center">$8.4 - 57$</td>
  </tr>
  <tr>
    <th align="left">Length</th>
    <td align="center">$\text{µm}$</td>
    <td align="center">$160$</td>
    <td align="center">$-$</td>
  </tr>
  <tr>
    <th align="left">Width</th>
    <td align="center">$\text{µm}$</td>
    <td align="center">$40$</td>
    <td align="center">$-$</td>
  </tr>
  <tr>
    <th align="left">Thickness</th>
    <td align="center">$\text{µm}$</td>
    <td align="center">$3.7$</td>
    <td align="center">$-$</td>
  </tr>
  <tr>
    <th align="left">Shape</th>
    <td align="center" colspan=3>Tetrahedral</td>
  </tr>
  <tr>
    <th align="left">Tip Length</th>
    <td align="center">$\text{µm}$</td>
    <td align="center">$14$</td>
    <td align="center">$-$</td>
  </tr>
  <tr>
    <th align="left">Tip Radius</th>
    <td align="center">$\text{µm}$</td>
    <td align="center">$7$</td>
    <td align="center">$-$</td>
  </tr>
  <tr>
    <th align="left">Lever Material</th>
    <td align="center" colspan=3>Silicon (N type doped)</td>
  </tr>
  <tr>
    <th align="left">Reflex Side Coating</th>
    <td align="center" colspan=3>Aluminum</td>
  </tr>
</table>

In the figure below, <abbr title="Scanning Electron Microscopy">SEM</abbr> images (from [[3](#8-references)]) showing the cantilever shape together with two views of the tip are displayed.

<table>
  <tr>
    <td align="center">
      <img alt="SEM cantilever image" src="https://github.com/CANTERhm/Wiki_images/blob/master/Sader_method_calibration/SEM_Cantilever.png" height="100"/><br>
      <figcaption>SEM image showing the cantilever shape.</figcaption>
    </td>
    <td align="center">
      <img alt="SEM cantilever tip front image" src="https://github.com/CANTERhm/Wiki_images/blob/master/Sader_method_calibration/SEM_Tip_Front.png" height="100"/><br>
      <figcaption>SEM image showing the tip front view.</figcaption>
    </td>
    <td align="center">
      <img alt="SEM cantilever tip side image" src="https://github.com/CANTERhm/Wiki_images/blob/master/Sader_method_calibration/SEM_Tip_Side.png" height="100"/><br>
      <figcaption>SEM image showing the tip side view.</figcaption>
    </td>
  </tr>
</table><br>

## 3. Recording Amplitude Sweep

> To be continued ...

Besides the amplitude sweep, also the cantilever length and width (see [Parameters](#5-parameters)) are needed for the calibration. These two parameters should also be measured for every single used cantilever.

## 4. Loading of Amplitude Sweep

After saving the amplitude sweep of the cantilever's fundamental resonance to a **SWEEP** file, it can be loaded by clicking on the button **Load Amplitude Sweep** ([GUI element &#x2780;](#2-gui-elements)). Select the **Sweep** file in the select file dialog. After the loading procedure has finished, the amplitude sweep is drawn in the **Amplitude Sweep Axes** ([GUI element &#x2783;](#2-gui-elements)). In the figure below, an amplitude sweep of the cantilever **OMCL AC160TS** is shown.

<img alt="Loaded amplitude sweep" src="https://github.com/CANTERhm/Wiki_images/blob/master/Sader_method_calibration/Loaded_Amplitude_Sweep.png" width="600"/><br>
<figcaption>Loaded amplitude sweep of the fundamental resonance of a <b>OMCL AC160TS</b> cantilever.</figcaption><br><br>

## 5. Parameters

After loading the amplitude sweep, you must enter the parameters needed for the spring constant calculation in the **Parameters Panel** (see [GUI element &#x2781;](#2-gui-elements).


## 6. Calculation

> To be continued ...

## 7. Result Export

> To be continued ...

## 8. References

<table>
  <tr>
    <td>[1]</td>
    <td>Sader, J. E., Chon, J. W. M. & Mulvaney, P. Calibration of rectangular atomic force microscope cantilevers. <i>Review of Scientific Instruments</i> <b>70</b>, 3967-3969, DOI: <a href="https://doi.org/10.1063/1.1150021" target="_blank">10.1063/1.1150021</a> (1999)</td>
  </tr>
  <tr>
    <td>[2]</td>
    <td>Hutter, J. L. & Bechhoefer, J. Calibration of atomic‐force microscope tips. <i>Rev. Sci. Instrum.</i> <b>64</b>, 1868-1873, DOI: <a href="https://doi.org/10.1063/1.1143970">10.1063/1.1143970</a> (1993)</td>
  </tr>
  <tr>
    <td>[3]</td>
    <td>OLYMPUS, (2023, Feb 23) <i>Olympus Micro Cantilevers - OMCL-AC160TS</i>, URL: <a href="https://probe.olympus-global.com/en/product/omcl_ac160ts_r3/spec.html">https://probe.olympus-global.com/en/product/omcl_ac160ts_r3/spec.html</a></td>
  </tr>
  </tr>
  <tr>
    <td>[4]</td>
    <td></a></td>
  </tr>
</table>

## Appendix A

> To be continued ...