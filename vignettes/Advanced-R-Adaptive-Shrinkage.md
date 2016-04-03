This is a more advanced application of DSC with R codes. We demonstrate in this tutorial features of DSC2 including:

*  Inline code as input parameters
*  Alias: for executables, parameters and return values
*  R library installation and version check

## DSC Problem
The DSC problem is based on the [ASH example](https://github.com/stephens999/dscr/blob/master/vignettes/dsc_shrink.rmd) of DSCR. Material to run this tutorial can be found in [DSC2 vignettes repo](https://github.com/stephenslab/dsc2/tree/master/vignettes/ash). Description below is copied from the DSCR vignette.

To illustrate we consider the problem of shrinkage, which is tackled by the [ashr package](http://www.github.com/stephens999/ashr). The input to this DSC is a set of estimates `\hat\beta`, with associated standard errors `s`. These values are estimates of actual (true) values for `\beta`, so the meta-data in this case are the true values of beta. Methods must take`\hat\beta` and `s` as input, and provide as output "shrunk" estimates for `\beta` (so output is a list with one element, called `beta_est`, which is a vector of estimates for `\beta`). The score function then scores methods on their RMSE comparing `beta_est` with `\beta`. We will also use the score function to assess the accuracy of estimates of parameter `\pi_0`.

First define a [datamaker](https://github.com/stephenslab/dsc2/blob/master/vignettes/ash/bin/datamaker.R) which simulates true values of `\beta` from a user-specified normal mixture, where one of the components is a point mass at 0 of mass `\pi_0`, which is a user-specified parameter. It then simulates `\hat\beta \sim N(\beta_j,s_j)` (where `s_j` is again user-specified). It returns the true `\beta` values as meta-data, and the estimates `\hat\beta` and `s` as input-data.

Now define a [method wrapper](https://github.com/stephenslab/dsc2/blob/master/vignettes/ash/bin/runash.R) for the `ash` function from the `ashr` package. Notice that this wrapper does not return output in the required format - it simply returns the entire ash output.

Then add a generic (can be used to deal with both `\pi` and `\beta`) [score function](https://github.com/stephenslab/dsc2/blob/master/vignettes/ash/bin/score.R).

## DSC Specification
The problem is fully specified in DSC2 language below:

```yaml
  simulate:
      exec: datamaker.R
      seed: R(1:5)
      params:
          g: Asis(ashr::normalmix(c(2/3,1/3),c(0,0),c(1,2))),
             Asis(ashr::normalmix(rep(1/7,7),c(-1.5,-1,-0.5,0,0.5,1,1.5),rep(0.5,7))),
             Asis(ashr::normalmix(c(1/4,1/4,1/3,1/6),c(-2,-1,0,1),c(2,1.5,1,1)))
          min_pi0: 0
          max_pi0: 1
          nsamp: 1000
          betahatsd: 1
          .alias: args = RList()
      return: data, true_beta = R(data$meta$beta), true_pi0 = R(data$meta$pi0)
  
  shrink:
      exec: runash.R
      params:
          input: $data
          args: Asis(list(mixcompdist="normal")),
                Asis(list(mixcompdist="halfuniform"))
      return: ash_data, beta_est = R(ash_data$PosteriorMean), pi0_est = R(get_pi0(ash_data))
  
  beta_score:
      exec: score.R
      .alias: score_beta
      params:
          beta_true: $true_beta
          beta_est: $beta_est
          .alias: est = beta_est, truth = beta_true
      return: result
  
  pi0_score:
      exec: score.R
      .alias: score_pi0
      params:
          pi0_est: $pi0_est
          pi0: $true_pi0
          .alias: est = pi0_est, truth = pi0
      return: result
  
  DSC:
      run: simulate *
           shrink *
           (beta_score, pi0_score)
      R_libs: stephens999/ashr (1.0.0+)
      exec_path: bin
      output: dsc_result
```

This is a more complicated example. It is suggested that you walk through every DSC block, cross-referencing the corresponding R code for [datamaker](https://github.com/stephenslab/dsc2/blob/master/vignettes/ash/bin/datamaker.R), [method wrapper](https://github.com/stephenslab/dsc2/blob/master/vignettes/ash/bin/runash.R) and [score function](https://github.com/stephenslab/dsc2/blob/master/vignettes/ash/bin/score.R) to figure out how DSC2 communicates with your R program.

### `simulate` block
## Run DSC
```
dsc execute settings.yaml -j8
```

```
  INFO: Constructing DSC from settings.yaml ...
  INFO: R library devtools (1.10.0) is available
  INFO: R library ashr (1.0.13) is available
  INFO: Running DSC jobs ...
  simulate_1+shrink_1+beta_score_1: 100% [======================] 3 0.2/s in 00:00:14
  DSC: 100% [===================================================] 1 0.1/s in 00:00:14
  simulate_1+shrink_1+pi0_score_1: 100% [=======================] 3 0.8/s in 00:00:03
  DSC: 100% [===================================================] 1 0.3/s in 00:00:03
  INFO: Building summary database dsc_result.csv.gz & dsc_result.db ...
  INFO: DSC complete!
  INFO: Elapsed time 21.314 seconds.
```

```
dsc query dsc_result.db
```

```
  INFO: Columns in DSC:
  [text] __input__
  [text] __output__
  [integer] betahatsd__datamaker_r
  [text] data__datamaker_r
  [text] g__datamaker_r
  [integer] max_pi0__datamaker_r
  [integer] min_pi0__datamaker_r
  [integer] nsamp__datamaker_r
  [integer] seed__datamaker_r
  [text] true_beta__datamaker_r
  [text] true_pi0__datamaker_r
  [text] args__runash_r
  [text] ash_data__runash_r
  [text] beta_est__runash_r
  [text] pi0_est__runash_r
  [text] result__score_beta
  [integer] result__score_pi0
```

```
dsc query dsc_result.db -i seed__datamaker_r result__score_beta -f "g__datamaker_r like '%rep%rep%'" "args__runash_r like '%halfuniform%'"
```

```
  seed__datamaker_r	result__score_beta
  1	0.6909455453928235
  2	0.7255326817717048
  3	0.7099999290309491
  4	0.5936403917764022
  5	0.7035020235683211
```

```
dsc query dsc_result.db -i seed__datamaker_r result__score_pi0 -f "g__datamaker_r like '%rep%rep%'" "args__runash_r like '%halfuniform%'"
```

```
  seed__datamaker_r	result__score_pi0
  1	0.21139495512660222
  2	0.16763317210482054
  3	0.2802943920660846
  4	0.18671055088595057
  5	0.2642262843596683
```

**FIXME: need to show the results better.**
