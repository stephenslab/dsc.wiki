DSC2 implements DSC by executing DSC script via command line program `dsc`. The program currently has two subcommands (use `dsc -h` to view them).

```
usage: dsc [-h] [--version] {exec,rm} ...

Implementation of Dynamic Statistical Comparisons

positional arguments:
  {exec,rm}
    exec      Execute DSC
    rm        Remove output of given steps

optional arguments:
  -h, --help  show this help message and exit
  --version   show program's version number and exit
```

## `dsc exec`
This is the command to execute a DSC script. Available options are:

```
usage: dsc exec [-h] [-s str [str ...]] [-o str] [-j N] [-f] [-v {0,1,2,3,4}]
                dsc_file

positional arguments:
  dsc_file              DSC file

optional arguments:
  -h, --help            show this help message and exit
  -s str [str ...], --sequence str [str ...]
                        DSC sequence to be executed. It will override the
                        DSC::run entry when specified. Multiple sequences are
                        allowed. Each input should be a quoted string defining
                        a valid DSC sequence. Multiple such strings should be
                        separated by space. (default: None)
  -o str                DSC output filename/directory. When used, it will
                        override the specification in DSC script (default:
                        None)
  -j N                  Number of concurrent processes allowed. (default: 1)
  -f                    Force executing DSC afresh regardless of already
                        created results. (default: False)
  -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                        Output error (0), warning (1), info (2), debug (3) and
                        trace (4) information. (default: 2)
```
* `-s` specifies which particular DSC sequence to run. See this [section](https://github.com/stephenslab/dsc2/wiki/04-Multiple-DSC-Sequences#execute-sequences-from-command-line) for an example.
*  `-j` specifies number of CPU threads to use. Parallelization in DSC is powered by [celery](http://www.celeryproject.org/). Due to the overhead of celery, for lightweight tasks with small number of parallelable jobs it is possible that `-j 1` (default, which does not use celery) is faster than `-j N`, N > 1.
*  `-o` changes the default output filename / directory specified in the DSC script.
*  `-f` forces executing DSC without using existing cache and runtime signature. During a DSC execution, cache files of intermediate output and runtime signatures of parameters are saved so that future re-runs of the same computational routine will be skipped. The `-f` option forces DSC to ignore existing cache and run the entire procedure afresh.
*  `-v` controls verbosity level. Default level is 2. If you encounter error messages you can increase the verbosity level to output more information to diagnose the cause.

## `dsc rm`
This subcommand can search and remove output from some DSC steps:

```
usage: dsc rm [-h] [-s str [str ...]] [-v {0,1,2,3,4}] dsc_file

positional arguments:
  dsc_file              DSC file

optional arguments:
  -h, --help            show this help message and exit
  -s str [str ...], --step str [str ...]
                        DSC steps whose output are to be removed. Multiple
                        steps are allowed. Each step should be a quoted string
                        defining a valid DSC step, in the format of
                        "block_name[step_index]". Multiple such steps should
                        be separated by space. (default: None)
  -o str                DSC output filename/directory. There is no need to set
                        it unless it is different from that specified in the
                        DSC script (default: None)
  -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                        Output error (0), warning (1), info (2), debug (3) and
                        trace (4) information. (default: 2)

```
* `-s` specifies which particular DSC step to remove
* `-o` specifies the filename / directory of the output data to remove from

In order to remove data properly, the dsc result database (defined in `dsc_file`) must be accessible to `dsc rm`.
