# Reward Processing Wiki

## General Overview
This wiki outlines the general structural processing of the 477 reward subjects. All subjects were run using both the XCP Engine and FreeSurfer. 

Subjects were run in four cohorts: /data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort*.csv

## XCP Engine
Steps:
1. antsCT
2. GMD
3. JLF
4. Roiquant
5. Norm
6. strucQA

## AntsCT

For a comprehensive overview of antsCT, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs).

Ants path: /data/joy/BBL/applications/ants_20151007/bin

Inputs
```
Template: /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateBrain.nii.gz
Template mask: /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateMask.nii.gz
Template priors: /data/joy/BBL/studies/reward/templateCohort/template/templatePriorsRenorm/prior00%d.nii.gz
Template non-extracted: /data/joy/BBL/studies/reward/templateCohort/template/templateTarg/template.nii.gz
Template mask dil.: /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateMaskDil.nii.gz
```

AntsCT output for reward can be found here:

/data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/antsCT

Contents of subject's specific time point processing can be found below:

```
BrainExtractionMask.nii.gz : A binary voxelwise mask indicating whether each voxel of the structural acquisition represents brain tissue.
BrainNormalizedToTemplate.nii.gz : The structural image, warped into template space.
BrainSegmentation0N4.nii.gz : A bias-field corrected version of the structural image. Why it is labelled as "segmentation" is not evident at this time.
BrainSegmentationConvergence.txt : A text file documenting iterations of the segmentation process prior to its convergence. It is unclear what this might be used for.
BrainSegmentation.nii.gz : A deterministic segmentation of the brain into tissue classes.
BrainSegmentationPosteriors1.nii.gz : A probabilistic map of cerebrospinal fluid in the subject's structural space.
BrainSegmentationPosteriors2.nii.gz : A probabilistic map of cortical grey matter in the subject's structural space.
BrainSegmentationPosteriors3.nii.gz : A probabilistic map of cerebral white matter in the subject's structural space.
BrainSegmentationPosteriors4.nii.gz : A probabilistic map of subcortical grey matter in the subject's structural space.
BrainSegmentationPosteriors5.nii.gz : A probabilistic map of the brainstem in the subject's structural space.
BrainSegmentationPosteriors6.nii.gz : A probabilistic map of the cerebellum in the subject's structural space.
BrainSegmentationTiledMosaic.png : Slices of the probabilistic segmentation overlaid on the subject's structural image.
CorticalThickness.nii.gz : The computed voxelwise cortical thickness, in the subject's structural space.
CorticalThicknessNormalizedToTemplate.nii.gz : The computed voxelwise cortical thickness, in template space.
CorticalThicknessTiledMosaic.png : Slices of the cortical thickness map overlaid on the subject's structural image.
ExtractedBrain0N4.nii.gz : The bias field-corrected image containing only brain voxels.
RegistrationTemplateBrainMask.nii.gz : A binary-valued voxelwise image indicating whether each voxel of the template corresponds to brain tissue.
sge : If this directory exists in the ANTsCT output, then it contains logs of the ANTs Cortical Thickness routine.
SubjectToTemplate0GenericAffine.mat : Affine transform from the subject's structural space into template space
SubjectToTemplate1Warp.nii.gz : Diffeomorphic warp transform from the subject's structural space into template space
SubjectToTemplateLogJacobian.nii.gz : A voxelwise measure of volume expansion or contraction when registering to the template.  Map is in template space.
TemplateToSubject0Warp.nii.gz : Diffeomorphic warp transform from template space into the subject's structural space
TemplateToSubject1GenericAffine.mat : Affine transform from template space into the subject's structural space
ANTs CT Post Proc Scripts: producing voxelwise GMD, regional GMD, and regional CT values
```

## GMD 

GMD output for reward can be found here: /data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/gmd

## JLF

JLF output for reward can be found here: /data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/jlf

* Five subjects failed to run JLF and were re-submitted: /data/joy/BBL/studies/reward/summaryScores/clinical/subjectLists/cohort_missing.csv.

## Roiquant

Parc file: /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/example.parc

Roiquant output for reward can be found here: /data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/roiquant

## Norm

Norm template: /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateBrain.nii.gz

Norm output for reward can be found here: /data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/norm

## strucQA

strucQA output for reward can be found here: /data/joy/BBL/studies/reward/processedData/structural/struct_pipeline/struct_pipeline_201705311006/bblid/datexscanid/strucQA