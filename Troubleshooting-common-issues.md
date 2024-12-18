## Why not fix them?
These are a few common issues that aren't (quite) bugs, or that are bugs that are outside of my control.  I am unlikely to be able to fully fix these issues at the moment, but I do have workarounds.

## Installation complications
- There may still be installation complications for people on Apple Silicon Macs.  I've highlighted a few in the [installation guide](https://github.com/g-e-kenney/prettyClusters/wiki/Installation-guide) as people have reported them, and as I've gotten a chance to try things out myself.  
- I don't anticipate quite the same level of problems for Windows 10 vs. Windows 11, but I also don't have a PC new enough to test any Windows 11-specific WSL issues. However, use of non-WSL `mafft` and `blast` installs on Windows isn't built-in and may not work; it's a low priority, so use of WSL packages is recommended.

## "EOF within quoted string" error in `prepNeighbors` (or later)
Detailed error:
```R
In scan(file = file, what = what, sep = sep, quote = quote, dec = dec,  : 
EOF within quoted string
```

This almost always happens because there is a stray quotation mark (`"`) in the gene or neighbor annotation file (or there are an odd number of stray quotation marks).  So far, one specific gene annotation is the most common offender:  `streptomycin 3"-adenylyltransferase` is rendered with one quotation mark (`"`) not two single quotes (`''`, `streptomycin 3''-adenylyltransferase`) by some sort of annotation-generating software.  The description for the SMART domain SM00543 can also be a culprit (and text-heavy descriptions for other domains could conceivably cause errors too).  For Reasons (mostly related to the sorts of characters one is likely to find in the input files), this one is actually a little challenging to avoid.  The stupid but easy solution:  in your metadata files, replace quotation marks with two single quotes using find/replace in your text editor of choice before running `prepNeighors`.

## missing neighborhoods in `prepNeighbors` when trimming of short neighborhoods is enabled
No error message, but in this error, you may see incorrect trimming of neighborhoods that are full-sized.

This can also happen because when there are an even number of unmatched quotation marks (`"`) in the gene or neighbor annotation file.  (Essentially, in this case, there are an even number of quotation marks within a file, but table import will treat everything between a pair of quotation marks as one big cell - meaning that all row between those quotation marks are mis-imported.)  Same solution as above: kill spare quotation marks.

## "Viewport has zero dimension(s)" error in `prettyClusterDiagrams`
Detailed error:
```R
Error in grid.Call(C_convert, x, as.integer(whatfrom), as.integer(whatto),  :
Viewport has zero dimension(s)
```

The most common cause:  `ggplot2` (which is one of the underlying packages responsible for making the gene cluster diagrams) gets weird about running in RStudio sometimes.  Specifically, _even when you aren't trying to visualize things in the Plot tab_, it cares about the available dimensions of the Plot tab when making images.  In this error, it's freaking out about the Plot tab size being too small.  Literally make it big (shrink the environment/console/source panels to be as tiny as possible and maximize the window.)  Yes, this is dumb.  Yes, it will probably fix this error.  

## Unable to find an inherited method for function 'ranges' during `gbToIMG`
Detailed error:
```R
Error in (function (classes, fdef, mtable)  : 
  unable to find an inherited method for function ‘ranges’ for signature ‘"NULL"’
```

I've seen this when "source" in the .gb file is unusual (e.g. includes < or > signs).  Try replacing it with something formatted like `N..NNNN` (where the N values are the starting and ending coordinates)?

## Error in switch(seqtype ...) during `gbToIMG`
Detailed error:
```R
Error in switch(seqtype, bp = DNAString(chars), aa = AAString(chars),  : 
  EXPR must be a length 1 vector
```
I've seen this when the name of the locus does not match the accession; this does not always cause crashes, but if it does, try changing the name of the locus (in the first line of the .gb file, not locus_tags) to match the accession.

## Other known limitations
Most of these aren't bugs, quite - they're issues you may run into that have to do with input data, approaches, etc.

- Auto-annotation in `prettyClusterDiagrams` may miss genes if their initial family categorization (or ORF-finding, particularly for small genes like RiPP precursors) was poor!  This is doubly the case for GenBank-derived files (use of `incorpIprScan` can improve annotation, but not ORF-finding).  If this is a big problem for your genome neighborhoods, you can consider manually updating problem genes (adding metadata lines and amino acid sequences, which I know is terrible) or re-annotating your sequences ([reannotated data](https://github.com/g-e-kenney/prettyClusters/wiki/Preparing-data-from-non-IMG-sources-for-prettyClusters#re-annotating-nucleic-acid-sequences) can be reintegrated into a `prettyClusters` workflow.)
- Generation of hypothetical protein and genome neighborhood clusters is approximate and sensitive to user-supplied cutoffs, to distance/clustering methods, to overrepresentation of closely related gene clusters, and to the conservation of genes outside of the gene cluster limits. There are limited ways around these problems, and they come with their own compromises.  (Overrepresentation at least can be dealt with using representative sequences chosen via [EFI-EST](https://efi.igb.illinois.edu/efi-est/) (repnodes) or [CD-HIT](https://github.com/weizhongli/cdhit).)
- Forward- and reverse-facing genes are on the same vertical level in `prettyClusterDiagrams`. I personally find it visually clearer to have forward genes above the line and reverse genes below, but will need to probably do a bunch more digging into [gggenes](https://github.com/wilkox/gggenes) and [ggplot2](https://github.com/tidyverse/ggplot2) to figure out if/how I can make it happen.
- Distance between genes of interest and their neighbors is not taken into account.  I have done some analyses using weighted distances rather than binary present/absent values; it is not clear they've added much more info than the binary value-based analyses, and they're more complicated to run.  Could revisit?
- Similarly, number of genes from a given family is not taken into account. Some families are much more specific while others are more like superfamilies, and weighting abundance of a given family by copy number alone can thus be misleading (I've seen this in some BGC families.) But it's something I should probably revisit and benchmark with some bigger datasets.