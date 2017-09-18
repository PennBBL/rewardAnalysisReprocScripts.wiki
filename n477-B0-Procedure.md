# B0 Processing and Visual Inspection

## Overview

B0 maps were created using BBL-specific scripts for the n477 reward subjects. Images were then visually inspected.

B0 output: /data/joy/BBL/studies/reward/processedData/b0mapwT2star

## B0 Processing

### Scripts
All B0 outputs were created using these two scripts:

Call B0 script: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/runB0Calc.sh```
* This is a top level script that calls the B0 map creation script and sets parameters for creation.

Calculate B0: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/dico_b0calc_v4_afgr.sh```
* This script is called by runB0Calc.sh to calculate the B0 map.

### Outputs

Each subject-specific directory contains the following outputs:
* bblid_datexscanid_mag1_brain.nii.gz  
* bblid_datexscanid_mag1.nii.gz     
* bblid_datexscanid_mag2.nii.gz  
* bblid_datexscanid_rpsmap.nii.gz  
* bblid_datexscanid_sortresult.txt
* bblid_datexscanid_mag1_ln.nii.gz     
* bblid_datexscanid_mag2_ln.nii.gz  
* bblid_datexscanid_mask.nii.gz  
* bblid_datexscanid_shims.txt      
* bblid_datexscanid_t2star.nii.gz

## Visual Inspection

Each B0 map was visually inspected via the slicesdir command. Two images (16467/*x5943 and 17794/*x7922) warranted exclusion as evidenced in ```/data/joy/BBL/projects/rewardAnalysisReproc/qa/b0/slicesdir```.

Exclusion csv: ```/data/joy/BBL/projects/rewardAnalysisReproc/qa/b0/n477_reward_QA_b0.csv```