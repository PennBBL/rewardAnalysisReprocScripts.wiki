## Processing: XCP Engine Restbold

Overview: The XCP Pipeline was used to process resting BOLD images for the reward dataset. Use of the XCP Engine requires a design file, a cohort file, and a specified output. More information on each of these components is listed below.

Restbold data were processed using the following command: 

```$XCPEDIR/xcpEngine -d /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/restbold_reward_fc.dsn -c /data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/restbold/n264_restbold_cohort.csv  -o /data/joy/BBL/studies/reward/processedData/restbold/restbold_201709/ -t 1 -m c -i /tmp/accelerator-reward-restbold```

Design file: ```/data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/b0/restbold_reward_fc.dsn```

Cohort file: ```/data/joy/BBL/projects/rewardAnalysisReproc/subjectLists/restbold/n264_restbold_cohort.csv```
* The cohort file requires a path to the dico image and the ANTsCT output.

Output: ```/data/joy/BBL/studies/reward/processedData/restbold/restbold_201709/$bblid/$datexscanid```