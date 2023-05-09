## Before You Begin - Required Software
FSL - https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation
<br>
MRtrix3 - https://www.mrtrix.org/download/



## First Steps - Understanding Your Data

## Diffusion-Weighted Imaging (DWI) Volume Files and Corresponding Gradient Tables

### The DWI Volume 

<img width="703" alt="Screenshot 2023-05-09 at 1 43 42 PM" src="https://github.com/rcali21/ENIGMA_DWI_Training/assets/71532882/2c8f3e5f-16dd-4ebe-a3bc-9f6e3e61adc4">




# Preprocessing Pipeline

## [Step_1 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_1.sh) - PCA-Based Denoising

[dwidenoise](https://mrtrix.readthedocs.io/en/dev/dwi_preprocessing/denoising.html)


## [Step_2 Script](https://github.com/rcali21/ENIGMA_DWI_Training/blob/main/processing_scripts/step_2.sh) - Removal of Gibbs Ringing Artifacts

[mrdegibbs](https://mrtrix.readthedocs.io/en/dev/reference/commands/mrdegibbs.html)


## Step_3 Script - Creating a Brain Mask With Brain Extraction Tool (BET)


## Step_4 Script - 
