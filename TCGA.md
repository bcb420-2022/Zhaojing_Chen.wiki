# The Cancer Genome Atlas

###### General Intro

* TCGA contains cancer sample data in RNA-seq, Microarray, mircro RNA, CNV... . However. most of them do not have a control to compare to
* It is very well packaged and tells you all the information about the datasets you downloaded 
* You are getting TCGA data from GDC : genome database common 
* There is a docker image you can pull, you can just opne the docker and it has all the data 
* Parmamertize the clinical data, Map and update your gene 

#### Verhaak et al.

This is a microarray data that defines 4 different subtype of the ovarian cancer cohort from TCGA, 

###### Getting and loading the data from GEC

* Filter the data you want by category, type, experimental strategy, and workflow, it will also tells you the mapped genome used in RNA-seq

```R
query<- GDCquery(project = "TCGA-OV",                    data.category = "Transcriptome Profiling",                    data.type = "Gene Expression Quantification",                    experimental.strategy = "RNA-Seq",workflow.type = "HTSeq - Counts" ,                    legacy = FALSE)
```

* Download the data and save in a  R object so that it will not redownload next time 

```R
GDCdownload(query)
OVRnaseqSE <- GDCprepare(query)
rnaseq <- assay(OVRnaseqSE)
```

* Tcga has name with  "- ", when loaded into R, R   will change "-"  to  ".". For consistence, we changed all "-" to "."

```R
rnaseq <- rnaseq[which(!duplicated(rownames(rnaseq))),]
rnaseqPatients <- cbind(colnames(rnaseq), gsub('\\.','-',substring(colnames(rnaseq),1,12)))
```

* Read the table from the Verhak paper. The table contains classifcation of cancer subtypes and I wanted to know how many of the sample classification in the Verhaak paper are in my TCGA pulled data.