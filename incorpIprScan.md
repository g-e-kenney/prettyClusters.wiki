### `incorpIprScan`
This tool is designed to supplement `gbToIMG`, though it can also be used to add InterPro annotations (or updated annotations in general) to IMG-style metadata from any source.  NCBI GenBank-derived metadata often does not list the families from which gene annotations are derived, which is a problem for this workflow. This function takes a tab-delimited InterProScan output file and an IMG-formatted metadata file for the same genes and adds Pfam, TIGRfam, and/or InterPro families to the metadata file.  Note that you may need to run [InterProScan](https://github.com/ebi-pf-team/interproscan) on your local cluster or install it on a linux machine or VM; there is not a Windows or MacOS-compatible version, and actually running it is thus not included in this workflow.  That said, a basic command outputting the required tab-delimited output file looks like this:  
```
./interproscan.sh -i neighborSeqs.fa -t p -o neighborSeqs_iprScan.txt -f TSV -iprlookup
```
#### Use of `incorpIprScan`
```
incorpIprScanOutput <- incorpIprScan(iprScanSource = "iprScanfile.txt", imgNeighborsSource = "imgNeighborsData.txt", geneName = "genE", addPfam = TRUE, addTigrfam = TRUE, addIPRfam = TRUE)
```
#### Options
- `iprScanSource` Folder path. For folder containing all .gb/.gbk files to be analyzed. Required.
- `imgNeighborsSource` Filename. For a text file IMG-formatted metadata for neighbors of genes of interest.  Required. 
- `geneName` Character string. Name of gene family of interest (purely for file naming). Required. 
- `addPfam` Boolean.  Specifies whether or not Pfam annotations should be added to the metadata sheet. 
- `addTigrfam` Boolean.  Specifies whether or not Pfam annotations should be added to the metadata sheet. 
- `addIprfam` Boolean.  Specifies whether or not Pfam annotations should be added to the metadata sheet. 
#### Output
- `20210101_incorpIprScan_genE_neighborData.txt` File. Fasta-formatted file for the protein sequences of genes of interest with simplified headers containing only the IMG-style gene_oids.
- `incorpIprScanOutput` List. Contains `imgNeighborsData` (a data frame of IMG-styled metadata for neighbors of genes of interest, now with more annotation info.)