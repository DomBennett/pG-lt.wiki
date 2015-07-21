### Installing phylogeny and alignment software

If you have RAxML, MAFFT and BLAST+ on your machine, you can skip this step and move on to [setting dependencies](https://github.com/DomBennett/pG-lt/wiki/Setting-dependencies).

>This is the hardest part of getting pG-lt setup! I can only offer help and general advice on how to get these programs installed, not many of them have simple download-and-double-click installs. So, if you don't already have them installed I'd thoroughly recommend taking your time, making yourself a cup of tea and preparing yourself for Luddite-esque anti-computer fury.

#### [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)

pG-lt can work with both sequential and pthreads versions of RAxML (not MPI version!), which one to choose depends on how you want to parallelise your pipeline. The sequential version does not run in parallel (1 thread) while the pthreads version does (2+ threads). I would recommend the pthreads version, as pG-lt by default will provide 2 threads per `list_folder`, as 2 threads is optimal for MAFFT. For more details see [threading](https://github.com/DomBennett/pG-lt/wiki/Threading) and [HPC](https://github.com/DomBennett/pG-lt/wiki/HPC).

**UNIX**

For Mac users see [RAxML in five steps for OS X](http://www.sfu.ca/biology2/staff/dc/raxml/).

For Ubuntu users you can simply:

```{bash}
sudo apt-get install raxmlHPC
```

(But this above may not install the latest version of RAxML.)

Otherwise, you will need to download the [RAxML zipped folder](https://github.com/stamatak/standard-RAxML/archive/master.zip) and compile an executable. You can copy this executable to the system path (if you know how) or store the executable into a programs folder and tell pG-lt where it can find it using: `pglt_set_dependencies.py -raxml [PATH-TO-RAXML]/raxml`. Otherwise, if it is on your system path use `which raxml` to find where it is installed.

**Windows**

First, check your bits! Type `dxdiag` into the Windows start button and press enter. You should get a box that appears and tells you about your machine. If you have a 32-bit version of Windows, I'm sorry but there are no executables of RAxML that will run for you (you'll only be able to run stages 1 to 3 in the pG-lt pipeline). If it's 64-bit, then you're good.

Click [here](https://github.com/stamatak/standard-RAxML/archive/master.zip) to download the latest version of RAxML. Unzip the folder, and navigate to the 'Windows executables' folder. Choose an executable (if you don't know which one to choose, stick with raxmlHPC, otherwise read the manual) and copy it to a suitable folder where you keep programs. To find out its path, right-click and select properties. Copy the absolute path and add it to pG-lt using `pglt_set_dependencies.py`. (Use the right-click to paste in command prompt.).

#### [MAFFT](http://mafft.cbrc.jp/alignment/software/)

**UNIX**

For Mac users you can install using `.pkg` available [here](http://mafft.cbrc.jp/alignment/software/macstandard.html).

For Ubuntu users you can:

```{bash}
sudo apt-get install mafft
```

Otherwise follow these [instructions](http://mafft.cbrc.jp/alignment/software/linux.html) for other Linux distributions.

Once installed use each of the following to point pG-lt to the installations of the different MAFFT executables:

```{bash}
# for mafft
pglt_set_dependencies.py -mafft [PATH-TO-MAFFT]
# for mafft-xinsi
pglt_set_dependencies.py -mafftx [PATH-TO-MAFFTX]
# for mafft-qinsi
pglt_set_dependencies.py -mafftq [PATH-TO-MAFFTQ]
```

**Windows**

Click [here](http://mafft.cbrc.jp/alignment/software/windows_without_cygwin.html) to download either the 32-bit or 64-bit version of MAFFT. This will download a folder containing a `.bat` file that will act like an exexcutable. As for RAxML, move its folder to a folder where you keep programs, find the absolute path to the `.bat` and add it to pG-lt using `pglt_set_dependencies.py -mafft [PATH-TO-BAT]\mafft.bat`.

Note Windows MAFFT does not support qinsi and xinsi.

#### Nucleotide BLAST

**UNIX**

Follow these [instructions](http://www.ncbi.nlm.nih.gov/books/NBK52640/) to install. Then use `which blastn` in terminal to find the path to blastn. Add to pG-lt with `pglt_set_dependencies.py -blastn [PATH-TO-BLASTN]/blastn`.


**Windows**

Follow these [instructions](http://www.ncbi.nlm.nih.gov/books/NBK52637/) to install. Then use `where blastn` in command prompt to find the path to blastn. Add to pG-lt with `pglt_set_dependencies.py -blastn [PATH-TO-BLASTN]\blastn`.