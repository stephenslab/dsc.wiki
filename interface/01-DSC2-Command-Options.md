DSC2 implements DSC by executing DSC script via command line program `dsc`, and browse results via command line program `dsc-viz`.

## `dsc`
This is the command to execute a DSC script. Available options are (listed via `dsc -h`):


```
usage: dsc [-h] [--version] [-v {0,1,2,3,4}] [-s str [str ...]] [-o str] [-f]
           [--recover] [-j N] [--host str] [-r str [str ...]]
           DSC file

Implementation of Dynamic Statistical Comparisons

positional arguments:
  DSC file

optional arguments:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                        Output error (0), warning (1), info (2), debug (3) and
                        trace (4) information.
  -s str [str ...], --sequence str [str ...]
                        DSC sequence to be executed. It will override the
                        DSC::run entry when specified. Multiple sequences are
                        allowed. Each input should be a quoted string defining
                        a valid DSC sequence. Multiple such strings should be
                        separated by space.
  -o str                DSC output filename/directory. When used, it will
                        override the specification in DSC script

Execute DSC:
  -f                    Force executing DSC ignoring existing results.
  --recover             Recover DSC based on names (not contents) of existing
                        files.
  -j N                  Number of concurrent processes allowed.
  --host str            URL of Redis server for distributed computation.

Remove DSC:
  -r str [str ...], --to_remove str [str ...]
                        DSC steps whose output are to be removed. Multiple
                        steps are allowed. Each step should be a quoted string
                        defining a valid DSC step, in the format of
                        "block_name[step_index]". Multiple such steps should
                        be separated by space.
```

* `-s` specifies which particular DSC sequence to run. See this [section](https://github.com/stephenslab/dsc2/wiki/04-Multiple-DSC-Sequences#execute-sequences-from-command-line) for an example.
*  `-j` specifies number of CPU threads to use. You may run DSC in parallel on a single desktop, or on distributed computer system that runs `Redis` server / worker (FIXME: link to tutorial), in which case `--host` will have to be specified.
*  `-o` changes the default output filename / directory specified in the DSC script.
*  `-f` forces executing DSC without using existing cache and runtime signature. During a DSC execution, cache files of intermediate output and runtime signatures of parameters are saved so that future re-runs of the same computational routine will be skipped. The `-f` option forces DSC to ignore existing cache and run the entire procedure afresh.
*  `--recover` executes DSC using only existing cache but not runtime signature -- it will skip existing files by file name, without trying to figure out if the file property has been changed. This is useful when files are migrated from one computational system to another: `--recover` prevents DSC from re-running due to change of file properties in this case.
*  `-v` controls verbosity level. Default level is 2. If you encounter error messages you can increase the verbosity level to output more information to diagnose the cause.
*  `-r` will remove some DSC steps as specified. In order to remove data properly, the dsc result database (defined in `DSC File`) must be accessible.


## `dsc-viz`
This tool can search and perform queries on DSC results:

```
usage: dsc-viz [-h] [--version] -t str -q str [str ...] [-o str] [--no-header]
               DSC output database

Implementation of Dynamic Statistical Comparisons (the visualization module)

positional arguments:
  DSC output database

optional arguments:
  -h, --help           show this help message and exit
  --version            show program's version number and exit

Output query:
  -t str               Name of master table to query from.
  -q str [str ...]     Queries to run. Please see DSC2 documentation for
                       details.
  -o str               Patterns of desired output columns. Please see DSC2
                       documentation for details.
  --no-header          Do not display header in output
```