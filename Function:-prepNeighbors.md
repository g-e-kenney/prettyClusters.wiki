### `prepNeighbors`
`prepNeighbors` takes input from `generateNeighbors` or `gbToIMG`/`incorpIprScan`, i.e. IMG-formatted metadata files for genes of interest and their neighbors, along with fasta-formatted files for their predicted protein sequences.  It's actually a wrapper for two subfunctions:
- `neighborHypothetical`
This tool identifies sets of hypothetical proteins that are overrepresented in the genomic neighborhood of the genes of interest.  Beyond R packages, this tool uses the NCBI blast+ package and MAFFT, which need to be pre-installed.  Note that for identifying subgroups of hypothetical proteins, an all-by-all blast step is used, which can lead to long computation time on large datasets!  [Tidygraph](https://github.com/thomasp85/tidygraph) (with [ggraph](https://github.com/thomasp85/ggraph)) and/or [pvclust](https://github.com/shimo-lab/pvclust) are used identify and visualize possible cutoff points for defining those subgroups of hypothetical proteins. For computational reasons, tidygraph is likely to be quicker for large datasets.
- `neighborTrim`
This tool identifies genomic neighborhoods where contig ends result in small neighborhoods.  Since truncated neighborhoods can mis-weight genome neighborhood clustering, they can optionally be removed from further analyses.  Additionally, ostensible neighbors that aren't actually on the same scaffold as the gene of interest are removed.
#### Use of `prepNeighbors`
```
prepNeighborsOut <- prepNeighbors(imgGenes = "20210101_img_genE.xls", imgNeighbors = "20210101_img_genE_neighbors.xls", geneSeqs = "20210101_generateNeighbors_genE.fa", neighborSeqs = "20210101_img_genE_neighbors.fa", neighborsContext = "20210101_generateNeighbors_genE_context.txt", geneName = "genE", neighborNumber = 10, sysTerm = "nix", efiRepnodes = FALSE, neighborThreshold = 0.025, hypoAnalysis = TRUE, clustMethod = "tidygraph", numThreads = 7, pidCutoff = 35, trimShortClusters = TRUE, pepScreen=TRUE, alnClust=TRUE) 
```
This is a good initial setting, but several assumptions are being made:  that you're running on MacOS or a Unix system, that you want to identify hypothetical protein families (and use tidygraph to do so) as well as peptide families, that you want multiple sequence alignments for all identified families, and that you want to get rid of gene clusters that are on truncated contigs (i.e. the number of genes between your gene of interest and the contig end is less than your chosen neighborhood size.)  More settings are available and can be tweaked
#### Options
- `imgGenes` Filename. IMG-formated metadata file for genes of interest. Required.
- `imgNeighbors` Filename. IMG-formated metadata file for neighbors of genes of interest. Required.
- `geneSeqs` Filename. FASTA-formatted sequence file for genes of interest. Required.
- `neighborSeqs` Filename. FASTA-formatted sequence file for neighbors of genes of interest. Required.
- `neighborsContext` Filename. File generated in `generateNeighbors` that ties the metadata of the neighbors to the gene_oids and scaffold IDs of the original genes of interest.  Required.
- `geneName` Text. the name of your gene family of interest - used for filenames and figure labels. Required.
- `neighborNum` Integer. The number of neighboring genes on either side of the gene of interest that will be investigated. Required.
- `sysTerm` Text. Used to identify the sort of terminal (current options: "wsl" for the Linux subsystem on Windows and "nix" for generic Linux, MacOS, etc.)  Used to run blast and mafft commands. Required.
- `efiRepnodes` Boolean. Just used for filename generation. Defaults to FALSE.
- `neighborThreshold` Number. (0-1.00). Fraction of gene clusters in which a protein family must occur to be included in further analyses.  Broadly, used to determine how widely the net for subsets of hypothetical proteins is cast. Defaults to 0.025 (2.5%).
- `hypoAnalysis` Boolean. Signals whether or not subsets of similar hypothetical proteins will be identified. Defaults to TRUE.
- `clustMethod` Text. The name of the package to be used to identify clusters of similar hypothetical proteins. [Tidygraph](https://github.com/thomasp85/tidygraph)  and pvclust are the current options, with the former suggested. Defaults to "tidygraph".
- `numThreads` Integer. Number of threads to use during analysis. Maximum value depends on your computer. Defaults to 1.
- `alphaVal` Number. (0.0-1.0). Alpha value cutoff for analyzing pvClust data.  Defaults to 0.95.
- `bootStrap` Number. Bootstrap number for pvClust.  Can be fairly computationally intensive: 100 is a good starting point for small datasets (e.g. 100 genes of interest, 5 genes on either size), and 10 for larger (500 genes of interest or more, 10+ genes in either direction.)  Defaults to 10.
- `pidCutoff` Number. (0-100). %ID cutoff to be used for edge generation when analyzing hypothetical proteins. Defaults to 35 (35% ID).
- `trimShortClusters` Boolean. Signals whether or not to remove gene clusters where a truncated contig interrupts the cluter and a sub-sized cluster remains. (Recommended when running further analyses and not just generating cluster diagrams.)  Defaults to TRUE.
- `pepScreen` Boolean. Specifies whether or not to look for families of peptides (<150 aa, annotated or not.)  Defaults to FALSE.
- `alnClust` Boolean. Specifies whether or not to make MAFFT multiple sequence alignments for hypothetical protein or peptide families.  Defaults to FALSE.
- `hmmClust` Boolean. NOT IMPLEMENTED YET. Specifies whether or not to make an HMM for protein or peptide families using a randomly selected subset of sequences.  Defaults to FALSE.
#### Output
- `20210101_neighborHypothetical_genE_hypoSeqs.fa` File. FASTA file containing amino acid sequences of all putative hypothetical proteins
- `20210101_neighborHypothetical_genE_blastFile.txt` File. All-by-all BLAST results for hypothetical sequences in a tab-delimited format
- `20210101_neighborHypothetical_genE_pvClustFile.txt` File. Present only if pvclust is used. Cluster information in text file format.
- `20210101_neighborHypothetical_genE_pvClustTree.pdf` File. Present only if pvclust is used. Image of pvclust tree at final alpha value cutoff, as a .pdf file.
- `20210101_neighborHypothetical_genE_pvCluster_x.fa` File. Present only if pvclust is used. In subfolder with other equivalent files. FASTA file containing amino acid sequences of members of a specific hypothetical protein cluster. "x" is the cluster number. 
- `20210101_neighborHypothetical_genE_pvCluster_x_mafft.fa` File. Present only if pvclust is used. In subfolder with other equivalent files. FASTA file containing amino acid sequences of members of a specific hypothetical protein cluster, MAFFT-aligned. "x" is the cluster number. 
- `20210101_neighborHypothetical_genE_networkFull_xx.pdf` File. Present only if tidygraph is used for clustering.  "xx" is the percent ID cutoff. PDF of full network, with the gene of interest highlighted (if applicable)
- `20210101_neighborHypothetical_genE_networkClusters_xx.pdf` File. Present only if tidygraph is used. Image of tidygraph network at the percent ID cutoff of "xx" with small clusters removed.
- `20210101_neighborHypothetical_genE_tgCluster_x.fa` File. Present only if tidygraph is used. In subfolder with other equivalent files. FASTA file containing amino acid sequences of members of a specific hypothetical protein cluster.  "x" is the cluster number. 
- `20210101_neighborHypothetical_genE_tgCluster_x_mafft.fa` File. Present only if pvclust is used. In subfolder with other equivalent files.  FASTA file containing amino acid sequences of members of a specific hypothetical protein cluster, MAFFT-aligned.  "x" is the cluster number. 
- `20210101_neighborHypothetical_genE_clusterList.txt` File. Tab-delimited text file with two columns listing the gene_oid of every hypothetical protein and its cluster group (entered in the annotation as a "Hypofam" family.)
- `20210101_neighborTrim_genE_genes.txt` File. IMG-formatted tab-delimited metadata text file of genes of interest with genes from short contigs removed.
- `20210101_neighborTrim_genE_neighbors.txt` File. IMG-formatted tab-delimited metadata text file of neighbors of genes of interest with genes from short contigs or from incorrect scaffolds. Contains Hypofam annotations if neighborHypothetical was run.
- `20210101_neighborTrim_genE_neighborsContext.txt` File. Tab-delimited list of IMG gene_oids for neighbors, their source genes, and the scaffolds of the source genes, with neighbors from short contigs or on incorrect scaffolds removed.
- `20210101_neighborTrim_genE_geneSeqs.fa` File. FASTA-formatted set of amino acid sequences, trimmed to match the updated gene list.
- `20210101_neighborTrim_genE_neighborSeqs.fa` File. FASTA-formatted set of amino acid sequences, trimmed to match the updated neighbor list.  