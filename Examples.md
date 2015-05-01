[Here](https://github.com/DomBennett/pG-lt/tree/master/examples) you will find folders containing taxonomic names of birds, bees, mammals, plants and reptiles step up for running pG-lt.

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

To run the examples, you will need to click the 'Download Zip' button. Unzip the downloaded folder, and navigate to `examples/`. To run type `run_pglt.py -e [YOUR EMAIL]`.