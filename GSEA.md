# GSEA

previously, I learned thresholded method (ORA), where I selected the genes with significant expression, whether up or town-regulated or together. Through easy use of web interface and gprofiler2 package, I was be able to perform pathway enrichment analysis. 

This method left out genes without a strong signals, they could be part of  a pathway where only one or two genes are drastically upregulated, and the rest of pathway is normally on but weak, and those weak signals together account for stronger signals.

###### General Intro

* GSEA is a non-thresholded method where it has the same pipline as ORA but take all of the signals

* GSEA was designed for microarray which assume a normally distributed data and uses a t test to calculated the rank
* GSEA walks down the list from the top down and from the bottom up. If you pathway contains both up and down regulated genes,you will lose the directional analysis ??

* GSEA  offers a pre-computed list, insteading of using their method to calculated the rank, you can give your rank using  $$ -\log10(\text{p\_value})*\text{sign}(\log \text{FC}) $$. The sign will put your gene at the top or bottom of the list. 19:00 ????????

###### Enrichment score calculation

* In the traditional microarray experiment, the microarray experimental  is designed with class A and class B .GSEA then calculated a ranked list of genes using the moderated T-test. For every signal geneset, GSEA walk down the ranked list, if it encounter a gene in you ranked list that is also appear in the geneset in question, your enrichment score will go up. Otherwise, you enrichemnt will go down. Any gene cause the enrichment is called a leading edge

##### P value calculation 

###### signal to noise variation

vertical shuffling 

* For microarry experiment, it uses phenotype permutation. It is assuming you have quite a few associated your data. It shuffles the label associated will your dataset and recalculate a ES for every single randomiztion of your datasets. It generates a distirbution of ES score when your data is not on its defined phenotype. Then it calculates how many times your current ES score is greater than the one you had.

###### geneset permutation

horizontal shuffling

* For RNA-seq data, since you are providing a ranked list, you don't want GSEA to calculate another ranked list for the randomized datasets. Instead of shuffling the label, it shuffles the genes associated with individual dataset, do a thousuand randomization and calculate ES score distribution 

###### Output

* The output is a bunch of files with indices, there are two phentype files, positive vs negative phenotype and  you can define what you phentype is. (control vs treatment)
* phentype files  will tell your what number of genes passed threshold with a FDR rate 25%.
* This high FDR rate was criticized but the purpose of GSEA is to find signals that we missed using only up or down regulated geneset. Once you have those genes, you then have to explore how those related to your question.

###### Genesets

* Some genesets are available for GSEA but some are good some are not.

###### Bader lab Gensets

* [Barber lab Geneset](http://download.baderlab.org/EM_Genesets/) calculated on a monthly basis, it grabs data from GO.... it has a lot more pathways ,more robust, and creates GMT file that GSEA has defined.

* there are genesets with IEA and without ( electronic annotation), start with no EIA, if no results, include EIA
* miR stat : post analysis, the information we use annotated our pathway.  Are those pathways specific for transcription factor? 

Journal entry 

Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

- [mesenchymal vs immuno rank file (Links to an external site.)](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- genesets from the [baderlab geneset (Links to an external site.)](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021 containing GO biological process, no IEA and pathways.
- maximum geneset size of 200
- minimum geneset size of 15
- gene set permutation

and answer the following questions in your journal:

1. Explain the reasons for using each of the above parameters.

* We use geneset size between 15 -200 because we want more specifc terms returned instead of general terms because GO is a hierarchy system
* We use gene set permutation becasue our dataset is RNA-seq, and so genes shuffleing would be more appropriate to randomize our dataset.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

   1. What is its pvalue, ES, NES and FDR associated with it.

   2. How many genes in its leading edge?
   3. What is the top gene associated with this geneset.

For Mesenchymal subtype :

* The top gene set returned is  ```HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION```
* pvalue, ES, NES and FDR associated with this gene set is 0.00, 0.86, 2.57, 0.00 respectively
* 144 genes are in its leading edge
* The top gene is FBN1

For Immunoreactive subtype

* The top gene set returned is  ```HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE```
* pvalue, ES, NES and FDR associated with this gene set is 0.00, -0.86, -2.98, 0.00 respectively
* 80 genes are in its leading edge
* The top gene is PROCR

###### Download database file using R 

```R
 data_dir <- paste0(getwd(), "/")
 gmt_url = "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"
 # list all the files on the server
 filenames = RCurl::getURL(gmt_url)
 tc = textConnection(filenames)
 contents = readLines(tc)
 close(tc)
 # get the gmt that has all the pathways and does not include terms inferred
 # from electronic annotations(IEA) start with gmt file that has pathways only
 rx = gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_no_GO_iea.*.)(.gmt)(?=\">)", contents,
              perl = TRUE)
 gmt_file = unlist(regmatches(contents, rx))
 dest_gmt_file <- file.path(data_dir, gmt_file)
 download.file(paste(gmt_url, gmt_file, sep = ""), destfile = dest_gmt_file)
```

