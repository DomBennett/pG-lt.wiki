*This is the hardest part of getting pG-lt setup! I can only offer help and general advice on how to get these programs installed, not many of them have simple download-and-double-click installs. So, if you don't already have them installed I'd thoroughly recommend taking your time, making yourself a cup of tea and preparing yourself for Luddite-esque anti-computer fury.*

## [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)

### Windows

First, check your bits! Type `dxdiag` into the Windows start button and press enter. You should get a box that appears and tells you about your machine. If you have a 32-bit version of Windows, I'm sorry but there are no executables of RAxML that will run for you (you'll only be able to run stages 1 to 3 in the pG-lt pipeline). If it's 64-bit, then you're good.

Click [here](https://github.com/stamatak/standard-RAxML/archive/master.zip) to download the latest version of RAxML. Unzip the folder, and navigate to the 'Windows executables' folder. Choose an executable (if you don't know which one to choose, stick with raxmlHPC, otherwise read the manual) and copy it to a suitable folder where you keep programs. To find out its path, right-click and select properties. Copy the absolute path and add it to pG-lt using `pglt_set_dependencies.py`. (Use the right-click to paste in command prompt.).

## [MAFFT](http://mafft.cbrc.jp/alignment/software/)

### Windows

Click [here](http://mafft.cbrc.jp/alignment/software/windows_without_cygwin.html) to download either the 32-bit or 64-bit version of MAFFT. This will download a folder containing a `.bat` file that will act like an exexcutable. As for RAxML, move its folder to a folder where you keep programs, find the absolute path to the `.bat` and add it to pG-lt using `pglt_set_dependencies.py -mafft [PATH-TO-BAT]\mafft.bat`.

Note Windows MAFFT does not support qinsi and xinsi.

## Nucleotide BLAST

### Windows

Follow these [instructions](http://www.ncbi.nlm.nih.gov/books/NBK52637/) to install. Then use `where blastn` in command prompt to find the path to blastn. Add to pG-lt with `pglt_set_dependencies.py -blastn [PATH-TO-BLASTN]\blastn`.