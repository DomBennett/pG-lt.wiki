### A modular pipeline that can be developed

Feel free to fork, modify and make pG-lt your own! To help you on your way, here are some important notes but how pG-lt is built and can be run for identifying errors.

**--debug**

Use this argument to print more detailed statements into log files. If you want to add statements to this log-stream without affecting user log output, use `logger.debug([STATEMENT])`.

**--clean**

This argument will delete all files and folders created by pG-lt. This is useful if you realise the changes you've made to pG-lt are wrong and you want to run it again with the same parameters.

**Downloading and testing**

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

**Style**

pG-lt uses [PEP8](https://www.python.org/dev/peps/pep-0008/) (although function names are camel case) implemented with [flake8](https://flake8.readthedocs.org/en/2.3.0/) linting.

**Coverage**

pG-lt is on [coveralls](https://coveralls.io/r/DomBennett/pG-lt)