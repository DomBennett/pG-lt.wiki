### Running on a HPC

pG-lt can be run on a High Performance Cluster (HPC) using [open MPI](http://www.open-mpi.org/).

pG-lt can run a 'coarse grain' parallelisation by running each of the list folders separately. An example task farm script written in python can be found in this repo, [pglt_farm.py](https://github.com/DomBennett/pG-lt/blob/master/misc/pglt_farm.py).

To run `pglt_farm.py` you will need to have set-up folders and performed stages 1 and 2 (resolved names and downloaded sequences). You can then run stages 3 and 4 in parallel with a PBS script like this:

```{bash}
#!/bin/bash
#PBS -l select=1:ncpus=12
#PBS -l walltime=00:01:00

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

Stages 1 and 2 can't be run in parallel because of request limits on the NCBI server.