### Running on a HPC

pG-lt can be run on a High Performance Cluster (HPC) using [open MPI](http://www.open-mpi.org/). It runs a 'coarse grain' parallelisation by running each of the list folders separately. An example task farm script written in python can be found in this repo, [pglt_farm.py](https://github.com/DomBennett/pG-lt/blob/master/misc/pglt_farm.py).

To run `pglt_farm.py` you will need to have set-up folders and performed stages 1 and 2 (resolved names and downloaded sequences). You can then run stages 3 and 4 in parallel with a PBS script like this:

```{bash}
#!/bin/bash
#PBS -l select=1:ncpus=12:mpiprocs=6:ompthreads=2
#PBS -l walltime=24:00:00

# ensure relevant modules are loaded e.g. mpi, intel-suite ...
# ensure farm script path is added
# to run: qsub -v folder='abs_path_to_parent_folder' 'script_name'.sh

# find pglt_farm.py in $PATH
FARMSCRIPT='path/to/farm/script'
# run $FARMSCRIPT with an absolute path to a parent folder
FOLDER=${folder}
echo 'Running with' $FOLDER
mpiexec python $FARMSCRIPT $FOLDER
```

The PBS script `select=1:ncpus=12:mpiprocs=6:ompthreads=2` selects one core of 12 CPUs. For each CPU, it runs a single process which requires 2 threads (2x6=12). In this case, a process is the running of a single `list_folder`, running both MAFFT and RAxML in parallel with 2 threads. N.B. make sure your using the pthreads version of RAxML if you do this, otherwise use `select=1:ncpus=12:mpiprocs=12:ompthreads=1` to run 12 `list_folders` in parallel making sure `-threads` is 1.

This, `walltime=24:00:00`, will mean the pG-lt pipeline will run for only 1 day. If the pipeline does not complete in that time, you can simply submit the script again. The pG-lt is cummulative and it will automatically restart from where it last stopped. Use the `--reset` tool to force pG-lt to re-run stages.

Stages 1 and 2 can't be run in parallel because of request limits on the NCBI server.