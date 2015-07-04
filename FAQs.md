## How would I re-run a single folder?

If pG-lt's pipeline has completed for an entire set of folders, you may want to re-run a single folder (e.g. to retry with more alignments/phylogenies). Taking the [`examples`](https://github.com/DomBennett/pG-lt/wiki/Examples) as an example, let's say you want to re-run just the mammal folder from the alignment stage. In the parent folder, type `run_pglt.py --reset`. This will present you with the reseter mode. Select the 4th option to change which folders to change, type in 'mammal'. Then select the 1st option and type 2 to reset the mammal folder to having just completed the download stage.

### How do I know pG-lt is running?

I've run pG-lt in the background using `run_pglt.py -e [EMAIL] &` -- how do I know it's working?

The first thing to check is the processes that are running on your machine. In UNIX systems, you can do this by typing `top` or `top -u [USERNAME]` if you're running on a shared server. In the list of processes you should see the `run_pglt.py` process and verify it by its PID.

To check that pG-lt is running successfully check the log files. For a UNIX system use your favourite command line editor or cat.

```
# using cat
cat log.txt
cat [list-folder]/1_names/log.txt
# using nano
nano log.txt
nano [list-folder]/1_names/log.txt
# etc ...
```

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