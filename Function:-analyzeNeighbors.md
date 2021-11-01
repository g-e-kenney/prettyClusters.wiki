### `analyzeNeighbors`
This is separate from `prepNeighbors` because most of the analyses make sense to do _after_ submitting data to EFI for SSN generation, so that they can be run on representative nodes and their neighbors only, or full datasets.  However, EFI processing is not required to proceed with data analysis.  Input consists of the metadata tables for genes of interest (all or repnodes) and their neighbors.  This is a wrapper for four subfunctions:
- `neighborCatalog` Identifies what protein families are present in all genomic neighborhoods, and which are above the neighborThreshold cutoff and will be used in further analyses.
- `neighborHere` Identifies which of those families are present in the genomic neighborhoods of genes of interest. Currently a binary present/absent value; it's not clear that weighting 
- `neighborMatrix` Generates a horrible matrix based on that binary data.
- `neighborCluster` Clusters genomic neighborhoods on the basis of their similarity, using that data.  Automatic assignment to clusters is an option, using [tidygraph](https://github.com/thomasp85/tidygraph) (currently recommended) or [pvclust](https://github.com/shimo-lab/pvclust).  The exported metadata can - among other things - be re-imported to Cytoscape while viewing the EFI-derived SSN, and the cluster info can also be used in `prettyClusterDiagrams`.
#### Use of `analyzeNeighbors`
```
analyzeNeighborsOut <- analyzeNeighbors(imgGenes = "20210101_repnodeTrim_genE_repnodeGenes.txt", imgNeighbors = "20210101_repnodeTrim_genE_repnodeNeighbors.txt", efiRepnodes = TRUE, neighborThreshold = 0.025, geneName = "genE", useInterPro = FALSE, useHypo = TRUE, autoClust = TRUE, clustMethod = "tidygraph", tgCutoff = 0.6)	
```
Note:  This is a good default starting point, but it's making several assumptions (that you're using tidygraph for clustering, that you do have hypothetical protein family annotations, that you are using EFI representative nodes, etc.)
#### Options
- `imgGenes` Filename. IMG-formatted metadata file for genes of interest. Can also be the name of the equivalent object from the previous suite member (i.e. neighborPrep, if no EFI repnodes are used). Required.
- `imgNeighbors` Filename. IMG-formatted metadata file for neighbors of genes of interest. Can also be the name of the equivalent object from the previous suite member (i.e. neighborPrep, if no EFI repnodes are used). Required.
- `efiRepnodes` Boolean. Just for labeling filenames (will add "repnodes" to distinguish files from full-network analyses). Defaults to FALSE.
- `neighborThreshold` Number. (0.0-1.0) The fraction of genomic neighborhoods that a protein family needs to show up in to be highlighted in further analyses. Required.
- `geneName` Text. The name of your gene family of interest - used for filenames and figure labels. Required.
- `useInterPro` Boolean. Determines whether InterPro families should be included in analysis. Defaults to FALSE. Required.
- `useHypo` Boolean. Determines whether hypothetical protein families from `prepNeighbors` should be included in analysis. Defaults to TRUE.  Required.
- `autoClust` Boolean. Signals whether or not to automatically assign cluster numbers for subsets of gene clusters, based on their similarity.  If used, requires a choice between tidygraph (currently recommended) and pvclust.  If not chosen, sets of genome neighborhoods will still be clustered according to their similarity via hierarchical clustering, as will sets of protein families that co-occur in similar sets of genomic neighborhoods. However, cutoffs for cluster identity will need to be drawn by the user, on their own, and added manually to the metadata file for use with `prettyClusterDiagrams`. Defaults to TRUE.
- `clustMethod` Text. Required if autoClust is TRUE.  "pvclust" or "tidygraph" are the two options I currently have working.  I'd suggest [tidygraph](https://github.com/thomasp85/tidygraph) (paired with [ggraph](https://github.com/thomasp85/ggraph)) based on the datasets I've looked at so far, but [pvclust](https://github.com/shimo-lab/pvclust)  is still an option. Defaults to "tidygraph".
- `alphaVal` Number. (0.0-1.0). Alpha value cutoff for use with [pvclust](https://github.com/shimo-lab/pvclust).  Defaults to 0.95.
- `bootStrap` Number. Number of bootstrap rounds for use with [pvclust](https://github.com/shimo-lab/pvclust). Defaults to 10.
#### Output
- `20210101_neighborCatalog_genE_familyList.txt` File. Tab-delimited table with protein families identified in the dataset.
- `20210101_neighborCatalog_genE_familySummary.txt` File. Tab-delimited table with protein families over the 2.5 % abundance cutoff, their actutal abundances, and the family names.
- `20210101_neighborHere_genE_neighborBinary.csv` File. CSV table with binary values representing assignment of protein families of interest to neighboring genes.
- `20210101_neighborMatrix_genE.csv` File. CSV table containing a matrix of binary values representing the presence or absence of protein families in the neighborhoods of specific genes of interest.
- `20210101_neighborMatrix_genE.csv` File. CSV table containing a matrix of values representing the abundance of specific protein families in the neighborhoods of specific genes of interest. 
- `20210101_neighborClusters_genE_clusterList.txt` File. Text file listing clusters.
- `20210101_neighborClusters_genE_geneMetadata.txt` File. Tab-delimited table of IMG metadata for genes of interest, with genome neighborhood cluster info added.
- `20210101_neighborClusters_genE_neighborMetadata.txt` File. Tab-delimited table of IMG metadata for neighbors of genes of interest, with genome neighborhood cluster info added.
- `20210101_neighborClusters_genE_heatmap.pdf` File. PDF of heatmap for hierarchically clustered genome neighborhoods and protein families, with cluster info.
- `20210101_neighborClusters_genE_heatmap.png` File. PNG of heatmap for hierarchically clustered genome neighborhoods and protein families, with cluster info.
- `20210101_neighborClusters_genE_heatmap.ps` File. PS of heatmap for hierarchically clustered genome neighborhoods and protein families, with cluster info.  (I've occasionally had some PDF export issues, so this is just a backup?  I dunno.)
- `20210101_neighborClusters_genE_pvClust.txt` File. Text file with pvclust assignments, if applicable.
- `20210101_neighborClusters_genE_pvClustTree.pdf` File. PDF with pvClust tree and identified clusters, if applicable.
- `20210101_neighborClusters_genE_networkFile.txt` File. PDF with node/edge information for tidygraph network (can be imported into Cytoscape), if applicable.
- `20210101_neighborClusters_genE_networkFigureFile.pdf` File. PDF with tidygraph-generated network representing genome neighborhood similarity, if applicable.
- `20210101_neighborClusters_genE_clustColorFile.txt` File. Key to coloring of clusters, just in case.
- `neighborClustersOut` List.  Contains `neighborClustersOut$imgGenesTrimmed` (data frame with IMG metadata for genes of interest, with genome neighborhood cluster info added), `neighborClustersOut$imgNeighborsTrimmed` (data frame with IMG metadata for neighbors of genes of interest, with genome neighborhood cluster info added), and `neighborClustersOut$orderedMatrix` (matrix of binary values representing the presence or absence of protein families in the neighborhoods of specific genes of interest)