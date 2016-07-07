## Intermediate scripts
Under the hood, DSC2 generates R, Python or Shell scripts based on computational routines provided in `exec` entries and executes these scripts to complete the computational tasks. When there is an error in provided computational routine the DSC procedure will fail.  

```r
undefined_foo_showoff()
score = function(est, truth){
  return(sqrt(mean((est-truth)^2)))
}
result = score(est, truth)
```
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