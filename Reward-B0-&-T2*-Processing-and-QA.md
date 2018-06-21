# Processing and Visual Inspection

## Overview

General Overview: Distortion correction is applied to images in order to address distortion in areas of the brain near cavities such as the frontal orbital areas. The proximity to the air introduces distortions to the raw images. Applying distortion correction seeks to remove these artefacts. In order to apply the distortion correction a B0 map must first be created, and then the B0 map will be applied to the modality of choice.  This wiki and code ONLY covers the creation of the B0 map, NOT the application of it to the BOLD timeseries.  Also, a T2* map is made in this process, which reflects susceptibility artifact due to minerals like iron.

Output: ```/data/joy/BBL/studies/reward/processedData/b0mapwT2star```

## Processing

### Scripts

All outputs were created using these two scripts (runB0Calc.sh & dico_b0calc_v4_afgr.sh):

1. Call B0 script: ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/dico/runB0Calc.sh```
* This is a job submission wrapper that calls the B0 map creation script and sets parameters for creation.
* Prior to calling the dico_b0calc_v4_afgr.sh script, this script carries out three functions:
    1. Convert the raw T1 to RPI orientation - this is performed with using the forceRPI.sh script, to ensure that both the extracted and raw image are in the correct orientation
    2. Create the output directory: ```/data/joy/BBL/studies/reward/processedData/b0mapwT2star```
    3. Check for the magnitude and phase dicoms located in ```/data/joy/BBL/studies/reward/rawData/*/*/b0_*```


2. Calculate B0: ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/dico/dico_b0calc_v4_afgr.sh```
* This script is called by runB0Calc.sh to creates the output rps maps for each subject (rps map is a distortion map in radians per seconds). 
* Requires five inputs: output directory, dicom directory for either magnitude or phase, dicom directory for either magnitude or phase, raw T1 image in RPI orientation, extracted T1 image
```
dico_b0calc_v4_afgr.sh  		
/data/joy/BBL/studies/reward/processedData/b0mapwT2star	
/data/joy/BBL/studies/reward/rawData/bblid/datexscanid/b0_* 		 		
/data/joy/BBL/studies/reward/rawData/bblid/datexscanid/t1/nifti/*_t1.nii.gz		
/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/bblid/datexscanid/antsCT/*_ExtractedBrain0N4.nii.gz
```

### Outputs

Each subject-specific directory contains the following outputs:
```
   bblid_datexscanid_mag1_brain.nii.gz  
   bblid_datexscanid_mag1.nii.gz     
   bblid_datexscanid_mag2.nii.gz  
   bblid_datexscanid_rpsmap.nii.gz  
   bblid_datexscanid_sortresult.txt
   bblid_datexscanid_mag1_ln.nii.gz     
   bblid_datexscanid_mag2_ln.nii.gz  
   bblid_datexscanid_mask.nii.gz  
   bblid_datexscanid_shims.txt      
   bblid_datexscanid_t2star.nii.gz
```

You can refer to examples of these images [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico).

## Quality assurance {@lbeard can you update this so have a combined CSV with b0Acquired, b0VisualQaExclude, b0Exclude)

Each B0 map was visually inspected via the slicesdir command. Four subjects warranted exclusion as evidenced in ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/b0/slicesdir```.

Exclusion csv: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/b0/n445_rewardB0_exclude.csv```

Final N = 441. 

445 subjects were run through b0. 4 removed for qa. Of the 489 with structural data, the 44 that do not have b0 output are documented here: `/data/jux/BBL/projects/rewardAnalysisReproc/subjectLists/n44_rewardb0_exclusion_comments.csv`