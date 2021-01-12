## Converting Gene IDs to Gene Symbols
If you're working with gene IDs, it can be more useful to include the gene symbol in figures. The _getSym()_ function uses gprofiler2's _gconvert()_ function to convert the symbols used as the rownames of a data frame object (for BinfTools, it's a results or normalized counts object) to find the gene symbols. The arguments for _getSym()_ are:
 * **object** The data.frame object (results or normalized counts) where the row names are the gene IDs
 * **obType** One of "res" or "counts" indicating if **object** is a results (res) or normalized counts (counts) object
 * **species** A character vector indicating the species used (e.g. "hsapiens", "mmusculus")
 * **target** A character vector indicating what type of gene ID has been used. See below for details on determining the code to use for this argument.
 * **addCol** A boolean (default FALSE) indicating if the gene symbols should be added as a separate column named SYMBOL (TRUE) or if the rownames should be replaced (FALSE). If FALSE, some gene IDs can point to the same symbol. If this happens, R will not allow multiple rows to have the same rowname, so _getSym()_ will use the row with the highest gene expression and remove the rest. It is recommended that you only use **addCol**=FALSE for making plots to label gene symbols. Otherwise, use **addCol**=TRUE for outputting all results.

![Finding code for target](https://github.com/kevincjnixon/BinfTools/blob/main/README_files/figure-markdown_strict/gprofiler_convert.png)
To find the correct code to put as the target flag, visit the [gprofiler](https://biit.cs.ut.ee/gprofiler/convert) site, select your organisms and use the dropdown menu to find the code describing the gene IDs used in your dataset. In this example, it's the ENSEMBL gene ID (ENSG). If you're using the ENSEMBL IDs with the version number (i.e. the ENSEMBL ID with a decimal after it, like ENSMUSG00000017167.6), use the code "ENSGV" as **target**.


Although this function is used in BinfTools for results and normalized count objects, it can be used with **addCol**=TRUE for any data.frame object in which the rownames are gene Symbols. In this case, **obType** can be either 'res' or 'counts'.

```{r}
#Convert rownames to symbols for volcano plot where we can label genes of interest with their symbols
sym_res<-getSym(res, obType="res", species="dmelanogaster", target="FLYBASENAME_GENE", addCol=F)
#get top significant genes
top_genes<-rownames(sym_res[order(sym_res$padj),])[1:5]
#Make a volcano plot - note that since there were duplicate symbols, there are now slightly fewer genes in this plot than before
volcanoPlot(sym_res, title="Volcano Plot", p=0.05, FC=log(1.5,2), lab=top_genes)

#Convert rownames to symbols for a heatmap labeled with gene symbols
sym_counts<-getSym(norm_counts, obType="counts", species="dmelanogaster", target="FLYBASENAME_GENE", addCol=F)
#Get the DE genes to plot in heatmap from sym_res
DEG<-rownames(subset(sym_res, padj<0.05 & abs(log2FoldChange)>log(1.5,2)))
#Make a heatmap
zheat(genes=DEG, counts=sym_counts, conditions=cond, con="WT", title="DEGs", labgenes=top_genes)

#Get all results with both gene IDs and gene symbols
all_res<-getSym(res, obType="res", species="dmelanogaster", target="FLYBASENAME_GENE", addCol=T)
```