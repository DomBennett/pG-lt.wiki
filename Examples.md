[Here](https://github.com/DomBennett/pG-lt/tree/master/examples) you will find folders containing taxonomic names of birds, bees, mammals, plants and reptiles step up for running pG-lt. You will also find the expected tree for the names given.

The examples are set-up to be fast, they will only generate 10 phylogenies per list of names.

```
-- examples/
        -- bees/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
        -- birds/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
        -- mammals/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
        -- plants/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
        -- reptiles/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
```

To run the examples, you will need to click [here](https://github.com/DomBennett/pG-lt/archive/master.zip) to download the zipped pG-lt repo. Unzip the downloaded folder, and navigate to `examples/` and then type `run_pglt.py -e [YOUR EMAIL]` to run the examples.

Or alternatively via UNIX terminal:

```{bash}
# clone repo
git clone https://github.com/DomBennett/pG-lt.git
# move into examples folder
cd pG-lt/examples
# run the examples (use & to run in background)
run_pglt.py -e [YOUR EMAIL] &
```