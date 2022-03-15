# Gene List Enrichment Analysis 

* Gene list of up and down regulated gene names
* Gene sets or pathway come from annotation database but some allow you to add your own, then you know each where your annotaion data is from and how recently is updated 
* looking for gene sets are overrepresented in a pathway or processes and associated it with a p vlaue so you know how strong the connectino is between the pathway and you set of genes 
* we have the gene list and the background which contains all the genes we discovered in our experiments, then we add annotaion databse the defines pathways and we want to know how many of the genes in my gene list fall into a particular pathway ? Is it significantly more than we would have expected ?
* e.g. If this pathway has 10 genes, 8 of which are in my gene list, what are the chances of finding those 8 genes given all this expression data  --- Fisher exact

###### Fisher's  exact Test

* Null hypothesis : my gene list is a random sample from the background
* Alternative hypothesis : more genes related to this pathway than expected in my list\
* What are the chances of seeing this gene set in your up reguated list ? If the chance of seeing this gene set is really low base on your background and you gene list contains them all, this gene set must be upreguated 
* If the background contains all red genes, and the pathway contains all black genes, the chance containing all balck gene from a random gene list is very low. If out gene list has all the  balck genes, then it associated with a very strong p- value 

#### gprofiler2 

* [**gprofiler2** ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7859841/#ref-8) is a collection of wrapper functions in R that simplify sending POST requests to the g:Profiler REST API using the RCurl package
* <code>gost </code>  is one of the four main API wrapper and is used for functional enrichment analysis
* The required inputs for this function are a vector of gene identifiers, query, and the name of the corresponding organism

```R
# keep only the significant genes
results_sig = subset(results, padj < 0.05)
# get the significant up-regulated genes
up = subset(results_sig, log2FoldChange > 0)
# get the significant down-regulated genes
down = subset(results_sig, log2FoldChange < 0)

```

###### Annotation database

*  Have database includes GO, KEGG etc. and you can upload your own un a Gene Matrix Transposed file format, defualt is use all annotation database for enrichment analysis 
*  For cases where the list of interesting genes can be ranked by some biologically meaningful measure, such as P-value or fold change in differential analysis, g:Profiler provides an ordered query option that takes the ranking into account when performing enrichment tests. The testing is then performed iteratively, starting from the first gene and sequentially adding genes one by one. For every term, the smallest enrichment P-value is reported along with the corresponding gene list size

```R
up_ordered = up[order(up$log2FoldChange, decreasing = TRUE),]
# ordered enrichment analysis
gp_up_ordered = gost(row.names(up_ordered), organism = "hsapiens",
		        ordered_query = TRUE)
head(gp_up_ordered$result, 8)

```

###### Visulization

* Manhattan plot, x axis shows the annotation database used, y axis shows the entichment p-vlaues on -log10 scale
* Each circle on this plot corresponds to a single term. The circles are colored according to the annotation source and size-scaled according to the total number of genes annotated to the corresponding term
* The locations on the x-axis are always fixed and ordered in a way that the terms from the same GO subtree are located closer to each other. This helps to highlight different enriched GO sub-branches as they form peaks in the Manhattan plot and makes plots from different queries easily comparable.
* For the same reason, by default the values on the y-axis are capped to a maximum value of 16 that corresponds to P-value less than 10 −16 . The same default threshold is also used in the statistical tests in R. This selection can be switched off to show the P-values in a wider scale range.
* As a unique feature, compared to other similar packages, the parameter interactive enables to switch between interactive plotly graph for browsing or static ggplot graph for saving as an image file. The parameter capped enables to turn off the upper limit of y-axis.

###### Grpofiler web server 

* Any organism in ensembl you can find in gprofiler
* paste the up or down regulated gene list in the query box
* Order query : runs multiple FIsher's exact by slowing increasing you list, it will show you where in your gene list selection you get the highest p value 
* There are multiple pathways so I will use BH, which is less strigenent than bonferrion 
* All result shows you all the result not just those pass significance
* Data sources for initial pathway I use GO, no electronic GO( low quality), for the first analysis, I want to use things that are has high quality , Reactome, Wikipathway
* Sometimes you gene name are mapped to multiple Ensembl is, often they are the same, you can go through manually, or you can select tge ensembl ID with the most GO annotation 
* Detailed results : filter based on gene set size, no allowed, there are pathways that have same amount of genes and of different value of annotation
* GO is a herichey, is uppropogated. a gene with a specifc annotaion appear in the parent of this gene so you will get enrichment. But some of the terms are really large e.g. biological process. 
* Filter you result to get specific processes Term size set to 200