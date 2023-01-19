***
## Table of Content

1. [Gwyddion](#1-gwyddion)<br>
2. [XYZ Data](#2-xyz-data)<br>

***

## 1. Gwyddion

The XYZ data format we use from [Gwyddion](http://gwyddion.net/), a modular program for scanning probe microscopy (SPM) data visualization and analysis. It is available for [Windows](http://gwyddion.net/download.php#stable-windows), [Mac OS](http://gwyddion.net/download.php#stable-osx), and [more](http://gwyddion.net/download.php).

We use xyz files as input for the [Lateral deflection processing](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Lateral-deflection-processing) application. How you can convert an AFM image to the xyz file format using Gwyddion is described in the [convert to xyz file](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Lateral-deflection-processing#convert-to-xyz-file) section of the wiki page of the **Lateral deflection processing** application.


## 2. XYZ Data

XYZ data are point clouds representing measurements in arbitrary sets of points in the XY plane. In the <abbr title="Scanning Probe Microscopy">SPM</abbr> context it is generally assumed the data define a function in the plane, i.e. one point in the XY plane corresponding to one Z value, at least conceptually. More generally, XYZ data can represent arbitrary three-dimensional shapes. However, this is unusual in SPM and Gwyddion currently assumes the data correspond to a single-valued surface.

The first few lines of a typical XYZ file look like the following:<br>

<table>
  <tr>
    <td colspan=3># Channel: Lateral Deflection</td>
  </tr>
  <tr>
    <td colspan=3># Lateral units: m</td>
  </tr>
  <tr>
    <td colspan=3># Value units: V</td>
  </tr>
  <tr>
    <td>9.7656e-009</td>
    <td>9.7656e-009</td>
    <td>0.72617</td>
  </tr>
  <tr>
    <td>2.9297e-008</td>
    <td>9.7656e-009</td>
    <td>0.73082</td>
  </tr>
  <tr>
    <td>4.8828e-008</td>
    <td>9.7656e-009</td>
    <td>0.73392</td>
  </tr>
  <tr>
    <td>6.8359e-008</td>
    <td>9.7656e-009</td>
    <td>0.73453</td>
  </tr>
</table>

The first three lines are only present if the file is saved with header information. These header lines indicate the image channel and units of the columns.<br>
After the header lines, the AFM image data is presented as three columns separated by tabs.<br>
The first and second columns contain the lateral coordinates x and y in m. The third column is the z coordinate of the exported image channel. In this example of a lateral deflection image, the unit of the z coordinate is V.

