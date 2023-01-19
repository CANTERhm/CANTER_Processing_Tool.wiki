***
## Table of Content

1. [Introduction](#1-introduction)<br>
2. [AFM Force Curves](#2-afm-force-curves)<br>
3. [MACH-1 Force Curves](#3-mach-1-force-curves)<br>

***
## 1. Introduction

Since text files are one of the easiest file formats to read, this was the first file format that could be imported into the **Force Curve Analysis** application. However, for force-indentation curves recorded with a JPK Instruments or Asylum Research AFM, the text file format is obsolete, as the application can now directly load the corresponding data file types ([jpk-force-map](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.jpk-force-map-filetype) and [ibw](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.ibw-file-type)).

For force curves recorded using the [MACH-1 Mechanical Tester](https://www.biomomentum.com/mechanical-testers/) from [Biomomentum](https://www.biomomentum.com/) the text file is the original result data type.

## 2. AFM Force Curves

> **Note:** The text file format is obsolete for force maps recorded with a JPK Instruments or Asylum Research AFM!<br>
Refer to the corresponding data types [jpk-force-map](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.jpk-force-map-filetype) and [ibw](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.ibw-file-type).

Usually, most AFM data analysis software products of any AFM manufacturer allow exporting the force-indentation curves of a force map as text files.

For instructions, refer to the software manual of your AFM manufacturer.

## 3. MACH-1 Force Curves

MACH-1 result text files are indicated by the entry **<Mach-1 File>** in the first line.<br>
After this first line, multiple data sets can be stored, always consisting of an **<INFO>** header section, a function-specific header section, and the actual data stored as tab-separated values.

An exemplary MACH-1 result file is shown below.

<table>
 <tr>
   <td colspan=9>&lt;Mach-1 File&gt;</td>
 </tr>
 <tr>
   <td colspan=9>&lt;INFO&gt;</td>
 </tr>
 <tr>
   <td colspan=9>Date:	Tue, Nov 19, 2019</td>
 </tr>
 <tr>
   <td colspan=9>Time:	15:36:53.228</td>
 </tr>
 <tr>
   <td colspan=9>Mach-1 Motion Software Version:	4.3.1.15</td>
 </tr>
 <tr>
   <td colspan=9>Mach-1 System S/N:	MA0561120</td>
 </tr>
 <tr>
   <td colspan=9>Mach-1 System Model:	V500cs</td>
 </tr>
 <tr>
   <td colspan=9>Load Cell Name:	FT22147</td>
 </tr>
 <tr>
   <td colspan=9>Load Cell Type:	Multiple-axis</td>
 </tr>
 <tr>
   <td colspan=9>Load Cell Calibration Factor:	1.005981</td>
 </tr>
 <tr>
   <td colspan=9>Load Cell Offset:	7.237250</td>
 </tr>
 <tr>
   <td colspan=9>Load Cell Calibration Date:	11/19/2019</td>
 </tr>
 <tr>
   <td colspan=9>&lt;END INFO&gt;</td>
 </tr>
 <tr>
   <td colspan=9>&lt;Move Absolute&gt;</td>
 </tr>
 <tr>
   <td colspan=9>Stage Axis:	Position (z)</td>
 </tr>
 <tr>
   <td colspan=9>Position, mm:	0.8000</td>
 </tr>
 <tr>
   <td colspan=9>Velocity, mm/s:	0.1000</td>
 </tr>
 <tr>
   <td colspan=9>&lt;DATA&gt;</td>
 </tr>
 <tr>
   <td>Time, s</td>
   <td>Position (z), mm</td>
   <td>Position (x), mm</td>
   <td>Fx, N</td>
   <td>Fy, N</td>
   <td>Fz, N</td>
   <td>Tx, N-mm</td>
   <td>Ty, N-mm</td>
   <td>Tz, N-mm</td>
 </tr>
 <tr>
   <td>0.000000</td>
   <td>-1.000000</td>
   <td>15.704500</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>-0.025150</td>
 </tr>
 <tr>
   <td>0.010000</td>
   <td>-1.000000</td>
   <td>15.704500</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>-0.025150</td>
 </tr>
 <tr>
   <td>0.020000</td>
   <td>-1.000000</td>
   <td>15.704500</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>-0.025150</td>
 </tr>
 <tr>
   <td>0.030000</td>
   <td>-1.000000</td>
   <td>15.704500</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>0.000000</td>
   <td>-0.025150</td>
 </tr>
 <tr>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
 </tr>
 <tr>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
   <td> ... </td>
 </tr>
 <tr>
   <td colspan=9>&lt;END DATA&gt;</td>
 </tr>
</table> 
<br>

The first info header lines from **<INFO>** to **<END INFO>** contain general information about the date, time, and MACH-1 setup used to conduct the measurement. In the example above, a multi-axis load cell was used on a V500cs MACH-1 setup. These first header lines are always present in the result file independent of the saved function.<br>
<br>
After the info block, information about the used function is given. In the example above, the function used to generate the data was the **Move Absolute** function with the parameters **Stage Axis: Position (z)**, **Position, mm: 0.8000**, and **Velocity, mm/s: 0.1000**.<br>
For a full overview of the available functions and the corresponding parameters, refer to the **Function** section of the [MACH-1 user manual](https://www.biomomentum.com/wp-content/themes/biomomentum/library/images/zoho/RelatedResources/MA056-ART01-D%20v8.8%20Mach-1%20-%20User%20Manual.pdf).

Because a multi-axis load cell was used in our example, the **DATA** section consists of 9 columns with the forces and torques in all three spatial directions. If a single-axis load cell is used beside the time and axis positions, only a force in the z direction is contained in the data.

A MACH-1 text file can contain several such sections, always consisting of the header section and data section.