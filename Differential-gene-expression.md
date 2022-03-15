# Differential Expression

* Estimated time taken : I actually do not know how long it will takes me to finish
* Time taken ~ 40h 

Notes : pay attention to details 

###### Summary of previous work 

* In the last assignment, I was working with gene expression data  pulling from Geo with id GSE152201. This dataset describes the experiment done for two breast cancer cell lines; HCC70 and MDA. HCC70 is a basal cell line while MDA is a meschemyal cell line. Each cell line was treated with a control(ETOH), and a treatment(DEX) with three replicates each. DEX is a inducer of GR, the experiment is trying to find out what genes are upreguated by this inducer. Complemented by other experiments, they ulitmately wanted to show that GR coordinates with STAT3 to active gene expression signature for basal-like triple-negative breast cancer. For this dataset, I filtered the gene that has count per million less than 3 for each cell line, normalizing by treatment using EdgeR. I also mapped the ensembl gene id to HGNC symbol using Biomart and merged the  HGNC symbol that was originally existed in my dataset to the unmapped HGNC symbol. I filtered the genes with duplicated ensembl id and the final coverage was 

* Since this data contains two cell lines, I am just going to perform one differential expression for the MDA cell line 

###### Load the data

* I created a data folder to put my normalized count data, thinking of an way to put all my other data for this project into the data folder

```R
normalized_count_data <- read.table(file=file.path(getwd(),"data",
                        "GSE152201_finalized_normalized_counts_2022.txt"),
                         header = TRUE,sep = "\t", stringsAsFactors = FALSE, )     
```


####  Heat Map

* Creat data graph that translates  R expression value  into a colour scale over many samples and
  measurements.
* Has multiple additional methods that we can use to restructure the format to highlight
  themes in the data.
* Depending on the type of cluster we are doing we can have dedol graphs that go on x and y axies and can show us how different sample/ genes cluster together

###### Setting up a heatmap matrix

* Subset a heatmap matrix (data frame)  with only the normalized columns

* Associated the Ensembl id to the row name ( There is a warning of non-unique name I have to get rid of  ✔︎ )
* Associated the colnames to this matrix ( why ?, there is already colname)

###### Setting up the color gradient

* Use <code> colorRamp2() </code> to assign colors for positive and negative expression values

* if all  my expression value is positive,use a two scale white red color
* if all my expression value ranges from negative to  positive, ise a three scale color

```R
if(min(heatmap_matrix) == 0){
	heatmap_col = colorRamp2(c( 0,max(heatmap_matrix)),
                           c("white", "red")) 
  } else {
  heatmap_col = colorRamp2(c(min(heatmap_matrix), 0,
                             max(heatmap_matrix)),
                           c("blue", "white", "red"))
  }
```

###### Creating the first heatmap

* Given the heat map matrix, sepecify that I want the row dendrograph ( how the genes clustered) , and column dendrograph( how the sample clustered), and put in my coloring gradient, and show my column (sample) name		

```cassandra
current_heatmap <- Heatmap(as.matrix(heatmap_matrix), 
											show_row_dend = TRUE, show_column_dend = TRUE, 																	col=heatmap_col, show_column_names = TRUE,
                      show_row_names = FALSE, show_heatmap_legend = TRUE)
```

* I first got an error saying uable to load the heatmap which was solaved by installing [XQuartz](XQuartz **allows cross-platform applications using X11 for the GUI to run on macOS**, many of which are not specifically designed for macOS. This includes numerous scientific and academic software projects.) 
* I then got an empty heatmap , it could be there is one super string signals that eliminate all other signals 
* I scale the matrix , row normalized each gene using <code> scale() </code> to  calculate the z score of each gene ( a bit confused) Na apperars so likely there is a row of Na . This is becasue I kept 0 counts gene if that gene also apper in the other cell line 
* I creat a missing list for to save those  0 count genes for future and then remove it from my data
* This z score normalization put all genes in the same range , mean = 0, varaince = 1 sd ,so that they are comparable, just like column normalization, we want unit of each feature to be 1 sd instead of one feature is in the unit of 1000 another one is in the unit of 1000000
* Traditionally, people did experiment on single gene or an handful of genes, we can look up gene specific expression data other ppl did in the experiment if you data is examining gene specific expression , but remember  hgnc symbol is the formal name not ensemble id, my data does not compare between two different genes so I would not be needing this step 



