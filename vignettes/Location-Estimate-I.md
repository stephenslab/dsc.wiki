### DSC setup
This minimal example shows comparison of location parameter estimation methods. It is a re-implementation of a [DSCR example](https://github.com/stephens999/dscr/blob/master/vignettes/one_sample_location.rmd) in DSC2 framework. Below is a list of contents involved:

```
  ├── R
  │   ├── methods
  │   │   ├── mean.R
  │   │   └── median.R
  │   ├── scenarios
  │   │   ├── rnorm.R
  │   │   └── rt.R
  │   └── scores
  │       └── MSE.R
  └── settings.yaml
```

Contents of R scripts are:

```r
  ==> ../vignettes/one_sample_location/R/methods/mean.R <==
  mean = mean(x)
  
  
  ==> ../vignettes/one_sample_location/R/methods/median.R <==
  mean = median(x)
  
  ==> ../vignettes/one_sample_location/R/scores/MSE.R <==
  mse = (mean_est-true_mean)^2
  
  ==> ../vignettes/one_sample_location/R/scenarios/rt.R <==
  # produces n random numbers from t with df=2 and  with specified mean
  x=mean+rt(n,df=2)
  
  ==> ../vignettes/one_sample_location/R/scenarios/rnorm.R <==
  # produces n random numbers from normal with specified mean
  x=rnorm(n,mean=mean)
  
```

And the dsc configuration file  `settings.yaml`:

```yaml
  simulate:
      level: 1
      exe: rnorm.R, rt.R
      seed: R(1:5)
      params:
          n: 1000
          mean: 0, 1
      return: x, mean
  
  estimate:
      level: 2
      exe: mean.R, median.R
      params:
          x: {.}$x
      return: mean
  
  mse:
      exe: MSE.R
      params:
          mean_est: {2}$mean
          true_mean: {1}$mean
      return: mse
  
  DSC:
      scenario: simulate
      method: estimate
      score: mse
      runtime:
          exe_path: R/scenarios, R/methods, R/scores
          output: one_sample_location
  
```

A basic configuration file should have 4 sections: `scenario`, `method`, `score`, and `runtime`. The first 3 sections **require** two **reserved** parameters: `exe` and `return`. In addition to these keywords one need to specify the parameters involved in running the benchmarking commands. All parameters in the `runtime` section are reserved.

### Run DSC
```
dsc execute -c settings.yaml
```

```
  MESSAGE: Setup scenarios ...
  MESSAGE: Apply methods ...
  MESSAGE: Compute scores ...
```

3 files are be produced in the process:

```
  simple_method.h5  simple_scenario.h5  simple_score.h5
```

Contents of these files can be examined via `dsc show` or visualized via `dsc viz` ... (TBA) ...
