##  Objective
Use this list of genes: [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profile](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:<br>
* Data sources : Reactome, Go biologoical process, and Wiki pathways
* Multiple hypothesis testing - Benjamini hochberg
## Duration
**Time estimate**: 2h; **taken**: 2.5h <br>
**Date Started**: 2023-03-07; **completed**: 2023-03-07

## Notes
__1. What is the top term returned in each data source?__<br>

* Reactome: Immune System
  * ID: REAC:R-HSA-168256
  * p-value: 3.998×10-74
* GO: biological process: immune response
  * ID: GO:0006955
  * p-value: 4.265×10-145
* Wiki Pathways: TYROBP Causal Network
  * ID: WP:WP3945
  * p-value: 3.842×10-20


__2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)__

* Immune System: 2146
* Immune response: 2286
* TYROBP Causal Network:61


__3. How many genes from our query are found in the above genesets?__

* Immune System: 217
* Immune response: 280
* TYROBP Causal Network: 27


__4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?__

Yes. The top results change to:

* Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
  * ID: REAC:R-HSA-198933
  * p-value: 7.165×10-29
* GO: biological process: response to interferon-gamma
  * ID: GO:0034341
  * p-value: 4.231×10-33
* Wiki Pathways: TYROBP Causal Network
  * ID: WP:WP3945
  * p-value: 3.842×10-20

__5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?__

According to [(Koshiyama, 2017)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5373021/) "The Cancer Genome Atlas (TCGA) project have revealed that high-grade serous carcinoma can be classified into one of four gene expression subtypes: mesenchymal, immunoreactive, proliferative, and differentiated."

Based on the top terms returned by the specified data sources, it seems like that immunoreactive is the most applicable.


## Conclusion and Outlook 
* Finished Homework Assignment 3!
* G:Profiler is very interesting and useful.


[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
