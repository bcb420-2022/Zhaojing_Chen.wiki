#  post analysis

###### Introduction

* Adding additional genesets that weren't there when we did the enrichment analysis, these sets are more specialized. you can create your own geneset to see where they are in your map

* A list of genes that you are interested in mapping to you analysis; examples : drug : drug bank, any drug target your pathway, regulators: anything can regulate  you genes , want to see you TF or mirna of interest, which part of you entichment analysis it affects, disease gene signatures :MsigDB

* You can add the note after the network has created , using the by pass column
* Edge represents significant overlaps thick p values< 0.05, thin 0.05 and 02
* In the enrchment map control panel, add significant gene sets

###### Exploratory analysis

Take all of the drug bank,compute all the edges and see which. one has the best fit for dug you may just need one good targets, wherease more targets for mitna may bemore suppression , specify any gmt file that has a gmtfile, compute a statistic that overlap is ,Specify the database of interest, Human phenotype database

###### Known signature analysis

Downloaded human phentotype database from Barbara genest  and grabbed for breast 12:00

###### tests for significant gene sets

Mann Whitney ranked tests,if you have a mirna , decrease expression of target, if you have a Myrna you think is a upreguted you want to run a less test becasue you want target to overlap with the lower part of you list while drug target on the top ,if there is only one target exist ont he top , it might not have a significant p value 

hypergeometric significant overlap size :number of overlapped genes 

percentage of overlapped genes

# Dark matter

###### Intro 

* genes might not be covered at all in our enrichment map analysis might be as important as those are 

* We start with Gene sets that are filtered out because they are too large or too small, and then we created our enrichment genesets using GSEA, followed by significant enrichment 
* Dark matter can be those genesets that are not part of the significant results or genesets with no annotation

###### Steps to find Dark matter

###### all file needed

* Load the gmt file
* Capture the geneset name in a notebook so that it is not messy
* associate geneset.names to genesets so my genesets are in one list

```r
gmt_file <- file.path(getwd(),"A3",
"Supplementary_Table3_Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt") 
capture.output(genesets<-
GSA.read.gmt(gmt_file),file="gsa_load.out") 
names(genesets$genesets) <- genesets$geneset.name
```

* load rank file and expression file?
* load GSEA results file, specifically the na_pos and na_neg tsp results start with sea-report
* check if there is more than one gsea directory
* Get all the genes in the enrichment results from the gmt file using the geneset name of our enrichment results
* Get all significant genes by seting up a threshold
* get all the genes in the universe gmt file













