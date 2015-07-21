### Options from the command-line

pG-lt uses command-line options to specify the way in which pG-lt is run across all folders. To change parameters for each folder that relate to alignment quality, sequence download and phylogeny settingsyou must edit the `parameters.csv` and `gene_parameters.csv` in each folder, see the section on [pG-lt parameters](https://github.com/DomBennett/pG-lt/wiki/Parameters). Command-line options can be viewed by typing `run_pglt.py -h`. Options that are available are described below.

>Note, the command-line examples below may use `&` at the end of a command. This is a bash argument (i.e. UNIX only) that tells the computer to run the command in the background. Don't use it in Windows and don't use it if you want to print to screen.

**--details**

Print version and license information to screen.

**--verbose**

Statements printed to `log.txt` will be duplicated and printed to screen also.

**-stages, -s**

Choose the stages pG-lt runs. For example, to run stages 1 (names) to 3 (alignment) only, type: 

```
run_pglt.py -e [YOUR EMAIL] -s 1-3 &
```

**--stats**

When a run is complete, use the stats generator to print the success rate of each folder to screen. For example,  typing `run_pglt.py --stats` in a folder of 421 list-folders produces output like this:

```
  Stage    Not run    Failed    Success
-------  ---------  --------  ---------
      1          0        72        349
      2          0        80        341
      3          3        80        338
      4          8        87        326
```

In this example, 326 of the list-folders produced phylogenies.

**--restart**

You may want to restart analysis from where it last stopped. pG-lt analyses can be several days long (depending on the number of names and studies) and internet connection problems or power outages may prematurely halt an analysis.

To re-run an analysis simply type `run_pglt.py --restart &`. This command will search the current folder for pG-lt related files, and restart the analysis from where it last stopped using parameters originally given.

**--reset**

After an analysis has run you may want to re-run an analysis again but with different parameters. Instead of setting up a new folder with `parameters.csv` and `gene_parameters.csv` you can edit the pG-lt parameters directly in each folder using the reset mode.

After making changes you can then re-run the analysis again using `run_pglt.py --restart`.

The reset mode is an interactive program and is commenced by typing `run_pglt.py --reset`.

```
----------------------------------------------------------------------

                              RESET MODE                              
----------------------------------------------------------------------

    Options:
    1 - Reset to previous stage for all in `folders`
    2 - Change general parameters for all in `folders`
    3 - Change gene parameters for all in `folders`
    4 - Specify `folders` and return to these options
    5 - Restore to defaults for all in `folders`

    By default, `folders` is a list of all pG-lt generated folders in current
    directory. To specify the folders for which you want to change settings,
    select option 4.

    Current directory: [WORKING_DIR]

    To exit, press ctrl+c at any time.
    
Enter option number (1-5): 
```

The reset mode will make changes in all list-folders contained within `'folders'`. To edit, which folders are edited, choose option 4.

With reset mode, you can reset folders to previous stages e.g. resetting a folder to stage 2 will delete all results from stages 3 and 4. You can also change general parameters or gene parameters for each folder.

**--retry**

Sometimes stages will fail for certain list-folders. For example, if there is a loss of internet connection when downloading (either locally or at the server end) then the names and download stages will fail. Or, if gene parameters are too severe, the alignment stage might fail for certain genes and list-folders.

`run_pglt.py --restart` will not re-run stages that have already been shown to fail. If you've made changes to the parameters and you want to retry failed stages again type: `run_pglt.py --restart --retry`.

**-threads, -t**

pG-lt can run multiple folders at the same time by running processes in parallel -- threads. By default, pG-lt will determine how many threads your machine can handle (note, pG-lt cannot do this for Windows machines and instead defaults to 1 thread).

To set the number of threads manually use `-t`. See [threading](https://github.com/DomBennett/pG-lt/wiki/Threading) for more details.