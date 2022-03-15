# Rmarkdown Tip

###### Table of Contents

```basic
---
title : ""
output: 
	html_document:
	toc: true
	toc_depth: 2 # only include those with ##
---
```



###### Code chunk Specifications

* Chunk option apply globally 

```basic
knitr::opts_chunk$set(
  comment = "#>", echo = FALSE, fig.width = 6
```

* `echo=FALSE  `  or `results = FALSE ` hide text output 
  `fig.show = 'hide' `hide plot
* Tidy your code using `tidy=TRUE` 

###### Reference using bibtex

* Store all the reference  bibtexts in a text file

* Example bibtext for gprofile2 paper

```R
@article{kolberg2020gprofiler2,
  title={gprofiler2--an R package for gene list functional enrichment analysis and namespace conversion toolset g: Profiler},
  author={Kolberg, Liis and Raudvere, Uku and Kuzmin, Ivan and Vilo, Jaak and Peterson, Hedi},
  journal={F1000Research},
  volume={9},
  year={2020},
  publisher={Faculty of 1000 Ltd}
}
```

