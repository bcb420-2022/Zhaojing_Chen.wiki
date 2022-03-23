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
