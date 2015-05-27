### How do I view my tree?

Find a good tree visualisation software such as [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) or copy and paste the text file into an online [Newick tree viewer](http://www.trex.uqam.ca/index.php?action=newick).

Or use R:
```{R}
# read in phylogenetics library
library(ape)
# read in consensus and plot
tree <- read.tree('consensus.tre')
plot(tree)
# read in distribution and plot
trees <- read.tree('distribution.tre')
plot(trees)
```