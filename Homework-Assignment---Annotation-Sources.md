##  Objective
Find an annotation data set (excluding GO and Reactome which I have outlined below as an example) for human genes - any data set that adds functional, process, location, disease status ... to a set of genes.<br>

## Duration
**Time estimate**: 1h; **taken**: 4h <br>
**Date Started**: 2023-02-27; **completed**: 2023-02-27

## Results
Annotation source found: [COSMIC](https://cancer.sanger.ac.uk/cosmic)

## Notes
* __What sort of data is it? What sort of information does it offer us?__<br>
COSMIC (the Catalogue of Somatic Mutations in Cancer) is a curated database pertaining specifically to somatic mutation information in human cancers. Its entry for each gene provides a mutation distribution, its location on the chromosome, alternative identifiers, molecular structure of the encoded protein, sequence data, and gene fusions. Some genes may also have drug sensitivity data if such studies exist. Each gene also has entire sections of data dedicated to outlining their drug resistance, tissue distribution, and mutant variants.<br>

* __When and where was is published?__
COSMIC was first published in [The Cosmic (Catalogue of Somatic Mutations in Cancer) database and website](https://www.nature.com/articles/6601894) (Bamford et al) on the British Journal of Cancer in 2004. The latest publication, [COSMIC: the Catalogue of Somatic Mutations in Cancer](https://academic.oup.com/nar/article/47/D1/D941/5146192) (Tate et al) was published in 2018 on Nucleic Acids Research.<br>

* __Is this annotation set updated regularly or is it a static source?__ <br>
This dataset is updated regularly. As of 29th November 2022, it released v97.<br>

* __Where can I find this data?__<br>
COSMIC has files of varying levels of specificity and filtering, all options can be found on [here](https://cancer.sanger.ac.uk/cosmic/download). To download, COSMIC requires users to register an account, as per their licensing strategy.<br>

* __How is the data formatted and released? Does it exist in some sort of standard file format?__<br>
The data is formatted as organized tables / data frames and released as text files. Most data files are either in csv or tsv format. They also have CDS sequences of all the genes in COSMIC as a FASTA file.<br>

* __What identifiers are associated with these annotations?__<br>
The principal identifier employed by COSMIC are HGNC symbols, though each gene entry page contains synonymous identifiers used by other databases, such as Ensemble Gene IDs, UniProt, NCBI Entrez, Atlas, UCSC, etc. These are also found as external links for each gene data page.<br>

## Referecene
1. Cosmic. (2022, November 29). COSMIC - catalogue of somatic mutations in cancer. COSMIC | Catalogue of Somatic Mutations in Cancer. Retrieved February 27, 2023, from https://cancer.sanger.ac.uk/cosmic <br> 
2. Tate, J. G., Bamford, S., Jubb, H. C., Sondka, Z., Beare, D. M., Bindal, N., Boutselakis, H., Cole, C. G., Creatore, C., Dawson, E., Fish, P., Harsha, B., Hathaway, C., Jupe, S. C., Kok, C. Y., Noble, K., Ponting, L., Ramshaw, C. C., Rye, C. E., … Forbes, S. A. (2018). Cosmic: The catalogue of somatic mutations in cancer. Nucleic Acids Research, 47(D1). https://doi.org/10.1093/nar/gky1015 