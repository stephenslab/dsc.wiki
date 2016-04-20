DSC2 implements DSC by executing DSC script via command line program `dsc`. The program currently has two subcommands (use `dsc -h` to view them).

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

## `dsc execute`
This is the command to execute a DSC script. Available options are:

```
usage: dsc execute [-h] [-s str [str ...]] [-j jobs] [-d] [-f]
                   [-v {0,1,2,3,4}]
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
  -j jobs               Number of concurrent processes allowed. (default: 1)
  -d                    "dryrun" mode. (default: False)
  -f                    Force executing DSC afresh regardless of already
                        created results. (default: False)
  -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                        Output error (0), warning (1), info (2), debug (3) and
                        trace (4) information. (default: 2)
```
* `-s` specifies which particular DSC sequence to run. See this [section](https://github.com/stephenslab/dsc2/wiki/04-Multiple-DSC-Sequences#execute-sequences-from-command-line) for an example.

*  `-j` specifies number of CPU threads to use. Parallelization in DSC is powered by [celery](http://www.celeryproject.org/). Due to the overhead of celery, for lightweight tasks with small number of parallelable jobs it is possible that `-j 1` (default, which does not use celery) is faster than `-j N`, N > 1.
*  `-d` turns on the *dryrun* mode. In this mode DSC does not execute any jobs; rather it checks sanity of input DSC script and requirement of computational environment. It is recommended that any DSC script should *dryrun* first to check for sanity and report potential problems upfront.
*  `-f` forces executing DSC without using existing cache and runtime signature. During a DSC execution, cache files of intermediate output and runtime signatures of parameters are saved so that future re-runs of the same computational routine will be skipped. The `-f` option forces DSC to ignore existing cache and run the entire procedure afresh.
*  `-v` controls verbosity level. Default level is 2. If you encounter error messages you can increase the verbosity level to output more information to diagnose the cause.

## `dsc query`
This subcommand provides a simple interface to interact with results from DSC, saved in a SQLite database. Available options are:

```
  usage: dsc query [-h] [-i [item [item ...]]] [-f [filter [filter ...]]]
                   [-g [group_by [group_by ...]]] [-d delimiter] [-p precision]
                   [-v {0,1,2,3,4}]
                   db

  positional arguments:
    db                    DSC database

  optional arguments:
    -h, --help            show this help message and exit
    -i [item [item ...]]  Items to display (SQLite functions supported).
                          (default: [])
    -f [filter [filter ...]]
                          Filter criteria (in SQLite syntax, plus two special
                          functions "exclude" and "include"). (default: [])
    -g [group_by [group_by ...]]
                          Items to form groups by which output will be reported.
                          (default: [])
    -d delimiter          Delimiter of output data. (default: )
    -p precision          Controls displayed precision of float numbers.
                          (default: None)
    -v {0,1,2,3,4}, --verbosity {0,1,2,3,4}
                          Output error (0), warning (1), info (2), debug (3) and
                          trace (4) information. (default: 2)

```

Please refer to a [dedicated tutorial](02-Exploring-DSC-Output) for detailed usage of the query command. As you might have assumed, this command is a wrapper for queries in SQL. However it is heavily customized and the behavior can be quite different despite of its resemblance to SQL on the face value. If you have some knowledge in SQL and want to understand and customize the queries, you can increase verbosity level to `-v 3` to output the underlying query and edit it to achieve your purpose.
