### Welcome!

'[phyloGenerator][pG]-light' or `pG-lt` is a python package for the automated
generation of phylogenies from multiple lists of taxon names.

The package implements a pipeline that uses 'mass phylogeny estimation' to
generate distributions of phylogenies from multiple sequences and alignments
with minimum human-input.

The pipeline consists of four stages: names resolution, sequence download,
sequence alignment and phylogeny estimation.

pG-lt is a member of the [phyloGenerator][pG] family.

For a basic install and run, type the following in a UNIX shell:

```{bash}
# download and install the pG-lt python package
pip install pglt
# set dependencies
pglt_set_dependencies.py -mafft [PATH TO MAFFT] -blastn [PATH TO BLASTN] -raxml [PATH TO RAXML]
# run! (assuming the folders are set-up correctly)
run_pglt.py -e [YOUR EMAIL ADDRESS] &
```

Baffled? To learn more click on the links on the right -->

**Features**

* One-line implementation: `run_pglt.py -e [EMAIL ADDRESS]`
* Automatic or user specified parameters
* Fuzzy taxonomic name matching
* Automatic outgroup selection
* Heuristic gene selection
* Automatic sequence download with taxonomic context
* Heuristic alignment and phylogeny checking
* Rate partitioning between genes and codon positions
* HPC compatible
* Runs on Windows, OSX and Linux

**External dependencies**

* Alignment tools: [MAFFT][mafft] and stand-alone [BLAST][blast]
* Phylogeny tools: [RAxML][raxml]

**Current version**

1.0.0

**License**

GPL v.2

**Authors**

[Dom Bennett][db], [Will Pearse][wp], [Lawrence Hudson][lh],
[Gerard Gorman][gg] and [Andy Purvis][ap]

<!-- References -->
[db]: https://github.com/DomBennett
[wp]: https://github.com/willpearse
[lh]: https://github.com/quicklizard99
[gg]: https://github.com/ggorman
[ap]: https://github.com/AndyPurvis
[pG]: http://willpearse.github.io/phyloGenerator/
[wiki]: https://github.com/DomBennett/pG-lt/wiki
[mafft]: http://mafft.cbrc.jp/alignment/software/
[raxml]: https://github.com/stamatak/standard-RAxML
[blast]: http://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download
