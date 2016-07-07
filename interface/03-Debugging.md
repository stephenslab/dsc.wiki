## Intermediate scripts
Under the hood, DSC2 generates R, Python or Shell scripts based on computational routines provided in `exec` entries and executes these scripts to complete the computational tasks. When there is an error from provided computational routine the DSC procedure will fail. However the automatically generated script will be saved to disk and DSC2 will point you to the script in question so that you can debug interactively. For example, I mess with this R script by adding an undefined function to it: 

```r
undefined_foo_showoff()
score = function(est, truth){
  return(sqrt(mean((est-truth)^2)))
}
result = score(est, truth)
```
And the DSC run fails:
```
INFO: Constructing DSC from settings.dsc ...
INFO: DSC exported to settings.html
simulate_1+shrink_1+beta_score_1:   0.0% [>                                                          ]  in 00:00:00

Error: could not find function "undefined_foo_showoff"
Execution halted
ERROR: Failed to process statement "sos_run('simulate_1+shrink_1+beta_score_1')": Failed to execute process
"R(r'''## BEGIN code auto-gener...1.0\n\n''')\n"
Failed to execute script. The script is saved to /home/gaow/GIT/software/dsc2/vignettes/ash/.sos/beta_score_1_0.R. Please use command "Rscript --default-packages=datasets,methods,utils,stats,grDevices,graphics  /home/gaow/GIT/software/dsc2/vignettes/ash/.sos/beta_score_1_0.R" under /home/gaow/GIT/software/dsc2/vignettes/ash to test it.
```
In the error message you see that the problematic script is saved to `.sos/beta_score_1_0.R`. You can run this script to debug without having to worry about the input / output because DSC automatically completed it. Then you can apply the fix to your original script and re-run the benchmark.

## Log files
The run-time information are kept in greater detail in `*.log` file. For the example above you should see `settings.log` generated for the DSC run. You can look into the log file for more run-time information and perform diagnostics.
