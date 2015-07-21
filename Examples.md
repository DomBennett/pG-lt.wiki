### Running the examples

[Here](https://github.com/DomBennett/pG-lt/tree/master/examples) you will find folders containing taxonomic names of birds, bees, mammals, plants and reptiles step up for running pG-lt. You will also find the expected tree for the names given.

The examples are set-up to be fast, they will only generate 10 phylogenies per list of names. Their folder structure is as follows:

```
-- examples/
        -- bees/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
            -- comp.jpeg
        -- birds/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
            -- comp.jpeg
        -- mammals/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
            -- comp.jpeg
        -- plants/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
            -- comp.jpeg
        -- reptiles/
            -- names.txt
            -- parameters.csv
            -- gene_parameters.csv
            -- expected.tre
            -- comp.jpeg
```

If you have not already downloaded the Git repo, you can do so by clicking on the 'Download' link in the footer of this page, or with git clone. Unzip the downloaded folder, and navigate to `examples/` and then type `run_pglt.py -e [YOUR EMAIL]` to run the examples.

Or alternatively via UNIX terminal:

```{bash}
# clone repo
git clone https://github.com/DomBennett/pG-lt.git
# move into examples folder
cd pG-lt/examples
# run the examples (use & to run in background)
run_pglt.py -e [YOUR EMAIL] &
```

If you want to increase the number of trees generated, the number of alignments or anything else, you can add new lines to the parameters and gene_parameters CSVs provided -- see [parameter descriptions](https://github.com/DomBennett/pG-lt/wiki/Parameters) for more info.

### Examples' results

The examples were created by taking random samples of names from large, published species-level phylogenies. Although not perfect, with just 10 alignments and phylogenies you are able to generate trees very similar to published trees:


**Bees example**
![Bee trees](https://raw.githubusercontent.com/DomBennett/pG-lt/master/examples/bee/comp.jpeg "Bee trees")

**Bird example**
![Bird trees](https://raw.githubusercontent.com/DomBennett/pG-lt/master/examples/bird/comp.jpeg "Bird trees")

**Mammal example**
![Mammal trees](https://raw.githubusercontent.com/DomBennett/pG-lt/master/examples/mammal/comp.jpeg "Mammal trees")

**Reptile example**
![Reptile trees](https://raw.githubusercontent.com/DomBennett/pG-lt/master/examples/reptile/comp.jpeg "Reptile trees")

**Plant example**
![Plant trees](https://raw.githubusercontent.com/DomBennett/pG-lt/master/examples/plant/comp.jpeg "Plant trees")
>Above trees generated with pG-lt (0.1-beta) in 07/2015 using examples files provided.

>Names missing in pG-lt tree (this is especially true for 'reptile' tree) due to GNR not being able to find them. This may be due to names not having DNA data on GenBank or the use of a non-official synonym. For example, *Alopex lagopus* is now referred to as *Vuples lagopus* hence why it is not in pG-lt generated mammal tree. This issue will soon be fixed once GNR starts working with synonyms ([Git issue logged](https://github.com/GlobalNamesArchitecture/gni/issues/34)).

>Note: published trees are not definitive, they can have errors too.

**References**:

Bee: Danforth, B. N., Cardinal, S., Praz, C., Almeida, E. A. B., & Michez, D. (2013). The impact of molecular data on our understanding of bee phylogeny and evolution. Annual Review of Entomology, 58, 57–78.

Bird: Jetz, W., Thomas, G. H., Joy, J. B., Hartmann, K., & Mooers, A. O. (2012). The global diversity of birds in space and time. Nature, 491(7424), 444–8.

Mammal: Bininda-Emonds, O. R. P., Cardillo, M., Jones, K. E., MacPhee, R. D. E., Beck, R. M. D., Grenyer, R., … Purvis, A. (2007). The delayed rise of present-day mammals. Nature, 446(7135), 507–12.

Reptile: Pyron, R. A., Burbrink, F. T., & Wiens, J. J. (2013). A phylogeny and revised classification of Squamata, including 4161 species of lizards and snakes. BMC Evolutionary Biology, 13(1), 93.

Plant: Durka, W., & Michalski, S. G. (2012). Daphne: a dated phylogeny of a large European flora for phylogenetically informed ecological analyses. Ecology, 93(10), 2297–2297.