# Reslicing your data
Prior to running the **peak_voxel script**, the preprocessed fMRI data must be resliced to match the atlas that the ROI is being chosen from. In order to do this, the **roi_reslice_lj** script must be run for every mean functional scan that an ROI will be drawn for. Specify the atlas that will be used in the **peak_roi_lj** script in line 8, and specify the name of the functional scan needing to be resliced in line 9.

*_You may receive an error if NiiStat is not downloaded or added to the Matlab path._*


# Using the wrapper
The included wrapper should be the only script the user needs to edit. 

To begin (line 4) the user should specify where the roi folder is located. This is included in the NiiStat-master folder. The user should then specify what atlas they plan to use for the peak voxel delineation. In the included script, the JHU atlas is selected. Next, one must then specify what ROI number (roiNum) one is interested in investigating the peak ROI in. To find what the ROI number is for a specific atlas, open the .txt file for the atlas (also located in the roi folder). The .txt file will have every ROI number specified. The ROI output name can be changed according to the user's preference.

Finally, change the prefix for the user's participant files (line 10) and the fmri_fname (line 14) to match the user's name paradigm.


# The peak_roi_lj script
This script should run without a hitch. If you forget to reslice your data, this will result in the following error:

```diff
- Attempt to grow array along ambiguous dimension.

```

Successful completion of this script should return the **roi_output_name** and the value/coordinates of the brightest voxel for the specified region (example shown below).


```diff
+ >> peak_roi_wrapper

+ roi_output_name =

+     'lisa_test'

+ Brightest voxel for region 186 is 1336.53 at location 120 63 66
+ >> 
```