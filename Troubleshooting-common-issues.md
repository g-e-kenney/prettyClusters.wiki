## Why not fix them?
These are a few common issues that aren't (quite) bugs, or that are bugs that are outside of my control.  I am unlikely to be able to fully fix these issues at the moment, but I do have workarounds.

## "EOF within quoted string" error in `prepNeighbors` (or later)
Detailed error:
```
In scan(file = file, what = what, sep = sep, quote = quote, dec = dec,  : 
EOF within quoted string
```

This almost always happens because there is a quotation mark (`"`) in the gene or neighbor annotation file.  So far, one specific gene annotation is the most common offender:  `streptomycin 3"-adenylyltransferase` is rendered with one quotation mark (`"`) not two single quotes (`''`, `streptomycin 3''-adenylyltransferase`) by some sort of annotation-generating software.  For Reasons (mostly related to the sorts of characters one is likely to find in the input files), this one is actually a little challenging to avoid.  The stupid but easy solution:  replace quotation marks with two single quotes using find/replace in your text editor of choice before running `prepNeighors`.

## "Viewport has zero dimension(s)" error in `prettyClusterDiagrams`
Detailed error:
```
Error in grid.Call(C_convert, x, as.integer(whatfrom), as.integer(whatto),  :
Viewport has zero dimension(s)
```

The most common cause:  `ggplot2` (which is one of the underlying packages responsible for making the gene cluster diagrams) gets weird about running in RStudio sometimes.  Specifically, _even when you aren't trying to visualize things in the Plot tab_, it cares about the available dimensions of the Plot tab when making images.  In this error, it's freaking out about the Plot tab size being too small.  Literally make it big (shrink the environment/console/source panels to be as tiny as possible and maximize the window.)  Yes, this is dumb.  Yes, it will probably fix this error.  