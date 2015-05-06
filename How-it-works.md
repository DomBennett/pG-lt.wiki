pG-lt aims to be an automated phylogeny generating pipeline. To this end, it uses an approach to phylogeny generation called 'Mass Phylogeny Estimation'. This is essentially a bootstrap approach, that avoids the influence of poor or mis-labeled sequences; makes use of the full range of available sequence data; accounts for alignment and phylogeny generating errors by downloading multiple sequences, generating multiple alignments and from these creating distributions of phylogenies.

pG-lt's pipeline has four stages: names resolution, sequence download, sequence alignment and phylogeny generation.


## 1. Names resolution

Large lists of names will always have spelling errors. Furthermore taxonomic names are not always definitive, there are often synonyms and defunct names in use. To account for this, pG-lt first runs all names against [Global Names Resolver](http://resolver.globalnames.biodinfo.org/), an API for fuzzy-matching names found in taxonomic databases on the web.

pG-lt matches names to NCBI taxonomic IDs (TIDs). To maximise sequence download, pG-lt chooses TIDs by identifying taxonomically unique lineages in the lists of names. For example, in a list of mammals species if only one mammal were a marsupial, than instead of using the TID for that marsupial species pG-lt would use the TID for all marsupials.

At this stage, pG-lt will use the downloaded taxonomic information for each name to generate a taxonomic tree for use as a constraint tree -- if specified by the user. By default, the taxonomic tree will be resolved from the family level up, this can be changed by the user by specifying the ranks used with the `taxonomic_constraint` -- see the [parameters page](https://github.com/DomBennett/pG-lt/wiki/Parameters).

pG-lt uses the python package `taxon-names-resovler` at this stage. For more details on how it works, visit its [wiki](https://github.com/DomBennett/TaxonNamesResolver/wiki/How-does-it-work%3F).

![pG-lt framework](https://raw.githubusercontent.com/DomBennett/pG-lt/master/misc/pG-lt%20framework.jpg "pG-lt framework")