##  Objective
* Select an expression data set that satisfies the criteria below:
  * human cells or tissues
  * interesting experiment which expression response to the experimental conditions must reflect some biological property.
  * complete coverage of expression data
  * high-quality experiment, publish data not older than ten years

* Clean the data and map to HUGO symbols
* Apply normalization
* Interpret the result and document the procedure

## Duration
**Time estimate**: 10h; **taken**: 20h <br>
**Date Started**: 2023-02-12; **completed**: 2023-02-14
## Procedure
### Select expression data set from [GEOMetadb](https://bioconductor.org/packages/release/bioc/html/GEOmetadb.html)
  * Searched GEO Datasets using `"Homo sapiens"[porgn] AND "Expression profiling by high throughput sequencing"[All Fields] AND ("attribute name tissue"[Filter] AND ("2018/01/31"[PDAT] : "2023/1/31"[PDAT]))` as advanced search parameters for requirements of the dataset outlined in the assignment.
  * Chose [GSE221786](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE221786) (Differentially Expressed Genes in Males and Females with Ankylosing Spondylitis (AS): Discrete Effectors in IL-17-producing Cells of Patients with AS.) as my dataset of interest

### Clean the data and map to HUGO symbols
  * Filter out low count genes
  * Delete duplicated genes
  * Define groups
### Apply normalization
  * Use TMM method
  * Compare pre-normalization and post-normalization box plots and density plots
### Interpret and document
## Conclusion and Outlook 
* Finally finished A1

## Reference
Isserlin, R. (2023). Lecture 4 Data Exploration and Normalization


[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
