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

The Sader method [[1](#8-references)] is a contactless calibration method to determine the spring constant of a rectangular <abbr title="Atomic Force Microscope">AFM</abbr> cantilever published in 1992. Usually, the thermal noise method [[2](#8-references)] is more commonly used for contactless spring constant determination. Nevertheless, the Sader method offers an alternative for stiff cantilevers with a resonance frequency higher than the range of the thermal noise spectrum acquired by your AFM setup.

For example, the NanoWizard I AFM system from JPK Instruments can record the thermal noise power spectrum of a cantilever up to a maximum frequency of $f_{maxAFM} = 40\ \text{kHz}$. If one wants to use the tapping cantilever OMCL AC160TS with a nominal resonance frequency of $f_{resC} = 300\ kHz$ for indentation experiments, the cantilever's spring constant can not be determined with the thermal noise method because $f_{resC} > f_{maxAFM}$.

Therefore, we used the Sader method to determine the spring constant from the amplitude spectrum recorded in the cantilever tuning procedure of the intermittent contact imaging mode of the NanoWizard I using this **Sader Method Calibration** application.

<u>Note:</u> Newer <abbr title="Atomic Force Microscope">AFM</abbr>s like the NanoWizard 4 from JPK Instruments can record the thermal power spectrum up to a much higher frequency. Thus, this approach may only be interesting for users of older devices.

## 2. GUI Elements

<img alt="GUI elements of the 'Sader-Method Calibration' application" src="https://github.com/CANTERhm/Wiki_images/blob/master/Sader_method_calibration/GUI_elements.png">

> To be continued ...

## 3. Recording Amplitude Sweep

> To be continued ...

## 4. Loading of Amplitude Sweep

> To be continued ...

## 5. Parameters

> To be continued ...

## 6. Calculation

> To be continued ...

## 7. Result Export

> To be continued ...

## 8. References

<table>
  <tr>
    <td>[1]</td>
    <td>Sader, J. E., Chon, J. W. M. & Mulvaney, P. Calibration of rectangular atomic force microscope cantilevers. <i>Review of Scientific Instruments</i> <b>70</b>, 3967-3969, DOI: <a href="https://doi.org/10.1063/1.1150021">10.1063/1.1150021</a> (1999)</td>
  </tr>
  <tr>
    <td>[2]</td>
    <td>Hutter, J. L. & Bechhoefer, J. Calibration of atomic‐force microscope tips. <i>Rev. Sci. Instrum.</i> <b>64</b>, 1868-1873, DOI: <a href="https://doi.org/10.1063/1.1143970">10.1063/1.1143970</a> (1993)</td>
  </tr>
  <tr>
    <td>[3]</td>
    <td></td>
  </tr>
</table>

## Appendix A

> To be continued ...