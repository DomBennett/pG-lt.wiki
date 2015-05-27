At its most basic, all that is required for pG-lt to run is a list of taxonomic names (these must be scientific names). pG-lt is built to generate phylogenies over multiple lists of names but these must be placed in separate folders. For example, if you had two lists for which you wished to create phylogenies they must be organised so:

```
-- parent_directory/
    -- list1_folder/
        -- list1.txt
    -- list2_folder/
        -- list2.txt
```

To then run pG-lt, open a terminal/command prompt, navigate to the `parent_directory/` and type:

```
run_pglt.py -e [YOUR EMAIL]
```

This will initiate the pG-lt pipeline which will run each of the lists of names sequentially for each stage. The only parameter you must supply is your email, with the `-e` -- this informs NCBI of who is downloading sequence data.

After a successful run, you will find the results of each stage saved in stage folders for each of the lists, like so:

```
-- parent_directory/
    -- list1_folder/
        -- list1.txt
        -- 1_names/
            [results from the names stage]
        -- 2_download/
            [results from the download stage]
        -- 3_alignment/
            [results from the alignment stage]
        -- 4_phylogeny/
            -- consensus.tre
            -- distribution.tre
            -- taxontree.tre
    -- list2_folder/
        -- list2.txt
        -- 1_names/
            [results from the names stage]
        -- 2_download/
            [results from the download stage]
        -- 3_alignment/
            [results from the alignment stage]
        -- 4_phylogeny/
            -- consensus.tre
            -- distribution.tre
            -- taxontree.tre
```

The distributions of generated trees are held in `distirbution.tre` and the majority-rule consensus tree (without branch lengths) is held in `consensus.tre`

And.... that's it!

See the [advanced section](https://github.com/DomBennett/pG-lt/wiki/Advanced-usage) for more details of how to change parameters and re-run code.

Or see the [example section](https://github.com/DomBennett/pG-lt/wiki/Examples) to try out pG-lt using set-up names and folders.
