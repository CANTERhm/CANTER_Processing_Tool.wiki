
***
## Table of content

1. [Introduction](#1-introduction)<br>
2. [GUI Elements](#2-gui-elements)<br>
3. [Load Data](#3-load-data)<br>
4. [Map Channels](#4-map-channels)<br>
   4.1 [JPK Force Maps](#41-jpk-force-maps)<br>
   4.2 [MFP-3D Force Maps](#42-mfp-3d-force-maps)<br>
   4.3 [Single TSV File](#43-single-tsv-file)<br>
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
$\quad \\,$ 5.2.9 [User defined initial guesses](#529-user-defined-initial-guesses)<br>
6. [Manipulation Flow](#6-manipulation-flow)<br>
   6.1 [Histogram Filtering](#61-histogram-filtering)<br>
   6.2 [Image Filtering](#62-image-filtering)<br>
7. [Mask Refinement](#7-mask-refinement)<br>
8. [Save Options](#8-save-options)<br> 
   8.1 [Save Filtered Data](#81-save-filtered-data)<br>
   8.2 [Save Images](#82-save-images)<br>

***


## 1. Introduction

Our **Result Filtering Tool** enables advanced filtering of the force map results generated using our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application.

In this tool, two different filter logics are implemented:
1. A visual filter to identify the origin of specific histogram data from the force map ([Histogram Filtering](#61-histogram-filtering)).
2. A spatial filtering of the force map, which only displays results in the histogram originating from defined map areas ([Image Filtering](#62-image-filtering)).

## 2. GUI Elements

<figure>
<img alt="GUI elements of the 'Result Filtering Tool'" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/GUI_element.png"><br>
<figcaption s><i>Default GUI of the <b>Result Filtering Tool</b> with the GUI elements numbered from &#x2460; to &#x2464;</i></figcaption>
</figure><br><br>

The main GUI elements are:
* &#x2460; Axes to display different [Map Channels](#4-map-channels).
* &#x2461; Button to change the [Manipulation Flow](#6-manipulation-flow) - meaning to switch between [Histogram Filtering](#61-histogram-filtering) and [Image Filtering](#62-image-filtering).
* &#x2462; Panel to set and adjust filter properties of the currently used filter type (see [Histogram Filtering](#61-histogram-filtering) and [Image Filtering](#62-image-filtering)).
* &#x2463; Axes to plot the full or filtered result data ([Histogram Axes](#51-histogram-axes)).
* &#x2464; Options to change and adjust the plotting of the results in the histogram axes ([Histogram Options](#52-histogram-options)).

## 3. Load Data

The first step is to load the force map and the corresponding result file.

Therefore, click on the <kbd>Open</kbd> button in the menu bar located in the top left of the user interface. 

<figure>
<img alt="Open button of the menu bar." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Menu_bar_open_button.png"><br>
<figcaption><i>Open button of the menu bar.</i></figcaption>
</figure><br><br>

This brings up a loading window. First, you can select the tab of the force map type you want to load.<br>
There are three options available:
* JPK Maps (for .jpk-force-map & .jpk-qi-data files)
* MFP-3D Maps
* .tsv-File (if only a TSV results file is available)

The corresponding loading windows are shown below.

<table>
  <tr>
    <th>JPK Maps</th>
    <th>MFP-3D Maps</th>
  <tr>
  <tr>
    <td>
      <figure>
        <img alt="Loading window for JPK Maps" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Load_Dialog_JPK.png"><br>
        <figcaption><i>Loading window for JPK force map results.</i></figcaption>
      </figure>
    </td>
    <td>
      <figure>
       <img alt="Loading window for MFP-3D Maps" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Load_Dialog_MFP.png"><br>
        <figcaption><i>Loading window for MFP-3D force map results.</i></figcaption>
      </figure>
    </td>
  </tr>
  <tr>
    <th>.tsv File</th>
  <tr>
  <tr>
    <td>
    <figure>
       <img margin-left="40px" alt="Loading window for TSV file" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Load_Dialog_tsv.png"><br>
       <figcaption><i>Loading window for a TSV file.</i></figcaption>
    </figure>
    </td>
  </tr>
</table><br>

In all tabs, you can select a <abbr title="tab-separated values">tsv</abbr> file containing the force curve analysis results obtained using our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application (or any comparable tool), by clicking on the first <kbd>Set</kbd> button. Subsequently, you can select the map file corresponding to the selected <abbr title="tab-separated values">tsv</abbr> file with a click on the second <kbd>Set</kbd> button.<br><br>
If you are in the **JPK Maps** tab, you have to select the corresponding [JPK-Force-Map](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.jpk-force-map-filetype) file.<br><br>
For **MFP-3D Maps**, select the folder containing the corresponding [IBW](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/.ibw-file-type) files of the force map.<br><br>
In the tab **.tsv File**, no additional map file is needed. Instead, all necessary map parameters have to be defined by the user. The parameters the user has to define are:<br>
* The order in which the force curves were recorded. **Meander Path** means the recording order of each line is alternating. **Same Direction** means all linear were recorded from left to right.
* The size of the map in the fast axis (y-axis) and slow axis (x-axis), respectively.
* The number of pixels in the fast axis (y-axis) and slow axis (x-axis), respectively.

Finally, to start the loading procedure, click on the <kbd>Submit</kbd> button.

## 4. Map Channels

After loading the force-map data, different map channels can be displayed in the two axes on the left of the <abbr title="User Interface">UI</abbr> (see [GUI Element &#x2460;](#2-gui-elements)). The displayed channel can be changed with the drop-down menu above the corresponding axes.

Depending on the loaded map type ([JPK Force Map](#41-jpk-force-maps) or [MFP-3D Force Map](#42-mfp-3d-force-maps)), different channels are available.

### 4.1 JPK Force Maps

After loading a JPK force map, usually, the following channels are available from the JPK-Force-Map file:

* adhesion
* height_measured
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

### 4.3 Single TSV File

When a single TSV file is loaded, only the data columns of the loaded TSV result file are available as channels. If the map was analyzed using our **Force Curve Analysis** application these channels are:

* EModul
* rsquare_fit

## 5. Histogram Plotting

After loading a TSV result file, the numeric data columns of the file are available for plotting as a histogram in the [histogram axes](#51-histogram-axes). If the column *EModul* is present in the result file, this column will be displayed after the loading. Otherwise, the first numeric column is plotted.

For customizing the histogram appearance, selecting a fit function, and adding an annotation, there are several options available underneath the histogram plot in the [histogram options](#52-histogram-options) panel.

### 5.1 Histogram Axes

The axes for plotting the result file data as a histogram are located in the middle of the left UI side (see [GUI Element &#x2463;](#2-gui-elements)). After loading the result data, the default histogram looks as shown in the figure below.

<figure>
<img alt="Exemplary default histogram." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram1_default.png"><br>
<figcaption><i>Histogram axes with exemplary loaded data.</i></figcaption>
</figure><br><br>

By default, the channel *EModul* (if contained in the result file) is plotted. The range is set to the minimum and maximum values of the data set (in this example $\sim 7.9e5$ and $\sim 1.9e6$). The default number of bins is $50$ and a bimodal distribution is fitted on the histogram.

Several options to customize the histogram plotting and fitting are available. For more information see the next section [Histogram Options](#52-histogram-options).

### 5.2 Histogram Options

The panel below the [histogram axes](#51-histogram-axes) allows various customization options for the histogram plotting and fitting. The whole panel is shown below.

<figure>
<img alt="Overview of the available histogram options." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/All_Histogram_Options.png" width="450" usemap="#optionsMap"><br>
<figcaption><i>Overview of the available histogram custimization options.</i></figcaption>
<map name="optionsMap">
  <area shape="rect" coords="0,0,450,28" alt="Color option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#521-color">
  <area shape="rect" coords="0,29,450,56" alt="Data channel option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#522-data-channel">
  <area shape="rect" coords="0,57,450,84" alt="Plot range option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#523-plot-range">
  <area shape="rect" coords="0,85,450,112" alt="Bin number option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit##524-number-of-bins">
  <area shape="rect" coords="0,113,450,154" alt="Fit type option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#525-fit-type">
  <area shape="rect" coords="0,155,450,182" alt="Show single gauss option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#526-show-single-gaussians">
  <area shape="rect" coords="0,183,450,210" alt="Show initial guess option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#527-show-initial-guess">
  <area shape="rect" coords="0,211,450,238" alt="Add annotation option" href="https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Result-Filtering-Tool/_edit#528-add-annotation">
</map>
</figure><br><br>

In the following sections, the options are explained in detail.

#### 5.2.1 Color

The default color of the histogram is blue. To change the color, click on the color drop-down menu. The available options can be seen in the figure below (see figure A).

<table>
  <tr>
    <th>A</th>
    <th>B</th>
    <th>C</th>
  </tr>
  <tr>
    <td>
      <figure>
      <img alt="Color drop-down menu figure" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram_Options_Color_Selection.png">
      </figure>
    </td>
    <td>
      <figure>
      <img alt="Standard color selection figure" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Color_selection_Standard_Colors.png">
      </figure>
    </td>
    <td>
      <figure>
      <img alt="Custom color selection figure" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Color_selection_Custom_Colors.png">
      </figure>
    </td>
  </tr>
  <tr>
    <td>
      <figcaption><i>Available options of the color drop-down menu.</i></figcaption>
    </td>
    <td>
      <figcaption><i>Selection dialog for a standard color.</i></figcaption>
    </td>
    <td>
      <figcaption><i>Selection dialog for a custom color.</i></figcaption>
    </td>
  </tr>
</table><br>

As direct options the four colors:
* blue
* red
* yellow
* green
are available in the color drop-down menu.

When the option **custom** is selected, a color-selection dialog is opened with much more color options. By default, the dialog tab for the standard colors is opened (see figure B above). Here, a color can be selected and applied by clicking on the <kbd>OK</kbd> button.

With a click on the custom color tab (top right corner of the color-selection dialog), the dialog window shown in figure C above is displayed. Here, the color can freely be selected using the color-gradient selection. Alternatively, the color can be defined by entering the corresponding values for <abbr title="Red">R</abbr>, <abbr title="Green">G</abbr>, and <abbr title="Blue">B</abbr> in the MATLAB notation (values between 0 and 1). Additional options for entering the RBG values can be selected with the drop-down menu in the middle of the window. The available options are:
* RGB [0-1] (default)
* RGB [0-255]
* [Hex](https://en.wikipedia.org/wiki/Web_colors#Hex_triplet)
* [HSV](https://en.wikipedia.org/wiki/HSL_and_HSV)

Thus, any desired color can be specified using the custom option. In the example shown below, the default color **red** was selected from the color drop-down menu.

<figure>
<img alt="Histogram red figure" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram2_color_changed.png"><br>
<figcaption><i>Exemplary histogram with color changed to red using the color drop-down menu.</i></figcaption>
</figure><br><br>

#### 5.2.2 Data channel

The drop-down menu for the data channel defines which numeric column of the TSV result file is plotted in the histogram axes. The usually available channels depending on the force map type (JPK or MFP) are listed in the section [Map Channels](#4-map-channels). As default the channel **EModul** is plotted - if the TSV file contains this column.

#### 5.2.3 Plot range

The values of the plot range define the minimum and maximum values of the x-axis of the histogram. After loading data, the range is set to the minimum and maximum values of the loaded dataset. In the example shown below, the minimum and maximum values of the dataset are $7.9e^5$ and $1.9e^6$. The default number of bins is $50$.

<figure>
  <img alt="Histogram with default plot range" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram1_default.png" />
  <figcaption><i>Histogram with the default plot range after loading of the TSV file.</i></figcaption>
</figure><br><br>

The plot range $\left(x_{max}-x_{min}\right)$ together with the number of bins $\left(N\right)$ defines the width $\left(w\right)$ of a bin of the histogram:

$$w=\frac{x_{max}-x_{min}}{N}$$

Thus, changing the plot range affects the bin width and bin counts which can affect the accuracy and convergence of a model fitted on the histogram. In the figure below, the same histogram data is plotted as in the figure above. But the plot range has been set to $0.5e^5$ - $2.5e^6$. The number of bins was not changed and is therefore still $50$.

<figure>
  <img alt="Histogram with changed plot range." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram3_range_changed.png" />
  <figcaption><i>Histogram with a user defined plot range of 0.5e<sup>5</sup> - 2.5e<sup>6</sup>.</i></figcaption>
</figure><br><br>

#### 5.2.4 Number of bins

This number controls how many count-bins the x-axis range is divided to create the histogram. The default value is $50$ as in the example histogram shown in the previous section ([Plot range](#523-plot-range)).

In the example below, the number of bins is set to $150$.

<figure>
  <img alt="Histgoram with 150 bins" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram4_bin-num_changed.png" />
  <figcaption><i>Histgoram with number of bins set to 150.</i></figcaption>
</figure><br><br>

#### 5.2.5 Fit type

The fit-type radio buttons let you choose between two options (*bimodal distribution* and *Gaussian distribution*) defining which distribution is fitted on the histogram data. A bimodal distribution is fitted by default, which extracts statistics of a linear combination of two Gaussian distributions.

To read more about the two available distributions, refer to the [gauss1 and gauss2 fits](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Histogram-Plotting-Tool#43-gauss1-and-gauss2-fits) section of the [Histogram Plotting Tool](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Histogram-Plotting-Tool). Here, **gauss1** is the same as **Gaussian distribution** and **gauss2** is the **bimodal distribution**.

To show the resulting fit coefficients in the histogram axes, turn on the annotation using the [Add annotation](#528-add-annotatio) switch.

In the figure below, the exemplary histogram from the previous section is shown with a fitted bimodal distribution (A) and a Gaussian distribution (B). Additionally, the annotation is added to show the fit results.

<table>
  <tr>
    <th>A</th>
    <th>B</th>
  </tr>
  <tr>
    <td>
      <img alt="Histogram with fitted bimodal distribution" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram5_bihertz_with_annotation.png" />
  </td>
  <td>
    <img lat="Histogram with fitted Gaussian distribution" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram6_Gauss_with_annotation.png" />
  </td>
  </tr>
  <tr>
    <td>
      <figcaption><i>Exemplary histogram with a fitted bimodal distribution.</i></figcaption>
    </td>
    <td>
      <figcaption><i>Exemplary histogram with a fitted Gaussian distribution.</i></figcaption>
    </td>
  </tr>
</table><br>

Which distribution is chosen depends on the composition of the probed sample (one or two main mechanical components) and the statistical quantities you want to extract from the data.

#### 5.2.6 Show single Gaussians

Because the bimodal distribution (see [Fit type](#525-fit-type)) is a linear combination of two normal distributions, it can be helpful to visualize these. When this option is turned on, the two single Gaussian distributions are shown as black dashed lines. Whether the single distributions are shown or not does not affect the fitting results. In the figure below, an exemplary histogram with a fitted bimodal distribution is shown with (A) and without (B) the single Gaussian distributions.

<table>
  <tr>
    <th>A</th>
    <th>B</th>
  </tr>
  <tr>
    <td>
      <img alt="Show single Gaussians turned on" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram5_bihertz_with_annotation.png" />
  </td>
  <td>
    <img lat="Show single Gaussians turned off" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram7_bihertz_no_single_dists.png" />
  </td>
  </tr>
  <tr>
    <td>
      <figcaption><i>Exemplary histogram with a fitted bimodal distribution and with the visualization of the single Gaussian distributions.</i></figcaption>
    </td>
    <td>
      <figcaption><i>Exemplary histogram with a fitted bimodal distribution but without the visualization of the single Gaussian distributions.</i></figcaption>
    </td>
  </tr>
</table><br>

<u>Note:</u> When only a single Gaussian distribution is fitted on the histogram, this option has no effect.

#### 5.2.7 Show initial guess

When this option is activated and the start parameters of the fit are defined by the user (see [here](#529-user-defined-initial-guesses)), the function resulting from the initially guessed values is displayed as a red solid line in the histogram axes (see figure below). This is particularly useful for checking if the entered initial guesses are suitable for the histogram. In the figure below, the shown initial guess origins from the values given in the table on the bottom right of the figure.

<figure>
  <img alt="Histogram fit result and initial guess" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram8_bihertz_initial_guesses.png" />
  <figcaption><i>Histogram with a visualized initial fit guess (red lines) and the corresponding fit result (black lines).</i></figcaption>
</figure><br><br>

#### 5.2.8 Add Annotation

With this switch, the annotation containing the fit results in the histogram axes can be displayed or hidden. In dependency of the selected fit type - bimodal or Gaussian - the annotation indicates six or three resulting fit coefficients.

#### 5.2.9 User-defined initial guesses

In some cases, the MATLAB fitting algorithm fails to converge correctly. Thus, the fit results are wrong and do not match the histogram data. In such situations, it can help to give estimates for the fitting coefficients. This can be done by using the **find start parameter** drop-down menu located above the parameter table (see figure below) and selecting **user defined**. By default, the fitting algorithm tries to determine initial guesses automatically. Thus, the drop-down menu indicates **auto** by default.

When **user defined** is selected, only when all necessary initial guesses are entered they are used in the fitting algorithm. As long as values are missing, the fitting algorithm still tries to calculate initial guesses automatically.

<figure>
  <img alt="Table for entering initial guesses" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram_Options_user_defined_guesses.png" width="500" /><br>
  <figcaption><i>Table for entering initial guesses for the fit coefficients corresponding to the selected fit type. Here, a bimodal distribution is selected as the fit type.</i></figcaption>
</figure><br><br>

For detailed information on how the fit functions look like and how you can find a suitable initial guess for each parameter, read the [gauss1 and gauss2 fits](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Histogram-Plotting-Tool#43-gauss1-and-gauss2-fits) section of the wiki page for our [Histogram Plotting Tool](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Histogram-Plotting-Tool). <u>Note:</u> In the referenced wiki page, the fit functions are named **gauss1** (Gaussian distribution) and **gauss2** (bimodal distribution). Also, the parameters $E_1$ and $E_2$ are referred to as $b_1$ and $b_2$.

## 6. Manipulation Flow

The manipulation flow defines the kind of filtering that is applied. The manipulation flow is indicated by the arrow button in the middle of the GUI (see [GUI element &#x2461;](#2-gui-elements)). The manipulation flow from the right (histogram) to the left (channel images) is called [Histogram Filtering](#61-histogram-filtering) (see figure (A) below). The manipulation from the left (channel images) to the right (histogram) is called [Image Filtering](#62-image-filtering) (see figure (B) below). To switch between the manipulation flow, click on the arrow button.

<table>
  <tr>
    <th>A</th>
    <th>B</th>
  </tr>
  <tr>
    <td>
      <img alt="Manipulation flow: Histogram Filtering" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Manipulation_Flow_Histogram_Filtering.png" width="280"/>
  </td>
  <td>
    <img lat="Manipulation flow: Image Filtering" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Manipulation_Flow_Image_Filtering.png" width="280"/>
  </td>
  </tr>
  <tr>
    <td>
      <figcaption><i>Manipulation flow: Histogram Filtering.</i></figcaption>
    </td>
    <td>
      <figcaption><i>Manipulation flow: Image Filtering.</i></figcaption>
    </td>
  </tr>
</table><br>

### 6.1 Histogram Filtering

The histogram filtering manipulation flow is active when the arrow button ([GUI element &#x2461;](#2-gui-elements)) is pointing from the right to the left. The arrow visualizes the logic (histogram $\rightarrow$ channel images) behind the histogram filtering. Thus, in this manipulation flow an interval is defined in the histogram and the corresponding pixels where the result values in this interval originate from are highlighted by a color mask (positive filter). Alternatively, all value origins NOT in the defined interval can be highlighted (negative filter).

When this manipulation flow is active, the panel of the filter options in the top right area of the GUI ([GUI element &#x2462;](#2-gui-elements)) offers the following options. After turning the filter on with the **Filter** toggle button, the panel looks like shown in the figure below.

<figure>
  <img alt="Histogram filtering panel" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Histogram_filtering_panel.png" /><br>
  <figcaption><i>Panel for the histogram filtering.</i></figcaption>
</figure><br><br>

In this panel, the **filter type** can be changed (positive or negative). Furthermore, the **color** (default: green) and **transparency** (default: 0.5) of the mask highlight the origins of the marked values. The values **left edge** and **right edge** define the start and end values of the filter interval. These values can either simply be entered in the corresponding edit field or interactively defined by clicking the button <kbd>set filter edges</kbd>.

To start filtering, data has to be loaded. In the figure below an exemplary JPK force map has been loaded and the map channels **Emodul** and **height** are selected. Additionally, the **EModul** data is also plotted as a histogram.

<figure>
  <img alt="Exemplary map data for histogram filtering" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Data_for_Histogram_Filter.png" /><br>
  <figcaption><i>Exemplary map data for histogram filtering.</i></figcaption>
</figure><br><br>

Now, the edge values of the filter interval can simply be entered in the corresponding edit files, or interactively set by clicking on the <kbd>set filter edges</kbd>. A click on this button opens an additional histogram window to select the left filter edge value. By left-clicking on the histogram, a cross marker indicates the selected x-axis value (see figure (A) below). If you want to refine the position, you can drag the marker to the desired position. To confirm the current position, double-click with the left mouse button. Proceed in the same way for the right filter value (see figure (B) below).

<table>
  <tr>
    <th rowspan="2">A</th>
    <td>
      <img alt="Selection of left edge" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Select_left_filter_edge.png" width="700"/><br>
    </td>
  </tr>
  <tr>
    <td>
      <figcaption><i>Selection of the left (lower) value for the histogram filter.</i></figcaption>
    </td>
  </tr>
  <tr>
    <th rowspan="2">B</th>
    <td>
      <img alt="Selection of right edge" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Select_right_filter_edge.png" width="700"/><br>
    </td>
  </tr>
  <tr>
    <td>
      <figcaption><i>Selection of the left (lower) value for the histogram filter.</i></figcaption>
    </td>
  </tr>
</table><br>

In the example above, the left and right edges of the filter interval have been set to $1.1e^6$ and $1.2e^6$. Thus, in both displayed map channels, the origins of the values laying in this interval are highlighted (positive filter type).

<figure>
  <img alt="Positive gistogram filtering" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Active_Histogram_Filtering.png" /><br>
  <figcaption><i></i></figcaption>
</figure><br><br>

Alternatively, by switching the filter type to **negative**, origins of the values **NOT** laying in the defined interval are highlighted in both image channels.

<figure>
  <img alt="Positive gistogram filtering" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Active_Histogram_Filter_negative.png" /><br>
  <figcaption><i></i></figcaption>
</figure><br><br>

### 6.2 Image Filtering

The image filtering manipulation flow is active when the arrow button ([GUI element &#x2461;](#2-gui-elements)) is pointing from the left to the right. The arrow visualizes the logic (channel image $\rightarrow$ histogram) behind the image filtering. Thus, in this manipulation flow a filter mask can be drawn on the top channel image. Only data values originating from map pixels highlighted by the mask are subsequently plotted in the histogram.

This offers an easy way for spatial map filtering. Meaning only data from specified regions of the map are plotted. After loading data, changing the manipulation flow to image filtering, and turning the filter on, the image filtering panel ([GUI element &#x2462;](#2-gui-elements)) offers the following options.

<figure>
  <img alt="Image filtering panel" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Image_filtering_panel.png" /><br>
  <figcaption>Options of the image filtering panel.<i></i></figcaption>
</figure><br><br>

The options **Color** and **Transparency** can be used to control the appearance of the filter masks in the channel images. The default values here are **green** (color) and $0.5$ (transparency). The **Filter geometry** drop-down menu offers the following filter masks geometries:

<figure>
  <img alt="Filter geometry dowp-down menu" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Filter_geometry_drop-down.png" width="400" /><br>
  <figcaption><i>Drop-down menu to select a filter geometry.</i></figcaption>
</figure><br><br>

After selecting the desired geometry, the filter mask can be set with a click on the button <kbd>Add</kbd>. When you already defined a filter geometry, with the button <kbd>Substract</kbd> you can also subtract any selected geometry from it with the button <kbd>Subtract</kbd>. With the button <kbd>Reset</kbd> an already set filter mask can be removed.

The figure below shows the process of setting a rectangular filter mask. After defining the mask, it still can be adjusted using the solid dots.<br>
<u>Note:</u> The mask can only be added to the top channel image!

<figure>
  <img alt="Setting rectangular filter mask." src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Adding_Rectangle_Filter_geometry.png" /><br>
  <figcaption><i>Applying a rectangular filter mask to the loaded force map data.</i></figcaption>
</figure><br><br>

Submitting the filter mask can be done with a double-click of the left mouse key. This applies the filter to the plotted histogram data. Thus, only data originating from masked map areas are now contained in the plotted histogram (compare the histogram of the above and below figure).

<figure>
  <img alt="Active image filtering" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Active_Image_Filtering.png" /><br>
  <figcaption><i>Image filtering of the example data. With the defined filter mask, the histogram only contains results of the lower half of the force map.</i></figcaption>
</figure><br><br>

If you want to know how to save the filtered data to a new TSV file, see the section [Save Filtered Data](#71-save-filtered-data).

## 7. Mask Refinement

For refining an applied image mask, we offer a **Mask Refinement** tool. This tool can be used if the task is to mask a certain feature in a channel image, that is characterized by either high or low values compared to the surrounding map regions.<br>
The tool uses a tubular neighborhood algorithm to push the mask boundaries outward and inward trying to suggest an improved masking for the feature of interest.<br>
More details about the underlying algorithm can be found [[here|Mask-Refinement-Algorithm]].<br><br>

To demonstrate the mask refinement, we use an example force map (lateral size: 8 x 8 µm containing 50 x 50 pixels) of a pulmonary alveolar wall. Here, the basement membrane (BM) is identifiable in the Young's modulus channel image as a bright (stiffer) diagonal stripe (see figure below). The BM is surrounded by the much darker (stiffer) appearing endothelial and epithelial cells. Because only the Young's modulus values of the BM are of interest in this example, we want to mask the BM to filter out the results of the surrounding structures. A first guess for this mask is shown below.

<table>
  <tr>
    <th>Force Map continaing the BM</th>
    <th>Initial masking of the BM</th>
  </tr>
  <tr>
    <td>
      <img alt="Save menu item" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/BM_Map_wo_Mask.png" /><br>
    </td>
    <td>
      <img alt="Full save menu options" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Initial_BM_Mask.png" /><br>
    </td>
  </tr>
  <tr>
    <td>
      <figcaption>Young's modulus channel image of the force map<br>of a pulmonary alveolar wall.<i></i></figcaption>
    </td>
    <td>
      <figcaption>Masking of the basement membrane (BM)<br>using the freehand filter geometry.<i></i></figcaption>
    </td>
  </tr>
</table><br>


The tool can be accessed via the <kbd>Mask Refinement</kbd> item of the <kbd>Masking</kbd> menu located in the menu bar of the **Result Filtering Tool**. Alternatively, the tool can be opened using the shortcut <kbd>Ctrl</kbd>+<kbd>B</kbd>.

<figure>
  <img alt="Masking Menu" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Masking_Menu_Items.png" /><br>
  <figcaption><i>Masking menu items</i></figcaption>
</figure><br><br>

After opening the **Refine Mask** tool, it automatically shows the top channel image and the user-defined filtering mask (if available) in the bottom left axes (*Initial Mask*). Additionally, in the bottom right axis (*Refined Mask*), the tool suggests a refined mask. If the refinement algorithm is not able to find a better mask, the same mask is shown in both axes.

In the top area of the **Refine Mask** tool, the following panel to control how the initial mask is determined is shown.<br>
<figure>
  <img alt="Masking Menu" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Get_Initial_Mask_From_Menu.png" /><br>
  <figcaption><i>Panel to define how the initial mask is determined.</i></figcaption>
</figure><br><br>

The first option **User defined mask** is only available if a mask has been defined in the **Result Filtering Tool** before the **Refine Mask** was opened.<br>
The second option **Use *top/bottom* *XX*% of image values**, uses the fraction of highest/lowest values defined by the percentage value to create an initial mask.<br>
**We suggest always pre-defining a mask (first option) because this gives in most cases a much better initial mask for the algorithm.**<br><br>

In the example shown below, the algorithm suggests a mask where the borders are slightly pushed outwards compared to the user-defined initial mask.<br>

<figure>
  <img alt="Masking Menu" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/BM_Mask_Refinement1.png" /><br>
  <figcaption><i>Exemplary mask refinement of a stiff structure in the Young's modulus channel. Here, the algorithm suggests using a bigger mask.</i></figcaption>
</figure><br><br>

In the example below, the user-defined mask of the BM is larger than in the previous example. Here, the algorithm suggests a mask where the borders are pushed inwards compared to the initial mask.<br>

<figure>
  <img alt="Masking Menu" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/BM_Mask_Refinement3.png" /><br>
  <figcaption><i>Exemplary mask refinement of a stiff structure in the Young's modulus channel. Here, the algorithm suggests using a tighter mask.</i></figcaption>
</figure><br><br>

If the algorithm can not find a better mask, the initial mask and the refined mask are the same (see example below).

<figure>
  <img alt="Masking Menu" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/BM_Mask_Refinement2.png" /><br>
  <figcaption><i>Exemplary mask refinement of a stiff structure in the Young's modulus channel. Here, the algorithm was not able to find a better mask. Thus, the same mask is shown in both axes ('Initial Mask' & 'Refined Mask').</i></figcaption>
</figure><br><br>

Finally, by clicking either on the <kbd>Cancel</kbd> or the <kbd>Apply Mask</kbd> button, the suggested refined mask can be discarded or applied to the currently loaded data in the **Result Filtering Tool**.
<br>

## 8. Save Options

The filtering application offers different save options for data and images. These can be found in the <kbd>Save</kbd> menu item of the menu bar.

<table>
  <tr>
    <th>A</th>
    <th>B</th>
  </tr>
  <tr>
    <td>
      <img alt="Save menu item" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Menu_bar_save_button.png" /><br>
    </td>
    <td>
      <img alt="Full save menu options" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Save_Menu_Items.png" /><br>
    </td>
  </tr>
  <tr>
    <td>
      <figcaption>Open item of the menu bar.<i></i></figcaption>
    </td>
    <td>
      <figcaption>All available options of the save menu.<i></i></figcaption>
    </td>
  </tr>
</table><br>

Alternatively, the save options available for the corresponding GUI element (Histogram axes, top channel image, and bottom channel image) can be reached by right-clicking on it.

### 8.1 Save Filtered Data

To save the data filtered using [Image Filtering](#62-image-filtering), you have to click on <kbd>Save</kbd> $\rightarrow$ <kbd>Save histogram</kbd> $\rightarrow$ <kbd>Save data</kbd>.

<figure>
  <img alt="Save data option" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Save_Menu_Save_data.png" /><br>
  <figcaption><i>Option to save the filtered data.</i></figcaption>
</figure><br><br>

After selecting the <kbd>Save data</kbd> option, a list dialog (see figure below) is shown where the columns have to be selected that you want to include in the new result file. If you want to select more than one, hold the <kbd>Ctrl</kbd> key while selecting the columns. Usually, the best strategy is to include all columns in the new file. This can quickly be done by clicking the button <kbd>Select all</kbd> below the list of column names.

<figure>
  <img alt="Select results list dialog" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Select_results_dialog.png" height="500"/><br>
  <figcaption><i>List dialog for selecting the result columns the new result file should contain.</i></figcaption>
</figure><br><br>

After selecting the columns, you can continue by clicking the <kbd>OK</kbd> button. Subsequently, you can select the location and name of the new result file in a **Save file** dialog.

### 8.2 Save Images
The channel images and the histogram together with applied filter masks can be saved as images. Therefore you can either right-click on the image you want to save or use the <kbd>Save</kbd> item in the menu bar. The three options are numbered in the figure below.

<figure>
  <img alt="save image options" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Save_Menu_Image_Items.png" /><br>
  <figcaption><i>Options for image saving in the save menu.</i></figcaption>
</figure><br><br>

With options &#x2460; and &#x2461;, the top or the bottom channel image can be saved. With option &#x2462; the plotted histogram can be saved. If a filter mask is applied, it will also be saved. When you click on any of these options, the corresponding axes are opened in a separate figure window (see figure below). Here, all kinds of customizations MATLAB offers are available. Finally, the figure can be saved in any desired image format by clicking on <kbd>File</kbd> $\rightarrow$ <kbd>Save As</kbd>.

<figure>
  <img alt="Example save image" src="https://github.com/CANTERhm/Wiki_images/blob/master/Result_filtering_tool/Save_top_Channel_Example.png" width="600"/><br>
  <figcaption><i>Exemplary figure window for saving an image channel. By default, in the title of the axes, the displayed force map channel is printed.</i></figcaption>
</figure><br><br>