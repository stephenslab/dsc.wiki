In this tutorial we will use DSC to compare methods implemented in [R](https://cran.r-project.org/) for location parameter estimations, based on this [DSCR example](https://github.com/stephens999/dscr/blob/master/vignettes/one_sample_location.rmd). Material used in this document can be found in [DSC2 vignettes repo](https://github.com/stephenslab/dsc2/tree/master/vignettes/one_sample_location).

## DSC Specification
The DSC problem is to assess location parameter estimation methods via simulation studies. We will simulate data under normal distribution and *t* distribution with 2 degrees of freedom; then estimate the location parameter using mean and median, and finally compare the performance of estimators by computing the difference between the estimate and the underlying parameter. The problem is fully specified in DSC2 language below:

```yaml
  simulate:
      exec: rnorm.R, rt.R
      seed: R(1:10)
      params:
          n: 1000
          true_mean: 0, 1
      return: x, true_mean
  
  estimate:
      exec: mean.R, median.R
      params:
          x: $x
      return: mean
  
  mse:
      exec: MSE.R
      params:
          mean_est: $mean
          true_mean: $true_mean
      return: mse
  
  DSC:
      run: simulate *
           estimate *
           mse
      exec_path: R/scenarios, R/methods, R/scores
      output: dsc_result
```

All computational routines in this DSC are R scripts (each with one line of code!), located in directories as specified in the `DSC::exec_path` entry of the configuration file. Contents of these R scripts are:

```r
  ==> ../vignettes/one_sample_location/R/methods/mean.R <==
  mean = mean(x)
  
  ==> ../vignettes/one_sample_location/R/methods/median.R <==
  mean = median(x)
  
  ==> ../vignettes/one_sample_location/R/scores/MSE.R <==
  mse = (mean_est-true_mean)^2
  
  ==> ../vignettes/one_sample_location/R/scenarios/rt.R <==
  # produces n random numbers from t with df=2 and  with specified mean
  x=true_mean+rt(n,df=2)
  
  ==> ../vignettes/one_sample_location/R/scenarios/rnorm.R <==
  # produces n random numbers from normal with specified mean
  x=rnorm(n,mean=true_mean)
  
```

It is important to ensure the parameter names and return variable names match between R script and DSC files. For example the `simulate` block involves computational routines `rnorm.R` and `rt.R`, both take parameters `n` and `true_mean` and generate a new variable `x` as return value (the other return variable `true_mean` already exists as an input parameter). The R script, `rnorm.R`, is ` x = rnorm(n, mean = true_mean)`, which uses the input parameters `n` and `true_mean` on the right hand side to produce `x` on the left hand side, as the return value of the `simulate` block. The same holds for `rt.R` which is `x = true_mean + rt(n, df = 2)`.

The `DSC::run` entry reflects a typical DSC setup where `simulate` creates *scenarios* under various settings, `estimate` applies various *methods* to analyze data and `mse` is a *score* that measures the performance of different methods. They are connected by `*` to allow for all possible combinations of computational steps from these 3 blocks.

## Run DSC
To execute the DSC on a computer using 8 CPU threads,

```
dsc exec settings.dsc -j8
```
```
INFO: Constructing DSC from settings.dsc ...
INFO: Running DSC jobs ...
simulate_1+estimate_1+mse_1: 100% [========================] 3 0.9/s in 00:00:03
simulate_1+estimate_2+mse_1: 100% [========================] 3 0.9/s in 00:00:03
simulate_2+estimate_1+mse_1: 100% [========================] 3 0.9/s in 00:00:03
simulate_2+estimate_2+mse_1: 100% [========================] 3 1.0/s in 00:00:03
DSC: 100% [================================================] 4 0.3/s in 00:00:12
INFO: Building output database dsc_result.rds ...
INFO: DSC complete!
INFO: Elapsed time 15.789 seconds.
```

In this example the results will be stored in `dsc_result.rds`. These files contain the same information only differing in format. We will discuss the output in detail in the [next tutorial](02-Exploring-DSC-Output). 

## Re-run DSC
DSC keeps track of commands that has been executed before so that if you re-run the same DSC command it will skip computational steps if there is no change in DSC configuration file. For example if you rerun this command it will end quickly:

```
dsc exec settings.dsc -j8
```
```
INFO: Constructing DSC from settings.dsc ...
INFO: Running DSC jobs ...
simulate_1+estimate_1+mse_1: 100% [=======================] 3 20.8/s in 00:00:00
simulate_1+estimate_2+mse_1: 100% [=======================] 3 20.9/s in 00:00:00
simulate_2+estimate_1+mse_1: 100% [=======================] 3 21.1/s in 00:00:00
simulate_2+estimate_2+mse_1: 100% [=======================] 3 20.4/s in 00:00:00
DSC: 100% [================================================] 4 6.1/s in 00:00:00
INFO: Building output database dsc_result.rds ...
INFO: DSC complete!
INFO: Elapsed time 3.548 seconds.
```

Notice the last line of output records elapsed time of 3.548 seconds, compared to 15.789 seconds in the first run. If you want to ignore existing cache you can use the `-f` switch to force DSC start afresh:

```
dsc exec settings.dcs -j8 -f
```
