# Comparing Multiple Results Objects

In many RNA-seq analyses, there is more than one test condition to be compared to the control. For example, timecourse analyses where we look at the effect of a treatment over time (compared to time 0, or the previous time point), or multiple gene perturbations where several members of a protein complex could be perturbed and compared to the control conditions. In these situations, we will perform multiple comparisons and end up with multiple results objects, wondering how they compare to each other. One simple solution is to just look at the gene overlap between comparisons (i.e. a Venn diagram) to identify genes that are commonly up-/down-regulated in each comparison. This can be useful, but sometimes you want to identify multiple groups of genes with different patters of expression changes in a more unbiased manner. This is where clustering can come in useful. 

BinfTools offers functions to perform _k_-means clustering for multiple results objects to generate figures and perform pathway enrichment analyses. These functions will take a list of results objects and compare the changes in gene expression between each comparison (i.e. it clusters based on the log2FoldChange in expression from all results objects). Let's start:

First, we start with combining our multiple results objects and putting them into a named list. The names will be used in the figures, so make sure they are descriptive enough for you to understand each comparison easily.

```{r}
resList<-list(Juvenile=res, Mature=res_mature)
lapply(resList, head)
```
Now that we have our resList object, we can move on to our functions:

## clusFigs()
This is the primary function for clustering your results. This will take the resList object, perform k-means clustering and assign each gene to a cluster based on how that gene's expression changes across all comparisons. The function will then generate two figures: 
1. A heatmap of the log2FoldChange in expression for each gene. The heatmap is ordered based on the assigned gene clusters.
2. A bar plot of the average log2FoldChange in expression for each cluster within each comparison. Error bars represent the standard deviation.
The function will also return a data frame where the rows are genes and each column is the log2 fold change in expression from each comparison in resList. There is also a column named "cluster" which contains the assigned clusters for each gene.
_clusFigs()_ has the following arguments:
 * **resList** A list (length>1) of results objects (see above)
 * **numClus** An integer indicating the number of k-means clusters to use. Unsure? Check out the [_calcGaps()_](https://github.com/kevincjnixon/BinfTools/wiki/Comparing-Multiple-Results-Objects#calcgaps) function below.
 * **title** A character indicating the title of both figures created.
 * **col** A character indicating the RColorBrewer palette name to be used in generating the bar plot. Default is "Dark2".

```{r}
clusRes<-clusFigs(resList, numClus=3, title="Clustered Results")
head(clusRes)
```
![Clustered Heatmap](https://github.com/kevincjnixon/BinfTools/blob/main/README_files/figure-markdown_strict/ClusFig_Heatmap.png)

![Clustered BarPlot](https://github.com/kevincjnixon/BinfTools/blob/main/README_files/figure-markdown_strict/ClusFig_BarPlot.png)
## clusGO()
One we have clustered genes based on expression patterns, it's useful to know if there are any pathways, processes, regulating transcriptions factors, etc enriched in any of the clusters. This way, if we are running a time-course analysis, for example, we can identify pathways that are enriched in genes showing certain changes in expression over time. 
The _clusGO()_ function uses the data frame output from _clusRes()_ to perform the gprofiler pathway enrichment analysis using the [_GO_GEM()_](https://github.com/kevincjnixon/BinfTools/wiki/Pathway-Enrichment-Analysis) function. All output from _clusGO()_ is of the same format as [_GO_GEM()_](https://github.com/kevincjnixon/BinfTools/wiki/Pathway-Enrichment-Analysis), just divided among each of the clusters. _clusGO()_ accepts the same arguments as _GO_GEM()_ however, instead of **geneList**, _clusGO()_ accepts **clusRes** - the output from _clusFigs()_. And additional note: _clusGO()_ will automatically set the background gene list (**bg**) to rownames(clusRes). This can be changed using the *bg* argument if this is not the case.

```{r}
#Create output directory for clustered GO results:
dir.create("clusterGO")
#run clusGO()
clusGO(clusRes=clusRes, species="dmelanogaster", source="GO:BP", prefix="clusterGO/clusBP")
```

## calcGaps()
It can be difficult to know the optimal number of clusters to generate from a dataset. You may have your own idea as to how genes may cluster. For instance, if you are comparing two sets of results, ideally, there would be 9 clusters:
| Cluster | Comparison1 | Comparison2 |
|---------|-------------|-------------|
| 1       | Up          | Up          |
| 2       | Up          | Down        |
| 3       | Down        | Up          |
| 4       | Down        | Down        |
| 5       | Up          | No Change   |
| 6       | No Change   | Up          |
| 7       | Down        | No Change   |
| 8       | No Change   | Down        |
| 9       | No Change   | No Change   |

But there could be more or less, depending on how the data is distributed. You can run _clusFigs()_ several times until you find the optimal number of clusters, however BinfTools offers a function to help with that search: _calcGaps()_.

This function makes use of the _gaps()_ function from the SAGx package to calculate the gap statistic (measure of goodness of clustering) for a series of k-means clustering calculations on the resList object. It returns the optimal number of clusters and its respective gap statistic for your data set. The returned number of clusters may not be the 100% ideal number, but it can be a good starting point if you're unsure.

_calcGaps()_ takes the following arguments:
 * **resList** A list of length>1 of results objects (see above)
 * **maxClus** The maximum number of clusters to test. Minimum 3. Default 10. NOTE: the greater the number, the longer this function will take.
 * **iter** The number of bootstrapping iterations for calculating the gap statistic. The default in _SAGx::gap()_ is 100. To save time, the default in _calcGaps()_ is 10. NOTE: the greater the number, the longer this function will take. 

_calcGaps()_ will take a long time to run, and will take longer with larger datasets (more genes, more comparisons), a larger **maxClus**, and a larger **iter**. Be sure to save the results for future reference. 

```{r}
gapStat<-calcGaps(resList=resList, maxClus=10, iter=10)
```