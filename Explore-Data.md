# Explore your RNA-seq data

To make analysis more accessible, use the _exploreData()_ function. The arguments are as follows:

 * **res** a DESeq2 results object or a named list of DESeq2 results objects.
 * **counts** a normalized count matrix with gene symbols matching the results object or a named list of normalized count matrices
 * **cond** a character vector of the conditions of each column in the normalized count matrix or a named list of condition character vectors

### Note:
 * Be sure to use data with the gene symbol so as it is easy to search for genes of interest and compatible with the g:profiler genesets for the targeted pathway analysis
 * Be sure to install and load gpGeneSets before use:
```{r}
devtools::install_github("kevincjnixon/gpGeneSets")
library(gpGeneSets)
```

## Usage
Simply execute:

```{r}
exploreData(res=res, counts=norm_counts, cond=cond)
#or
exploreData(res=list(Juvenile=res, Mature=mature_res), counts=list(Juvenile=norm_counts, Mature=mature_counts), cond=list(Juvenile=cond, Mature=mature_cond))
```

And watch as your data comes to life!

An example of the results of _exploreData()_ is available with BinfTools. If you have not recently installed/updated it, reinstall BinfTools to get this example:

```{r}
devtools::install_github("kevincjnixon/BinfTools", force=T)
library(BinfTools)
library(gpGeneSets)
exploreExample
```

More documentation to come...