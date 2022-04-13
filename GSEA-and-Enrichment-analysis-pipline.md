# Enrichment analysis pipeline in R

#### GSEA in R

###### Load the required packages

* TryCatch consists of a try block followed by catch clauses to handle different exceptions. 
* Load `library("Curl")`
* Other required packages `BiocManager`,`ggplot2`,`RCy3`

```R
tryCatch(expr = { library("RCurl")}, 
         error = function(e) {  install.packages("RCurl")}, 
         finally = library("RCurl"))
```

######  Configurable Parameters

* You need to download a specific [GSEA jar]((http://software.broadinstitute.org/gsea/downloads.jsp)) to run GSEA from the command line

* R markdown can include one or more parameters whose values can be set when you render the report. 

* Specify the GSEA jar path, rank file path, working_directory, java_version,pval_thresh, fdr_thresh in the param 

```R
---
params:
  analysis_name: mda
  working_dir: A3
  rnk_file: rank_final.rnk
  run_gsea: yes
  gsea_jar: /Users/chenzhaojing/Downloads/GSEA_4.2.3/gsea-cli.sh
  gsea_directory: ''
  fdr_thresh: 0.01
  pval_thresh: 1
  java_version: 11
---
```

###### Download the latest pathway geneset file from [baderlab

(http://download.baderlab.org/EM_Genesets/current_release/)

* list all the files on the server

```R
gmt_url = "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"
#list all the files on the server
filenames = getURL(gmt_url)
tc = textConnection(filenames)
contents = readLines(tc)
close(tc)
```

* get the specific file using regular expression

```R
rx = gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_no_GO_iea.*.)(.gmt)(?=\">)",
  contents, perl = TRUE)
gmt_file = unlist(regmatches(contents, rx))
```

* specify the path to the gmt file that is to be downloaded

```R
dest_gmt_file <- file.path(working_dir,paste("Supplementary_Table3_",gmt_file,sep="") )

download.file(
    paste(gmt_url,gmt_file,sep=""),
    destfile=dest_gmt_file
)
```

###### Run GSEA 

* This can be useful, for example, when you want to analyze several datasets at once or analyze a large dataset, or a large number of gene sets, on a server or compute cluster. For more details see (here)[http://software.broadinstitute.org/gsea/doc/GSEAUserGuideTEXT.htm#_Running_GSEA_from]
* specify the command to run pre-ranked gsea with downloaded baderlab GMT file, 1000 permutation, no collapse,  size between 15 and 200, a random seed of 12345

```R
if(run_gsea && java_version == "11"){
  command <- paste("",gsea_jar,  "GSEAPreRanked -gmx", dest_gmt_file, "-rnk" ,file.path(working_dir,rnk_file), "-collapse false -nperm 1000 -scoring_scheme weighted -rpt_label ",analysis_name,"  -plot_top_x 20 -rnd_seed 12345  -set_max 200 -set_min 15 -zip_report false -out" ,working_dir, " > gsea_output.txt",sep=" ")
  system(command)
}
```

#### Cytoscape Automation

###### intro

* We can script Cytoscape using a variety of different methods to handle large-scale datasets.
* `view-> show automation panel` within Cytoscape manual allows us to open up the automation command panel, type `help` we will see all the command. This can be useful for debugging if something was wrong in another interface, you can always to this panel to check
* Talking to Cytoscape in R basically is writing command in R and R will connect to Cytoscape app to run 

###### CyREST

* an interface where you can talk to web servers through URL, you make Cytoscape sever and talking directly  by giving request
* `Help-> automation` has all the commands you can use through CyREST

###### RCy3

* R packages within Bioconductor where all the functions are written so you don't need to write command lines 
* Cytoscape must be opened to be able to send request to it through R

```R
   cytoscapePing ()
   cytoscapeVersionInfo ()
```

###### Create an enrichment map

* parameter set up 

```R
# threshold
pvalue_gsea_threshold <- params$pval_thresh
qvalue_gsea_threshold <- params$fdr_thresh
similarity_threshold <- "0.375"
similarity_metric = "COMBINED"
cur_model_name <- analysis_name
# path to GSEA result
gsea_results_path <- file.path(gsea_output_dir,"edb")
gsea_results_filename <- file.path(gsea_results_path,"results.edb")
# path the baderlab dataset used for GSEA 
gmt_gsea_file <- file.path(getwd(), dest_gmt_file)
# path to the rank file
gsea_ranks_file <- file.path(gsea_results_path,list.files(gsea_results_path,pattern=".rnk"))

```

* EM command line 

```R
current_network_name <- paste(cur_model_name,pvalue_gsea_threshold,qvalue_gsea_threshold,sep="_")

# EM command
em_command = paste('enrichmentmap build analysisType="gsea" gmtFile=',gmt_gsea_file,
                   'pvalue=',pvalue_gsea_threshold, 'qvalue=',qvalue_gsea_threshold,
                   'similaritycutoff=',similarity_threshold,
                   'coefficients=',similarity_metric,'ranksDataset1=', 
                   gsea_ranks_file,'enrichmentsDataset1=',gsea_results_filename, 
                   'filterByExpressions=false'
                   )

response <- commandsGET(em_command)

```

* I explored rest of the command in Cytoscape app using help command and they are a bit hard, so most of the command I try out was not listed here

```
CommandsHelp("help <command>")
```