######  Grouping

* Group the control and treatment samples,so  later on in the heatmap, we can cluster genes according to samples and force my column to stay in cluster acoording to which sample they are ETOH or DEX

  

###### T test 

* Since DEX stimulate the expression of GR, I can  look at specific gene expression of GR from ETOH and DEX group, and  compare them using a T test
* To do this,I find the row index of my gene of interest, GR(NR3C1). Then I find the column indexs containing ETOH or DEX. Filtering the data according to row index and column indexs to get gene and sample specific expression
* Transpose the subdata and run a T test on the two sample specific GR gene expression 

```R
etoh_samples <- grep(colnames(normalized_count_data), pattern ="ETOH") 
dex_samples <- grep(colnames(normalized_count_data), pattern ="DEX")

gr_gene_of_interest <- which( normalized_count_data$hgnc_symbol == "NR3C1")

gr_etoh_samples <-t(normalized_count_data[gr_gene_of_interest,etoh_samples]) 
colnames(gr_etoh_samples) <-c("etoh_samples") 
gr_dex_samples <-t(normalized_count_data[gr_gene_of_interest,dex_samples]) 
colnames(gr_dex_samples) <-c("dex_samples") 

t.test(x=t(gr_etoh_samples),y=t(gr_dex_samples))

```

* The result is not significant, it could be that I have not yet account for other factors such as replicates 

  

### Limma 

* Account for the variability that not resulted from gene expression variation
* Using linear model to define differential expression, trying to describe the data by generalzieing what the data look like( fitting a line)
* Given a linear model, it uses empirical bays to calculate for each gene whether or not it is differentiate expressed 

###### PCA

* Visualize the data in 2 components, get a sense of how you data seperate 

```R
limma::plotMDS(heatmap_matrix, col =c(rep("black",3), rep("red",3)) )
```

* Good seperation between control and treatment but I notice there is one ETOH replicate that is really far from rest of ETOH samples, maybe there is some variation I have not yet account for 

###### ?Define the Group

* Account for the variability in the replicate, I want to encode this infromation in my  model
* I split the colnames to have the informaiton about the treatment and replicates and cell line ???

######  Multiple Testing Correction

*  As the number of tests performed increases the liklihood that a positive results will occur simply by chance increases.
*  We need to control for this Multiple hypothesis testing will come up for differential expression, pathways analysis and for any analysis where there are multiple tests being performed Control for family-wise error rate or for false discovery rate
*  There are a range of different methods to correct for this: Bonferonni, Benjamni - hochberg, and  Benjamini - Yekutieli

###### Simple Model

* I want to creat a simple model no accounting any variability except for treatment 
* I creat a design matrix, which is the same thing as specifying the model I want to use to fit the data
* Associate Ensembl gene id as the row names of my expression matrix, colnames as colnames 
* Transform my data into an container for high-thoughput assay 
* Fit the model for each gene using the design matrix 

```react
model_design <- model.matrix(~ samples$treatments )
expressionMatrix <- as.matrix(normalized_count_data[,3:8])
rownames(expressionMatrix)<-normalized_count_data$ensembl_gene_id
colnames(expressionMatrix) <- colnames(normalized_count_data)[3:8]
minimalSet <- ExpressionSet(assayData=expressionMatrix)
fit <- lmFit(minimalSet, model_design)
```

* Apply empirical bays to calculate for each gene whether or not it is differentiate expressed, Trend = TRUE specify the model in limma is optimal for RNA-seq
* Recieve one wrning Warning: Zero sample variances detected, have been offset away from zero
* The difference between EdgeR and Limma is that in EdgeR, you have to specify the model 
* Ajust for multiple hypothesis testing using BH 
* Merge HGNC symbol by ensembl id, the row name of my expression matrx and order accoring to P value 
* Look at how many genes pass threshold, GR did not pass

