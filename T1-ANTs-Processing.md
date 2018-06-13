# Reward Processing Wiki


## General Overview
This wiki outlines the general structural processing of 489 reward subjects. All modules of the XCP Engine (antsCT, GMD, JLF, roiquant, norm, and strucQA) were run on the reward dataset. Each of these modules is expanded upon below.

## Run the XCP Engine

Example command (to run XCP): 

```$XCPEDIR -d /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/struct_pipeline_Cohort1_201705311006.dsn -c /data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort1.csv -o /data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/ -i $TMPDIR -t 1```

**Requirements**: 
1. Design file: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/struct_pipeline_Cohort1_201705311006.dsn```
2. Cohort file: ```/data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort1.csv```
3. Output path: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/```

**Cohorts**

A cohort file lists all of the subjects of interest that will run through the structural pipeline as a group. This csv consists of three columns: bblids, datexscanids, and path to raw T1 MPRAGE Images. The path to the cohort files is the command used to create a cohort file are listed here. 

Subjects were run in four cohorts: ```/data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort*.csv```. 

Create cohort file: 
```
subjects=/data/joy/BBL/studies/reward/rawData/*/*/t1/nifti/*.nii.gz
for s in $subjects; do ID=$(echo $s|cut -d '/' -f8); TP=$(echo $s|cut -d '/' -f9); echo $ID,$TP,$s>> exampleCohort.csv; done
```

**Design File**

A design file is used to define the input and output path, as well as to set which sub-pipelines should be processed vs skipped. An example of a design file is listed below.

Design File:

```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/design/struct_pipeline_201705311006.dsn```

## Output

**AntsCT**

For a comprehensive overview of antsCT, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs).

Ants path: ```/data/joy/BBL/applications/ants_20151007/bin```

AntsCT output for reward can be found here:

```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/$bblid/$datexscanid/antsCT```

**GMD**

GMD output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/$bblid/$datexscanid/gmd```

**JLF**

JLF output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/$bblid/$datexscanid/jlf```

* Five subjects failed to run JLF and were re-submitted post-hoc: ```/data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort_missing.csv```.

* For the five that failed, the xcpEngine also had to be re-run to generate the "JLF_val_corticalThickness.1D" file: ```xcpEngine -d /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/struct_pipeline_Cohort_Missing_201705311006.dsn -m c -t```

**Roiquant**

Parc file (required input file): ```/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/example.parc```

Roiquant output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/$bblid/$datexscanid/roiquant```

**Norm**

Norm template: ```/data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateBrain.nii.gz```

Norm output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/$bblid/$datexscanid/norm```

**strucQA**

strucQA output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline_201705311006/$bblid/$datexscanid/strucQA```