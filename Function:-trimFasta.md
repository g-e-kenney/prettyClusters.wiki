### `trimFasta`
This is a quick-and-dumb accessory function to take an input list of gene_oids and a big multifasta file, and return a smaller fasta file with only the subset of genes of interest.  There are many functions that do this; this one is mine.  "Mostly to just to make it work in a standardized way with the rest of this toolset." 
#### Use of `trimFasta`
```R
trimFastaOut <- trimFasta(seqInput = "20210101_repnodeTrim_genE_repnodeNeighborSeqs.fa", trimInput="20210101_genE-neighbors_tbdts.txt", seqName = "genE")
```
In this case, I'm taking an input list of genes belonging to a specific protein family (TonB-dependent transporters) and grabbing them out of the most recent iteration of the neighbor sequences list, from the `repnodeTrim` function.
#### Options
- `seqInput` Filename. For the multifasta file containing your desired sequences. Required.
- `trimInput` Filename. For a text file containing a list of genes whose sequences you want. Names are provided on single lines, with a header.  Required. 
- `seqName` Character string. Generally the name of gene family of interest (purely for file naming). Required.   
#### Output
- `20210101_trimFasta_genE.fa` File. Fasta-formatted file for the desired protein sequences with simplified headers containing only the IMG-style gene_oids.
- `trimFastaOut` List. Contains the protein sequences of interest.