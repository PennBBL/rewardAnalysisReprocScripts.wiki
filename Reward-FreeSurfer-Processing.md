## FreeSurfer

### General Overview 

This wiki outlines the FreeSurfer processing of the 477 reward subjects. All subjects were processed using FreeSurfer v5.3.

For a comprehensive overview of FreeSurfer processing, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview).

### Input

Some subjects had already been run using FreeSurfer on monstrum. These subjects were copied over to the reward freesurfer53 directory. The remaining subjects that were run on chead are included in this csv.

* Subject list: ```/data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/n198_needFS.csv```


### Processing 

The remainder of subjects were run using FreeSurfer on chead. Both the these scripts live in ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/freesurfer```.

* surf2grid.sh: wrapper script that specifies the subjects to be run using FreeSurfer 
* freesurfer_grid_submission.sh: script submitted by the wrapper script that runs FreeSurfer on the subjects given by the wrapper script 

**Requires**:

* FreeSurfer output directory: ```SUBJECTS_DIR="/data/joy/BBL/studies/reward/processedData/structural/freesurfer53"```
* List of subjects: ```slist=$(cat /data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/n198_needFS.csv)```
* MPRAGE nifti (infile): ``` infile=`ls -d /data/joy/BBL/studies/reward/rawData/$subjid/t1/nifti/*t1.nii.gz` ```
* Full path to log files: ```logs="/data/joy/BBL/projects/rewardAnalysisReproc/qa/freesurfer/logs/"```

**Steps**:

1. Loops through each subject, and creates variables for the bblid (bblid), subject id (subjid) (unique to timepoint, in the form of datexscanid), MPRAGE nifti (infile), the subject/timepoint specific directory (surfpath), and the subject specific directory (SUBJECTS_DIR)

2. Locates the T1 structural MPRAGE nifti and creates a variable called infile for this

3. Creates FreeSurfer specific directory variables for the subject/timepoint output directory (surfpath) where processed data for that subject/timepoint will be created

4. Checks that the subject/timepoint specific output directory (surfpath) is empty. If not, moves on to the next subject.

5. If the surfpath is empty, then the raw MPRAGE nifti (infile), subject specific (not timepoint specific) output directory (SUBJECTS_DIR), and subject/timepoint specific subject id (subjid) are passed to the next script (/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh) to run on the grid.

```
qsub -V -e $logs -o $logs -q all.q -S /bin/bash /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/freesurfer/freesurfer_grid_submission.sh $infile $SUBJECTS_DIR $subjid
```

6. The script then moves on to the next subject in the loop and performs the same steps

### Output
Output (N = 477): ```/data/joy/BBL/studies/reward/processedData/structural/freesurfer53```

Example directory structure:
```
ls /data/joy/BBL/studies/reward/processedData/structural/freesurfer53/100088/*x7944/
bem  label  mri  scripts  src  stats  surf  tmp  touch  trash
```