Estimated time : ~40h

Actual time : ~45h

I initially run GSEA using the local desktop version, but later switch to use R to run GSEA, notes for running GSEA both ways are documented below. I also use the Cytoscape short manual to run Cytoscape and Enrichment pipline to run both command line in R and within in Cytoscape to perform enrichment analysis and post analysis

[[GSEA notes]]

[[GSEA and Enrichment analysis pipline]]

[[Cytoscape Short manual]]

[[Post analysis and Dark matters]]

* In post analysis, I initially select the ROBO signaling, it is the geneset that connects to a lots of different geneset but when I load my rank file, few genes show expression. I noticed this pathway is a nested pathway, there are many more genes listed below not in the pathway and I export the pathway node table and compare to my gene symbol in my rank file. I had to remove the trailing space to have more matches. Nevertheless, I switch to another genesets for post analysis.