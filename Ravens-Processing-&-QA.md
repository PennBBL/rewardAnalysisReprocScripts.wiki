## Overview

RAVENS maps provide voxewlise estimates of volume, akin to VBM. Maps were generated for all subjects, using teh atropos 3 class segmentation from the  XCP pipeline. RAVENS maps are created using DRAMMS v1.4. RAVENS maps are created for GM, WM, and CSF. Note that maps in the data release are unsmoothed; smoothing should be performed as appropriate for each project.

## Input

In order to generate our RAVENS maps we used the following:

1. Reward Template in 1mm: ```/data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateBrain.nii.gz```
2. ExtractedBrain0N4.nii.gz : The bias field-corrected image containing only brain voxels. 
3. ${bblid}_${datexscanid}_segmentationImage.nii.gz : 3 class segmentation from the output of the XCP gmd module 

## Scripts

Code: [Generate RAVENs Maps](https://github.com/PennBBL/rewardAnalysisReprocScripts/blob/master/ravens/dramms_chead_que.sh)

The script to generate the RAVENS maps has the following inputs and submits individual DRAMMS jobs to the queue.

Inputs:

* List of bblids and scanids
* Path to the output log directory
* Root input path
* Root output path

Example call is here:

```
sublist=/data/jux/BBL/projects/rewardAnalysisReproc/subjectLists/n489_bblid_datexscanid_scanid.csv
logpath=/data/jux/BBL/projects/rewardAnalysisReproc/qa/ravens/logs
inpath=/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/
outpath=/data/joy/BBL/studies/reward/processedData/structural/ravens/
/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/ravens/dramms_chead_que.sh $sublist $logpath $inpath $outpath
```

Each individual DRAMMS calls looks like this:

```/data/joy/BBL/applications/dramms/bin/dramms -S $mprage -T $pncTemplate -D $defName -R $ravens -l 1,2,3 -L $segname```

For the following call each variable is defined as:

* $mprage : Points to our subject specific extracted brain
* $rewardTemplate: Points to the Reward template
* $defName: Output name for the deformation field
* $ravens: output name for the ravens maps
* $segname: atropos 3-class segmentation

## Output

Output path: ```/data/joy/BBL/studies/reward/processedData/structural/ravens```

The pipeline outputs generates the following:

Tissue specific RAVENS Maps:

```
${bblid}_${scanid}_RAVENS_1.nii.gz (CSF specific RAVENS Map)
${bblid}_${scanid}_RAVENS_2.nii.gz (GM specific RAVENS Map)
${bblid}_${scanid}_RAVENS_3.nii.gz (WM specific RAVENS Map)
Deformation Field from template to subject space: ${bblid}_${scanid}_deformation_field.nii.gz
```

Template in subject space: ```${bblid}_${scanid}_templateInSubjectSpace.nii.gz```

Mean GM values on cortical GM prior thresholded at 0.1: ```${bblid}_${scanid}_MeanGM_CT_RAVENS2.txt```

These values were used in QA below to find outliers.

 {@lbeard-- change this filename so does not include `ct`}

## Post-Processing 

We resampled the Ravens GM map to 2mm isotropic space using the following script: [resampling script](https://github.com/PennBBL/rewardAnalysisReprocScripts/blob/master/ravens/resample_RavensMaps_2mm.sh)

The output of the pipeline has the suffix ```${bblid}_${scanid}_RAVENS_2GM_2mm.nii.gz```

## QA

Two automated measures were used to flag images for manual review: the mean GM ravens value and the spatial correlation between the template in subject space and the extracted brain image. 
* script: [spatial corr code](https://github.com/PennBBL/rewardAnalysisReprocScripts/blob/master/ravens/output_Ravens_MeanGM_CT.sh)
* output: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/ravens/n489_Ravens_MeanCT.csv```

**Code**:
This [script](https://github.com/PennBBL/rewardAnalysisReprocScripts/blob/master/ravens/generateQA_Ravens_meanCT.R) was then used to assess outliers. Outliers were determined as being +/- 2.5 SD from the mean for either ravens GM or spatial correlation. These participants were flagged for review and then excluded based on manual review.  This process resulted in the exclusion of 9 subjects (listed in the output file below).

**Output**: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/ravens/n489_ravensQA.csv```

Final sample: N = 480