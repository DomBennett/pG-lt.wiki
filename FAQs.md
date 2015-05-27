### How do I view my tree?

Find a good tree visualisation software (e.g. [FigTree](http://tree.bio.ed.ac.uk/software/figtree/)) or copy and paste the text file into an online Newick tree viewer (e.g. [Trex](http://www.trex.uqam.ca/index.php?action=newick), [ETE](http://etetoolkit.org/treeview/) or [phylodendron](http://iubio.bio.indiana.edu/treeapp/treeprint-form.html)).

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