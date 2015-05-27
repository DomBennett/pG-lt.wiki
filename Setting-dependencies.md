pG-lt requires external programs to run its pipeline. These are:

* [MAFFT](http://mafft.cbrc.jp/alignment/software/)
* [RAxML](https://github.com/stamatak/standard-RAxML)
* [BLASTN](http://blast.ncbi.nlm.nih.gov/Blast.cgi)

For details on how to install these, see [installing external programs](https://github.com/DomBennett/pG-lt/wiki/Installing-external-programs).

To tell pG-lt where these dependencies are installed on your machine, use `pglt_set_dependencies.py`. Running it by itself will show what dependencies pG-lt already knows about. On my machine it displays this information:

```
----------------------------------------------------------------------
                       Set dependencies                       
----------------------------------------------------------------------
Dependency    Status    Stages required    Path
------------  --------  -----------------  ---------------------------
mafft         Present   3                  /usr/local/bin/mafft
mafftq        Absent    -                  -
mafftx        Absent    -                  -
raxml         Present   4                  /usr/bin/raxml
blastn        Present   2-3                /usr/local/ncbi/blast/bin/blastn
```

The information above shows what dependencies pG-lt knows about, where they are required in the pG-lt pipeline and where on the machine it thinks they are. `mafftx` and `mafftq` are optional external dependencies and are only required for more informed RNA structural alignment.

To tell pG-lt where these dependencies are, you must run `pglt_set_dependencies.py` with `-mafft`, `-mafftq`, `-mafftx`, `-raxml` or `-blastn` followed by their *absolute paths*.

For example, to set the above dependencies on my machine I typed:

```{bash}
pglt_set_dependencies.py -mafft /usr/local/bin/mafft -raxml /usr/bin/raxml -blast /usr/local/ncbi/blast/bin/blastn
```

If you don't know the absolute paths to your dependencies use `which` on a UNIX system and `where` on a Windows machine e.g.

```{bash}
# list each one
(mpe)MacBook-Air:examples djb208$ which mafft
/usr/local/bin/mafft
# or all in one go
pglt_set_dependencies.py -mafft $(which mafft) -raxml $(which raxml) -blast $(which blastn)
``` 