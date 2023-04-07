##  Objective
* Download and install [Docker](https://www.docker.com/products/docker-desktop)
* Create a Docker image built from the BCB420 base image.
* Add the additional `DESeq2` and `pheatmap` packages.
* Create a container with your Docker image
* Use the container to do tasks in R.
## Duration
**Time estimate**: 2h; **taken**: 2h <br>
**Date Started**: 2023-01-20; **completed**: 2023-01-20
## Procedure
* Install Docker (finished on 2023-01-13)<br>
* Read [Docker for beginners](https://docker-curriculum.com)
* `mkdir Users/phoebelin/Desktop/bcb420`
* `cd Users/phoebelin/Desktop/bcb420`
* Create a Docker image built from the BCB420 base image.
  * touch Dockerfile
```
FROM risserlin/bcb420-base-image:winter2023

# Install DESeq2 from Bioconductor
RUN R -e "BiocManager::install('DESeq2')"

# Install pheatmap from CRAN
RUN install2.r \
    -d TRUE \
    -r 'https://cran.rstudio.com' \
    pheatmap
```
* Build the container with:
  * `docker build '/phoebelin/Docker'`


## Conclusion and Outlook 
* Docker can help create a consistent environment

## Reference
1. Docker. (2023). Get started. https://docs.docker.com/get-started/
2. Steipe, B., & Isserlin, R. (2022) Chapter 2 Installing R and RStudio https://bcb420-2023.github.io/R_basics/r-install.html#r_docker
3. Srivastav, P. A Docker tutorial for Beginners. A Docker Tutorial for Beginners. Retrieved January 20, 2023, from https://docker-curriculum.com/ 


[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
