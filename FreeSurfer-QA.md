# FreeSurfer QA Process

Brief: FreeSurfer data was QA'd based on the euler number method. Any subject whose euler number was lower than -200 (based on pnc results) was flagged for visual qa. Those subjects were then visually inspected to determine exclusion status. 

Final QA csv: 
```/data/jux/BBL/projects/rewardAnalysisReproc/qa/freesurfer/eulerQA_20180611.csv```

QA breakdown:
* 489 subjects total; 3 marked for exclusion.
* all subjects marked with a "1" in the exclude column should be excluded from analysis

Create external reconstructions: `/data/jux/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/freesurfer/fsqc.sh`
* This script will create .tif files for all subjects in the SUBJECTS_DIR directory. it will then concatenate those .tif files into a single index.html
* Any subject with a bad external reconstruction and euler number of less than -200 was marked with a "1" under exclude/

Euler number method reference: [https://www.biorxiv.org/content/early/2017/10/01/125161](https://www.biorxiv.org/content/early/2017/10/01/125161)