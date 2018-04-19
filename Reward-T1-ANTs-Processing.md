# Reward Processing Wiki

## General Overview
This wiki outlines the general structural processing of the 477 reward subjects. All subjects were run using both the XCP Engine and FreeSurfer. 

## XCP Engine
All modules of the XCP Engine (antsCT, GMD, JLF, roiquant, norm, and strucQA) were run on the reward dataset. Each of these modules is expanded upon below. Subjects were run in four cohorts: ```/data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort*.csv```. 

The XCPEngine was run using the following example command:
```$XCPEDIR -d /home/asharma/xcpEngine/designs/struct_pipeline_Cohort1_201705311006.dsn -c /data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort1.csv -o /data/joy/BBL/studies/reward/processedData/structural/ struct_pipeline/struct_pipeline_201705311006/ -i $TMPDIR -t 1```

### AntsCT

For a comprehensive overview of antsCT, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs).

Ants path: ```/data/joy/BBL/applications/ants_20151007/bin```

AntsCT output for reward can be found here:

```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/antsCT```

### GMD 

GMD output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/gmd```

### JLF

JLF output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/jlf```

* Five subjects failed to run JLF and were re-submitted post-hoc: ```/data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort_missing.csv```.

* For the five that failed, the xcpEngine also had to be re-run to generate the "JLF_val_corticalThickness.1D" file: ```xcpEngine -d <yourDsnFile> -m c -t```

### Roiquant

Parc file (required input file): ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/example.parc```

Roiquant output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/roiquant```

### Norm

Norm template: ```/data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateBrain.nii.gz```

Norm output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/norm```

### strucQA

strucQA output for reward can be found here: ```/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/strucQA```

## FreeSurfer

For a comprehensive overview of FreeSurfer processing, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview).

Output: ```/data/joy/BBL/studies/reward/processedData/structural/freesurfer53```

Some subjects had already been run using FreeSurfer on monstrum. These subjects were copied over to the reward freesurfer53 directory. The remaining subjects that were run on chead are listed here:
* Subject list: ```/data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n198_needFS.csv```

The remainder of subjects were run using FreeSurfer on chead. Both the these scripts live in ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1```.

* surf2grid.sh: wrapper script that specifies the subjects to be run using FreeSurfer 
* freesurfer_grid_submission.sh: script submitted by the wrapper script that runs FreeSurfer on the subjects given by the wrapper script 