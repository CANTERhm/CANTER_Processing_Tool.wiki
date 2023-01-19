
***
## Table of content

1. [Introduction](#1-introduction)<br>
2. [GUI elements](#2-gui-elements)<br>
   2.1. [The menu bar](#21-the-menu-bar)<br>
   2.2. [The original data axes](#22-the-original-data-axes)<br>
   2.3. [The filter cut-off value](#23-the-filter-cut-off-value)<br>
   2.4. [The filtered data axes](#24-the-filtered-data-axes)<br>
3. [Loading a tsv file](#3-loading-a-tsv-file)<br>
4. [Filtering data](#4-filtering-data)<br>
5. [Saving filtered data](#5-saving-filtered-data)<br>

***

## 1. Introduction

After force curves have been analyzed using our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application, the results are saved in a tsv (tab separated values) file. A typical tsv result file contains the following information:

<table>
  <tr>
    <th>File_name</th>
    <th>Index</th>
    <th>EModul</th>
    <th>rsquare_fit</th>
  </tr>
  <tr>
    <td>map_30x30-data-2022.02.22-13.38.01.895.curve0</td>
    <td>1</td>
    <td>13378.4636563548</td>
    <td>0.953193967202414</td>
  </tr>
  <tr>
    <td>map_30x30-data-2022.02.22-13.38.01.895.curve1</td>
    <td>2</td>
    <td>15301.04327828</td>
    <td>0.980730990306331</td>
  </tr>
  <tr>
    <td>map_30x30-data-2022.02.22-13.38.01.895.curve2</td>
    <td>3</td>
    <td>15890.6967300725</td>
    <td>0.993429632802435</td>
  </tr>
  <tr>
    <td>map_30x30-data-2022.02.22-13.38.01.895.curve3</td>
    <td>4</td>
    <td>269265.167897209</td>
    <td>0.916236881951991</td>
  </tr>
  <tr>
    <td>map_30x30-data-2022.02.22-13.38.01.895.curve4</td>
    <td>5</td>
    <td>651218.593599485</td>
    <td>0.918406978843526</td>
  </tr>
  <tr>
    <td>map_30x30-data-2022.02.22-13.38.01.895.curve5</td>
    <td>6</td>
    <td>132780.548305393</td>
    <td>0.937580739114305</td>
  </tr>
  <tr>
    <td>$\qquad\qquad\qquad\qquad\qquad\vdots$</td>
    <td>$\vdots$</td>
    <td>$\qquad\quad\vdots$</td>
    <td>$\qquad\quad\vdots$</td>
  </tr>
</table>

The columns are:
* <b>File_name</b><br>This is a text column where each row consists of the name of the force map file followed by the number of the force-indentation curve the fit results were obtained from.<br><b>Note: In JPK force maps the curve numbers start at 0.</b><br><br>
* <b>Index</b><br>The index column contains the map index of the corresponding force-indentation curve as an integer, starting at 1.<br><br>
* <b>EModul</b><br>This column contains the Young’s modulus values determined by the Hertz model fit in Pa (SI unit of the Young’s modulus).<br><br>
* <b>rsquare_fit</b><br>This column contains the R² value of the fitting algorithm as an indicator of how accurately the fit model described the force-indentation curve. This value can be used to identify and filter out results originating from unrepresentative fits.<br>

With our **R² Filtering Tool**, the results can be filtered to eliminate values originating from a strangely distorted force curve (low R² value) and/or a result where the fit algorithm has not correctly converged (very low or negative R² value).

## 2. GUI elements

The GUI of our **R² Filtering Tool** contains the following elements:

<img src="https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/GUI_with_markers.png" alt="Figure of the GUI elements with markers" height="600">

The numbered GUI elements are:

1) [The menu bar](#the-menu-bar)<br>
2) [The original data axes](#the-original-data-axes)<br>
3) [The filter cut-off value](#the-filter-cut-off-value)<br>
4) [The filtered data axes](#the-filtered-data-axes)<br>

### 2.1. The menu bar

The menu bar enables the loading of a tsv result file by clicking on <kbd>Open</kbd> → <kbd>Open tsv file</kbd> (see below). Alternatively, you can use the shortcut <kbd>Ctrl</kbd>+<kbd>O</kbd> to load a tsv result file.

![Open menu item](https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/menu_bar_open.png)

To save filtered data to a new tsv file, click on <kbd>Save</kbd> → <kbd>Save filtered data to tsv</kbd> (see below). Alternatively, when the application is in focus, you can save the filtered results using the shortcut <kbd>Ctrl</kbd>+<kbd>S</kbd>.

<img src="https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/menu_bar_save.png" alt="Save menu item" height="64">

### 2.2. The original data axes

The axes of the original data display the unfiltered data as histograms. In the left axes, the Young's modulus is shown. The right axes show the corresponding R² values. The number of bins can be adjusted in both axes by right-clicking on a blank white space and selecting <kbd>Change Bin Number</kbd>.

For the x-axis of the original Young's modulus data, the order of magnitude is detected automatically and the unit of the axis label is adjusted accordantly to Pa, kPa, MPa, ... and so on.

The x-axis range of the R² data is 0 to 1 when no negative values are in the data set. When negative R² values are in the data set, the x-axis range is from the lowest occurring value to 1.

### 2.3. The filter cut-off value

The value in the edit field defines the cut-off value for the data filtering. This means all results with an R² value lower than the set cut-off value are filtered out of the data.

### 2.4. The filtered data axes

The axes for the filtered data represent the data set after the result of filtering as histograms. To enable easy visual comparison of the data before and after the filtering, the axes ranges are set to the same values as the corresponding axes of the original data.

## 3. Loading a tsv file

The first step of the filtering procedure is to load a tsv result file. This can be done by clicking on the <kbd>Open tsv file</kbd> item in the <kbd>Open</kbd> entry of the [menu bar](The menu bar).

Subsequently, the column name containing the Young's modulus data in the tsv file has to be selected in the first list dialog (see the left figure below). The standard column name for result files created with our **Force Curve Analysis** application is **EModul**. After the first dialog box, a second dialog shows up (see the right figure below). Here, you must select the column containing the corresponding R² value of the results. The default column name for tsv files of our **Force Curve Analysis** application is **rsquare_fit**.

You can select a column by either highlighting the column name and clicking on the <kbd>Submit</kbd> button at the dialog bottom, or you can double-click the column name.

|First list dialog|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|Second list dialog|
|:---------------:|:--------------:|:----------------:|
|<img alt="First list dialog" src="https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/Select_data_EModul.png" height="500">| |<img alt="Second list dialog" src="https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/Select_data_rsquare.png" height="500">|

After the selection of the columns, the data is loaded from the tsv file and displayed as histograms in the corresponding axes. An example is displayed in the figure below.

<img src="https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/GUI_only_original_data.png" alt="GUI after the loading of the original data" height="600">

## 4. Filtering data

After loading data from a tsv result file, you should define the [cut-off value](#the-filter-cut-off-value) for the filtering in the edit field. To select a cut-off value, the histogram of the original R² value can be helpful.

General suggestions:
|Cut-off value|Interpretation|
|:-:|:--|
|$\le 0.6$|Only very bad fit results or results where the fitting algorithm could not converge are filtered out.|
|$0.8$|Most bad fit results are filtered out.|
|$0.9$|Moderately strict filtering of the data that filters out nearly all bad fit results.|
|$0.95$|Strict filtering of the data that only keeps good fit results.|
|$\ge 0.98$|Very strict filtering of the data that only keeps very good fit results.|

After setting a cut-off value, by either clicking on the <kbd>Filter Data</kbd> button or by pressing <kbd>Enter</kbd>, the filter is applied to the data and the filtered data is displayed in the lower area of the GUI, like the below example with a cut-off value of 0.95 shows. The red patch appearing in the axes of the original R² value highlights the values lower than the cut-off value and thus are filtered out.

<img src="https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/GUI_with_filtered_data.png" alt="GUI with original and filtered data" height="600">

## 5. Saving filtered data

To save the filtered data for following processing or plotting procedures to a new tsv file, you can either select the <kbd>Save filtered data to tsv</kbd> item in the save option of the [menu bar](#the-menu-bar) or use the shortcut <kbd>Ctrl</kbd>+<kbd>S</kbd>.

A save dialog box will appear with a suggested file name consisting of the original tsv file name and the cut-off value used to filter the data. After selecting the desired file location and (optionally) entering a different file name, a click on <kbd>Save</kbd> will save the filtered data to the new tsv file.