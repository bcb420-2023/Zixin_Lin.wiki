
<img width="799" alt="Screenshot 2023-01-24 at 15 41 06" src="https://user-images.githubusercontent.com/105260932/214406111-6e4e987c-0384-42be-9bf4-486dc684102b.png">

1. Write an R expression that returns all gene names from myIDs that begin with a number
`myIDs$name[grep(myIDs$name, pattern = “^[0-9]”]`

2. Write an R expression that returns all gene names from myIDs for which both UniProt ID and RefSeq ID are available. Ensure the uID and refID is not NA.<br>
`myIDs$name[which(!is.na(myIDs$uID & !is.na(myIDs$refID))]`

3. Write an R expression that returns all gene names which have expression greater than 20 in at least one condition.<br>
`myIDs$name[which(myIDs$ctrl > 20 | myIDs$stim > 20]`

4. Write an R expression that adds a column of expression changes as log-ratio values to myIDs.<br>
`myIDs$log_ratio <- log2(myIDs$stim/myIDs$ctrl)`

***

5. You type install.packages("stringr") into the RStudio console, since you want to use the str_pad() function. But when you then type str_pad("DIVMTQSPSS", 15), you get the error: Error in str_pad("DIVMTQSPSS", 15) : could not find function "str_pad". What happened, how do you fix this?<br>
`library(stringr)` OR
`stringr::str_pad("DIVMTQSPSS", 15)`

6. Given:

seq <- "mssyfvnsfcgrypngpdyqlhnygdhssvseqfrdsasmhsgrygygyngmdlsvgrsg"

What is one way this string representation of a sequence can be split into a vector of single characters?

`unlist(strsplit(seq,split=””))`OR
`strsplit(seq, “”)[[1]]` OR
`unlist(strsplit(seq, “”))`

***

<img width="542" alt="Screenshot 2023-01-24 at 15 43 11" src="https://user-images.githubusercontent.com/105260932/214406930-38cc8d3f-f1e4-4805-bd21-0a902360e08d.png">

7. Write a command that retrieves all distinct species in tf. <br>
`unique(tf$species)`

8. Write a command to return all names of proteins shorter than 2,000 residues.<br>
`tf$name[which(tf$seqLen < 2000)]`

9. Write a command to return the number of proteins longer than "Hoxa5".<br>
`length(which(tf$seqLen > tf$seqLen[which(tf$name == “Hoxa5”)])]`

***

10. Given:
 x <- 6:1
For each of the below check true for the R commands that give the result 3.5. <br>
ALL

11. What does this piece of code set mySeq to?<br>

mySeq <- "ABC_12"
mySeq <- gsub("[^a-zA-Z]", "", mySeq)

It will substitute any non character with nothing
ABC

12. Check all true statements about using R <br>
  * To execute a single line from an R script , the best way is to copy/paste it into the console pane. F <br>
  * RStudio loads help files into your Web browser. F <br>
  * Packages have to be loaded via the "Install packages ..." function under the Tools menu. F
  * To customize R Studio, place commands in a script called .Rstudio in your home directory. F
  * It's much preferred to work with RStudio's history tab and not to constantly have to edit script files. F

13. Describe an abstraction to represent protein – protein interactions. <br>
One can abstract protein-protein interactions as a network, where the nodes are proteins and the edges are interactions 

14. Given the R code:
x <- matrix(c(0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89), ncol = 3, 4)
... what is the ouput of: 

x[ , 2] the second column
[1] 3 5 8 13

x[1, 2]
3

x[ncol(x), nrow(x)]
Error in x[ncol(x), nrow(x)] : subscript out of bounds

x[nrow(x), ncol(x)]
89

x[as.integer(TRUE), TRUE] 
as.integer(TRUE)=1, the second TRUE means everything in row 1
[1] 0 3 21


Name the different types of identifiers that can be associated with a protein?
  HGNC 
  MGI 
  ensembl 
  Hugo Gene ID 
  refseq, example NP_001138811, NM_001145339 or XP_006719462
  uniprot, example Q00987
  gene bank identifier
We often encounter the idiom x <- unlist(strsplit(mySeq, "")). Why does strsplit() need unlist? Couldn’t it just return a vector?

