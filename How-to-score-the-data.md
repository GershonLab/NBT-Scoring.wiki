# score_data.R
(1) Change the item_export_path to where your “ItemExportNarrowStructure” .csv files are.
(2) Change the registration_export_path to where your “RegistrationExportNarrowStructure” .csv files are. Likely, this will be the same folder as #1.
(3) Change the json_export_parth to where your json files are. This is relevant for scoring Executive Function or other gaze measures.
(4) Change the file_name number to the ItemExportNarrowStructure if you would like to score files individually. The subsequent code will find the matching registration export, which includes the participant’s id and age information.
(5) Change the last line containing “write.csv” to a the folder path you would like to store your scored data as a .csv file. 

# score_data_batch.R
(1) Change the item_export_path to where your “ItemExportNarrowStructure” .csv files are.
(2) Change the registration_export_path to where your “RegistrationExportNarrowStructure” .csv files are. Likely, this will be the same folder as #1.
(3) Change the json_export_parth to where your json files are. This is relevant for scoring Executive Function or other gaze measures.

# Score names
* mirtTheta1 = raw IRT based score
* analyticSE1 = standard error based on IRT score
* CSS = Change Sensitive Score (linear transformation of mirtTheta1 to positive integers)
* CSS_SE = Change Sensitive Score Standard Error (linear transformation of analyticSE1 to positive integers)
* SS = Standard Score (age-adjusted norm score)
* SS_SE = Standard Score Standard Error 
* natl_percentile = national percentile of child's Standard Score