```react
fit2 <- eBayes(fit,trend=TRUE)
topfit <- topTable(fit2,coef=ncol(model_design),
                   adjust.method = "BH",number = nrow(expressionMatrix))
output_hits <- merge(normalized_count_data[,1:2],topfit,
                     by.y=0,by.x=1,all.y=TRUE)
output_hits <- output_hits[order(output_hits$P.Value),]
length(which(output_hits$P.Value < 0.05)) 
length(which(output_hits$adj.P.Val < 0.05)) 
gr<-output_hits[which(output_hits$hgnc_symbol== "NR3C1"),
```

* logFC : difference in logfold change betwee the two samples

###### Complex Model

* Take into account there are different replicate in our design matrix
* Result worse than the simple model, gonna stick with the sample model and specific to want all result instead of the top hits. This is important when we do pathway analysis because we are not limit our analysis on the top hits, those genes with different expression might find be in similar pathway 
* Group my data based on treatment and control, will there be a more clear signal, do not want cluster columns, want the heatmap to structure what I have given it



#### Volcano Plot

*  Use volcano plot to visulized genes that are significant and upregulated, significant and down-regulated, and insignificant.
*  Creat a new column name differentiated expression to store information about genes that are up, down and no change

####  Threshold List

* Creat three files, a file store all gene name for upregulated genes, a file store all gene name for downregulated genes, a rank file. 
* This is because a given pathway might not have genes going up and down, they might in conjunction all going up 
* A rank file stores all of the genes from top to bottom irresective whether or not they are significant. It going to have a gene name and a rank, the rank is related to whehter or not gene is significant or not and is up or down 
* To calculate rank, -log(p-value) represents the significance of the p-vlaue and multiple by the sign of foldchange . The smaller the p-value, the larger its - log, if it is upreguated it would be positive 

```R
upregulated_genes <- output_hits$hgnc_symbol[which(output_hits$adj.P.Val < 0.05              &output_hits$logFC > 0)] 
downregulated_genes <- output_hits$hgnc_symbol[which(output_hits$adj.P.Val < 0.05&output_hits$logFC < 0)] 
output_hits[,"rank"] <- -log10(output_hits$adj.P.Val)*sign(output_hits$logFC)
output_hits<-output_hits[order(output_hits$rank),]
write.table(x=upregulated_genes,file=file.path("data","mda_upregulated_genes.txt"),sep = "\t",row.names = FALSE,col.names = FALSE,quote = FALSE)
write.table(x=downregulated_genes,file=file.path("data","mda_downregulated_genes.txt"),sep = "\t",row.names = FALSE,col.names = FALSE,quote = FALSE)
write.table(x=output_hits[,c("hgnc_symbol","rank")],file=file.path("data","rank.txt"),sep = "\t",row.names = FALSE,col.names = FALSE,quote = FALSE)
```



##### Why Threshold ? Why not start with the whole list ?

* need a place to start, the whole list is a lot, strongest signal might be best place to start
* Threshold list ask the question - Are there any genes sets or pathways that are overrepresented and underrepresented in my list 
* It use ststics like fisher exact test, hypergeometric test to assess this
* No good for reproducibility because you genelist change evertime you change the threshold

##### Non-thresholded list 

* Ask the question - Are there any gene sets of pathway that are ranked surprisingly high or low in my ranked list 
* you can have only one strong signal in the pathway and the rest is weak, but taken together they might be strong pathway
* It uses statistics like KS test, linear models











adds an annotation a row on top make all positive cell green all the negative yellow

EdgeR have more models 

Analysis package designed for the processing of RNASeq data. Interestingly, the Limma guide direct users to use edgeR up to the point of calculating differential expression. And limma and edgeR are all written by the same people though... There are many different models available in edgeR that can be used for differential expression.
exactTest - used for models that only have one factor
Quasi liklihood - used for more complicated models and is highly recommended -> fitting a generalized linear model 
for bulk RNASeq experiments. (glmQLFTest)
liklihood ratio test - can be useful for some experiments with limit number of
samples or single sample RNA Seq.. (glmLRTest)



