
***
## Table of content

1. [Introduction](#1-introduction)<br>
2. [GUI Elements](#2-gui-elements)<br>
3. [Load Data](#3-load-data)<br>
4. [Map Channels](#4-map-channels)<br>
   4.1 [JPK Force Maps](#41-jpk-force-maps)<br>
   4.2 [MFP-3D Force Maps](#42-mfp-3d-force-maps)<br>
5. [Histogram Plotting](#5-histogram-plotting)<br>
   5.1 [Histogram Axes](#51-histogram-axes)<br>
   5.2 [Histogram Options](#52-histogram-options)<br>
$\quad \\,$ 5.2.1 [Color](#521-color)<br>
$\quad \\,$ 5.2.2 [Data channel](#522-data-channel)<br>
$\quad \\,$ 5.2.3 [Plot range](#523-plot-range)<br>
$\quad \\,$ 5.2.4 [Number of bins](#524-number-of-bins)<br>
$\quad \\,$ 5.2.5 [Fit type](#525-fit-type)<br>
$\quad \\,$ 5.2.6 [Show single Gaussians](#526-show-single-gaussians)<br>
$\quad \\,$ 5.2.7 [Show initial guess](#527-show-initial-guess)<br>
$\quad \\,$ 5.2.8 [Add Annotation](#528-add-annotation)<br>
6. [Manipulation Flow](#6-manipulation-flow)<br>
   6.1 [Histogram Filtering](#61-histogram-filtering)<br>
   6.2 [Image Filtering](#62-image-filtering)<br>
7. [Save Filtered Data](#7-save-filtered-data)<br>

***


## 1. Introduction

Our **Result Filtering Tool** enables advanced filtering of the force map results generated using our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application.

In this tool, two different filter logics are implemented:
1. A visual filter to identify the origin of specific histogram data from the force map ([Histogram Filtering](#61-histogram-filtering)).
2. A spatial filtering of the force map, which only displays results in the histogram originating from defined map areas ([Image Filtering](#62-image-filtering)).

## 2. GUI Elements

<img alt="GUI elements of the 'Result Filtering Tool'" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/GUI_element.png">

<br>The main GUI elements are:
* &#x2460; Axes to display different [Map Channels](#4-map-channels).
* &#x2461; Button to change the [Manipulation Flow](#6-manipulation-flow) - meaning to switch between [Histogram Filtering](#61-histogram-filtering) and [Image Filtering](#62-image-filtering).
* &#x2462; Panel to set and adjust filter properties of the currently used filter type (see [Histogram Filtering](#61-histogram-filtering) and [Image Filtering](#62-image-filtering)).
* &#x2463; Axes to plot the full or filtered result data ([Histogram Axes](#51-histogram-axes)).
* &#x2464; Options to change and adjust the plotting of the results in the histogram axes ([Histogram Options](#52-histogram-options)).

## 3. Load Data

The first step is to load the force map and the corresponding result file.

Therefore, click on the <kbd>Open</kbd> button in the menu bar located in the top left of the user interface. 

<img alt="OPen button of the menu bar." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Menu_bar_open_button.png">

This brings up a loading window. First, you can select the tab of the force map type you want to load.<br>
At the moment you only have the choice between two options:
* JPK Maps
* MFP-3D Maps

The corresponding loading windows are shown below.

<table>
  <tr>
    <th>JPK Maps</th>
    <th>MFP-3D Maps</th>
  <tr>
  <tr>
    <td><img alt="Loading window for JPK Maps" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Load_Dialog_JPK.png"></td>
    <td><img alt="Loading window for MFP-3D Maps" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Load_Dialog_MFP.png"></td>
  </tr>
</table

The third tab **.bhlf File** is currently not functional. But it will probably be added in a future release to offer an easier and faster way of loading the force-map results (the result data & the force-map channels) with one file.<br><br>

In both tabs, you can select the <abbr title="tab-separated values">tsv</abbr> files containing the force curve analysis results obtained using our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application, by clicking on the first <kbd>Set</kbd> button. Subsequently, you can select the map file(s) corresponding to the selected <abbr title="tab-separated values">tsv</abbr> file with a click on the second <kbd>Set</kbd> button.<br> 
If you are in the **JPK Maps** tab, you have to select the corresponding [JPK-Force-Map](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.jpk-force-map-filetype) file.<br>
For **MFP-3D Maps**, select the folder containing the corresponding [IBW](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.ibw-file-type) files of the force map.

Finally, to start the loading procedure, click on the <kbd>Submit</kbd> button.

## 4. Map Channels

After loading the force-map data, different map channels can be displayed in the two axes on the left of the <abbr title="User Interface">UI</abbr> (see [GUI Element &#x2460;](#2-gui-elements)). The displayed channel can be changed with the drop-down menu above the corresponding axes.

Depending on the loaded map type ([JPK Force Map](#41-jpk-force-maps) or [MFP-3D Force Map](#42-mfp-3d-force-maps)), different channels are available.

### 4.1 JPK Force Maps

After loading a JPK force map, usually, the following channels are available from the JPK-Force-Map file:

* adhesion
* height
* slope
* vDeflection

Additionally, the data columns of the loaded TSV result file are available as channels. If the map was analyzed using our **Force Curve Analysis** application these channels are:

* EModul
* rsquare_fit

### 4.2 MFP-3D Force Maps

After loading an MFP-3D map, usually, the following channels are available derived from the IBW files:

* height_map
* slope

Additionally, the data columns of the loaded TSV result file are available as channels. If the map was analyzed using our **Force Curve Analysis** application these channels are:

* EModul
* rsquare_fit

## 5. Histogram Plotting

After loading a TSV result file, the numeric data columns of the file are available for plotting as a histogram in the [histogram axes](#51-histogram-axes). If the column *EModul* is present in the result file, this column will be displayed after the loading. Otherwise, the first numeric column is plotted.

For customizing the histogram appearance, selecting a fit function, and adding an annotation, there are several options available underneath the histogram plot in the [histogram options](#52-histogram-options) panel.

### 5.1 Histogram Axes

The axes for plotting the result file data as a histogram are located in the middle of the left UI side (see [GUI Element &#x2463;](#2-gui-elements)). After loading the result data, the default histogram looks as shown in the figure below.

<img alt="Exemplary default histogram." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram1_default.png"><br><br>

By default, the channel *EModul* (if contained in the result file) is plotted. The range is set to the minimum and maximum values of the data set (in this example $\sim 7.9e5$ and $\sim 1.9e6$). The default number of bins is $50$ and a bimodal distribution is fitted on the histogram.

Several options to customize the histogram plotting and fitting are available. For more information see the next section [Histogram Options](#52-histogram-options).

### 5.2 Histogram Options

<img alt="Overview of the available histogram options." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/All_Histogram_Options.png" width="450"><br><br>


#### 5.2.1 Color

> To be continued ...

#### 5.2.2 Data channel

> To be continued ...

#### 5.2.3 Plot range

> To be continued ...

#### 5.2.4 Number of bins

> To be continued ...

#### 5.2.5 Fit type

> To be continued ...

#### 5.2.6 Show single Gaussians

> To be continued ...

#### 5.2.7 Show initial guess

> To be continued ...

#### 5.2.8 Add Annotation

> To be continued ...

## 6. Manipulation Flow

> To be continued ...

### 6.1 Histogram Filtering

> To be continued ...

### 6.2 Image Filtering

> To be continued ...

## 7. Save Filtered Data

> To be continued ...
