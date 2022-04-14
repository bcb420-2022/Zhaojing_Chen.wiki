# Network Visulization and Analysis

Six degrees of separation

* Everyone in the world is connected by at most six links--networks

* There are centers of networks that are more important than others, also exists in protein network

Why networks? why networks for biological data?

* Reduce complexity from lists of lists, more efficient than tables, greate for data inegration, and intutive visulization
* Represent relationships of biological molecules whether is. Physical, regulatory, genetic, functional interactions
* Useful for discovering relationships in large dataset, more efficient thatn table
* Visulize multiple data types together to discover interesting patterns. i.e. two type of protein: SARS and Human
* We can perform network analysis to find sub-metworks(densely connected protein complex, co-expressed, frequently mutated, clincial characteristics), or to find motifs ( interconnected network, path from one protein to another ) and central nodes 

SARS-CoV-protein network

* Reseaches investigate the SARS-CoV2 proteins interaction with human protein, if the SARS-CoV2 protein interact with a human protein that is causing negative effect, and there is drug target for that human protein, hopefully it can reduce the negative effect
* They also highligh Protein complex is large amount of protein coming together to perform a function i.e. ribosome , and biological process.
* Biological process has the idea that for the same disease, the genetic representation say protein of people having the disease might be different, however, those proteins might comes from the same pathway, if we can extrapolate from genes to pathways, maybe we can have mire disease representation that hit different part of the pathway, and is the abrrent pathway that causes the disease 
* The stenght of interaction can also be represented using the thickness of the lines

Application

* Detection of protein complexes
* Gene functino prediction, a noval gene associated with a pathway 
* Subnetwork based diagnosis - biomarker of subnetworks activated in disease
* Motif analysis - feedback loops over-represented 
* Network Alignment and comparison - analyze evolution of networks between differenc species to identify evoluionary relationships
* Pathway based gene association- commmon pathway in disease

Network Basics

###### define

* Nodes : entity , can be anything ( transcript, drug, microRNA, patients)
* Edge :  relationship, can be anything 

###### Analysis

* Topological properties : numbers of nodes and edges, node degree( hub), degree distribution, clustering coefficient
* Hubs and subnetworks
* Classify, cluster, diffuse and over-representation
* Stuctural of data

###### Visulization

###### Weakness

* There is no dynamics between pathways. i.e. difficult to represent a feedback loop
* Cannot handle kinetic modelling...
* Missing contect of genes, you can have genes found in different developmental stage 



