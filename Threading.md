*For large scale parallelisation of pG-lt, see the page on using the [HPC]().*

Threading refers to the running of multiple processes in parallel on a single core in order to reduce runtime. If you're not running Windows, pG-lt will detect the number of CPUs on your machine automatically and minimise the time needed for it to run. If you wish to specify the number of threads pG-lt uses, use the `-t` argument. The more threads provided, the faster a set of folders can be completed. But if you run a program with more threads than CPUs on your computer, this will cause overloading.

pG-lt runs parallelisation at two levels: the folder-level and the within-folder-level. The within-folder-level is produced by the parallelisation methods of MAFFT and RAxML (pthreads version only). The names and download stage cannot be run in parallel as there are limits on the number of URL requests to online servers, pG-lt will always run these stages sequentially. Increasing the number of threads at the within-folder-level reduces the number of folders that can be run at the same time.

Below is a table demonstrating how pG-lt shares out the number of threads provided to it. *N. worker* refers to the number of folders that can be run in parallel and *Threads per worker* is the number of threads each can use. For example, the first row has 10 folders which need to be run and 2 threads are available. In this instance pG-lt only uses 1 worker as it always tries to always use 2 threads as this is the most efficient for MAFFT. (Note if you've installed a sequential version of RAxML then increasing *threads per worker* will have no performance gain.)

Once each worker has 2 threads, then it increases the number of threads. If will only then increase the number of threads per worker if the number of workers would then be greater than the number of folders to be run.

pG-lt should always state the number of threads it is using in the log file.


|**N. folder**|**Threads**|**N. workers**|**Threads per worker**|**Spare**|
|-------------|-----------|--------------|----------------------|---------|
|10|2|1|2|0|
|10|1|1|1|0|
|10|1|1|1|0|
|10|10|5|2|0|
|5|10|5|2|0|
|4|10|4|2|1|
|3|10|3|3|1|
|1|11|1|10|1|