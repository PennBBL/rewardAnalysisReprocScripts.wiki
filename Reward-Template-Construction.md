### **Construction of a reward sample-specific structural template**

**FINAL OUTPUT IS HERE**

All Template images: `/data/joy/BBL/studies/reward/templateCohort/template`

Select template image: `/data/joy/BBL/studies/reward/n477_dataFreeze/neuroimaging/rewardTemplate`

`Template Brain: /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateBrain.nii.gz`

`Template Mask (final): /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateMask.nii.gz`

`Template Mask (dilated): /data/joy/BBL/studies/reward/templateCohort/template/templateMask/templateMaskDil.nii.gz`

`Normalized priors (tissue classes, but not CSF): /data/joy/BBL/studies/reward/templateCohort/template/templatePriorsRenorm`

`Normalized priors (CSF via Atropos): /data/joy/BBL/studies/reward/templateCohort/template/templatePriorsRenorm/kmeans/kmeansPosterior01.nii.gz`

**1) Select template subject sample:**

The objective is to generate a subsample (n = 120) of the reward dataset  is balanced across age, sex, and diagnostic categories. This subsample will subsequently be used to generate a dataset-specific template. Cohort identification requires a table of demographic variables and QA information for the entire dataset.

**Overview of cohort selection strategy**

1. Determine age bins. In this case, age quintiles were used.

2. Define diagnostic categories. We separated subjects into three categories: healthy/controls (no diagnosis), psychotic disorders (schizophrenia, schizoaffective disorder, schizophreniform disorder, psychotic disorder NOS, and clinical risk), and mood disorders (bipolar I, bipolar II, MDD, bipolar NOS, depressive NOS). Subjects whose diagnostic labels did not match any specifications were excluded from further consideration.

3. Screen all subjects using the QA information.

4. Categorize all subjects according to age, sex, and diagnosis. We defined total of 30 categories (5 age * 2 sex * 3 diagnosis).

5. Balance across the 30 categories, ensuring that the same subject is not represented multiple times (e.g., in two different age bins for two different scan sessions).

Code: `/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/template/BalancedSampleReward032716.R`


Subject lists for 120 subjects are here:

`/data/joy/BBL/studies/reward/summaryScores/clinical/subjectData/n120TempSample/`

**2) Creating an initial un-targeted template with antsMultivariateTemplateConstruction.sh**

Initially ran this without a target, rigid + affine only

Call: 

[this code needs to be in repo also]

`/data/joy/BBL/studies/reward/rewardAnalysisReprocScripts/scripts/templateConstructRewardTest -c ~/TEMPLATE/tempCohort_T1_Paths_041317.csv -o /data/joy/BBL/studies/reward/templateCohort/ -r 1`

Output here:  

`/data/joy/BBL/studies/reward/templateCohort/template/templateInit/`

**3) Creating a targeted template with antsMultivariateTemplateConstruction.sh**

Second iteration using that as a target, default parameters.  [Note that this initial template was padded before proceeding.]

Call: 

`/data/joy/BBL/studies/reward/rewardAnalysisReprocScripts/scripts/templateConstructRewardTest -c ~/TEMPLATE/tempCohort_T1_Paths_041317.csv -o /data/joy/BBL/studies/reward/templateCohort/ -r 2`

Output here: 

`/data/joy/BBL/studies/reward/templateCohort/template/templateTarg`

**4) JLF using OASIS IMAGES TO MAKE PRIORS**

Next step is to make priors; this is done in several stages. 

Call: 

`/data/joy/BBL/studies/reward/rewardAnalysisReprocScripts/scripts/templateConstructRewardTest -c ~/TEMPLATE/tempCohort_T1_Paths_041317.csv -o /data/joy/BBL/studies/reward/templateCohort/ -r 3`

Output: 

`/data/joy/BBL/studies/reward/templateCohort/template/templatePriors`

*A) Joint Label Fusion*

Next we segmented the JIF template with ants joint label fusion using the OASIS labels.  Script is here:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/jointLabelFusionOasis.sh`

Note that the "target" is the whole-head image from JIF made above.  The labeled images are the whole-head labeled oasis images

`/data/jet/grosspeople/Volumetric/SIEMENS/pipedream2014/antsMalf/data/OASIS30/Heads`

The output of JLF is here:

`/data/joy/BBL/studies/reward/templateNewTest/template/templatePriors/labels`

Note however, that the JLF wrapper (i..e, antsJointLabelFusion.sh) in the end calls antsJointFusion (JIF) and failed due to a bug.  Thus I had to call it manually at the last step.  

`/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/template/jointIntensityFusionOasis.sh`

Note that this script, like the JIF call for the template, makes an intermediate "command" file that gets submitted to the grid:

`/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/template/callJifOasis.sh`

Thus the segmented image and posteriors get made and are here:

`/data/joy/BBL/projects/pncReproc2015/template/jlfOasis/jlfLabels.nii.gz`
`/data/joy/BBL/projects/pncReproc2015/template/jlfOasis/jlf_Posteriors*`

*B) Make priors*

Next step is to take the segmeneted image from JLF, and smooth it using a 1mm kernel

Also, the CSF that comes out of that segmentation is not great (doesn't include extra-parenchymal CSF) so we get another CSF prior using Atropos on the brain-extracted template image.

Script that does all this is here:

`/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/template/makePriors.sh`

[cut and paste error? can please check that there are no others?]

As part of this script I also copied over the template images into this "final" directory

`/data/joy/BBL/projects/pncReproc2015/template/pncTemplate_20151029`

Note that originally the UNNORMALIZED priors (prior1.nii.gz, prior2.nii.gz, etc) lived in this directory, as did the atropos output (in "kmeans") but I later moved them here to reduce confusion.

`/data/joy/BBL/studies/reward/templateCohort/template/templatePriorsRenorm`
`/data/joy/BBL/studies/reward/templateCohort/template/templatePriorsRenorm/kmeans`

*C) Normalize priors*

As the CSF prior came from k-means, and the others were smoothed JLF segmentations, need to normalize them so the priors add up to 1 at every voxel

Script to normalize priors is here:

`/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/template/renormPriorsWrapper.R`

This script is a wrapper that passes parameters to a generalised underlying script (written by the ANTslords) that does the work of renormalising Atropos and JLF priors so that they sum to 1 within the template brain mask:

`/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/template/renormalizePriorsPreserveCSF.R`

Final normalized priors are here:

`/data/joy/BBL/studies/reward/templateCohort/template/templatePriorsRenorm/`

NOTE: prior_001-prior_006 are different tissue classes: 1 = csf; 2 = Cortical GM; 3 = Cortical WM; 4 = DGM; 5 = brain stem; 6 = cerebellum

*D) Resampling to 2mm space (very fast)*

Output:

`/data/joy/BBL/studies/reward/templateCohort/template/templateResample`

*E) Creating maps between template and MNI space*

[if possible, would include for mapping this to MNI-- if not no worries]

Output:

`/data/joy/BBL/studies/reward/templateCohort/template/templateTransforms`