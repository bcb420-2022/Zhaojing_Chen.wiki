
[[GSEA notes]]

# Journal entry 

Estimated Time : 2h

Actual Time : 3h

Obstacles : couldn't find database file initially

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
