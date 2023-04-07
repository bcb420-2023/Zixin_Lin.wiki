##  Objective
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

* [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* Genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021 containing GO biological process, no IEA and pathways.
* Maximum geneset size of 200
* Minimum geneset size of 15
* Gene set permutation

## Duration
**Time estimate**: 2h; **taken**: 4h <br>
**Date Started**: 2023-03-20; **completed**: 2023-03-21
## Procedure
* Download [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* Download [Bader Lab](http://download.baderlab.org/EM_Genesets/February_01_2020/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_February_01_2020_symbol.gmt)
* Download [GSEA](https://www.gsea-msigdb.org/gsea/index.jsp)
* Load my two files.
* Go to "RunGSEAPreranked"
* Selected my gene sets database from ii)
* Set Collapse to "no collapse"
  * number of permutation = 1000
  * max size = 200, min size = 15
* After it finished running, I opened the "index.html" file, it shows the pos (Mesenchymal) and neg (Immunoreactive) along with more detailed information if I click on "Detailed enrichment results in html format".

## Notes
__1. Explain the reasons for using each of the above parameters.__<br>
* max size = 200, min size = 15 : We set the max to 200 because it will be better for GSEA to normalize as it is not able to normalize extremely large datasets, plus it can run faster. The min is default: 15, to avoid GSEA normalizing extremely small datasets.
* gene set permutation = 1000: the greater the permuation number, the stabler the estimation. Therefore, I left the permutation as default.<br>

__2. What is the top gene set returned for the Mesenchymal sub type?__<br>

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION<br>
* What is its pvalue, ES, NES and FDR associated with it.<br>
  * pvalue = 0.0, ES = 0.86, NES =2.61 and FDR = 0.0<br>
* How many genes in its leading edge?<br>
  * There are 193 genes in its leading edge<br>
* What is the top gene associated with this geneset?<br>
  * The top gene is FBN1<br>

__3. What is the top gene set returned for the Immunoreactive subtype?__<br>

HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE<br>
* What is its pvalue, ES, NES and FDR associated with it.<br>
  * pvalue = 0.0, ES = -0.86, NES = -2.98 and FDR = 0.0<br>
* How many genes in its leading edge?<br>
  * There are 94 genes in its leading edge<br>
* What is the top gene associated with this geneset?<br>
  * The top gene is PROCR<br>

## Conclusion and Outlook
* GSEA provides a quick and simple, if clunky, interface to perform non-thresholded GSEA.
* Requires a ranked list of genes and a dataset.

## Reference
Resources.qiagenbioinformatics.com. Retrieved March 21, 2023, from http://resources.qiagenbioinformatics.com/manuals/clcgenomicsworkbench/650/Gene_set_enrichment_analysis.html 


[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
