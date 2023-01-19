
***
## Table of content

1. [Introduction](#1-introduction)<br>
2. [GUI elements](#2-gui-elements)<br>
3. [Loading histogram data](#3-loading-histogram-data)<br>
   3.1. [Classic histogram](#31-classic-histogram)<br>
   3.2. [Stacked histogram](#32-stacked-histogram)<br>
4. [Customizing histogram and fit](#4-customizing-histogram-and-fit)<br>
   4.1. [Customizing title and labels](#41-customizing-title-and-labels)<br>
   4.2. [Customizing histogram plotting](#42-customizing-histogram-plotting)<br>
   4.3. [gauss1 and gauss2 fits](#43-gauss1-and-gauss2-fits)<br>
   4.4. [Export histogram plot](#44-export-histogram-plot)<br>
   4.5. [Context menu of histogram axes](#45-context-menu-of-histogram-axes)<br>
5. [Merging loaded tsv files](#5-merging-loaded-tsv-files)<br>
6. [Displaying detailed fit results](#6-displaying-detailed-fit-results)<br>
7. [References](#7-references)<br>

***
## 1. Introduction

Our **Histogram Plotting Tool** enables an easy data visualization as a histogram. Furthermore, using a fit of a single Gaussian distribution (gauss1) or a bimodal distribution (gauss2), statistical values (e.g. most probable value and standard deviation) of the data can be determined. To present the analyzed data, it is also possible to customize and export the histogram together with the results of the fitted function.

## 2. GUI elements

The GUI of our **Histogram Plotting Tool** has the following elements:

<img alt="Numbered GUI elements" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Default_GUI_with_Numbers.png">

<br><br>
The main elements are:

1) In this general GUI section are basic operations for [loading data](#loading-histogram-data), setting labels, and defining the SI unit of the data you load. It is important only to give the basic SI unit here because prefixes for $10^3$ (<abbr title="kilo">k</abbr>), $10^6$ (<abbr title="Mega">M</abbr>), and so on, are added automatically to labels and annotations.
2) The section for the plot settings is for [customizing the histogram appearance](#customizing-histogram-plotting).
3) Here, the [fit function](#gauss1-and-gauss2-fits) (gauss1 or gauss2) can be selected and initial guesses for the fit parameters defined, if necessary.
4) The axes for the histogram of the loaded data together with the corresponding fit. By right-clicking on the axes, a [context menu](#context-menu-of-histogram-axes) for further interactions is available.
5) Buttons to [merge multiple selected data files](#merging-loaded-tsv-files) into one result file, and to open the content of the histogram axes in a figure window for further [customization and image export](#export-histogram-plot).

## 3. Loading histogram data

The first step is to load the data you want to visualize from one or more tsv (*tab-separated values*) files. It is not important, that the tsv files are a result file generated with one of our applications. Any tsv file that contains numeric tabular data with one header line containing the column names can be loaded.

To load data, click on the <kbd>Open Files</kbd> button in the top left corner of the UI (see [GUI element](#gui-elements) &#9312;). This brings up a select file dialog, where you can select one or more tsv files. In the example below, three tsv files are selected.

<img alt="Figure of the file dialog to select tsv files." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Dialog_select_tsv_files.png" width="700">
<br><br>

> <b>Note:</b> When selecting more than one file, all files must contain the same named columns!!

<br>
After the file selection, a list box pops up. Here, the names of the tsv file columns containing numeric data are displayed. Select the column name of which you want the data to be plotted and click on the <kbd>OK</kbd> button.<br><br>

<img alt="Figure of the list box to select a column." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/List_box_column.png" width="250"><br><br>

Right after the list box, a dialog shows up asking if the data should be plotted as a [classic histogram](#classic-histogram) or a [stacked histogram](#stacked-histogram). 

<img alt="Dialog for selecting if data should be plotted as a 'classic' or 'stacked' histogram" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Select_plot_style.png" width="500"><br><br>

### 3.1. Classic histogram

When selecting a classic histogram by clicking the <kbd>Classic</kbd> button, the individual selected columns of the three tsv files are summarized indistinguishable in a single-color histogram. If no specific plot range is defined by the user, the plot range (see [GUI element](#gui-elements) &#9313;) is set from the smallest to the biggest value of the loaded dataset. All values are automatically displayed in the data's order of magnitude. In our example in MPa. Additionally, also the result of the default fit function "gauss2" and an annotation are added to the histogram axes.

<img alt="Figure of the GUI after loading data" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Loaded_data_classic_gauss2.png"><br><br>

### 3.2. Stacked histogram

If you select to plot a stacked histogram, the data from the individual tsv files are displayed in different colors. Thus, if you only lode one tsv file, there is no difference between a classic and a stacked histogram. But if you load multiple tsv files, the stacked histogram enables you to visually identify the origin of the different datasets by color. In the figure below, the same three tsv files are loaded as in the figure above for the [classic histogram](#classic-histogram). But in contrast to the previous histogram, here it is visible how the three files individually contribute to the total histogram.

<img alt="Figure of the GUI after loading data as a stacked histogram." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Loaded_data_cstacked_gauss2.png">

By default, the legend names the datasets Map 1, Map 2, ... Map x. But you can rename them when you open the graph in a [figure window](#export-histogram-plot). The order is the same as in the file selection window.<br><br>

## 4. Customizing histogram and fit

There are several options available to customize the histogram plotting, fit function, and annotation in the **Histogram Plotting Tool**. In the following sections, all options for customization are explained. 

### 4.1. Customizing title and labels

Beside the button <kbd>Open Files</kbd>, three edit fields are allowing to customize the histogram plot labeling in [GUI element &#9312;](#gui-elements).<br>

<img alt="GUI element 1" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/GUI_element_1.png" width="350" align="left">

In detail, the three edit fields are:

$\bullet$ <b>Title:</b> The string entered here is used as the title of the histogram axes. This is particularly useful if you want to create many histograms with the same title. If you want to remove the title, you can delete the string inside this edit field.

$\bullet$ <b>x-Label:</b> The string entered in this field is used as the label of the x-axis of the histogram axes. You do not have to enter the unit of the data here, because the unit with its prefix of the order of magnitude is added automatically.

$\bullet$ <b>SI-Unit</b> Here, you should enter the *SI* unit of the loaded data. By default, in this edit field, the SI unit of the Young's modulus $Pa$ is used. <u>Note:</u> Only enter the SI unit here without any prefix. The prefix will be added automatically in dependency on the order of magnitude of the loaded data.

### 4.2. Customizing histogram plotting

In the [GUI element &#9313;](#gui-elements)-<b>Plot-Settings</b> are several options available to customize the plotting of the histogram and the annotation (legend of the plot).

<img alt="GUI element 2" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/GUI_element_2.png" width="350" align="left">

The options in detail are:

$\bullet$ <b>Plot-Range:<b> Here, a custom range of the histogram plot can be set. By default, the values are set to the minimum and maximum values of the loaded data. If the user entered values here, the range is not changed even new data is loaded. To restore the default min-max range, you can click on the button <kbd>Reset Range</kbd>. <u>Note:</u> This range is also used to calculate the bin width of the histogram by dividing it with the **Bin-Number**. Therefore, if you change the plot range, also the effective bin width of the histogram changes.

$\bullet$ <b>Bin-Number</b> With this field, the number of histogram bins is defined.

$\bullet$ <b>Annotation:</b> This checkbox controls if the figure legend is displayed in the histogram axes. By default, the annotation is activated.

$\bullet$ <b>Unit:</b> The unit dropdown menu controls the order of magnitude the fit results are shown in the figure legend. By default, an appropriate <abbr title="Order of Magnitude">OoM</abbr> is determined when data is loaded. But if you want to have another <abbr title="Order of Magnitude">OoM</abbr> in the figure legend, you can change it here.

### 4.3. gauss1 and gauss2 fits

[GUI element &#9314;](#gui-elements) is the **Fit-Settings** panel. Here, the fit function can be selected. And if necessary, initial guesses for the fit algorithm can be entered.

<img alt="GUI element 3" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/GUI_element_3.png" width="350" align="left">

In detail:

$\bullet$ <b>Fit-Function:</b> Using this drop-down menu, the distribution that is fitted on the histogram to extract statistical quantities can be selected. Two distributions are available:<br><br>
$\qquad\bullet$ gauss1 $\rightarrow$ is the normal distribution in MATLAB's notation [[1]](#references):<br><br>
$\qquad\qquad y(x)=a_1\cdot e^{-\left(\frac{x-b_1}{c_1}\right)^2}$<br><br>
$\qquad$ In the legend, the fit result of $b1$ is given as the<br>$\qquad$ representative Young's modulus $E$ of the histogram. The width of the distribution $c_1$<br>$\qquad$ is transformed into one standard deviation $\sigma$:<br><br>
$\qquad\qquad\sigma=\frac{c_1}{\sqrt{2}}\$<br><br>
$\qquad\bullet$ gauss2 $\rightarrow$ is the linear combination of two normal distributions and thus represents a bimodal distribution.<br>
$\qquad$ The fitted bimodal distribution in MATLAB notation [[1]](#references) is:<br><br>
$\qquad\qquad y(x)=a_1\cdot e^{-\left(\frac{x-b_1}{c_1}\right)^2} + a_2\cdot e^{-\left(\frac{x-b_2}{c_2}\right)^2}$<br><br>
$\qquad$ In the figure legend, the fit results $b_1$ and $b_2$ are given as the representative Young's modulus results<br>$\qquad$ $E_1$ and $E_2$, respectively. Additionally, the fit parameters $c_1$ and $c_2$ are transformed (as described in the<br>$\qquad$ previous point **gauss1**) and given as one standard deviation $\sigma_1$ and $\sigma_2$, respectively.

$\bullet$ <b>Initial Guesses:</b> With the two radio buttons, the user has the choice between **No Initial Guesses** and **Use Initial Guesses**. The default is the option **No Initial Guesses**. Here, the built-in MATLAB fitting algorithm determines the starting values for the fit by itself. In most cases, this should perfectly work.<br>
If the standard fitting procedure fails or does not result in a properly converged fit, the user can select the **Use Initial Guesses** to give the fitting algorithm initial starting values. If **gauss1** is selected as the fit function, only initial guesses for $a_1$, $b_1$ and $c_1$ can be given. For the fit function **gauss2**, all six parameters have to be inserted.<br>
The unit for the edit fields $b_1$, $c_1$, $b_2$, and $c_2$ will be transformed to the <abbr title="Order of Magnitude">OoM</abbr> of the loaded data.

The figures below should help you to determine good initial guesses for the **gauss1** fit function.<br><br>

<img alt="Figure how the initial guesses for the 'gauss1' fit function can be estimated." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/FullFigGauss1.png"><br><br>

The left figure above shows, how to estimate the coefficients of the **gauss1** function.<br>
In general:<br>
* $a_1$ is the peak height of the normal distribution on the y-axis. This parameter is here estimated to be around $500$.
* $b_1$ is the position of the peak on the x-axis. This parameter is estimated to be around $2\ \text{MPa}$.
* $c_1$ is roughly (not exactly) the half-width of the distribution at half maximum. In this example, it is estimated to be around $0.5\ \text{MPa}$

The red solid curve is the resulting normal distribution using the initial guesses for $a_1$, $b_1$, and $c_1$.

The right figure shows in addition to the initial guess curve (red solid line) the resulting curve of the **gauss1** fit and the determined coefficients.

For help how estimate the six coefficients of the **gauss2** fit function $(a_1$, $b_1$, $c_1$, $a_2$, $b_2$, and $c_2)$ have a look at the figures below.<br><br>

<img alt="Figure how the initial guesses for the 'gauss2' fit function can be estimated." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/FullFigGauss2.png"><br><br>

In the case of a bimodal normal distribution (linear combination of two normal distributions) you have to estimate the peak heights $(a_1$ and $a_2)$, the peak positions $(b_1$ and $b_2)$, and the curve widths $(c_1$ and $c_2)$ individually for each of the two normal distributions.<br>
In the example displayed in the left figure above, the coefficients were estimated to be:<br>
* $a_1 = 1200$
* $b_1 = 2\ \text{MPa}$
* $c_1 = 0.5\ \text{MPa}$
* $a_2 = 400$
* $b_2 = 3\ \text{MPa}$
* $c_2 = 1\ \text{MPa}$

The right figure shows the results for each coefficient after the actual fit of the **gauss2** function on the bimodal histogram. The dashed black lines are the two individual normal distributions and the solid black line is the resulting linear combination of these two.

### 4.4. Export histogram plot

With a click of the button <kbd>Open in Figure Window</kbd> (located in [GUI element &#9316;](#gui-elements)) or by using the [context menu of the histogram axes](#context-menu-of-histogram-axes) you can export the current plotted elements (histogram, fit, axes labels and annotation) to a separate figure window.

The figure window gives you the full interactivity of MATLAB with the plot.<br>Thus, enabling the complete customizability and export of the plot that MATLAB offers.

For more information, see the following topics of the MATLAB documentation:
* [Print Figure from File Menu](https://de.mathworks.com/help/matlab/creating_plots/overview-of-printing-and-exporting.html)<br>
* [Save Plot as Image or Vector Graphics File](https://de.mathworks.com/help/matlab/creating_plots/saving-your-work.html)<br>
* [Customize Figure Before Saving](https://de.mathworks.com/help/matlab/creating_plots/customize-figure-before-saving.html)<br>

### 4.5. Context menu of histogram axes

By right-clicking on an empty area of the histogram axes ([GUI element &#9315;](#gui-elements)) a context menu will appear (see red box in the figure below), that allows advanced options.

<img alt="Context menu of the histogram axes" src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Right_click_context_menu.png" width="700">
<br>

The options of the context menu are:
* <b>Show Fit Results:</b> This option displys the fit results in more detail. You find more information about this option in the section [Displaying detailed fit results](#displaying-detailed-fit-results).
* <b>Open in Figure:</b> This option does the same as the <kbd>Open in Figure Window</kbd> button in the [GUI element &#9316;](#gui-elements). For more information see the section [Export histogram plot](#export-histogram-plot).
* <b>Merge tsv Files:</b> This options does the same as the <kbd>Merge Loaded tsv Files</kbd> button in the [GUI element &#9316;](#gui-elements). More information can be found in the section [Merging loaded tsv files](#merging-loaded-tsv-files).

## 5. Merging loaded tsv files

With a click on the button <kbd>Merge Loaded tsv Files</kbd> (see [GUI element &#9316;](#gui-elements)), you can save all loaded result files into one single file. This can be very handy for any following analysis, where you want to handle the results of multiple experiments as one batch.

A practical example of this is <abbr title="indentation-type atomic force microscopy">IT-AFM</abbr> force maps from multiple tissue sections derived from the same specimen. For subsequent analysis and comparison of different specimens, usually, the results of the maps are combined into one dataset representing all results from one specimen.

Of course, this procedure is only useful, if more than one file is currently loaded. Otherwise, the new file will just be a replicate of the loaded file.

## 6. Displaying detailed fit results

By default, the figure legend only contains the determined results of $E$ and $\sigma$ for the **gauss1** fit function and the results of $E_1$, $\sigma_1$, $E_2$, and $\sigma_2$ for the **gauss2** fit function (see figure legend [here](#classic-histogram)).

If you need the detailed fit results for the currently selected fit function, this is possible by the option <kbd>Show Fit Results</kbd> of the [context menu of the histogram axes](#context-menu-of-histogram-axes). When this is selected, the detailed fit results with their corresponding 95% confidence bounds are displayed in a pop-up window.

<table>
  <tr>
    <th>Gauss1</th>
    <th>Gauss2</th>
  </tr>
  <tr>
    <td><img alt="Detailed fit results of the gauss1 fit function." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Fit_Results_Gauss1.png"></td>
    <td><img alt="Detailed fit results of the gauss2 fit function." src="https://github.com/CANTERhm/Wiki_images/blob/master/Histogram_plotting_tool/Fit_Results_Gauss2.png"></td>
  </tr>
</table><br><br>

For more information about the fit coefficients see the section [gauss1 and gauss2 fits](#gauss1-and-gauss2-fits).<br>
<br>
The unit of the coefficients $b_i$ and $c_i$ is indicated in the last line of the info window.

## 7. References

<table>
  <tr>
    <td>[1]</td>
    <td>List of Library Models for Curve and Surface Fitting - MATLAB & Simulink - MathWorks, URL: <a href="https://de.mathworks.com/help/curvefit/list-of-library-models-for-curve-and-surface-fitting.html#btbcvnl">https://de.mathworks.com/help/curvefit/list-of-library-models-for-curve-and-surface-fitting.html#btbcvnl</a>, Data accessed: January 16, 2023.</td>
  </tr>
<table>
