

# G:Profiler

Use this list of genes:[genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:

- Data sources : Reactome, Go biologoical process, and Wiki pathways
- Multiple hypothesis testing - Benjamini hochberg



My Steps

* copy and paste the gene in the genelist in the search box, adjust the options as above and I also selected No elelctronic GO, and then  run query
* Select Ensembl id aithe the most Go annotation 
* link to the result page https://biit.cs.ut.ee/gplink/l/OyZ0eGVJRQ



**Answer the questions below:**

1. What is the top term returned in each data source?

For a term size between 1 to 10000

* GO:BP  returns immune system process
* REAC returns Immune System
* WP returns Allograft Rejection 

![Enrichment result for terms between 2 and 10000.](https://github.com/bcb420-2022/Zhaojing_Chen/blob/main/top3_2_10000.png){width=20%}

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

For a term size between 1 to 10000

* GO:BP  immune system process returned 2020 genes
* REAC Immune System returned 2041 genes
* WP Allograft Rejection returned 88 genes

3. How many genes from our query are found in the above genesets?

* GO:BP  found  252 genes in  our query that are also found in  immune system process
* REAC  found 221 genes in  our query that are also found Immune System
* WP found 32 genes in  our query that are also found  Allograft Rejection 

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

* Yes, the gensets returned are more specific
* GO:BP  returns positive regulation of leukocyte cell-cell adhesion
* REAC returns Immunoregulatory interactions between a Lymphoid 
* WP did not change, it returns Allograft Rejection 

![{width=50%}](https://github.com/bcb420-2022/Zhaojing_Chen/blob/main/top3_5_200.png)

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

* There are  four subtypes of Ovarian center introduced in Lec 6. They are  Immuno, Mesenchymal, Proliferative and differential. Judging by the top terms, it is immuno

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

6. 

```R
file <-read.delim("all2_10000.txt", header = TRUE, sep = "\t")
class(file$Genes)
file_top3<-file[which(file$Description %in% c("immune system process", "Immune System","Allograft Rejection")),]
top_compar <-file[grep("TFEC",file$Genes),]
```

* Since I used the file containing term between 2-10000, there are a total of 23 terms returned. Ranking by p_value, the top three terms are response to stimulus, response to stress, and cellular response to stimulus

###### Practice adding photos in rmarkdown

```R
![caption.](file path)
# set working direction to folder that has the file
![Enrichment analysis result for term size between 2-10000.](top3_2_10000.png)

```

