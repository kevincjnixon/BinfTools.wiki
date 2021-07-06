# BinfTools

## Introduction
The purpose of BinfTools is to create a package of user-friendly functions that can aid beginners with bioinformatic analyses of next-generation sequencing. This package makes use of many other available tools to facilitate different analyses and generate figures using a single command. 
BinfTools will be a growing list of functions for what will hopefully be a variety of NGS analyses. For now, it contains only functions for analyses related to RNA-seq. 

For a Quick Start guide, please refer to the README on the [BinfTools GitHub page](https://github.com/kevincjnixon/BinfTools).

I am a usually a little behind on updating the documentation in the Wiki, however the most up-to-date function information can always be found in R help (i.e. ?function())

To learn about how data should be structured for use with BinfTools, click [here](https://github.com/kevincjnixon/BinfTools/wiki/Data-Structures).

# NEW! exploreData() Function
New function (still in development) will take your data and generate a Shiny user interface app to explore your RNA-seq data:
 * [exploreData()](https://github.com/kevincjnixon/BinfTools/wiki/Explore-Data)

## Functions
 * [fromLimma()](https://github.com/kevincjnixon/BinfTools/wiki/Data-Structures#fromlimma)
 * [fromEdgeR()](https://github.com/kevincjnixon/BinfTools/wiki/Data-Structures#fromedger)
 * [GenerateGSEA()](https://github.com/kevincjnixon/BinfTools/wiki/Gene-Set-Enrichment-Analysis#generategsea)
 * [MA_Plot()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-DE-Results#ma_plot)
 * [volcanoPlot()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-DE-Results#volcanoplot)
 * [interMA()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-DE-Results#new-interactive-plots)
 * [interVP()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-DE-Results#new-interactive-plots)
 * [GO_GEM()](https://github.com/kevincjnixon/BinfTools/wiki/Pathway-Enrichment-Analysis)
 * [zheat()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-Normalized-Counts#zheat)
 * [count_plot()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-Normalized-Counts#count_plot)
 * [gsva_plot()](https://github.com/kevincjnixon/BinfTools/wiki/Gene-Set-Enrichment-Analysis#gsva_plot)
 * [getSym()](https://github.com/kevincjnixon/BinfTools/wiki/Converting-Gene-IDs-to-Symbols)
 * [normToGene()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-Relative-Gene-Expression#normalizing-gene-expression-to-certain-genes)
 * [barGene()](https://github.com/kevincjnixon/BinfTools/wiki/Plotting-Relative-Gene-Expression#plotting-relative-gene-expression-1)

## Functions to compare multiple results
 * [clusFigs()](https://github.com/kevincjnixon/BinfTools/wiki/Comparing-Multiple-Results-Objects#clusfigs)
 * [clusGO()](https://github.com/kevincjnixon/BinfTools/wiki/Comparing-Multiple-Results-Objects#clusgo)
 * [calcGaps()](https://github.com/kevincjnixon/BinfTools/wiki/Comparing-Multiple-Results-Objects#calcgaps)


_If you have any problems, questions, or suggestions on improving/adding to BinfTools, leave a comment in the Issues section of the GitHub_