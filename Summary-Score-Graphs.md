# **How To Create Summary Score Graphs**

* Run either date-matching script (collapse_data_across_forms_v3.4.R) or append script (append_items.R) so that the output has the desired summary score scale as well as a date-matched diagnosis procedure which is used to form the groups.

* Because the diagnosis variable is very specific may need to edit and combine certain diagnoses together. For example, can group "schizophrenia", "schizoaffective" and "schizophreniform" into one group labeled "PSY". Similarly groups can be separated by mood state (or any other criteria) for example can have two bipolar groups "BPDdep" and "BPDnotdep" depending on their mood state. These types of groupings are usually determined by DW and TS.

(NOTE: Certain groupings, such as Family Members (FM), can cause confusion because the FM group is a study enrollment group and not a diagnosis therefore at the time these graphs were created, only FM with "NoDiagnosis" were grouped into FM. For example, in the SIS scale there are three family members who had a diagnosis of CR and therefore were not included in the FM group. Due to this there is a CR group in the SIS plots)

* After editing the sheets, run the graphing script called "/import/monstrum/Users/adaldal/summaryscore_graphs.R" which creates three different types of graphical outputs for each subscale of EVERY summary score (ex. for bisbas summary scores creates one page of three different plots for each of bistotal, basdrive_total, basreward_total, basfun_total).

1. creates histogram illustrating the distribution of the scores
2. creates a scatterplot illustrating the total number of observations based on the date associated with the summary score
3. creates boxplots determined by diagnosis groups (described above)

* Output has been consolidated into a powerpoint that houses all 153 plots and a correlation matrix that correlates all 153 summary score output measures on the last slide of the power point. The plots and the correlation matrix are also saved individually. The powerpoint, calculation breakdown, individual plots and the actual scales that the scores are calculated from can all be found at the following two paths (one on monstrum and the other on CFN):

1. /import/monstrum/rewardCombined/summaryscores/
  * summaryscorePlots - 153 individual pdf plots for each measure 
  * summaryscoreScales - copies of scales for which summary scores are calculated
  * SummaryScoreGraphs_20160608.pptx - powerpoint of individual plots and corr. matrix
  * summaryscorebreakdown_20160513.docx - describes calculation, scoring and range
  * StudyTasks_ALL_summ_score_tracker_12-2-2015.xlsx - study tracker, notes which scales were from which studies

2. /data/joy/BBL/studies/reward/summaryScores/
  * summaryscorePlots - 153 individual pdf plots for each measure
  * summaryscoreScales - copies of scales for which summary scores are calculated
  * SummaryScoreGraphs_20160608.pptx - powerpoint of individual plots and corr. matrix
  * summaryscorebreakdown_20160513.docx - describes calculation, scoring and range
  * StudyTasks_ALL_summ_score_tracker_12-2-2015.xlsx - study tracker, notes which scales were from which studies

**Miscellaneous Notes:**

BOXPLOT using GGPLOT in R
Tukey’s 5-number summary for each data subset, plotted as follows: 
* 1. the sample minimum, defining the horizontal line at the bottom of each plot
* 2. the lower quartile, defining the lower limit of the box in each figure
* 3. the sample median, represented by the heavy line inside each box
* 4. the upper quartile, defining the upper limit of each box
* 5. the sample maximum, defining the horizontal line at the top of each plot


**Description:** The upper and lower "hinges" correspond to the first and third quartiles (the 25th and 75th percentiles). The upper whisker extends from the hinge to the highest value that is within 1.5 * IQR of the hinge, where IQR is the inter-quartile range, or distance between the first and third quartiles. The lower whisker extends from the hinge to the lowest value within 1.5 * IQR of the hinge. Data beyond the end of the whiskers are outliers and plotted as points (as specified by Tukey).

