# Reward QA Process

Brief: Regional data derived from various pipelines (detailed here) went through various QA steps. These involved:

1. Manual, independent rating of raw images
2. Quantification of regional values
3. Distribution-based flagging of regional quantified measures from pipeline output
4. Manual review of flagged images from #3

Each of these steps is further expanded upon below.

## Manual rating of raw images

## Quantification of regional values
Generate volume and cortical thickness values

**JLF Volumes**

Scripts: The final output for the JLF volume values were produced by the following scripts:
1. /data/joy/BBL/studies/reward/processedData/struct_pipeline/QA/prepareDataValues.sh
* This is the top level script which should be called to produce all of the output.

2. prepSubjFields.R: This script is called from within prepareDataValues.sh and creates the proper bblid and scanid fields.

3. prepVolHeader.R: This script is called within prepareDataValues.sh and creates the JLF column names.

4. prepCtHeader.R: This script is called within prepareDataValues.sh and creates the ANTsCT segmentation column names.

5. combineAllVolVals.R: This script is called within prepareDataValues.sh and combines the QA variables and writes the proper output.

Output:

/data/joy/BBL/studies/reward/processedData/struct_pipeline/QA/antsCT/n324_jlfAntsCTIntersectionCt_20170629.csv

**ANTsCT Values**

Brief: CT values were produced for the JLF atlas and merged into a final csv using n324_prepAntsCTJLFOutput.R.

Output: The n324 CT values can be found here on chead:

/data/joy/BBL/studies/reward/processedData/struct_pipeline/QA/antsCT/n324_jlfAntsCTIntersectionCt_20170629.csv

## Distribution-based flagging of quantified measures from pipeline output
[QA Script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R)

## Manual review of flagged images from #3