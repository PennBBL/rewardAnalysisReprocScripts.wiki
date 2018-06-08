# FreeSurfer QA Process

Final QA csv: 
```/data/jux/BBL/projects/rewardAnalysisReproc/qa/freesurfer/euler_reward.csv```
* 489 subjects total; *** marked for exclusion.
* all subjects marked with a "1" in the fsExclude column should be excluded from analysis

Brief: FreeSurfer data was QA'd based on the euler number method. Any subject whose euler number was lower than -200 (based on pnc results) was flagged for visual qa. Those subjects were then visually inspected to determine exclusion status. 

Create external reconstructions: `/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/freesurfer/fsqc.sh`

Example bad reconstruction: