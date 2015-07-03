## How to install a pG-lt

**Required python libraries**

* Python 2.7 (on UNIX systems by default, else see [Windows installation instructions](https://www.python.org/downloads/windows/))
* [dendropy](https://pythonhosted.org/DendroPy/) library
* [taxon-names-resolver](https://github.com/DomBennett/TaxonNamesResolver) library
* [numpy](http://docs.scipy.org/doc/numpy/user/install.html) library
* [biopython](http://biopython.org/DIST/docs/install/Installation.html) library
* [tabulate](https://pypi.python.org/pypi/tabulate) library

**With [Pip](https://pip.pypa.io/en/latest/installing.html)**

```{bash}
# UNIX system
sudo pip install pglt
# Windows system
pip install pglt
```

This will install pG-lt along with all dependent python libraries. This is the easiest option, other methods require downloading and installing each dependent python library

**Through [Git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git)**

```{bash}
# download repo and place in folder called pG-lt
git clone https://github.com/DomBennett/pG-lt.git
# move to new folder
cd pG-lt
# run setup
python setup.py install
```

Before installing via Git, you will have to ensure you've installed all the dependent libraries listed above. Also, note using Git will install the development copy of pG-lt rather than a stable release version.

Alternatively, if you do not have Git installed, click this [link](https://github.com/DomBennett/pG-lt/archive/master.zip) to download the zipped repo manually.

**Checking your installation**

When pG-lt is installed you should be able to type `run_pglt.py --details` to see the version and details about the program. (For Windows uses, if running these commands opens a text editor, you'll need to change the default program for running `.py` files. Right click on a `.py`, select properties and change default program to python.)

After installation, you will now have to set the external dependencies (non-python library programs).
* [Installing external programs](https://github.com/DomBennett/pG-lt/wiki/Installing-external-programs)
* [Setting dependencies](https://github.com/DomBennett/pG-lt/wiki/Setting-dependencies)