## making sure that you have everything needed to run `prettyClusters`
`prettyClusters` is primarily R-based, but it draws on some outside tools.  Getting everything installed before you start is probably a good idea.

### R 
If you haven't already, install [R](https://www.r-project.org/) and - if desired - the [RStudio IDE](https://www.rstudio.com/products/rstudio/download/) and set up as required for your OS.  Most R packages used in `prettyClusters` are available on [CRAN](https://cran.r-project.org/).  Note that most of the core tidyverse packages - dplyr, ggplot2, stringr, tibble, tidyr - get used at some point, so i'd suggest installing it all.
```
install.packages(c("data.table", "devtools", "gggenes", "ggraph", "ggtext", "igraph", "magrittr", "pheatmap", "pvclust", "rlang", "scales", "seqinr", "tidygraph", "tidyverse", "utils", "viridis"))
```
Listing the palette-focused packages separately, yes, there are too many options. If you don't install all of them, viridis will be the default color package.
```
install.packages(c("fishualize", "ghibli", "lisa", "nord", "rtist", "scico", "wesanderson"))
```
Some packages are instead found on the biology-focused Bioconductor.  To ensure that the latter can be installed, make sure you've installed BiocManager first:
```
# installing BiocManager
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(version = "3.12")
# installing the two non-CRAN packages
BiocManager::install(c("genbankr", "GenomicRanges", "GenomeInfoDb"))
```
Finally, `prettyClusters` isn't legit enough to be in a repository yet, so you'll have to install it here (this is why I included `devtools` in the package list):
```
devtools::install_github("g-e-kenney/prettyClusters")
```

### blast, mafft, and hmmer
In `prepNeighbors`, these tools are called when investigating hypothetical protein subgroups. However, they are not R packages and need to be installed separately.  You can install [blast+](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) and [mafft](https://mafft.cbrc.jp/alignment/software/) without package managers, but I don't think there's a current option for [hmmer](http://hmmer.org/documentation.html).  I haven't tested `prettyClusters` with (bio)conda-based environments, so caveat emptor on that front.

#### macOS
If you're a [homebrew](https://brew.sh/) user:
```
%   brew install blast
%   brew install mafft
%   brew install hmmer
```
Or if you prefer [macports](https://www.macports.org/):
```
%   port install ncbi-blast+
%   port install mafft
%   port install hmmer
``` 

#### wsl (Ubuntu on Windows)
Ubuntu apt-based package instructions below; if you use something else, you probably can extrapolate accordingly.
```
%   apt install ncbi-blast+
%   apt install mafft
%   apt install hmmer
```

### Cytoscape
If you are working with datasets where you have run EFI-EST analyses, or if you want to view the neighborhood network, you may want to [download Cytoscape](https://cytoscape.org/) - it's cross-platform and Java-based.

### EFI-EST
If you want to generate sequence similarity networks for your genes of interest, the [EFI-EST](https://efi.igb.illinois.edu/efi-est/) webtool is the current standard.  Use of EFI-EST is its own topic, and they have a lot of [resources](https://efi.igb.illinois.edu/training/).  For the purposes of `prettyClusters` usage, you'll want to submit a fasta file of your genes of interest via Option C (user fasta file), making sure that "Read FASTA headers" is _not_ selected (it looks for UniProt protein IDs).