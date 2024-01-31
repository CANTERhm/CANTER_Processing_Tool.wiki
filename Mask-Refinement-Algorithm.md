

***
## Table of content

1. [Introduction](#1-introduction)<br>
2. [General Algorithm Workflow](#2-general-algorithm-workflow)<br>
3. [Detailed Step Descriptions](#3-detailed-step-descriptions)<br>
   3.1. [Step 1: Missing Value Imputation](#31-step-1-missing-value-imputation)<br>
   3.2. [Step 2: Determine Tubular Neighborhoods](#32-step-2-determine-tubular-neighborhoods)<br>
   3.3. [Step 3: Erase Mask Regions](#33-step-3-erase-mask-regions)<br>
   3.4. [Step 4: Impute Erased Mask Regions](#34-step-4-impute-erased-mask-regions)<br>
   3.5. [Step 5: Determine Means of Imputed Mask and Detritus](#35-step-5-determine-means-of-imputed-mask-and-detritus)<br>
   3.6. [Step 6: Selection of Best Mask](#36-step-6-selection-of-best-mask)<br>


***

<u>Advance Information</u>: The original task of this algorithm was to help adjust the mask of the *Basement Membrane (BM)* in a force map of a pulmonary alveolar wall. Therefore, the feature of interest described in this wiki page (as well as the examples shown) refers to the basement membrane. The BM is identifiable in the force map of such sample as a stiffer (thus brighter) stripe compared to the surrounding tissue.

## 1. Introduction

Here we introduce an interactive user-machine tool to help adjust the positioning of the object of interest: the *Basement Membrane (BM)* in the Young's modulus map of a pulmonary alveolar wall. The user starts by making a first guess for the position of the *BM*. A small error in the boundary of this user-generated *BM (uBM)* can influence the computed stiffness level of the *BM*. This tool helps by suggesting an improvement of the original user-defined BM mask.

## 2. General Algorithm Workflow

The algorithm needs two inputs (see also [Detailed Step Descriptions](#3-detailed-step-descriptions)):
1. the data matrix containing the feature of interest (here: a 50&nbsp;x&nbsp;50 sized matrix of Young's modulus values).
2. A boolean mask with the same size as the data matrix containing *true* for the pixels containing the feature of interest (here the BM) and *false* for pixels of the surrounding (Detritus).

Starting with these inputs, the algorithm tries to find a mask improvement by conducting the following 6 steps:<br>

* <u>Step 1:</u> Imputation of all the missing values in the data matrix using a *missing value algorithm (MVA)*. Therefore, the algorithm uses the means of nearby pixels to insert an imputed value for each missing value.<br>For more information see [Step 1: Missing Value Imputation](#31-step-1-missing-value-imputation)<br><br>
* <u>Step 2:</u> Using a tubular neighborhood approach 6 different alternative BM masks are generated (*algorithmically generated BM's (aBM)*) by pushing the original BM mask outwards (3 step sizes) and inwards (3 step sizes), respectively.<br>
For more information see [Step 2: Determine Tubular Neighborhoods](#32-step-2-determine-tubular-neighborhoods).<br><br>
* <u>Step 3:</u> For all 6 different generated *aBM* masks and the original user-defined mask, a new data matrix is generated where the masked BM area is deleted from the map by setting it to NaN, leaving only the surrounding *detritus (DET)*.<br>
For more information see 3.3. [Step 3: Erase Mask Regions](#33-step-3-erase-mask-regions).<br><br>
* <u>Step 4:</u> The same *MVA* algorithm as in step 1 is used to work in from the boundary, to fill in the entire deleted image of the deleted BM regions (see step 3) with values imputed gradually, by approximating and extending the values of the *DET* from the boundary for all 7 maps with deleted BM region. If the user-defined BM mask is set perfectly, the filled-in values will have a very similar mean value as the *DET*. Otherwise, small boundary choice errors of the masked regions are magnified by this imputation step.<br>
For more information see [Step 4: Impute Erased Mask Regions](#34-step-4-impute-erased-mask-regions).<br><br>
* <u>Step 5:</u> To have a quantification about the quality of the different imputed masks, the mean of the imputed region and the detritus, respectively.<br>
For more information see [Step 5: Determine Means of Imputed Mask and Detritus](#35-step-5-determine-means-of-imputed-mask-and-detritus).<br><br>
* <u>Step 6:</u> Finally, the algorithm decides which masking (the original or any of the inward or outward pushed) is the best using the different means of the imputed BM regions and the detritus. Defined as the best masking is the one where the difference between the imputed BM mean and the detritus mean is minimal.<br>
For more information see [Step 6: Selection of Best Mask](#36-step-6-selection-of-best-mask).<br><br>


## 3. Detailed Step Descriptions

In the following sections, more details are given for each algorithm step. Additionally, where applicable visualizations are given of the different mask and map transformation results. As example data, an 8&nbsp;x&nbsp;8&nbsp;µm Young's modulus map with 50&nbsp;x&nbsp;50 pixels and a user-defined mask of the BM inside the map. Both inputs are shown below together with an overlay of the map and BM mask to visualize the region the user has identified as the BM.<br><br>

<table width="100%">
  <tr>
    <th width="33.3%">Young's modulus map</th>
    <th width="33.3%">User-defined BM mask</th>
    <th width="33.3%">Overlay of map and mask</th>
  </tr>
  <tr>
    <td width="33.3%">
      <figure>
        <img alt="Original Force Map" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Original_Map_Data.png">
        <figcaption>Young's modulus map of a pulmonary alveolar wall. The colormap shows high values as bright and low values as dark.</figcaption>
      </figure>
    </td>
    <td width="33.3%">
      <figure>
        <img alt="Original BM Mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Original_BM_Mask.png">
        <figcaption>Boolean map of the user-defined BM mask. Green represents 'true' (*BM*) and blue represents 'false' (*Detritus*).</figcaption>
      </figure>
    </td>
    <td width="33.3%">
      <figure>
        <img alt="Force Map + BM Mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Original_Map_with_BM_Mask.png">
        <figcaption>The Young's modulus map overlaid by the user-defined BM mask.<br>&nbsp;</figcaption>
      </figure>
    </td>
  </tr>
</table><br>

### 3.1. Step 1: Missing Value Imputation

To make sure the algorithm can work properly, missing values in the data map are imputed using a *missing value algorithm (MVA)*. Therefore, the algorithm uses the means of nearby pixels to insert an imputed value for each missing value. The pixel distance is controlled by the integer parameter 'step'. For the imputation of missing values, the step parameter is set to 1. Therefore, the algorithm computes the mean only by using the very nearby pixels.<br><br>
The example Young's modulus map has some missing values which are highlighted in red in the image below. On the right side, the map with imputed missing values is shown.<br><br>
<table width="60%">
  <tr>
    <th width="30%">Map with missing values</th>
    <th width="30%">Map with imputed values</th>
  </tr>
  <tr>
    <td width="30%">
      <figure>
        <img alt="Original Force Map" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Missing_values_highlighted.png">
        <figcaption>Young's modulus data map of a pulmonary alveolar wall with missing values highlighted in red.</figcaption>
      </figure>
    </td>
    <td width="30%">
      <figure>
        <img alt="Original BM Mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Missing_values_imputed.png">
        <figcaption>Young's modulus data map of a pulmonary alveolar wall with missing values imputed by our *MVA* algorithm.</figcaption>
      </figure>
    </td>
  </tr>
</table><br>

### 3.2. Step 2: Determine Tubular Neighborhoods

Using a tubular neighborhood approach 6 different alternative BM masks are generated (*algorithmically generated BM's (aBM)*) by pushing the original BM mask outwards (3 step sizes) and inwards (3 step sizes), respectively. The step sizes are for each direction 1, 2, and 3. This number represents the pixel number the boundary of the original mask is pushed outward or inward.<br>
<br>
In the figure below, the 6 *aBM* masks together with the original user-defined mask are shown. The title of each mask tells you if it is the original mask or a mask resulting from the tubular neighborhood (*TN*) algorithm followed by the used step size (1, 2, or 3) and the direction (*out* or *in*).<br>
<br>
<table>
  <tr>
    <th>&nbsp;TN3 in&nbsp;</th>
    <th>&nbsp;TN2 in&nbsp;</th>
    <th>&nbsp;TN1 in&nbsp;</th>
    <th>Original</th>
    <th>&nbsp;TN1 out&nbsp;</th>
    <th>&nbsp;TN2 out&nbsp;</th>
    <th>&nbsp;TN3 out&nbsp;</th>
  </tr>
  <tr>
    <td width="14.25%">
      <figure>
        <img alt="TN3 in mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN3_in_mask.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN2 in mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN2_in_mask.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN1 in mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN1_in_mask.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="Original mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Original_BM_Mask.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN1 out mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN1_out_mask.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN2 out mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN2_out_mask.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN3 out mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN3_out_mask.png">
      </figure>
    </td>
  </tr>
  <tr>
    <td colspan="7">
      <figcaption>The original user-defined mask and the algorithmically generated masks using a tubular neighborhood (*TN*) algorithm using different step sizes (1, 2, or 3) and different directions (inward = *in* and outward = *out*). The green pixels represent *true* values in the mask whereas blue pixels represent *false* values of the original and generated masks.</figcaption>
    </td>
  </tr>
</table><br>

### 3.3. Step 3: Erase Mask Regions

For all 6 generated aBM masks and the original user-defined mask (see [Step 2](#32-step-2-determine-tubular-neighborhoods)), a new data matrix is generated where the masked BM area is deleted from the map by setting it to NaN, leaving only the data of the surrounding detritus (DET).

The resulting data matrices only containing the DET data are shown below. Here, black pixels correspond to NaN values.<br>
<br>
<table>
  <tr>
    <th>TN3 in only DET</th>
    <th>TN2 in only DET</th>
    <th>TN1 in only DET</th>
    <th>Original only DET</th>
    <th>TN1 out only DET</th>
    <th>TN2 out only DET</th>
    <th>TN3 out only DET</th>
  </tr>
  <tr>
    <td width="14.25%">
      <figure>
        <img alt="TN3 in mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN3_in_Detritus_Data.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN2 in mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN2_in_Detritus_Data.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN1 in mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN1_in_Detritus_Data.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="Original mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/Original_Detritus_Data.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN1 out mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN1_out_Detritus_Data.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN2 out mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN2_out_Detritus_Data.png">
      </figure>
    </td>
    <td width="14.25%">
      <figure>
        <img alt="TN3 out mask" src="https://github.com/CANTERhm/Wiki_images/blob/master/Mask_refinement_algorithm/TN3_out_Detritus_Data.png">
      </figure>
    </td>
  </tr>
  <tr>
    <td colspan="7">
      <figcaption>Data matrices where only the DET data is left. The masked regions of the BM are deleted by replacing the corresponding values with NaN values. Here, black pixels contain a NaN value.</figcaption>
    </td>
  </tr>
</table><br>



### 3.4. Step 4: Impute Erased Mask Regions

> Under construction ...

### 3.5. Step 5: Determine Means of Imputed Mask and Detritus

> Under construction ...

### 3.6. Step 6: Selection of Best Mask

> Under construction ...