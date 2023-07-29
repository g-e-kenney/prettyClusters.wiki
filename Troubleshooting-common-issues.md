## Why not fix them?
These are a few common issues that aren't (quite) bugs, or that are bugs that are outside of my control.  I am unlikely to be able to fully fix these issues at the moment, but I do have workarounds.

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