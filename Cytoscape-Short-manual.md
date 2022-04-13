# ENRICHMENT MAp Using Cytoscape



* youcan search and load netowrk by Ndex 
* Miscode: if an interaction is only found from a high-thoughput experiment is going to be lower than an interaction found from 10 publication
* load different type of network, one of which is the traditional informative netword diagram, you can take this network and overlay you expression data to see how your protein are changing in this given pathway
* connect to our pathway analysis

we define a node as a geneset of pathway, the geneset are connected by the number of genes they have in common. There is a lot of redundecy in the pathway information, a lot of pathways are similar and  have the same genes with slightly different result, we want to find the underlying theme of network

##### Basic manupulation of cytoscape

* cytoscape app that translate enrichment results into networks where nodes are gene sets and the connection between then are the genes that the sets have in common

* Generic results : you can take the enrichment results from any algorithm with a certain format as long as there is genesets with list of associated genes, p,q values associated with the geneset 

* Node : Geneset/pathway

* Edge : similarity between two pathways

###### Similarity coefficient

* Jaccard coefficient - Intersection / Union -> percentage of common genes
* Overlap - Intersection / Minimum
* Combination - (Jaccard + Overlap) / 2

Default for enrichment map is combination that sets for 0.375 and jaccard default is 0.25, overlap is 0.5

Side bar: more dense or more spars 12:22 

more related the two geneset, more edges there are, the larger the cluster

###### Entichment Map control panel

Mapping : define a rule and take an attribute associated with the network and map onto a visual property on you networf

By pass : for a given selection of nodes, ingnore the default and mapping and map like this( I wants these node to be trangle and red)

Size by default map to the size of geneset, you can map FDR value to size, highlighting sets that are important 

color of the node correspond to phenotype or p-value( positive or negatively regualted )

lable is the geneset description 

thickness of the edge is the overlap staistics 

Leading Edge : highlighted, genes within the enrichment that come before reaches the maxiumn Enrichment, any genes contributed to this enrichment are called leading edge, specific to each genesets 20:00

SBML BioPAX : computaion file for pathway that can be edited in certain programs 



# expand the pathway details on individual geneset of interest

each node is a gene set , if it is a pathway, there is intricate information about the flow of signals, a network behind it , how these genes are connected, trajectory these genes are going to take and maybe involve in the mechanism of the disease you are looking at

Depends on the geneset source, there are different way to visulize the network and is a way to educe redundancy, a lots of the datasets have different ways to represent the same information

Reactome app in Cytoscape , there is no way to search for identifier, go to reacotme website and looks for navigation, not really integrate well with Cytoscape 

#### wikipathway

scientist can come and annotate their own pathway  within Cytoscape, using file, import, data from pubilc database

SEARCH public databse and select wikipathway to  import as network without the flow or pathway with flow, location, how signal from outside of side into the inside 

you can put in expression value, log fold change rank file, shows both the direction and strength up or down regulated 

load pathway, and put rnak file to see where in the pathways genes are up or down regualted of which gene, and how that affect the signal