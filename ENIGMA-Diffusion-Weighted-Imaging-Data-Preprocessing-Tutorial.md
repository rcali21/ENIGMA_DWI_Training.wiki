## Before You Begin - Required Software
FSL - https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation
<br>
MRtrix3 - https://www.mrtrix.org/download/


## First Steps - Understanding Your Data

### Diffusion-Weighted Imaging (DWI) Volume Files and Corresponding Gradient Tables
* There are 4 files that are required for us to reach our end goal in diffusion-weighted image processing of fitting a specific model to our data. In this case, we are focused on fitting the diffusion tensor model or 'DTI'. These required files are detailed below with explanations as to how they integrate with the main DWI volume.

* This tutorial uses the data included in this repository that can be found [here](https://github.com/rcali21/ENIGMA_DWI_Training/tree/main/data) which assumes a directory structure like the one pictured below.

<div style="display:flex; justify-content:space-between;">
  <img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/ce650dc6-f594-469b-976e-e47cf907f86a" width="700" style="align-self: flex-end; margin-top: 20px;">
</div>


### 1 . The DWI Volume 
* Here we can see a screen capture of the header of our DWI volume in our terminal. We used the command '[mrinfo](https://mrtrix.readthedocs.io/en/dev/reference/commands/mrinfo.html)' to generate an output containing the image header information. In this case, we can see that our image is of 128 x 128 x 75 x 65 dimensions. This means that we have a 3-dimensional image of matrix size 128x128x75 with 64 diffusion volumes plus 1 b0 volume. In the movie, we can see our diffusion volumes from volume 0 to 64 (the bright image at the end being our b0 volume).



<div style="display:flex; justify-content:space-between;">
  <img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/2c8f3e5f-16dd-4ebe-a3bc-9f6e3e61adc4" width="700" style="align-self: flex-end; margin-top: 20px;">
</div>


**The entire diffusion volume as a movie.**
<div style="display:flex; justify-content:space-between;">
  <img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/8dc65784-fd06-4d6e-bb6c-3c6762ed0393" width="300" style="align-self: flex-end; margin-top: 20px;">
</div>


***

### 2. The DWI JSON File

* Below the JSON files associated with our acquisition is displayed. This file should be generated when you convert your raw dicom data to nifti (.nii or .nii.gz). The JSON file or "sidecar" contains a wide variety of information pertaining to data acquisition. 

* For our purposes, we are most interested in the fields "EstimatedTotalReadoutTime" and "PhaseEncodingAxis." Readout time tells us the time it took the MRI scanner to acquire the data and phase encoding axis tells us the direction at which the acquisition began and ended. Phase encoding axis is generally Anterior-Posterior, Superior-Inferior, or Left-Right, and can also be the inverse. We will note the readout time as 0.045 and save this to be used in our [dwifslpreproc](https://github.com/rcali21/ENIGMA_DWI_Training/blob/8519b04a11e6a9500ef54a8a51d89e392b41ed1b/processing_scripts/step_4.sh#LL11C252-L11C271) command when we do eddy current correction.

<img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/bfb25767-e018-4da3-a5c4-d1f32263ee4e" alt="dwi_json" width="450"/>

***

### The DWI bvec and bval files

### 3. **bvecs**

***

<img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/21eb1429-3806-466e-8161-4cd13d426c18" alt="dwi_bvec" width="450"/>

### 4. **bvals**



<img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/6061a87d-b7b5-422b-9d73-6572cf06f0b3" alt="dwi_bval" width="450"/>


***
# Preprocessing Pipeline

## [Step_1 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_1.sh) - PCA-Based Denoising

**Command:** [dwidenoise](https://mrtrix.readthedocs.io/en/dev/dwi_preprocessing/denoising.html)

**Pre and Post-denoising**

* Here you can see the results of performing principal component analysis(PCA)-based denoising on our data. Pictured left is the raw volume, and right the denoised volume.


<p align="left">
  <img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/b65d1774-b497-4583-a11e-3424409b94f1" alt="Image 1" width="200">
  <img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/e0a6999e-1ae1-4c58-8bd5-effb8379cd5f" alt="Image 2" width="200">
</p>





## [Step_2 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_2.sh) - Removal of Gibbs Ringing Artifacts

Gibbs ringing artifacts are often seen in magnetic resonance imaging (MRI) where we are transforming MR signals into a series of 2D images. This occurs when we reduce our sample of frequencies when constructing a Fourier series. Gibbs artifacts can be seen in the image to the right.



<p align="left">
  <img src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/9ba3acb6-c778-4c93-9e51-edd668baf5e1" alt="Image 1" width="300">
</p>


Source: [mriquestions/gibbs-artifact](https://mriquestions.com/gibbs-artifact.html)




 

**Command:** [mrdegibbs](https://mrtrix.readthedocs.io/en/dev/reference/commands/mrdegibbs.html)


## [Step_3 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_3.sh) - Creating a Brain Mask With dwi2mask [dwi2mask](https://mrtrix.readthedocs.io/en/dev/reference/commands/dwi2mask.html)

* In this step, we create a mask containing solely the brain tissue, removing the skull and all non-brain tissue from the DWI volume. This new brain-only volume will be used as our input to the next step where we will correct for Eddy-induced currents and motion-related artifacts. NOTE: The performance of dwi2mask can vary widely from dataset to dataset, and brain to brain. To account for this, it is recommended that you download the development version of MRtrix which includes an option to explore masking across several different algorithms when running the dwi2mask command. Additionally, it offers the option to generate a 'consensus' mask by averaging the results from several masking algorithms.  


<img width="800" alt="Screenshot 2023-05-09 at 7 26 41 PM" src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/b6682783-9eb3-41b0-bec4-a88a0109839b">


**Command:** [dwi2mask](https://mrtrix.readthedocs.io/en/dev/reference/commands/dwi2mask.html)

## [Step_4 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_4.sh) - Eddy Current and Motion Correction

**Command:** [dwifslpreproc](https://mrtrix.readthedocs.io/en/dev/reference/commands/dwifslpreproc.html)

## [Step_5 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_5.sh) - Creating a Post-Eddy Brain Mask With [dwi2mask](https://mrtrix.readthedocs.io/en/dev/reference/commands/dwi2mask.html)

Now that we have corrected our data for eddy-induced currents, we must mask the corrected data to ensure that when we perform tensor fitting in the final step, it is only done within the corrected brain area. We apply the mask that is generated in this step to the command in step 6 with the -m option.


**Command:** [dwi2mask](https://mrtrix.readthedocs.io/en/dev/reference/commands/dwi2mask.html)

## [Step_6 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_6.sh) - Fitting Tensors to The Diffusion Volume

<img width="800" alt="Screenshot 2023-05-23 at 4 31 22 PM" src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/5a7c6cba-f019-4b20-8b85-270f717675a3">

<img width="800" alt="Screenshot 2023-05-23 at 5 14 56 PM" src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/14be82b8-d545-4b57-98c1-18553145b67f">


**Command:** [dtifit](https://users.fmrib.ox.ac.uk/~behrens/fdt_docs/fdt_dtifit.html)
