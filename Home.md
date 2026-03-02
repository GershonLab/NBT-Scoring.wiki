# Welcome to the NBT-Scoring wiki!

This wiki serves as an overview of the files and scoring procedures for some of the NIH Baby Toolbox measures.
* For scoring individual files, please only change information in the “score_data.R” file.
* For scoring all files in a folder, use “score_data_batch.R”.

# Measures and scores
Scores are available for the following measures:

Measure|Domain|EN score|SP score|Age Range (months)| Norms 
--- | --- | --- | --- | --- | ---
Looking While Listening (LWL) | Language | CSS | `Percentage correct=(# of items correct/# items completed)*100`| 6-24 | -
Mullen Receptive (MR)|Language| CSS | CSS| 1-42| 1-42
Mullen Expressive (ME) | Language | CSS | CSS | 1-42 | 1-42
Executive Function (EF), i.e., Familiarization | EF/Mem | Sum looking, Mean looking, Peak looking | Sum looking, Mean looking, Peak looking| 22-42 | -
Memory Task Learning (MTL) | EF/Mem | CSS | CSS | 22-42 | -
Memory Task Test (MTT) | EF/Mem | CSS | CSS | 22-42 | -
Visual Delayed Response (VDR) | EF/Mem | CSS | CSS | 22-42 | -
Subitizing (SUB) | Math | CSS | CSS | 25-42 | -
Verbal Arithmetic (VA) | Math | CSS | CSS | 25-42 | -
Who Has More (WHM) | Math | CSS | CSS | 25-42 | -
Counting | Math | CSS | CSS | 25-42 | -

# Notes 
* Mullen Expressive combines Mullen Expressive Observational and Mullen Expressive Prompted portions

* Familiarization score 
> * Sum looking = sum of looking to the center of the screen during Habituation/Familiarization portion
> * Peak looking = maximum duration of center looking across items in seconds during Habituation/Familiarization portion
> * Mean looking = the average looking duration to the center of the screen for that set of items in seconds during 
> * Scores are available for Round 1, Round 2, and Both Rounds (if the child did not look away during the entirety of Rounds 1 or 2 - otherwise, no `Both Rounds score is provided). 

* Acronyms:
> * CSS = Change Sensitive Score based on Item Response Theory (IRT) score, which you can use this as an index of change within the individual (e.g., test-retest) or comparing with your sample
> * CSS SE = standard error around the CSS

* In progress:
> * Social-emotional functioning scores
> * Motor scores
> * Other Language scores

# Composite scores

Composite | Measures | Age Range (months) + Norms 
--- | --- | --- | 
Mullen Language Composite | ME, MR | 1-42
Executive Function/Memory (EF/Mem) Composite | MTL, MTT, VDR | 22-42
Math Composite | WHM, SUB, Counting | 25-42
Cognition Composite | ME, MR, MTL, MTT, VDR, WHM, SUB, Counting | 25-42

* All composites are currently normed and produce the following scores and for English and Spanish:
> * CSS
> * CSS SE
> * SS = Norm referenced (age-adjusted) standard scores
> * SS SE = standard error around the SS
> * confidence CSS lower and upper = 90% confidence band around the CSS
> * confidence SS lower and upper = 90% confidence band around the SS
> * National percentiles

* In progress:
> * Negative Affect composite
> * Self-Regulation composite
> * Social Communication composite
> * Motor composite

# File format
There are three types of files most relevant for scoring: the narrow item exports (CSV), narrow registration exports (CSV), and gaze based data (JSON)
* The narrow item exports are necessary to transform item-level data to measure-level scores
* Narrow registration exports are necessary to obtain the participant's age for scoring measures that have different scoring rules by age (e.g., LWL English) as well as to calculate the norm-referenced age adjusted score
* JSON data is necessary to calculate the EF scores based on the Familiarization portion of this task

