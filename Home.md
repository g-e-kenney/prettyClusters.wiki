## Why `prettyClusters`?
Because there weren't any tools that did quite what I needed them to do:
- Export diagrams of gene clusters as a vector (not bitmap!) file suitable for figure layout.
- Export diagrams with multiple gene clusters with the same relative scale for publication (and control coloring).
- Import gene metadata from the JGI's [IMG database](https://img.jgi.doe.gov/index.html), which has many genomes, metagenomes, and so on that are absent from NCBI's NR database (and UniProt), or that are present but poorly annotated in databases like NCBI/WGS.  
- Handle hypothetical and predicted proteins helpfully (i.e. by identifying new groups of hypothetical proteins that frequently appear in the genomic neighborhoods of interest), along with vaguely annotated superfamilies.
- Integrate into workflows using sequence similarity networks generated via the [EFI-EST toolset](https://efi.igb.illinois.edu/efi-est/).
- Interrogate similarity of genomic neighborhoods without relying on the sequence similarity of genes of interest (which doesn't always track pathway similarity well) - sorry, EFI-GNT.
- Interrogate genomic neighborhoods without relying on antiSMASH predictions or similarity to known genome neighborhoods - or even a known neighborhood type

(A number of tools have sprung up since the 2020-2021 versions of `prettyClusters` - and its spreadsheets-of-doom ancestors - but particularly when it comes to handling hypothetical proteins and weird/unknown pathways, there are still datasets I think it's particularly useful for.)

## The `prettyClusters` toolset
The wiki entries contain a more detailed description of the use of specific functions.
### The core toolset
- [`generateNeighbors`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-generateNeighbors)
- [`prepNeighbors`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-prepNeighbors)
- [`analyzeNeighbors`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-analyzeNeighbors)
- [`prettyClusterDiagrams`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-prettyClusterDiagrams)

### Accessory components
- [`gbToIMG`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-gbToIMG)
- [`identifySubgroups`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-identifySubgroups)
- [`incorpIprScan`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-incorpIprScan)
- [`repnodeTrim`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-repnodeTrim)
- [`trimFasta`](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-trimFasta)

## Workflows for `prettyClusters`
### Preparing for use of `prettyClusters`
- A [basic installation guide](https://github.com/g-e-kenney/prettyClusters/wiki/Installation-guide) is the best starting point.
### Basic workflow
- A [standard run](https://github.com/g-e-kenney/prettyClusters/wiki/A-standard-prettyClusters-run) for the `prettyClusters` toolset
### Incorporation of data from other sources (EMBL, GenBank, private data)
- This is very much a work in progress, and doing this is using `prettyClusters` in Difficult mode, but I've got a [rough workflow](https://github.com/g-e-kenney/prettyClusters/wiki/Preparing-data-from-non-IMG-sources-for-prettyClusters) for getting this data and doing some pre-processing to get it into standardized GenBank files, and from there, using [GenBank files](https://github.com/g-e-kenney/prettyClusters/wiki/Running-prettyClusters-with-GenBank-files) as an input into `prettyClusters`. 