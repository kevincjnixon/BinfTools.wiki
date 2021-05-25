# Plotting Differential Expression Results
Once the differential expression analysis is complete, the next step is to make some plots to visualize the results. Two kinds of plots that can be made with these results are MA plots and volcano plots. BinfTools offers functions to generate and customize these plots:
 * _MA_Plot()_
 * _volcanoPlot()_

Both of these functions take the same arguments:
 * **res** A [results]() object 
 * **title** The title of the plot
 * **p** The adjusted p-value threshold for significant genes. Should be _NULL_ if using **pval**
 * **pval** The raw p-value threshold for significant genes. Should be _NULL_ if using *p*
 * **FC** The log2 Fold Change threshold for significant genes. Default is 1 (i.e. fold-change of 2). If 0, no line will be drawn.
 * **lab** A character vector of genes to be labelled with text in the plot. Should match the rownames of **res**. If set to "labDEG" all differentially expressed genes (up/down) will be labelled. This could be 'messy' if there are a lot of DEGs.
 * **col** A character vector of genes to be coloured orange on the plot. This is useful if you wish to visualize a group of related genes on the plots. Should match the rownames of **res**.
 * **fclim** A number indicating the maximum absolute log2 fold-change limit to plot. In some cases, there can be be outlying genes that show an extreme log2 fold change compared to other genes. If included in the axes of these plots, it can change how all genes look. If this is the case, **fclim** can be specified to restrict the axis showing log2 fold change. Any genes outside of this limit will appear in the figure at the limit as a diamond shape.
 * **showNum** This is a boolean (TRUE/FALSE) value that indicates whether the number of genes for each group (up, down, no change, total) should be displayed on the figure.
 * **returnDEG** This is a boolean (TRUE/FALSE) value that indicates whether the differentially expressed genes (up/down) should be returned. If TRUE, a list object with entries 'Down' and 'Up' will be returned with the gene names of the DEGs that are called with the given p-value and fold-change thresholds - useful for use with GO_GEM() function. Default is FALSE.
 * **sigScale/expScale** (MA_Plot/volcanoPlot) This is a boolean (TRUE/FALSE) value indicating if the points should be scaled by significance (_MA_plot()_ only) or gene expression (_volcanoPlot()_ only). Larger point sizes indicate higher significance/gene expression values for that gene.

## MA_Plot()
An MA plot is a figure with the log2 fold-change in gene expression plotted on the y-axis with the log10 average expression plotted along the x-axis. This figure helps to visualize the relationship between gene expression and the change in gene expression between conditions. With genes passing the significance and fold-change thresholds coloured red (upregulated) and blue (downregulated), it is simple to visualize how the level of gene expression is related to genes that are called differentially expressed.

![MA Plot](https://github.com/kevincjnixon/BinfTools/blob/main/README_files/figure-markdown_strict/MA_Plot-1.png)

## volcanoPlot()
A volcano plot is a figure with the log2 fold-change in gene expression plotted on the x-axis and the significance (as -log10 p-value) on the y-axis. This figure helps to visualize the relationship between the significance and magnitude in difference in gene expression between conditions.

![Volcano Plot](https://github.com/kevincjnixon/BinfTools/blob/main/README_files/figure-markdown_strict/volcano-1.png)

## NEW! Interactive Plots
Two new functions have been added to create interactive MA and volcano plots. Run your mouse over a point to see which gene it is representing. This is helpful to quickly browse your results in the context of a figure and can help you plan the final version from _MA_Plot()_ or _volcanoPlot()_:

* _interMA()_ : interactive MA Plot
* _interVP()_ : interactive volcano Plot

**Arguments:**
* **res** A results object
* **title** A Character vector describing the title of the plot
* **p** A numeric value indicating the adjusted p-value threshold (leave NULL if using **pval**)
* **pval** A numeric value indicating the p-value threshold (leave NULL if using **p**)
* **FC** A numeric value indicating the log2FoldChange threshold. Default=1.