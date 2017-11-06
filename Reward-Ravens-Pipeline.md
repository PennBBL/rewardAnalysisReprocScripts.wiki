## Overview

RAVENS maps provide voxewlise estimates of volume, akin to VBM. Maps were generated for all subjects, using some of the output from the XCP pipeline. RAVENS maps are created using DRAMMS v1.4. RAVENS maps are created for GM, WM, and CSF. Note that maps in the data release are unsmoothed; smoothing should be performed as appropriate for each project.

## Input

In order to generate our RAVENS maps we used the following:

1. Reward Template in 1mm
2. ExtractedBrain0N4.nii.gz : The bias field-corrected image containing only brain voxels. 
3. ${bblid}_${datexscanid}_segmentationImage.nii.gz : 3 class segmentation from the output of the XCP gmd module 

## Scripts

The script to generate the RAVENS maps has the following inputs and submits individual DRAMMS jobs to the queue.

Inputs:

* List of bblids and scanids
* Path to the output log directory
* Root input path
* Root output path

Subject level call is here:

```
sublist=/data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/n477_scanid_bblid_date_datexscanid.csv
logpath=/data/joy/BBL/projects/rewardAnalysisReproc/qa/ravens/logs
inpath=/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/
outpath=/data/joy/BBL/studies/reward/processedData/structural/ravens/
/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/dramms_chead_que.sh $sublist $logpath $inpath $outpath
```

For the following call each variable is defined as:

* $mprage : Points to our subject specific extracted brain
* $pncTemplate: Points to the PNC template
* $defName: Output name for the deformation field
* $ravens: output name for the ravens maps
* $segname: atropos 3-class segmentation