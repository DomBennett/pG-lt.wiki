### Command line options

```
usage: run_pglt.py [-h] [-email EMAIL] [--restart] [--retry] [--reset]
                   [--stats] [-threads THREADS] [-stages STAGES] [--verbose]
                   [--details] [--debug] [--clean]

optional arguments:
  -h, --help            show this help message and exit
  -email EMAIL, -e EMAIL
                        please provide email for NCBI
  --restart             restart pipeline if stopped
  --retry               if restarting, retry failed stages and folders?
  --reset               open reset mode to change files and folders
  --stats               get stats on status of folders
  -threads THREADS, -t THREADS
                        number of threads, default '-1', will use all
                        available on machine
  -stages STAGES, -s STAGES
                        stages to run, default '1-4'
  --verbose             increase output verbosity
  --details             display information about the program
  --debug               log warnings (developer only)
  --clean               remove all pG-lt files and folders (developer only)
```

### Reset mode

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

### Stats output

```
  Stage    Not run    Failed    Success
-------  ---------  --------  ---------
      1          0        72        349
      2          0        80        341
      3          3        80        338
      4          8        87        326
```

### Threading