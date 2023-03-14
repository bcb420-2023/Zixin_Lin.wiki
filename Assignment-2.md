#  Objective
* Take the normalized expression data that was created in Assignment #1 and rank your genes according to differential expression. Once your list is ranked you will perform thresholded over-representation analysis to highlight dominant themes in your top set of genes.

# Duration
**Time estimate**: 10h; **taken**: 20h <br>
**Date Started**: 2023-03-13; **completed**: 2023-02-14
# Procedure
* GENERAL TASK
Conduct differential expression analysis with your normalized expression set from Assignment #1.
** STEP 1: Define model
To be used to calculate differential expression (MDS plot from A1)
Model of "cell_type" worked best for my dataset.
** STEP 2: Calculate p-val
How many genes were differentially expressed? 1883 up, 5473 down
What thresholds and why? logFC > 0, PValue < 0.05
** STEP 3: Multiple hypothesis testing
Correct p-val with a multiple hypothesis correction method.
Which method and Why?
How many genes passed correction?
** STEP 4: Show # of differentially expressed genes
MA Plot / Volcano plot.
Highlight genes of interest.
** STEP 5: Visualize top hits
heatmap
Conditions cluster together? Explain why or why not.
### PART 2: Thresholded over-representation analysis
* GENERAL TASK: Run enrichment analysis with up- and down-regulated gene sets.
Which method?
What annotation data and why? Which version?
How many genesets were returned?
Run up and down separately vs. whole list


[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
