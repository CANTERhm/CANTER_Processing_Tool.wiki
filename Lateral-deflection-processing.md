
Software to visualize the scan lines of a lateral force image and to identify and save rupture-peak forces of the lateral force direction.

This software was developed and used to determine the lateral rupture forces in:<br>
> Tanja D. Becke, Stefan Ness, Benedikt K. Kaufmann, Bastian Hartmann, Arndt F. Schilling, Stefanie Sudhop, Markus Hilleringmann, and Hauke Clausen-Schaumann, **Pilus-1 Backbone Protein RrgB of Streptococcus pneumoniae Binds Collagen I in a Force-Dependent Way**, <i>ACS Nano</i> 2019 13 (6), 7155-7165.<br>DOI: [10.1021/acsnano.9b02587](https://doi.org/10.1021/acsnano.9b02587)

***

## Table of content

1. [Convert to .xyz file](#1-convert-to-xyz-file)<br>
2. [Load file](#2-load-file)<br>
3. [GUI elements and controls](#3-gui-elements-and-controls)<br>
   3.1. [The menu bar](#31-menu-bar)<br>
   3.2. [The lateral force image](#32-lateral-force-image)<br>
   3.3. [The plot of the current image line](#33-plot-of-the-current-image-line)<br>
   3.4. [The control panel](#34-control-panel)<br>
   3.5. [The peak table](#35-peak-table)<br>
4. [Data processing](#4-data-processing)<br>
5. [Results file](#5-results-file)<br>

***

## 1. Convert to .xyz file

First, you need to convert your lateral force image into the .xyz file format with [Gwyddion](http://gwyddion.net/).<br>
Any corrections like baseline correction or subtraction of the polynomial background should be done forehand in the data processing software of your AFM manufacturer. For .jpk files, this is the JPK Data Processing software.<br>
<br>
Then open the image file with Gwyddion. In the "Data Browser", which you can find under **Info**->**Show Data Browser**, you can select the **"Lateral Deflection"** Channel.<br>
Click then on **File**->**Save As...** to bring up the save dialog window

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/Save_dialog_gwyddion.png)

Things to take care of:
* Select the **XYZ text data (.xyz)** file format in the file type selection box at the bottom part of the window. As depicted in the above screenshot.
* Navigate to the desired save location via the folder tree window on the left side.
* Enter the name of the file in the text edit field in the top location of the window. **Important:** End the file name with the file-ending .xyz -> Example: "name_of_xyz_map.xyz".
<br>
Now you can start the **Lateral Deflection Processing** of the **CANTER Processing Toolbox**.

***

When the software is started, the following GUI shows up

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/initial_GUI_nothing_loaded.png)

## 2. Load file

The first thing to do now is to click on **Load file**, which is the first item in the menu bar. After clicking on that button you will face a select file dialog box where you choose the .xyz file you want to open.<br>

After selecting the desired file and clicking the **Open** button you will be asked via a dialog box (see window a) in the figure below) if the loaded picture is either **Trace** or **Retrace**. If you choose **Trace** the image data will be loaded as it is. When you choose **Retrace** the x- and y-coordinates will also be the same, but the lateral deflection values (z-values of the map) will be multiplied by -1 to have higher lateral deflections in the positive axis direction like it is in the trace image.

![Image was not loaded!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/loading_dialogs.png)

The second window (window b) in the figure above) asks you about the pixel number per line. This information is important to properly arrange the x-, y- and z-coordinates of the .xyz file to reconstruct the image since this information is lost due to the conversion with Gwyddion from the origin file format to the .xyz file.

***

## 3. GUI elements and controls

When the .xyz file is loaded successfully, the GUI looks similar to the following figure

![Image was not loaded!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/GUI_with_loaded_map.png)

The main GUI components are:
* [The menu bar](#menu-bar)
* [The lateral force image](#lateral-force-image)
* [The plot of the current image line](#plot-of-the-current-image-line)
* [The control panel](#control-panel)
* [The peak table](#peak-table)
<br>
<br>

### 3.1. Menu bar

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/menu_bar.png)

* **Load file**<br>
With this button, you can load a .xyz file for processing as described in [Load file](#load-file)<br>

* **Save data**<br>
With this button, you can save the processed peak line-peak values anytime.<br>For more information about the results file click [here](#results-file)<br>

* **Continue from Line**<br>
When you click on this menu item, a popup window will appear where you can write a line number you want to jump to. <br> Important here is that the entered line number must be greater than the current line number. The current line number can be seen in the legend of the [bottom line plot](#plot-of-the-current-image-line).<br>
This button is really useful if you already processed a part of the image and you want to continue your processing from the last previously processed line.<br>

* **Help**<br>
This button opens a PDF file with a short manual for the software.<br>

* **Exit**<br>
By clicking this button you can close the whole program. If an image is loaded a popup window will appear that asks you if you really want to close the GUI.

### 3.2. Lateral force image

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/lateral_force_image.png)

This depicts the current loaded and processed lateral deflection image. The blue line in the image highlights the current line which is displayed in the line plot at the bottom of the GUI.<br>
If you want to adjust the displayed colormap, you can adjust the **Colorbar multiplier** in the [Control panel](#control-panel).

### 3.3. Plot of the current image line

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/current_line_plot.png)

This plot displays the currently processed scan line of the lateral deflection image. The dimension of the x-axis is the same as the image x-axis and plotted in µm. The y-axis shows the lateral deflection in mV (z-axis of the image). In the legend of the line plot, you can see the current line number and the corresponding y-coordinate of this line in the lateral deflection image.<br><br>Peaks that are detected in the current line are highlighted by a blue triangle and the corresponding peak number.<br>The peak number is important for the identification of this peak in the [peak table](#peak-table).<br>When too many peaks are detected which are rather a noise than due to a rupture event, you can increase the **peak prominence factor** in the [control panel](#control-panel).


### 3.4. Control panel

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/control_panel_parameters.png)

In the control panel, you can set two parameters:
* **Colorbar multiplier**<br>
With this multiplier, you can adjust the color bar range for the lateral deflection image. The color bar range is calculated as the following:<br><br>
  1. First, the mean _mu_ and the standard deviation _sigma_ from the lateral deflection values of the image (height values) are calculated.<br><br>
  2. Afterward, the color bar range _cbar_range_ and the middle value of the color bar _cbar_middle_ are calculated with the following equations:<br><br>
_cbar_range = sigma*multiplier_<br>
_cbar_middle = mu+(0.9*sigma)_<br><br>
Here:<br>
_sigma_ is the calculated standard deviation of the image height values.<br>
_multiplier_ is the **Colorbar multiplier** entered in the control panel of the GUI. (default:2.2)<br>
_mu_ is the calculated mean value of the image height.<br><br>
  3. Now the minimum and maximum values of the displayed image height values.<br><br>
_min = cbar_middle - cbar_range_<br>
_max = cbar_middle + cbar_range_<br><br>

  _Note:_ This procedure of color bar range calculation is the same that JPK uses in their _JPK Data Processing_ software.

* **Peak prominence factor**<br>
This factor controls how prominent a peak must be, compared to the noise level of the line, to be detected as a peak.<br>
For further information look [here](https://de.mathworks.com/help/signal/ref/findpeaks.html#buhd30k).<br>

### 3.5. Peak table

![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Lateral_deflection_processing/peak_table.png)

In this table, the detected peaks are listed according to their peak number you can see in the line plot beside the blue triangle highlighting the peak.<br>
The **Value** is the peak height in mV. The **Width** is the width of the peak in µm. More information about the peak width can be found [here](https://de.mathworks.com/help/signal/ref/findpeaks.html#bufbbs1-w).<br><br>
If you identify one detected peak as a lateral rupture event, you can click the **Keep** checkbox of this peak to store the peak parameters in the results file.<br><br>
When you are done with the current line, you can click on **Next Line** to go to the next line of the lateral deflection image. If you need to go a line backwards, click on **Previous Line**. **Important:** When **Previous Line** is clicked the current saved peak parameters of the current line will be deleted. If you come back to this line you have to check the keep box of rupture event peaks again.<br>

***

## 4. Data processing

The general data processing procedure is:
1. Load the .xyz file of the lateral deflection image. ([Load file](#load-file))
2. Adjust the two parameters now or during processing when needed. ([The control panel](#control-panel))
3. For each line, click the keep checkbox for those peaks you identify as a rupture event and click on **Next Line** to submit the marked peaks and continue with the next line. ([The peak table](#peak-table))
4. When you processed the last line of the image, a dialog will appear asking you if you want to save the results. If you accidentally click on **No** you can still save by clicking on the **Save data** button in the menu bar ([The menu bar](#menu-bar)).<br>When you save the results, a .tsv file containing the parameters of the selected peaks. ([Results file](#results-file))

***

## 5. Results file

The results file contains the peak results as tab-separated values (.tsv-file). The results file contains the following exemplary information:<br>

Map_name|Line_index|Peak_value_mV|Peak_width_um
--------|----------|-------------|-------------
test_file|line14|27.875|0.0399472982732041
test_file|line14|28.245|0.0379930445470409
test_file|line34|17.355|0.109707276710562
test_file|line35|30.671|0.1952181753146324
test_file|line40|25.301|0.095414841456766
...|...|...|...
<br>

As the names already indicate, the **peak values** are saved in **mV** and the **peak widths** are saved in **µm**.
<br>

This file can be used for any further processing e.g. plotting a histogram showing the Peak-value distribution.



