## FreeSurfer

For a comprehensive overview of FreeSurfer processing, refer to [this page](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview).

Output: ```/data/joy/BBL/studies/reward/processedData/structural/freesurfer53```

Some subjects had already been run using FreeSurfer on monstrum. These subjects were copied over to the reward freesurfer53 directory. The remaining subjects that were run on chead are listed here:
* Subject list: ```/data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n198_needFS.csv```

The remainder of subjects were run using FreeSurfer on chead. Both the these scripts live in ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1```.

* surf2grid.sh: wrapper script that specifies the subjects to be run using FreeSurfer 
* freesurfer_grid_submission.sh: script submitted by the wrapper script that runs FreeSurfer on the subjects given by the wrapper script 