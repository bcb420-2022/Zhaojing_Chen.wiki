# ENRICHMENT MAp Using Cytoscape

#### Introduction

* you can search and load network by Ndex 
* Miscode: if an interaction is only found from a high-thoughput experiment is going to be lower than an interaction found from 10 publication
* load different types of network, one of which is the traditional informative netword diagram, you can take this network and overlay you expression data to see how your protein are changing in this given pathway
* SBML BioPAX : computaion file for pathway that can be edited in certain programs 
* This connects to our pathway analysis

we define a node as a geneset of pathway, the geneset are connected by the number of genes they have in common. There is a lot of redundecy in the pathway information, a lot of pathways are similar and  have the same genes with slightly different result, we want to find the underlying theme of network

#### Basic manupulation of Cytoscape

* Cytoscape app that translate enrichment results into networks where nodes are gene sets and the connection between then are the genes that the sets have in common

* Generic results : you can take the enrichment results from any algorithm with a certain format as long as there is genesets with list of associated genes, p,q values associated with the geneset 

* Node : Geneset/pathway

* Edge : similarity between two pathways

###### Similarity coefficient: threshold for significance

* Jaccard coefficient - Intersection / Union -> percentage of common genes
* Overlap - Intersection / Minimum
* Combination - (Jaccard + Overlap) / 2

* Default for enrichment map is combination that sets for 0.375 and jaccard default is 0.25, overlap is 0.5

Side bar: more dense or more spars 12:22 

more related the two geneset, more edges there are, the larger the cluster

###### Entichment Map control panel

* Mapping : define a rule and take an attribute associated with the network and map onto a visual property on you networf

* By pass : for a given selection of nodes, ingnore the default and mapping and map like this( I wants these node to be trangle and red)

* Size by default map to the size of geneset, you can map FDR value to size, highlighting sets that are important 

* color of the node correspond to phenotype or p-value( positive or negatively regualted )

* lable is the geneset description 

* thickness of the edge is the overlap statistics 

* Leading Edge :  in the edge table, highlighted, genes within the enrichment that come before reaches the maxiumn Enrichment, any genes contributed to this enrichment are called leading edge, specific to each genesets 20:00





# expand the pathway details on individual geneset of interest

#### Introduction

In the traditional enrichment map, each node is a gene set, if we visualize using a pathway, there is intricate information about the flow of signals, it is a network behind genesets, how these genes are connected, the trajectory of  these genes, and  maybe how those genes are involved in the mechanism of the disease you are looking at

Depending on the geneset source, there are different ways to visualize the network and is a way to reduce redundancy, a lot of the annotated datasets have different ways to represent the same information

There is the Reactome app in Cytoscape, but it does not offer a way to search using identifier, we can go to the Reactome website and looks for navigation, not really integrate well with Cytoscape 

#### wikipathway

* scientist can come and annotate their own pathway  within Cytoscape, using files, import, data from a public database to first load the pathway or network they want to annotate on 

* SEARCH public databse and select wikipathway to  import as network without the flow or pathway with flow, location, how signal from outside of side into the inside 

* you can put in expression value, log fold change rank file, shows both the direction and strength up or down regulated genes by loading table 

* load pathway, and put rnak file to see where in the pathways genes are up or down regualted of which gene, and how that affect the signal using the style panel -> fill -> select your rank columns

* In A3, problems, I initially select the ROBO signaling, it is the geneset that connects to a lots of different geneset but when I load my rank file, few genes show expression. I noticed this pathway is a nested pathway, there are many more genes listed below not in the pathway and I export the pathway node table and compare to my gene symbol in my rank file. I had to remove the trailing space to have more matches. Nevertheless, I switch to another genesets for post analysis.