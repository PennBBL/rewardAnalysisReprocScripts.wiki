# B0 Processing and Visual Inspection

## Overview

Distortion correction is applied to images in order to address distortion in areas of the brain near cavities such as the frontal orbital areas. The proximity to the air introduces distortions to the raw images. Applying distortion correction seeks to remove these artefacts. In order to apply the distortion correction a B0 map must first be created, and then the B0 map will be applied to the modality of choice.

B0 output: ```/data/joy/BBL/studies/reward/processedData/b0mapwT2star```

## B0 Processing

### Scripts

All B0 outputs were created using these two scripts (runB0Calc.sh & dico_b0calc_v4_afgr.sh):

1. Call B0 script: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/runB0Calc.sh```
* This is a job submission wrapper that calls the B0 map creation script and sets parameters for creation.
* Prior to calling the dico_b0calc_v4_afgr.sh script, this script carries out three functions:
    1. Convert the raw T1 to RPI orientation - this is performed with using the forceRPI.sh script, to ensure that both the extracted and raw image are in the correct orientation
    2. Create the output directory: ```/data/joy/BBL/studies/reward/processedData/b0mapwT2star```
    3. Check for the magnitude and phase dicoms located in ```/data/joy/BBL/studies/reward/rawData/*/*/b0_*```


2. Calculate B0: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/dico_b0calc_v4_afgr.sh```
* This script is called by runB0Calc.sh to creates the output rps maps for each subject (rps map is a distortion map in radians per seconds). 
* Requires five inputs: output directory, dicom directory for either magnitude or phase, dicom directory for either magnitude or phase, raw T1 image in RPI orientation, extracted T1 image
```
dico_b0calc_v4_afgr.sh  		
/data/joy/BBL/studies/reward/processedData/b0mapwT2star	
/data/joy/BBL/studies/reward/rawData/*/*/b0_* 		 		
/data/joy/BBL/studies/reward/rawData/*/*/t1/nifti/*_t1.nii.gz		
/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/*/*/antsCT/*_ExtractedBrain0N4.nii.gz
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

## Visual Inspection

Each B0 map was visually inspected via the slicesdir command. Two images (16467/*x5943 and 17794/*x7922) warranted exclusion as evidenced in ```/data/joy/BBL/projects/rewardAnalysisReproc/qa/b0/slicesdir```.

Exclusion csv: ```/data/joy/BBL/projects/rewardAnalysisReproc/qa/b0/n477_reward_QA_b0.csv```


## Apply B0 maps to restbold images

B0 maps were applied using the following method:

Scripts: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/applyDicoCorrectWrapper.sh```
* Command to run: ```./applyDicoCorrectWrapper.sh -r /data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/rpsPaths.txt```

Required input:
* Subject list (to RPS images): ```/data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/rpsPaths.txt``` 
* Example dicoms: ```/data/joy/BBL/studies/reward/rawData/99949/*/restbold/dicom/99949_*x9044_restbold_exampleDicom.dcm``` (one for each subject)

Output: ```/data/joy/BBL/studies/reward/processedData/restbold/dico/```
```   
   *_dico.nii.gz  
   *_shiftmap.nii.gz 
   *_shims.txt
```

Note that subject 16973/*x6418 did not have a restbold nifti and thus does not have output for this set.


## XCP Engine Restbold

Restbold data were processed using the following command: ```$XCPEDIR/xcpEngine -d /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/restbold_reward_fc.dsn -c /data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/restbold/n477_restbold_cohort.csv  -o /data/joy/BBL/studies/reward/processedData/restbold/restbold_201709/ -t 1 -m c -i /tmp/accelerator-reward-restbold```

Design file: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/restbold_reward_fc.dsn```

Cohort file: ```/data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/restbold/n264_restbold_cohort.csv```

Output: ```/data/joy/BBL/studies/reward/processedData/restbold/restbold_201709/$bblid/$datexscanid```