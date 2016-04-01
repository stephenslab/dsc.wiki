## Package Installation
### Install conda
```
wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
bash Miniconda-latest-Linux-x86_64.sh
```

### PIP release
```
pip install dsc2
```

### Source compile
```
conda install scipy pandas pytables sympy psutil
pip install rpy2
```

## Interface Preview
You can test your `dsc2` installation by viewing its interface via `dsc -h`:

```
  usage: dsc [-h] [--version] {execute,query} ...
  
  Implementation of Dynamic Statistical Comparisons
  
  positional arguments:
    {execute,query}
      execute        Execute DSC
      query          Explore DSC benchmark data
  
  optional arguments:
    -h, --help       show this help message and exit
    --version        show program's version number and exit
  
```

and `dsc execute -h`:

```
<<<<<<< HEAD
  usage: dsc execute [-h] [-j jobs] [-d] [-f] [-v {0,1,2,3,4}] dsc_file
=======
  usage: dsc execute [-h] [-j jobs] [-d] [-v {0,1,2,3,4}] dsc_file
>>>>>>> 8a15d9c8ae172d535a114eefcb274006b24b5c7a
  
  positional arguments:
    dsc_file              DSC file
  
  optional arguments:
    -h, --help            show this help message and exit
    -j jobs               Number of concurrent processes allowed. (default: 1)
    -d                    "dryrun" mode. (default: False)
<<<<<<< HEAD
    -f                    Force executing DSC afresh regardless of already
                          created results. (default: False)
=======
>>>>>>> 8a15d9c8ae172d535a114eefcb274006b24b5c7a
    -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                          Output error (0), warning (1), info (2), debug (3) and
                          trace (4) information. (default: 2)
  
```
