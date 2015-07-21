### Log files

pG-lt records all its operations in log files. Within the parent folder, a log file is created that lists the basic parameters and progress of the current run.

Via a UNIX terminal you can see the progress of your pG-lt run by typing `cat log.txt` which will print something like:

```
----------------------------------------------------------------------
pG-lt version v0.1-beta, Copyright (C) 2015 Bennett
----------------------------------------------------------------------
This program comes with ABSOLUTELY NO WARRANTY. This is free software,
and you are welcome to redistribute it under certain conditions.
For more details, type `run_pglt.py --details`.
----------------------------------------------------------------------

---------------------------- Run details -----------------------------
Running on [login-3] [Linux-2.6.32-504.1.3.el6.x86_64-x86_64-with-redhat-6.4-Santiago]
Python [2.7.3 (default, Nov 26 2012, 13:17:44)
[GCC 4.4.6 20120305 (Red Hat 4.4.6-4)]]
Using [1] threads with [0] spare
Using [dominic.john.bennett@gmail.com] as Entrez email
Running stages ['1', '2']
Working with the following [421] folders:
```

Additionally, within each list-folder log files are produced in each stage folder. For example below is a log file for a successfully executed names stage.

```
----------------------------------------------------------------------
Stage [1] started at [Friday, 05 December 2014 04:05PM]
----------------------------------------------------------------------
Stage 1: Names resolution
Searching for taxids ....
------TaxonNamesResolver:Start------
------TaxonNamesResolver:End------
Generating names dictionary ....
Finding an outgroup ....
Generating taxonomic tree ....
Unresolved names:
Stage finished. Resolved [28] names including outgroup.
----------------------------------------------------------------------
Stage [1] finished at [Friday, 05 December 2014 04:06PM]
----------------------------------------------------------------------
```

If a list-folder seems to have halted unexpectedly, check the log files in its stage folders to determine the cause.