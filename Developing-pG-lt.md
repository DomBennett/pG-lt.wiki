>pG-lt aims to be a modular pipeline that can be developed. Feel free to fork, modify and make pG-lt your own! Who knows maybe one day it could grow up to be.... something else! To help you on your way, here are some important notes but how pG-lt is built and can be run for identifying errors.

#### Table of elements

|**Element** | **Description** |
| ------- | -------- |
|Style|pG-lt uses [PEP8](https://www.python.org/dev/peps/pep-0008/) (although function names are camel case) implemented with [flake8](https://flake8.readthedocs.org/en/2.3.0/) linting.|
|Coverage|pG-lt is on [coveralls](https://coveralls.io/r/DomBennett/pG-lt)|
|Logging|pG-lt uses the [logging](https://docs.python.org/2/library/logging.html) module|
|Testing|pG-lt uses the [unittest](https://docs.python.org/2/library/unittest.html) module. Tests are run for all functions in `stages/` and `tools/`. All test data is available in the `tests/` folder [here](https://github.com/DomBennett/pG-lt/tree/master/tests)|

#### Structure

The pG-lt python package is organised into `stage` and `tools` modules. Each stage module contains a `run()` function that will run the stage, assuming the files and folders are setup correctly e.g. `pglt.stages.alignment_stage.run()` will run the alignment stage. Tools modules are read in by each stage for specific tasks (e.g. interfacing with NCBI or running RAxML).

```{bash}
-- pglt/
    -- stages/
        -- names_stage.py
        -- download_stage.py
        -- alignment_stage.py
        -- phylogeny_stage.py
    -- tools/
        -- setup_tools.py  # create init tempfiles by reading in parameters and names
        -- system_tools.py  # Stager and Runner classes et al for logging and running stages
        -- names_tools.py  # interface with TaxonNamesResolver, generate names dictionary and taxonomic trees
        -- entrez_tools.py  # interface with NCBI
        -- download_tools.py  # Downloader class et al for downloading, parsing and filtering sequences
        -- alignment_tools.py  # Aligner class et al for incremental alignment with MAFFT
        -- phylogeny_tools.py  # Generator class et al for generating supermatrices and running RAxML
        -- special_tools.py  # Misc functions
        -- reseter_tools.py  # Reseter class for modifying already-run folders
   -- dependencies.p  # dictionary of SYSPATHs to BLAST, MAFFT and RAxML (initially empty)
   -- gene_parameters.csv  # default gene parameters in .csv
   -- parameters.csv  # default parameters in .csv
-- run_pglt.py  # global script for running pG-lt
-- set_dependencies.py  # fill dependencies.p dictionary
```

I use `.csv` files for providing parameters because these are user friendly files that anyone can use. Note, please do not commit changes to `dependencies.p`, it should always be an empty dictionary that is then filled with `set_dependencies.py`.

`tempfiles/` is a folder in all `list_folders/`, it contains pickled data related to the progress and parameters of the folder.

```{bash}
allrankids.p  # all the NCBI taxonomic IDs represented by the names given
namesdict.p  # dictionary of names with metadata (ID, rank etc.)
progress.p  # dictionary of progress of each stage: 'not run', 'failed' or 'success'
threads.p  # number of threads the folder can use
genedict.p  # dictionary of gene_parameters.csv
paradict.p  # dictionary of parameters.csv
terms.p   # list of terms given in names.txt
```

#### Command-line options

**--debug**

Use this argument to print more detailed statements into log files. If you want to add statements to this log-stream without affecting user log output, use `logger.debug([STATEMENT])`.

**--clean**

This argument will delete all files and folders created by pG-lt. This is useful if you realise the changes you've made to pG-lt are wrong and you want to run it again with the same parameters without any interference from previous files and folders.

#### Testing

To download, install and test pG-lt on your machine use the following:

```{bash}
# clone
git clone https://github.com/DomBennett/pG-lt.git
# install
cd pglt
python setup.py install
# set deps in local copy
pglt_set_dependencies.py -mafft $(which mafft) -raxml $(which raxml) -blast $(which blastn) -mafftq $(which mafft-qinsi) -mafftx $(which mafft-xinsi) --local --overwrite
# run tests
python setup.py test
```