# T1 QA Process

Final QA csv: 
```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_reward_QAFlags_Structural_final.csv```

Brief: Regional data derived from various pipelines went through various QA steps. These involved:

1. QA of "pseudo-raw" data by Euler number
2. Creation of the AntsCT-JLF Intersection Image
3. Quantification of regional values and correlation values
4. Distribution-based flagging of regional quantified measures from pipeline output
5. Manual review of flagged images

Each of these steps is further expanded upon below.

## FreeSurfer Euler Values

Brief: QA of "pseudo-raw" data using Euler number (this approximates the manual rating of the raw image). FreeSurfer was run on all subjects using the scripts freesurfer_grid_submission.sh and surf2grid.sh. Euler values (as well as cnr values) can be pulled from this output via the cnrEulerCalc.sh script.

Process: Euler threshold of -197: those with Euler numbers lower than -197 were manually reviewed for exclusion. If a subject was flagged via euler number, it has a "1" in the "eulerFlag" column in the final QA csv. Subjects that had a "1" in the "eulerFlag" column were then manually reviewed, as reflected in the "eulerManualflag" column.

FreeSurfer directory home: ```/data/joy/BBL/studies/reward/processedData/structural/freesurfer53```

Script: ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/cnrEulerCalc.sh```

Output: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/freesurfer/euler_reward.csv```


## AntsCT-JLF Intersection Image ##

Brief: Creates a union of JLF and CT GM Mask. This applies the ANTsCT based brain mask to the JLF labels, as the JLF labels are felt to be over-inclusive and the ANTsCT based mask is more accurate. 

Script: ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/createUnionJLFAndCTGMMask.sh```

Example output: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/100088/*x7944/jlf/100088_*x7944_jlfLabelsANTsCTIntersection.nii.gz```

## Quantification of regional values and correlation values

Generate volume and cortical thickness values

**JLF Volumes**

Scripts: All of these scripts live in ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1```. The final output for the JLF volume values were produced by the following scripts:

1. ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/prepareDataValues.sh```
    * This is the top level script which should be called to produce all of the output.

2. prepSubjFields.R: This script is called from within prepareDataValues.sh and creates the proper bblid and scanid fields.

3. prepVolHeader.R: This script is called within prepareDataValues.sh and creates the JLF column names.

4. prepCtHeader.R: This script is called within prepareDataValues.sh and creates the ANTsCT segmentation column names (e.g., from the six-class segmentation of antsCt).

5. combineAllVolVals.R: This script is called within prepareDataValues.sh and combines the QA variables and writes the proper output.

Output:

```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_jlfAntsCTIntersectionCt_20180612.csv```

**ANTsCT Values**

Brief: CT values were produced for the JLF atlas and merged into a final csv using prepAntsCTJLFOutput.R.

Output: The n489 CT values can be found here on chead:

```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_jlfAntsCTIntersectionCt_20180612.csv```

**Correlation Values**

Brief: Spatial correlation measures the alignment between the normalized brain and the template brain.  Spatial correlation values were concatenated from $bblid_$datexscanid_quality.csv files that are produced from the pipeline. 

Script: ```/data/joy/BBL/applications/xcpEngine/xcp_v05/utils/qualityWrapper```
* this script is called from the command line
* example call: $XCPEDIR/qualityWrapper -d </path/to/your/design/file.dsn> -S 3
* this scripts creates the output in the same place that your design file produces its output

Output: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_norm_20180611.csv```

## Distribution-based flagging of quantified measures from pipeline output

Brief: Each of the above measures-- JLF volume, JLF CT, global volumes from ANTsCT (i.e., CTVol), and the normalized spatial correlation-- was evaluated for outliers as in prior practice (i.e., the PNC).  As prior, any subject with values on any of the below +/- 2.5 SD was flagged for review.  See the PNC QA wiki for more details.  

Script: ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/overallQAJLF.R```

Input measures: JLFVol, JLF_CT, CTVol, normCrossCorr
* JLFVol: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_jlfAntsCTIntersectionVol_20180611.csv```
* JLF_CT: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_jlfAntsValuesCT_20180611.csv```
* CTVol: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_ctVol20180611.csv```
* normCrossCorr: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_norm_20180611.csv```

Output: ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_reward_QAFlags_Structural_final.csv```
* this was merged with ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/freesurfer/eulerQA_20180611.csv``` to include the euler flag for each subject.

## Manual review of images flagged by any outlier (including all above measures and Euler)

Brief: Visual inspection of subjects flagged in the distribution-based quantified measures. This resulted in the final exclusion of 6 subjects. 

1. For this procedure, refer to ```/data/jux/BBL/projects/rewardAnalysisReproc/qa/t1/output/n489_reward_QAFlags_Structural_final.csv```

2. Look at the flagged image for each subject with a "1" in any of the flag columns. 

    Excluded example: As subject 13128/*x2957 was flagged for JLFVolROIFlag, JLFVolLateralFlag, JLFCTROIFlag, JLFCTLateralFlag , and brainMaskFlag. Manually reviewing this subject resulted in the decision to exclude, resulting in a "1" in the "finalFlag" column.

    Non-excluded example: As subject 12073/*x2958 was flagged for JJLFVolROIFlag, it had a sum of 1 in the "sumOfFlags" column. Manually reviewing this subject resulted in the decision to not exclude, resulting in a "0"  "finalFlag column."

Final N = 483, with a total of 6 subjects were excluded following QA. 

{@lbeard can you update the last col to be `t1Exclude` like PNC, not `flag`}?