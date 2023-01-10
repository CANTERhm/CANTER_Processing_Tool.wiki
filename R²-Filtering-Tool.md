
***
## Table of content

1. [Introduction](#introduction)<br>
2. [GUI elements](#gui-elements)<br>
   * [The menu bar](#the-menu-bar)<br>
   * [The original data axes](#the-original-data-axes)<br>
   * [The filter cut-off value](#the-filter-cut-off-value)<br>
   * [The filtered data axes](#the-filtered-data-axes)<br>
3. [Loading a tsv file](#loading-a-tsv-file)<br>
4. [Filtering data](#filtering-data)<br>
5. [Saving filtered data](#saving-filtered-data)<br>

***
## Introduction

After force curve have been analyzed using our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application, the results are saved in a tsv (tab separated values) file. A typical tsv result file contains the following information:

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
    <td>$\vdots$</td>
    <td>$\vdots$</td>
    <td>$\vdots$</td>
    <td>$\vdots$</td>
  </tr>
</table>

The columns are:
* <b>File_name</b><br>This is a text column where each row consists of the name of the force map file followed by the number of the force-indentation curve the fit results were obtained from.<br><b>Note: In JPK force maps the curve numbers start at 0.</b><br><br>
* <b>Index</b><br>The index column contains the map index of the corresponding force-indentation curve as an integer, starting at 1.<br><br>
* <b>EModul</b><br>This column contains the Young’s modulus values determined by the Hertz model fit in Pa (SI unit of the Young’s modulus).<br><br>
* <b>rsquare_fit</b><br>This column contains the R² value of the fitting algorithm as an indicator of how accurately the fit model described the force-indentation curve. This value can be used to identify and filter out results originating from unrepresentative fits.<br>

With our **R² Filtering Tool**, the results can be filtered to get rid of values originating from a strangely distorted force curve (low R² value) and/or a result where the fit algorithm not correctly converged (very low or negative R² value).

## GUI elements

The GUI of our **R² Filtering Tool** contains the following elements:

![Figure of the GUI elements with markers](https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/GUI_with_markers.png)

The numbered GUI elements are:

1) [The menu bar](#the-menu-bar)<br>
2) [The original data axes](#the-original-data-axes)<br>
3) [The filter cut-off value](#the-filter-cut-off-value)<br>
4) [The filtered data axes](#the-filtered-data-axes)<br>

### The menu bar

The menu bar enables the loading of a tsv result file by clicking on <kbd>Open</kbd> → <kbd>Open tsv file</kbd> (see below). Alternatively, you can use the shortcut <kbd>Ctrl</kbd>+<kbd>O</kbd> to load a tsv result file.

![Open menu item](https://github.com/CANTERhm/Wiki_images/blob/master/R2_filtering_tool/menu_bar_open.png)

To save filtered data to a new tsv file click on <kbd>Save</kbd> → 

### The original data axes

### The filter cut-off value

### The filtered data axes

## Loading a tsv file

> To be continued ...

## Filtering data

> To be continued ...

## Saving filtered data

> To be continued ...