## FreeSurfer

## General Overview 

This wiki outlines the FreeSurfer processing of the 477 reward subjects. All subjects were processed using FreeSurfer v5.3.

For a comprehensive overview of FreeSurfer processing, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview).

### Input

* Subject list: ```/data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/n198_needFS.csv```

Some subjects had already been run using FreeSurfer on monstrum. These subjects were copied over to the reward freesurfer53 directory. The remaining subjects that were run on chead are included in the csv above.

### Processing 

The remainder of subjects were run using FreeSurfer on chead. Both the these scripts live in ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1```.

* surf2grid.sh: wrapper script that specifies the subjects to be run using FreeSurfer 
* freesurfer_grid_submission.sh: script submitted by the wrapper script that runs FreeSurfer on the subjects given by the wrapper script 

Requires:

* FreeSurfer output directory (SUBJECTS_DIR): ```export SUBJECTS_DIR="/data/joy/BBL/studies/reward/processedData/structural/freesurfer53"```
* List of subjects (slist) (in the form of a wildcard ls statement in the subjects directory): ```slist=$(ls -d /data/joy/BBL/studies/reward/rawData/*/*x*)```
* MPRAGE nifti (infile): ```infile=ls -d $i/mprage*/*_t1.nii.gz```
* Full path to log files: ```logs="/data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/logs/"```

### Output
Output: ```/data/joy/BBL/studies/reward/processedData/structural/freesurfer53```

Example directory structure:
```ls /data/joy/BBL/studies/reward/processedData/structural/freesurfer53/100088/*x7944/
bem  label  mri  scripts  src  stats  surf  tmp  touch  trash```