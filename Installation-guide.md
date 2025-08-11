## making sure that you have everything needed to run `prettyClusters`
`prettyClusters` is primarily R-based, but it draws on some outside tools.  Getting everything installed before you start is probably a good idea.  Take a look at the TOC at the side of the page (on a desktop view) and you skip past stuff you don't need to revisit.

### A hardware note 
Some tools allow you to specify the number of threads on your CPU are getting used.  

On macOS, you can use a sysctl command to get this information - the "hw.logicalcpu" value is your number of threads.
```zsh
%      sysctl hw.physicalcpu hw.logicalcpu
hw.physicalcpu: 8
hw.logicalcpu: 16
```
On Windows, going to Task Manager > performance > CPU will give you the number of logical processors, i.e. threads.

On Linux, try nproc.
```zsh
%      nproc --all
16
```

### R 
#### Installing R and RStudio
If you haven't already, install first [R](https://www.r-project.org/) and then - if desired - the [RStudio IDE](https://www.rstudio.com/products/rstudio/download/) and set up as required for your OS.  Note: as of December 2024, the current version of R is 4.4.2.  
##### On Windows
If you are on Windows, install [rtools](https://cran.r-project.org/bin/windows/Rtools/) for building packages from source.  If you are on windows, you may also need to install [git](https://git-scm.com/) separately before using r_tools; some users have had issues using `devtools::install_github` without it.
##### On macOS
If you are on MacOS, make sure you have XCode installed, and install [gfortran](https://github.com/fxcoudert/gfortran-for-macOS/releases) and [XQuartz](https://www.xquartz.org/).  The first two are going to be necessary for building packages from source, and XQuartz is necessary for graphics in some R packages.  If you aren't sure you have XCode installed, run the following in Terminal and it'll either tell you it is installed or install itself:
```zsh
%   xcode-select --install
```
The `gfortran` link goes to the package [suggested](https://mac.r-project.org/tools/) by the R team, but you can also install it via homebrew (`brew install gcc`), macports, etc. (See my notes on installing [other packages](https://github.com/g-e-kenney/prettyClusters/wiki/Installation-guide#blast-mafft-and-hmmer) - they apply here too.)  At this stage, you can skip over the next two troubleshooting sections and proceed with [R package](https://github.com/g-e-kenney/prettyClusters/wiki/Installation-guide#installing-r-packages) installation and installing [non-R tools](https://github.com/g-e-kenney/prettyClusters/wiki/Installation-guide#installing-non-r-tools), _unless_ you get errors mentioning gcc, gfortran, xz, or lzma.h when trying to install/run R packages.  

###### gcc, gfortran, and non-Intel macs
NOTE FOR PEOPLE ON M1/M2/etc. "Apple Silicon" COMPUTERS:  While issues when running R/RStudio in native mode are less frequent these days, they're not all gone.  One common one: based on the experiences of some users, `gfortran` may not install in the location that R and RStudio look for it on modern macs.  First, see what your system is actually calling up when it tries to use it:
```zsh
%   gcc --version
%   gfortran --version
```
If the output for either is something including "Apple clang version [...]", the system is _not_ by default calling the version you installed.  First, try adding its location to your `$PATH`.  On macOS, you can edit the `.zshrc` file in your home directory (`cd ~` to get there) to contain the following somewhere (note: correct the `gfortran` location depending on whether you installed via the recommended package or homebrew, and whether you're on an Intel or Apple Silicon computer):
```zsh
export PATH = "/usr/local/gfortran/bin:/Library/Frameworks/R.framework/Resources:$PATH"
```
(Or you can just add the directories to whatever $PATH list you already have.) You'll need to reload your .zshrc (`source ~/.zshrc`, or the equivalent for your .bashrc or whatever) and see if the output for the version commands above changes.  If so, excellent.  Check out what gfortran version you see listed; we're going to use this to edit another R configuration file.  There may already be a `.r` directory in your home directory; if so, you can go there (`cd ~/.r`).  If not, you'll have to make it first with `mkdir` (`mkdir ~/.r`).  In this folder, you want to add a file called `Makevars`. (I usually use emacs, but any text editor is fine). Add the following, but change your actual `gfortran` installation location to whatever's correct on your computer, and update the XX.X.X to match the version reported above.  Take the 2-digit version number and replace the XX in the "VER" line with it.
```
VER=-XX
CC=gcc$(VER)
CXX=g++$(VER)
CFLAGS=-mtune=native -g -O2 -Wall -pedantic -Wconversion
CXXFLAGS=-mtune=native -g -O2 -Wall -pedantic -Wconversion
FC=/usr/local/gfortran/bin/gfortran
F77=/usr/local/gfortran/bin/gfortran
FLIBS=-L/usr/local/gfortran/lib/gcc/x86_64-apple-darwin20/XX.X.X -L/usr/local/gfortran/lib -lgfortran -lm 
```
Save that file, close, close RStudio, and re-open it.  Hopefully R and RStudio will draw on the `gfortran` that you installed and not Apple's `clang` implementation, and your packages will compile.

Failing that: there are some reports that adding the FC and FLIBS lines to a Makeconf file located here (where X.X is your R version) works if the Makevars edits don't:
```zsh
/Library/Frameworks/R.framework/Versions/X.X-arm64/Resources/etc/Makeconf
```

Failing _that_: a (potentially worse) hack to address this involves linking the actual `gfortran` location to the place R will look for it (note: this assumes you installed the [ARM64 gfortran](https://github.com/fxcoudert/gfortran-for-macOS/releases) from GitHub; change the source directory if you installed `gfortran` via brew or macports):
```zsh
%   ln -s /usr/local/gfortran /opt/R/arm64/
```
After this, you'll probably still want to edit `Makevars` as described above.  I haven't heard anyone reporting needing to resort to this recently, but I'm leaving it here as a legacy note.

###### xz and lzma.h on non-Intel macs
Occasionally, during package installation in R on M1/etc. macs, some tools cannot locate a file called `lzma.h` when installing certain packages.  If you get an error mentioning this file, try installing the xz package via brew (or macports, if desired), and then either symlinking the `lzma.h` file and the `lzma` directory to the directory in which R is looking for them (shown below for the most recent (Apple Silicon) homebrew location, but please confirm the file locations!), or simply copying the files into that directory:
```zsh
%   brew install xz
%   ln -s /opt/homebrew/Cellar/xz/5.2.5/include/lzma.h /opt/R/arm64/include/lzma.h
%   ln -s /opt/homebrew/Cellar/xz/5.2.5/include/lzma /opt/R/arm64/include/lzma
```
Note that these hacks may break when, say, you update `gfortran` or `xz` or possibly R/RStudio - you will need to change any hardcoded symlinks, and version numbers in the Makevars file, and so on.

#### Installing R packages
Most R packages used in `prettyClusters` are available as precompiled packages on [CRAN](https://cran.r-project.org/); a few are found in other repositories or need to be compiled from source, which is why I suggested installing `gfortran` and XCode and/or rtools.  Note that most of the core tidyverse packages - dplyr, ggplot2, stringr, tibble, tidyr - get used at some point, so I'd suggest installing it all.  
```R
install.packages(c("data.table", "devtools", "gggenes", "ggraph", "ggtext", "igraph", "influenceR", "magrittr", "pheatmap", "pvclust", "rlang", "scales", "seqinr", "tidygraph", "tidyverse", "utils", "viridis"))
```
Listing the palette-focused packages separately, yes, there are too many options. If you don't install any of them, viridis will be the default color package.
```R
install.packages(c("fishualize", "ghibli", "lisa", "nord", "rtist", "scico", "wesanderson"))
```
Some packages are instead found on the biology-focused Bioconductor repository.  To ensure that the latter can be installed, make sure you've installed BiocManager first (you can check on the current version available and its compatibility with your installed version of R [here](https://www.bioconductor.org/install/).):
```R
# installing BiocManager (v 3.20 to go with R 4.4.x)
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(version = "3.20")
# installing the non-CRAN packages
BiocManager::install(c("genbankr", "GenomicRanges", "GenomeInfoDb"))
```
NOTE: `genbankr` is deprecated in BiocManager 3.21.  If you are not going to be importing GenBank formatted genomes, this is irrelevant to you and you can go ahead with a standard installation.  If you will be (i.e. you will be using [gb2ToMG](https://github.com/g-e-kenney/prettyClusters/wiki/Function:-gbToIMG):  for now, stick with R 4.4.x and BiocManager 3.20, but a fix is in the works. 

Finally, `prettyClusters` isn't legit enough to be in CRAN/Bioconductor yet, so you'll have to install it here (this is why I included `devtools` in the package list):
```R
devtools::install_github("g-e-kenney/prettyClusters")
```

#### Updating
I do try to keep this package more or less in sync with major changes in [tidyverse](https://www.tidyverse.org/) or other key packages, and I've been trying to fix bugs regularly.  It's worth re-installing if my main repository page says there is an update or if you haven't used this tool in a while - I might well have updated something useful!  Generally standard R use of `install.packages()` (and `devtools::install_github()` for this package) should suffice. However, an RStudio caveat: if it doesn't seem to be correctly using a newer version of a package, try restarting or opening a new RStudio project. I've occasionally run into weird RStudio issues where cached versions of functions remain even when a package is fully removed and reinstalled.

### Installing non-R tools
In `prepNeighbors`, tools including `blast`, `mafft`, and `hmmer` can be called when investigating hypothetical protein subgroups. However, they are not R packages and need to be installed separately.  I've written up some basic guidelines here for getting these tools installed in a way that will work well with R & RStudio.  Note that some of these tools have standalone installers, but it's honestly going to be less trouble to install everything via one method (if you need to troubleshoot things, you don't have to do it separately for each tool).
#### Managing packages
As a result, it can be convenient to use a package manager.  There are some common options these days:
##### Windows
On Windows, I'd make sure you've installed [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (the Windows Subsystem for Linux).  I just use a standard Ubuntu installation for WSL; when you are using that, you can stick with the built-in apt-based package management system.  I have _not_ tried other non-WSL options, and do not guarantee that they will work.
##### Linux
See above - if you're using something other than Windows or macOS you probably already know what kind of package system your OS uses.
##### macOS
These days [homebrew](https://brew.sh/) is probably the most common option - [installation instructions here.](https://docs.brew.sh/Installation).  While [macports](https://www.macports.org/) also works, I'm not going to list commands for it too - if you're already a macports user, I'll list the package names and you can install accordingly.
#### Environment settings
Note that some RStudio/R/OS/shell combinations don't correctly pass on PATH information so depending on what installation method you use, you might need to update to update the paths that R is looking for. If you're not sure what directories to add, but you know that mafft or blastp work in the Terminal, check your profile files and see what the PATH variables contain there (or just list your full and probably ugly $PATH):
```zsh
%   more ~/.zshrc
%   more ~/.bash_profile
%   echo $PATH
```
You can compare the $PATH reported there to what R(Studio) finds:
```R
Sys.getenv("PATH")
```
If the R version is missing key things, you can tell it that no really, it needs to look in some additional places, either via R commands as below (replacing the miscellaneous paths with the rest of your $PATH output), or via editing your .Renviron file:
```R
Sys.setenv(PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/YOUR/MISCELLANEOUS/PATHS/HERE")
```
If you're on a non-Intel Mac, you'll also want to make sure that any package managers you are using are getting detected (e.g. you would want to make sure that `/opt/homebrew/bin:/opt/homebrew/sbin` are present for homebrew.)
#### actual package installation
You can install [blast+](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) and [mafft](https://mafft.cbrc.jp/alignment/software/) without package managers, _but_ I don't think there's a current option for [hmmer](http://hmmer.org/documentation.html), and I'm not sure how well the standalone packages play with R and other tools.  I haven't tested `prettyClusters` with (bio)conda-based environments, so caveat utilitor on that front too.  

##### macOS
For the [homebrew](https://brew.sh/) install, you will want:
```zsh
%   brew install blast
%   brew install mafft
%   brew install hmmer
```
They're also on macports (`ncbi-blast+`, `mafft`, `hmmer`).

NOTE: older versions of HMMER required additional futzing to work on Apple Silicon machines, but ARM's supported since v3.4, so using rosetta2 is not necessary anymore.

##### wsl (Ubuntu on Windows) & unix/linux
Ubuntu apt-based package instructions below; if you use something else, you probably can extrapolate accordingly.
```zsh
%   apt install ncbi-blast+
%   apt install mafft
%   apt install hmmer
```

### Additional tools for working with UniProt, EMBL, GenBank, and Cytoscape/network files:
For extracting data from GenBank formatted files, I use a range of additional tools.  Depending on what you're trying to do, it _might_ be a good idea to use them too.

#### python
It can be a good idea to use a local install of python rather than the OS version, which doesn't get updated much, so that you can control updates.  Homebrew and MacPorts (`python311`) are fine options, and python can be installed as above.  
```zsh
%   brew install python
```
And on WSL/unix/linux:
```zsh
%   apt install python3
```

#### BioPerl
As with python, it can be good to have a version of perl that is not the MacOS-controlled default, though this is less mission-critical than having an up-to-date python install for most purposes.  You can install it via Homebrew or macports (`perl5`) as above (or from other sources like [perlbrew](https://install.perlbrew.pl):
```zsh
%   brew install perl
```
And on WSL/unix/linux:
```zsh
%   apt install perl
```

Then install the BioPerl modules. Start by opening up CPAN:
```zsh
%   perl -MCPAN -e shell
```
Look for bioperl distributions and figure out which is the newest:
```zsh
cpan> d /bioperl/
Distribution    CJFIELDS/BioPerl-1.6.901.tar.gz
Distribution    CJFIELDS/BioPerl-1.6.923.tar.gz
Distribution    CJFIELDS/BioPerl-1.6.924.tar.gz
```
Now install it:
```zsh
cpan> install CJFIELDS/BioPerl-1.6.924.tar.gz
```

#### emboss
Emboss is occasionally helpful when working with self-annotated files (from RAST, prokka, etc.) but is not needed for many workflows. Installable via homebrew (`EMBOSS` on macports):
```zsh
%   brew install brewsci/bio/emboss
```
And on WSL/unix/linux:
```zsh
%   apt install emboss
```
### InterProScan
You will need access to a Linux machine when using InterProScan (or a cluster, which is what I run it on.)  If you're in a situation where you can and must set it up yourself, [install instructions](https://interproscan-docs.readthedocs.io/en/latest/UserDocs.html) are available.

### Cytoscape
If you are working with datasets where you have run EFI-EST analyses, or if you want to view the neighborhood network, you may want to [download Cytoscape](https://cytoscape.org/) - it's cross-platform and Java-based.  (It's also a huge memory hog - run on whatever you can find that has the most memory.)

#### EFI-EST
If you want to generate sequence similarity networks for your genes of interest, the [EFI-EST](https://efi.igb.illinois.edu/efi-est/) webtool is the current standard.  Use of EFI-EST is its own topic, and they have a lot of [great resources](https://efi.igb.illinois.edu/training/).  For the purposes of `prettyClusters` usage, you'll want to submit a fasta file of your genes of interest via Option C (user fasta file), making sure that "Read FASTA headers" is _not_ selected (it looks for UniProt protein IDs and will become very sad when it finds only IMG ones).