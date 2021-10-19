## Getting data from the ENA or NCBI for `gbToIMG`
Native IMG data is easier to work with, but some tools do not play nicely with IMG, and not all organism types are well-represented in all databases.  Unfortunately, there are a lot of terrible kludges involved in getting a bunch of input files that will work - particularly if you are doing any work with non-EMBL/NCBI files.  You probably want [enaBroswerTools](https://github.com/enasequence/enaBrowserTools), [eUtils](https://www.ncbi.nlm.nih.gov/books/NBK179288/#chapter6), [emboss](http://emboss.sourceforge.net/), and functioning [BioPython](https://biopython.org/wiki/Getting_Started) and possibly even [BioPerl](https://github.com/bioperl/bioperl-live/blob/master/README.md) installations.  Yes, everything is terrible; there's a reason I recommend starting with IMG.

### Getting a list of UniProt IDs for your genes of interest
...you can do this via a bunch of different methods.  [Blast](https://www.uniprot.org/blast/) on UniProt (or search by Pfam, TIGRfam, etc.), searches of several varieties on [hmmer at EMBL-EBI](https://www.ebi.ac.uk/Tools/hmmer/), etc.  The list of IDs can be submitted to UniProt via [retrive/ID mapping](https://www.uniprot.org/uploadlists/).  A metadata table for the results can be exported - make sure EMBL and RefSeq columns are enabled (they're under Databases: Sequences) - and the scaffold list can be scraped from that.  Note that you can also implement some other crude filters at this point - removing sequences below or above certain cutoffs, for example, or sequences with (or lacking) transmembrane helices.

### Scaffold download from EMBL via `enaDataGet.py`
With a list of scaffolds containing genes of interest, [enaBroswerTools](https://github.com/enasequence/enaBrowserTools) can be used to bulk download those scaffolds from EMBL.  The first step targets non-WGS scaffolds (note: correct the enaDataGet.py path as necessary):
```
#!/bin/bash
# get-embl-genomes.sh
# Read a string with spaces using for loop                                                                                  
while read LINE; do python3 enaDataGet.py -f embl -a $LINE; done < genome-list.txt
```
Run as:
```
%   bash get-embl-genomes.sh 
```
The second list  uses trimmed IDs for WGS sequences (remove the last 6 numbers and sometimes an additional final 0 via regex in emacs or vim).
```
#!/bin/bash                                                                                                                 
# get-embl-wgs-genomes.sh
# Read a string with spaces using for loop                                                                                  
while read LINE; do python3 /Volumes/drink-me/gkenney/enaBrowserTools/python3/enaDataGet.py -f embl -a $LINE; done < genome-list-trimmed.txt
```
Run as:
```
%   bash get-embl-wgs-genomes.sh 
```

Files will be compressed and (when extracted) will have .dat suffixes; this will handle that:
```
%   for g in *.gz; do gunzip $g; done
%   for f in *.dat; do mv -- "$f" "${f%.dat}.embl"; done 
```
### Converting EMBL files to GenBank files via `embl2gbk.py`
To convert EMBL-formatted files into GenBank-formatted files for `genbankr`via a BioPython script::
```
##!/opt/local/bin/python                                                                                                    
# embl2gbk

from Bio import SeqIO
from os import scandir

# will convert all files ending in .embl in the directory
with scandir() as it:
    for entry in it:
        if entry.name.endswith('.embl') and entry.is_file():
            count = SeqIO.convert(entry.name, 'embl', '{}.gb'.format(entry.name[:-5]), 'genbank')
            print("Converted %i records" % count)
```
Run as:
```
%   python embl2gbk.py
```

### Scaffold download from GenBank
With a list of bulk NCBI accession codes for scaffolds of interest, [eUtils](https://www.ncbi.nlm.nih.gov/books/NBK179288/#chapter6) can be used to download the scaffolds.  Some epost/efetch-based scripts for this that I have not yet vetted are on [Biostars](https://www.biostars.org/p/66921/).  There's also a web interface called [Batch Entrez](https://www.ncbi.nlm.nih.gov/sites/batchentrez).  From a given tBLASTn search against NR or WGS, you can also choose "Download"/"GenBank (Complete Sequence)", directly to the right of "Sequences producing significant alignments" on the "Descriptions" panel of the results, and you'll get the results in one ginormous multi-GenBank file.  Note that these must be nucleotide records; a BLASTp query will produce records for single proteins, and those are not suitable for analyzing genome neighborhoods.  Some of the nucleotide records will be huge (entire genomes); you can manually open the Graphics view for any given accession and export the ~50kb around your blast hit as a GenBank file, but that's relatively time-intensive.

### Splitting files with multiple GenBank records via `splitgb.py`
Multi-GenBank files cause issues with `genbankr` in R (though that's a bit downstream), so we've got to split them.  BioPython script for this:
```
##!/opt/local/bin/python                                                                                                    
# splitgb.py                                                                                                   
from Bio import SeqIO
import sys
for rec in SeqIO.parse(sys.argv[1], "genbank"):
    SeqIO.write([rec], open(rec.id + ".gb", "w"), "genbank")
```
To process every .gb file in the directory, run as:
```
%   for file in *.gb ; do python3 splitgb.py $file ; done
```

### gbk2fna
If the annotations are too much of a dumpster fire - poor ORF assignment, for example - you may want to start over with the nucleotide
sequences and annotate them entirely yourself.  If so, and if it's too annoying to track down the nucleic acid-only file, you can extract the sequence via this script.
```
##!/opt/local/bin/python                                                                                                    
#gbk2fna

from Bio import SeqIO
from os import scandir

# will convert all files ending in .gb in the directory
with scandir() as it:
    for entry in it:
        if entry.name.endswith('.gb') and entry.is_file():
            count = SeqIO.convert(entry.name, 'genbank', '{}.fna'.format(entry.name[:-5]), 'fasta')
            print("Converted %i records" % count)
```
Run as:
```
%   python gbk2fna.py
```

### Handling non-standard metadata from RAST, prokka, etc.
A word of caution: some annotation tools like RAST generate GenBank-formatted files that aren't quite standard and that lack important fields - above all, a correct locus_tag identifier.  I've seen this in the [kBase](https://www.kbase.us/) version of [RAST](https://rast.nmpdr.org/rast.cgi), but it may be a larger issue.  Using the [.gff](https://useast.ensembl.org/info/website/upload/gff.html)/[.gff3](https://useast.ensembl.org/info/website/upload/gff3.html) files (_not_ [.gb/.gbk/.gbff](https://www.ncbi.nlm.nih.gov/Sitemap/samplerecord.html)) that can be produced for your newly annotated genome, one can do some terrible sed-based regex stuff to make IDs into locus tags, handle some other weirdness, and generally make something that can be transformed into a halfway passable GenBank file via the emboss tool seqret (available via [brewsci/bio](https://github.com/brewsci/homebrew-bio) on macOS): 
```
%   sed -i '' "s/ID=/locus_tag=/g" *.gff
%   sed -i '' "s/_mRNA//g" *.gff
%   sed -i '' "s/_exon_1//g" *.gff
%   sed -i '' "s/_CDS//g" *.gff
%   sed -i '' "s/Parent=.*\;//g" *.gff
%   sed -i '' "s/Parent=.*\$//g" *.gff
%   seqret -sequence *.fa -feature -fformat gff -fopenfile *.gff -osformat genbank -auto
```
You'll also need to add `source` feature for each scaffold, for which I don't have a great tool at the moment.  To do this, you can add it manually as the first thing under FEATURES in every GenBank file - "NNNNN" is just the scaffold length here, which you'll find as the length in bp on the very first (LOCUS) line.
```
FEATURES
     source          1..NNNNN
```
The protein translations are missing at this stage; we can use some BioPerl adapted from [here](https://github.com/thackl/seq-scripts/blob/master/bin/gb-add-trans) to get translations added back into the "product" tags:
```
#!/usr/bin/env perl                                                                                                                                                                                                       
use strict;                                                                                                                                                                                                               
use Bio::SeqIO;                                                                                                                                                                                                           
use Bio::Tools::CodonTable;                                                                                                                                                                                               
use Data::Dumper;

my(@Options, $verbose, $format, $hypo, $idtag, $sep, $desctags, $blank, $pseudo, $minlen, $gcode, $productlen);
setOptions();

my $in = Bio::SeqIO->new(-fh=>\*ARGV, -format=>$format);
my $out = Bio::SeqIO->new(-fh=>\*STDOUT, -format=>$format);

while (my $seq = $in->next_seq) {
  print STDERR "\rParsing: ",$seq->display_id, "\n";
  my $counter = 0;
  for my $f ($seq->get_SeqFeatures)   {

#    if ($f->primary_tag eq 'gene') {                                                                                                                                                                                     
#          $f->remove_tag('product');                                                                                                                                                                                     
#    }                                                                                                                                                                                                                    
    next unless $f->primary_tag eq 'CDS';

    next unless $f->length >= $minlen;

    next if !$pseudo and $f->has_tag('pseudo');

    my $prod = TAG($f, 'product') || $blank;

    next if !$hypo and $prod eq 'hypothetical protein';

    my $cds = $f->spliced_seq;  # don't forget eukaryotes!                                                                                                                                                                

    $counter++;

    # HANDLE CODON START FOR FUZZY FEATURES!                                                                                                                                                                              
    if ($f->has_tag('codon_start')) {
      my($cs) = $f->get_tag_values('codon_start');
      if ($cs != 1) {
        print STDERR "\t/codon_start=$cs - trimming mRNA!\n";
        $cds = $cds->trunc($cs, $cds->length);
      }
    }
    #END                                                                                                                                                                                                                  

    # DNA -> AA                                                                                                                                                                                                           
    my $tt = $gcode || TAG($f, 'transl_table') || 11;
    print STDERR "\tUsing specified /transl_table=$tt\n" if $verbose && $tt != 1;

    # http://www.bioperl.org/wiki/HOWTO:Beginners#Translating                                                                                                                                                             
    $cds = $cds->translate(-codontable_id => $tt, -complete => 1) if $tt >= 0;

    $f->add_tag_value('translation', $cds->seq);

#    if($productlen && $prod && length($prod) > $productlen){                                                                                                                                                             
#        $f->remove_tag('product');                                                                                                                                                                                       
#        $f->add_tag_value('product', substr($prod, 0, $productlen));                                                                                                                                                     
#    }                                                                                                                                                                                                                    
  }
  $out->write_seq($seq);
}
print STDERR "Done.\n";

#----------------------------------------------------------------------                                                                                                                                                   

sub TAG {
  my($f, $tag) = @_;
  return unless $f->has_tag($tag);
  # Seems new submissions have 2 protein IDs - one useful and one annoying!                                                                                                                                               
  # /protein_id="REF_PRJNA193299:EFAU085_p1001"                                                                                                                                                                           
  # /protein_id="YP_008390691.1"                                                                                                                                                                                          
  return ( grep { ! m/PRJNA/ } $f->get_tag_values($tag) ) [0];
}

#----------------------------------------------------------------------                                                                                                                                                   
# Option setting routines                                                                                                                                                                                                 

sub setOptions {
  use Getopt::Long;

  @Options = (
    {OPT=>"help",      VAR=>\&usage,                       DESC=>"This help"},
    {OPT=>"verbose!",  VAR=>\$verbose, DEFAULT=>0,         DESC=>"Verbose progress"},
    {OPT=>"format=s",  VAR=>\$format,  DEFAULT=>'genbank', DESC=>"Input format"},
    {OPT=>"pseudo!",   VAR=>\$pseudo,  DEFAULT=>1,     DESC=>"Include /pseudo gene, --no-pseudo to disable"},
    {OPT=>"hypo!",     VAR=>\$hypo,    DEFAULT=>1,     DESC=>"Include 'hypothetical protein' genes, --no-hypo to disable"},
    {OPT=>"gcode=i",   VAR=>\$gcode,   DEFAULT=>0,     DESC=>"Force this genetic code for translation (otherwise /transl_table), -1 to disable translation"},
    {OPT=>"productlen=i",  VAR=>\$productlen,  DEFAULT=>'0', DESC=>"Maximum length of product description field, 0 to disable"},
  );
  );

  (!@ARGV) && (usage());

  &GetOptions(map {$_->{OPT}, $_->{VAR}} @Options) || usage();

  # Now setup default values.                                                                                                                                                                                             
  foreach (@Options) {
    if (defined($_->{DEFAULT}) && !defined(${$_->{VAR}})) {
      ${$_->{VAR}} = $_->{DEFAULT};
    }
  }
}

sub usage {
  print "Usage: $0 [options] [genome1.gbk ...] > proteins.faa\n";
  foreach (@Options) {
    printf "  --%-13s %s%s.\n",$_->{OPT},$_->{DESC},
           defined($_->{DEFAULT}) ? " (default '$_->{DEFAULT}')" : "";
  }
  exit(1);
}

#----------------------------------------------------------------------~
```
Run as: 
```
./gb-aa.sh  genome.genbank > genome.gb
```

And now you ought to have something that looks GenBank-ish enough to proceed with.  Finally, note that if you've reannotate things, you'll need to re-ID your list of genes of interest, with whatever locus tags they now have - depending on how you IDed them to begin with, this may be more or less painful.  (Blasting your starting sequences against extracted coding sequences, for example, or running extracted coding sequences against a .hmm via hmmsearch.)  This starts to get pretty project-specific, unfortunately, making it hard to provide a generic guide.