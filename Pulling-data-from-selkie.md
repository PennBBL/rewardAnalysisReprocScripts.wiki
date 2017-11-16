###**Motivation:** 

This script was created to be able to date-match clinical data (both item-level and summary scored) stored on Selkie and download in the form of a CSV. 

###**Requirements:**

In order to run this script successfully the user must have access to the selkie redcap server and to the project titled "Wolf Satterthwaite Repository". 

You must have a token for API access to the project.  To check if you have a token, log into selike (https://selkie.uphs.upenn.edu/) and click on the "Wolf Satterthwaite Repository".   Scroll down or search for "API" on the left.  If you have a token it should indicate that here. If you have the token, this string of numbers and letters needs to be copied and placed in the .cfg file described below. If you do not have a token, contact Scott, Kosha or Chad.   

Next, you need to make the config file in your home directory:

 `/import/monstrum/Users/[YOUR_USERNAME_HERE]/.redcap.cfg`

To make this file, create a text file (with gedit, vi or emacs) and copy the following two lines into the file 
project,token  
Wolf Satterthwaite Repository,[yourRedCapTokenHere]

Libraries & Dependencies & Packages Required for Script:
* /import/monstrum/Applications/R3.2.3/bin/R (most current/updated version of R)
* RedcapR (R package)
* RCurl (R package)
* bitops (R package)
* httr (R package)

To check if the config file is set up correctly, the user must try to run the script. The following error output `The REDCapR metadata export operation was not successful. The error message was: ERROR: You do not have permissions to use the API` in the terminal indicates either the config file was not set up correctly and does not match the specified format above or that the token supplied is incorrect (ex. mistyped).

###**Script Overview (version 3.4):**

/import/monstrum/rewardCombined/scripts/redcapAggregate/collapse_redcap_data_across_forms_v3.4.R

It has two main functions: 
 * Date-match clinical data collected across Wolf/Satterthwaite studies and match to a user-provided date
 * Allow for specification of the date-matched data based on NA ratio and date range

###**Usage:**
_[note that need to call this version of R for this to work: /import/monstrum/Applications/R3.2.3/bin/R]_

`R --file=/import/monstrum/rewardCombined/scripts/redcapAggregate/collapse_redcap_data_across_forms_v3.4.R --slave --args "project name" "date range" "input csv" "output csv" NA ratio "demographics" "procedure1" "procedure2" "procedure3" "procedure4"`

OR

`R --file=/import/monstrum/rewardCombined/scripts/redcapAggregate/collapse_redcap_data_across_forms_v3.4.R --slave --args "project name" "date range" "input csv" "output csv" NA ratio "path to csv listing all procedures"`

1. **project name** -- name of project on redcap Selkie server
2. **date range** -- maximum date range allowed between the date provided and the date of data being pulled in days 
3. **input csv** -- CSV with a column of bblids and column of dates (yyyymmdd format) with no headers
4. **output csv** -- path and name of output CSV
5. **NA ratio** -- ratio of data to NAs (ex. .8 allows for data with NAs composing 20% or less of total amount of cells associated with the procedure)
6. **procedure** -- procedure that needs to be pulled from Selkie and date-matched
7. **procedure csv path** -- path to csv with all procedures requested; useful for pulling numerous procedures

**NOTE:** You must **ALWAYS** specify "demographics" as a procedure to be pulled; failing to do so will result in error and no ouput

This script sources /import/speedy/scripts/hopsonr/R_utilities/redcap_read_rdh.R in order to pull data from the redcap server in batches currently set at a size of 10,000 records per batch with a five second inter-batch delay.

###**Background Information:**

The "Wolf Satterthwaite Repository" project on redcap houses both item-level and summary-scored data across all Wolf/Satterthwaite studies (Day2, FNDM, FNDM2, Effort and Nodra). The procedures of studyenroll, scanids, diagnosis, occupation and medication are their own independent procedures and are not part of demographics procedure (decision made circa 2015 by Wolf Lab). All procedures are defined in the project data dictionary on redcap.

In order for the script to pull the most up-to-date item-level and summary scored data, the following several steps **MUST BE FOLLOWED** prior to the running of this script:

1. Item-level data collected for currently active studies (ex. Nodra and Effort) must correctly formatted and imported into the "Wolf Satterthwaite Repository" on selkie.

2. The script /import/monstrum2/users/adaldal/WOLFSATT_summaryscorecalcs_2016011.R must be run. This script calculates summary scores for all scales, however can be edited to calculate only scales administered in certain studies by commenting out certain sections of code. This script also sources the script /import/monstrum/Users/adaldal/Franken_SPACE_5-4-15.R which is necessary before calculating Franken summary scores due to the fact that these scores come from several different versions/formats (nsrs, franken and franken adol) that need to be properly sorted before the summary scores can be calculated.

3. All CSVs that are output from the above script need to be correctly formatted and uploaded into the "Wolf Satterthwaite Repository" on the selkie. The output destination of the CSVs can be manually edited inside of the script itself.

Step by Step Instructions on how to do this can be found here: https://github.com/PennBBL/rewardAnalysisScripts/wiki/Updating-Data-&-Records-in-Selkie

###**Example Call:** 

Downloading and date-matching one procedure (in this case Franken summary scores)

`R --file=/import/monstrum/rewardCombined/scripts/redcapAggregate/collapse_redcap_data_across_forms_v3.4.R --slave --args "Wolf Satterthwaite Repository" "1500" "/import/monstrum/Users/[YOUR_USERNAME_HERE]/exmottrait_75.csv" "/import/monstrum/Users/[YOUR_USERNAME_HERE]/dwexmottrait_75.csv" .8 "demographics" "newfranksummary" `

Downloading and date-matching multiple procedures (in this case Franken summary scores, diagnosis and medications)

`R --file=/import/monstrum/rewardCombined/scripts/redcapAggregate/collapse_redcap_data_across_forms_v3.4.R --slave --args "Wolf Satterthwaite Repository" "1500" "/import/monstrum/Users/[YOUR_USERNAME_HERE]/exmottrait_75.csv" "/import/monstrum/Users/[YOUR_USERNAME_HERE]/dwexmottrait_75.csv" .8 "demographics" "newfranksummary" "diagnosis" "medications" `

If date-matching numerous procedures a path to a csv file containing the names of the procedures can be substituted instead of typing each one out in quotes. Demographics must still be included as a procedure within this list.

`R --file=/import/monstrum/rewardCombined/scripts/redcapAggregate/collapse_redcap_data_across_forms_v3.4.R --slave --args "Wolf Satterthwaite Repository" "1500" "/import/monstrum/Users/[YOUR_USERNAME_HERE]/exmottrait_75.csv" "/import/monstrum/Users/[YOUR_USERNAME_HERE]/dwexmottrait_75.csv" .8 "/import/Users/[YOUR_USERNAME_HERE]/testmeasures.csv" `

###**Project-specific Call:** 

A copy of this script is housed on CFN and can be run on the CFN server as well. It can be found at the following path: /data/joy/BBL/projects/rewardAnalysis/rewardAnalysisScripts/summaryScores/ and also has example input csvs and a test output csv.

Reward Project-specific call (includes demographics, reward scales, imaging measures, diagnosis and medications)

`Rscript /data/joy/BBL/projects/rewardAnalysisOld/rewardAnalysisScripts/summaryScores/collapse_redcap_data_across_forms_v4_test.R "Wolf Satterthwaite Repository" "1095" "/data/joy/BBL/studies/reward/summaryScores/clinical/subjectData/bblid_DOS_for_redcap_050117.csv" "/data/joy/BBL/studies/reward/summaryScores/clinical/subjectData/redcapClinical_ItemLevel_1095_050117.csv" .6 "demographics" "scanid" "studyenroll" "diagnosis" "medications" "bdi" "bdiold" "rpas" "rsas" "rpasshort" "rsasshort" "bisbas" "bdisummary" "bisbassummary" "rpasshortsummary" "rpasshortcombsummary" "rsasshortsummary" "rsasshortcombsummary" "franken" "frankenadol" "nsrs" "newfranksummary" "bbl1_restbold1_204" "ep2d_bold_mgh" "bbl1_restbold1_124" "mprage_navprotocol"` 


###**Current Data Dictionary:** 
An excel that contains all of the current procedures in the Wolf Satterthwaite Repository redcap project titled "WolfSat_ProjectDictionary_20160511.xlsx" can be found in the project repository on this github page. A copy also lives in /import/monstrum/rewardCombined/scripts/redcapAggregate/dataDictionary. Examples of input csvs can be found at /import/monstrum/rewardCombined/scripts/redcapAggregate/examples

###**Miscellaneous Notes:** 
• BE CAREFUL when using the NA ratio as it will occasionally exclude subject data and output NAs. For example, subjects with floor prt (missing reaction time variables) will get excluded at a .8 NA ratio because approx. 25% of their data is entered as “missing” NAs and therefore is excluded. In cases like this, will want to pull such procedures will a lower NA ratio allowing for more "missing" data. 

• Conversely, some scales with essentially no data might still be considered to have data present due to certain variables. This was specifically seen with BDI where it will occasionally match to an entry with no data, because the entry is closer in date and has certain variables such as bdi_version and bdi_flag which will contain information and therefore not count as missing. In this case, it is important to try a more stringent threshold that would help to exclude such cases.

• NAs are calculated based on columns in that specific procedure and DO NOT include participant_id or procedure columns but DO include NAflag columns and measure_complete columns.

• If more than one procedure entry exists on the same date, it will output the one with fewest NAs.

• BE CAREFUL when sharing/sending output CSVs as they contain dob variables (PHI).