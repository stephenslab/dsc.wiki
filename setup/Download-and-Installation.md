## Package Installation
### Binary releases
TBA

### Source compile
TBA

## Interface Preview
You can test your `dsc2` installation by viewing its interface via `dsc -h`:

```
  usage: dsc [-h] [--version] {execute,show} ...
  
  Implementation of Dynamic Statistical Comparisons
  
  positional arguments:
    {execute,show}
      execute       Execute DSC
      show          Explore DSC benchmark data
  
  optional arguments:
    -h, --help      show this help message and exit
    --version       show program's version number and exit
  
```

and `dsc execute -h`:

```
  usage: dsc execute [-h] [-v {0,1,2,3,4}] dsc_file
  
  positional arguments:
    dsc_file              DSC file
  
  optional arguments:
    -h, --help            show this help message and exit
    -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                          Output error (0), warning (1), info (2), debug (3) and
                          trace (4) information. (default: None)
  
```
