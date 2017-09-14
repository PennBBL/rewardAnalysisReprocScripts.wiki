# Reward QA Process

[would provide overview: 
1) QA of "pseudo-raw" data w/ euler number-- approximates manual rating of RAW image (not interested in specific quantified measures)

2) QA of specific quantified measures with ANTs output]



Final QA csv: 
```/data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_reward_QAFlags_Structural_final.csv```

Brief: Regional data derived from various pipelines (detailed here) went through various QA steps. These involved:

1. Create of the AntsCT-JLF Intersection Image
2. Quantification of regional values and correlation values
3. Distribution-based flagging of regional quantified measures from pipeline output
4. Manual review of flagged images from #3

Each of these steps is further expanded upon below.

## AntsCT-JLF Intersection Image ##

Brief: Creates a union of JLF and CT GM Mask.

Script: /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/n477_createUnionJLFAndCTGMMask.sh

[add code blocks for all paths]

[need to remove dates from paths]

Example output: /data/joy/BBL/studies/reward/processedData/struct_pipeline/struct_pipeline_201705311006/100088/20130501x7944/jlf/100088_20130501x7944_jlfLabelsANTsCTIntersection.nii.gz

## Quantification of regional values and correlation values
Generate volume and cortical thickness values


**JLF Volumes**

Scripts: All of these scripts live in /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts. The final output for the JLF volume values were produced by the following scripts:

1. /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/prepareDataValues.sh
    * This is the top level script which should be called to produce all of the output.

--> would add t1 level here

2. prepSubjFields.R: This script is called from within prepareDataValues.sh and creates the proper bblid and scanid fields.

3. prepVolHeader.R: This script is called within prepareDataValues.sh and creates the JLF column names.

4. prepCtHeader.R: This script is called within prepareDataValues.sh and creates the ANTsCT segmentation column names (e.g., from the six-class segmentation of antsCt).

5. combineAllVolVals.R: This script is called within prepareDataValues.sh and combines the QA variables and writes the proper output.

Output:

```/data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_jlfAntsCTIntersectionCt_20170731.csv```

[would just add t1 --> QA]

**ANTsCT Values**

Brief: CT values were produced for the JLF atlas and merged into a final csv using n477_prepAntsCTJLFOutput.R.

Output: The n477 CT values can be found here on chead:

/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/n477_jlfAntsCTIntersectionCt_20170629.csv

[seems to have wrong path-- please check all paths and look at CSVs in excel to make sure look kosher]

**Correlation Values**

Brief: Correlation values were concatenated from $bblid_$datexscanid_quality.csv files that are produced from the pipeline.

Script: /data/joy/BBL/applications/xcpEngine/utils/qualityWrapper
* this script is called from the command line
* example call: $XCPEDIR/qualityWrapper -d </path/to/your/design/file.dsn> -S 3
* this scripts creates the output in the same place that your design file products its output

Output: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_norm.csv

[would remove rownames]

## Distribution-based flagging of quantified measures from pipeline output

Script: /data/joy/BBL/projects/rewardAnalysisReproc/qa/scripts/overallQAJLF.R

Input measures: JLFVol, JLF_CT, CTVol, normCrossCorr
* JLFVol: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_jlfAntsCTIntersectionVol_20170721.csv
* JLF_CT: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/jlfAntsValuesCT.csv
* CTVol: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_ctVol20170721.csv
* normCrossCorr: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_norm.csv

Output: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_reward_QAFlags_Structural_final.csv

[would rename current "final flag" col as "sum" and then have a binary 0/1 col called t1Exclude]

## FreeSurfer Euler Values

Brief: FreeSurfer was run on all subjects using the scripts freesurfer_grid_submission.sh and surf2grid.sh. Euler values (as well as car values) can be pulled from this output via the cnrEulerCalc.sh script.

Process: A Euler threshold of -197 was set by manually reviewing subjects' raw images. Those with Euler numbers lower than -197 were manually reviewed for exclusion.

FreeSurfer directory home: /data/joy/BBL/studies/reward/processedData/structural/freesurfer53

Script: /data/joy/BBL/projects/rewardAnalysisReproc/qa/scripts/cnrEulerCalc.sh

Output: /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/euler_reward.csv


## Manual review of images flagged by any outlier (including JLF or Euler)

Brief: Visual inspection of subjects flagged in the distribution-based quantified measures. 

1. For this procedure, refer to /data/joy/BBL/projects/rewardAnalysisReproc/qa/output/n477_reward_QAFlags_Structural_final.csv (column: ManualFlag).

2. Look at the flagged image for each subject with a "1" in the finalFlag column. 

    Ex: As subject 13128/*x2957 was flagged for JLFVolROIFlag, JLFVolLateralFlag, JLFCTROIFlag, JLFCTLateralFlag in the n477_reward_QAFlags_Structural_final.csv file, inspect their JLF, CT, and JLF_CT images. Subjects with abnormal images should be excluded.