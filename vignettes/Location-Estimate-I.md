## DSC Setup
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
  x=true_mean+rt(n,df=2)
  
  ==> ../vignettes/one_sample_location/R/scenarios/rnorm.R <==
  # produces n random numbers from normal with specified mean
  x=rnorm(n,mean=true_mean)
  
```

And the dsc configuration file  `settings.yaml`:

```yaml
  simulate:
      exec: rnorm.R, rt.R
      seed: R(1:5)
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
      work_dir: one_sample_location
      output: dsc_test
  
```

The **run** sequence in the DSC section reflects a typical DSC setup where `simulate` creates *scenarios* under various settings, `estimate` applies various *methods* to analyze data and `mse` is a *score* that measures the performance of different methods. They are connected by `*` to allow for all possible combinations of computational steps from these 3 blocks.

## Add New Method
The example above contains 3 DSC blocks, `simulate`, `estimate` and `mse`. It is straightforward to incorporate new computational routines into existing blocks, or add additional blocks if the new routine does not resemble existing routines in interface (i.e., input parameters and return values).

For example we want to add a new routine for location estimate via the *Winsorized* mean. The routine is implemented as `winsor.R`:

```r
  mean = winsor.mean(x, trim = trim, na.rm = TRUE)
```

Note that this routine requires an additional parameter `trim` that does not exist in any old routines. Adding it to current DSC requires minimal changes to the DSC file and we do it in two flavors which will result in the same outcome. In practice a DSC task may often be implemented in multiple flavors; one should always try to adopt a flavor that is most logically clear and succinct.

### Add to existing block
We change the `estimate` block to the following:

```yaml
  estimate:
      exec: mean.R, median.R, winsor.R
      params:
          x: $x
          exec[3]:
              trim: 0.1, 0.2
      return: mean
  
```

Note that we appended the new executable `winsor.R` to the `exe` entry, along with an executable specific parameter specification in the `params` section to assign two possible values to `trim` which essentially provides two versions of Winsorization for comparison.

### Add a new block
We keep the `estimate` block the same but we add a new block `estimate_winsor`, and modify the **run** sequence in the DSC section to use this new block:

```yaml
  estimate_winsor:
      exec: winsor.R
      params:
          x: $x
  	      trim: 0.1, 0.2
      return: mean
  
  DSC:
      run: simulate *
           (estimate, estimate_winsor) *
           mse
  
```

In the **run** sequence, the previous `estimate` and the new `estimate_winsor` blocks will be executed in parallel to each other, both taking input from `simulate` block and generating output for `mse` block.

## Run DSC
**(TBA)**

```
dsc execute -c settings.yaml
```

```
  MESSAGE: ...
```

Contents of DSC output can be examined via `dsc show` or visualized via `dsc viz` ...
