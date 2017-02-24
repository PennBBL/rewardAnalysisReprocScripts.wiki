# **How To Add Item-Level Data to Selkie Project “Wolf Satterthwaite Repository”**

* Download data from redcap project that it is actively collected in through redcap on Banshee (ex. Effort Trait Day Scales)

* If the procedure already exists in the larger project (aka its not a brand new set of data that DW and TS are asking to add to the project), download the current data dictionary for the Wolf Satterthwaite Repository

* Find the procedure you are looking to upload and make sure that the excel you downloaded from the active project on banshee has the same variables, they may need to be edited to match the naming convention in the larger selkie project, and some variables may need to be added or removed depending on the procedure.

* Add four columns to the beginning, these four columns are required whenever data is being imported: 
participant_id (must be in excel position A1), procedure, bblid, dovisit
  1. participant_id is the bblid_procedure_dov (ex. 11010_franken_20131203) and this must exist for every entry as this is how the script date matches the data stored, it is a unique identifier
  2. bblid is the subjects bblid
  3. procedure is the name of the procedure, make sure that the procedure name in the excel sheet matches that in the data dictionary of the larger project so that it can match up the data
  4. dovisit in the yyyymmdd format (ex 20150607) so that each measure and data associated with the measure has a date

* Once the excel you are editing is complete, you can upload it into the larger redcap project on selkie. Before committing the changes, the project will show you new data you are adding (in black) and older identical data that already exists in the project (in grey). If you make changes to existing records it will show these changes in red. Review the data and changes you are planning to make before committing. Updates are in real time so the next time the date-matching script is run, the item-level data you have added will be present

* If the procedure is a new procedure that DW and TS want to add to the project (ex. CNB variables, PMU, etc. something that does not already exist in the Monster project), first download the current data dictionary and add to it the new procedure you want to create as well as the variables associated with that new procedure. Participant_id, bblid, dovisit and procedure are automatically associated and do not need to be added to the data dictionary. Procedure specific variables (ex. CNB_battery, CNB_task etc.) will need to be listed. Once the data dictionary reflects the changes you want, import it back into the larger project as the updated data dictionary that you want to become the current one. It will ask if you want to commit the changes – review the changes you made and commit.

* Now that you have created a place for the new procedure to exist, can import the data for that new procedure the same way as above by editing excel sheets to match the variable names you defined in the dictionary and then importing the data (see steps above)

# **How To Add Calculated Summary Scores to Selkie Project “Wolf Satterthwaite Repository”**

* After you have finished adding item-level data and are satisfied that everything in the larger project is correct, proceed by running the scripts “Franken_SPACE_5-4-15.R” followed by “WOLFSATT_summaryscorecalcs_2016011.R”. 

* The franken space script will convert all franken data from different sources (nsrs, franken, frankenadol) into common comparable values. After this is done, run the summaryscorecalcs script which will run on the item-level data in the monster project, calculating summary scores for item-level data that require it (ex. Franken, Sans/Saps/Bprsv4 etc.) and outputting each summary score as its own excel sheet saved with the current date in the users home directory.

* These calculated summary scores are separate procedures that also exist in the larger project and should be uploaded in the same manner as item-level data for procedures that already exist, by making sure the variable names match those in the data dictionary and then importing the data. Updates are in real time so the next time the date-matching collapse script is run, the summary scored data you have added will be present

**Additional Notes/Changes:**

1. **MDQ (Mood Disorder Questionnaire) Summary Score:** TS requested that the score include only the 13 subitems in question 1, thereby having the possible range from 0-13 (instead of the previous 0-19, which included questions 2 and 3.

2. **FET (Future Events Task) Summary Score:** The way the scale scoring was described in the original paper (which we implemented ), does not yield a good distribution, it looks like a clinical scale where most people get a zero and there is a long right tail.  Its  a little hard to find papers that use it, because the original paper didn’t give the scale a name, so it gets called by various things (e.g. Future Events Task, Future Events Questionnaire, probably other things) and it itself was adapted from an earlier longer scale with a similar name which some people use.  DW and TS to decide if they want to score it dimensionally the way the PANAS is scored, as an average certainty score for positive events, an average certainty score for negative events, and can consider averages and differences of these if desired.

