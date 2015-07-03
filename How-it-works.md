## How does it work?

pG-lt aims to be an automated phylogeny generating pipeline. To this end, it uses an approach to phylogeny generation called 'Mass Phylogeny Estimation'. This is essentially a bootstrap approach, that avoids the influence of poor or mis-labeled sequences; makes use of the full range of available sequence data; accounts for alignment and phylogeny generating errors by downloading multiple sequences, generating multiple alignments and from these creating distributions of phylogenies.

pG-lt's pipeline has four stages: names resolution, sequence download, sequence alignment and phylogeny generation.

![pG-lt framework](https://raw.githubusercontent.com/DomBennett/pG-lt/master/misc/pG-lt%20framework.jpg "pG-lt framework")
**Figure 1**: *Each stage has its own box, the names and download stages require internet access. The alignment and phylogeny stages can be run in parallel (either through threading or HPC). Blue boxes indicate the products of each stage, green indicate the internal products, yellow indicate the external dependencies.*

### 1. Names resolution

Large lists of names will always have spelling errors. Furthermore taxonomic names are not always definitive, there are often synonyms and defunct names in use. To account for this, pG-lt first runs all names against [Global Names Resolver](http://resolver.globalnames.biodinfo.org/), an API for fuzzy-matching names found in taxonomic databases on the web.

pG-lt matches names to NCBI taxonomic IDs (TIDs). To maximise sequence download, pG-lt chooses TIDs by identifying taxonomically unique lineages in the lists of names. For example, in a list of mammals species if only one mammal were a marsupial, than instead of using the TID for that marsupial species pG-lt would use the TID for all marsupials.

At this stage, pG-lt will use the downloaded taxonomic information for each name to generate a taxonomic tree for use as a constraint tree -- if specified by the user. By default, the taxonomic tree will be resolved from the family level up, this can be changed by the user by specifying the ranks used with the `taxonomic_constraint` -- see the [parameters page](https://github.com/DomBennett/pG-lt/wiki/Parameters).

pG-lt uses the python package `taxon-names-resovler` at this stage. For more details on how it works, visit its [wiki](https://github.com/DomBennett/TaxonNamesResolver/wiki/How-does-it-work%3F).

![TIDs](https://raw.githubusercontent.com/DomBennett/TaxonNamesResolver/master/example.jpg "Determining the TIDs")

**Figure 2**: *If these names in this taxonomic tree were used to generate a phylogenetic tree (disclaimer: these names are purely demonstrative, a phylogeny can't really be made with them!), then for B.subtilis the TID would be 2 (Eubacteria), A thaliana 33090 (Viridiplantae), C. tytonis 311790 (Afrotheria) etc.*

### 2. Download

Sequences are downloaded from Genbank by gene by TID. Genes for download are automatically identified by pG-lt using the default [gene parameters](https://github.com/DomBennett/pG-lt/blob/master/pglt/gene_parameters.csv), if none are given.

pG-lt will first perform a strict search in Genbank, searching only the gene name taxonomic ID search fields. If no sequences are found, it then loosens its strictness by searching other field names. In cases, where large numbers of sequences match the search criteria (e.g. a search for humans and COI returns very large numbers of sequences), pG-lt filters out sequences by returning only those that overlap with `votesize` number of sequences using BLAST.

Often, genes stored in Genbank are not overlapping as sequences may represent different sections of the same gene. To avoid this problem, pG-lt ensures that sequences downloaded overlap by using BLAST to identify unique clusters among all sequences downloaded for a single gene. Separate clusters are saved separately to prevent alignment between non-overlapping sequences. Any sequences that do not form part of a cluster are discarded.

### 3. Alignment

pG-lt uses a incremental seed alignment. For each gene cluster a random set of sequences are selected and aligned, if the alignment is successful -- as determined by the gene parameters provided -- the alignment procedure will add more sequences to the alignment, align and test the alignment until all species with gene cluster sequence are represented. This process is repeated `naligns` times for each gene cluster downloaded.

The 'goodness' of an alignment is determined by three gene parameters: `minlen`, `maxgaps` and `minoverlap`. The first is simply the total length of the alignment including overhangs. The second is the minimum number of gaps, not counting extensions, this will usually be greater for RNA sequences. The third and most important, is the minimum overlap. This is the mean number of overlapping nucleotides across the whole alignment. See [parameters](https://github.com/DomBennett/pG-lt/wiki/Parameters) and example below.

![Alignment check](https://raw.githubusercontent.com/DomBennett/pG-lt/master/misc/alignment-check.jpg "Alignment check")
**Figure 3**. *Three examples of alignments with each of the keys stats reported length: (L), number of gaps (G) and overlap (O). Each sequence is 20 nucleotides. Overlap measures the number of nucleotides of a sequence that overlap with other sequences in the alignment. Imagining that `maxgaps` is 5 and `minoverlap` is 15, then alignments A and C pass, while B and D fail. Although B and C have the same number of gaps across the alignment, C just passes because its gaps are spread across two sequences rather than one. D fails on two counts: too many gaps and too little overlap.*

### 4. Phylogeny

Random alignments for each gene cluster are selected and converted into a supermatrix. This supermatrix is partitioned by gene cluster and also by codon partition if specified in the gene parameters.

At the names stage an outgroup will have been identified and a taxonomic tree will have been created. If specified in parameters, these will be used to constrain the phylogeny building process. By default, the taxonomic tree is resolved from the family level up.

Using these parameters `nphylos` trees are generated and saved to a file called `distribution.tre`. pG-lt also generates a majority rule consensus without branch lengths from this distribution and saves it to `consensus.tre`.

Poor trees are filtered using the `rttstat` -- see [parameters](https://github.com/DomBennett/pG-lt/wiki/Parameters). If a tree has very high root-to-tip (rtt) variance than it's likely the phylogeny is poor because it implies every species has evolved at extremely different rates. Whereas, in fact it is more likely that there has been an alignment error making some species appear to have changed a lot more quickly than others. By default, pG-lt ignores all trees whose `rttstat` (calculated as the coefficient of variation of root-to-tip distances) is greater than 0.5, as this is the maximum found for sampled trees from TreeBase.

![RTT-stat-demo](https://raw.githubusercontent.com/DomBennett/pG-lt/master/misc/rtt-stat-demo.jpeg "Demonstrating the RTT stat")
**Figure 4**. *Two examples of trees where the root-to-tip (RTT) variance differs markedly. On left, a near ultrametric tree whose `rttstat` is less than 0.01 (0 means no variance). On right, two species have 'changed' at a much fast rate than others in the tree, leading to high RTT variance.*