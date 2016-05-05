This is an enhanced version of [the Quick Start tutorial](01-Quick-Start) to demonstrate the use of multiple sequences in DSC. Material used in this document can be found in [DSC2 vignettes repo](https://github.com/stephenslab/dsc2/tree/master/vignettes/one_sample_location_winsor).

## DSC Specification and Execution
The DSC problem is similar to what we have previously worked on, i.e. comparison of location parameter estimation methods. This time we simulate data under *t* distribution (df = 2) and Cauchy distribution. Then before estimating location parameter using mean or median method, there is an **optional** `transform` step where we provide two methods for *Winsorization*. This results in two possible DSC sequences:

*  simulate -> estimate -> score
*  simulate -> transform -> estimate -> score

The DSC problem is fully specified as:

```yaml
  simulate:
      exec: rt.R, rcauchy.R
      seed: R(1:5)
      params:
          n: 1000
          true_loc: 0, 1
      return: x, true_loc

  transform:
      exec: winsor1.R, winsor2.R
      params:
          x: $x
          exec[1]:
              fraction: 0.05
          exec[2]:
              multiple: 3
      return: x

  estimate:
      exec: mean.R, median.R
      params:
          x: $x
      return: loc

  mse:
      exec: MSE.R
      params:
          mean_est: $loc
          true_mean: $true_loc
      return: mse

  DSC:
      run: simulate *
           (transform * estimate, estimate) *
           mse
      exec_path: R
      output: dsc_result
```

where Winsorization routines in `transform` block are:

```r
  ==> ../vignettes/one_sample_location_winsor/R/winsor1.R <==
  ##  replace the extreme values with limits
  winsor1 <- function (x, fraction=.05)
  {
     if(length(fraction) != 1 || fraction < 0 ||
           fraction > 0.5) {
        stop("bad value for 'fraction'")
     }
     lim <- quantile(x, probs=c(fraction, 1-fraction))
     x[ x < lim[1] ] <- lim[1]
     x[ x > lim[2] ] <- lim[2]
     return(x)
  }
  x = winsor1(x, fraction)

  ==> ../vignettes/one_sample_location_winsor/R/winsor2.R <==
  ## move the datapoints that are x times the absolute deviations from mean
  winsor2 <- function (x, multiple=3)
  {
     if(length(multiple) != 1 || multiple <= 0) {
        stop("bad value for 'multiple'")
     }
     med <- median(x)
     y <- x - med
     sc <- mad(y, center=0) * multiple
     y[ y > sc ] <- sc
     y[ y < -sc ] <- -sc
     return(y + med)
  }
  x = winsor2(x, multiple)

```

To execute the DSC on a computer using 8 CPU threads,

```
dsc exec settings.dsc -j8
```

```
INFO: Constructing DSC from settings.dsc ...
INFO: Running DSC jobs ...
simulate_1+transform_1+estimate_1+mse_1: 100% [===============] 4 33.6/s in 00:00:00
simulate_1+transform_1+estimate_2+mse_1: 100% [===============] 4 34.8/s in 00:00:00
simulate_1+transform_2+estimate_1+mse_1: 100% [===============] 4 33.7/s in 00:00:00
simulate_1+transform_2+estimate_2+mse_1: 100% [===============] 4 33.6/s in 00:00:00
simulate_2+transform_1+estimate_1+mse_1: 100% [===============] 4 33.6/s in 00:00:00
simulate_2+transform_1+estimate_2+mse_1: 100% [===============] 4 34.3/s in 00:00:00
simulate_2+transform_2+estimate_1+mse_1: 100% [===============] 4 33.1/s in 00:00:00
simulate_2+transform_2+estimate_2+mse_1: 100% [===============] 4 32.1/s in 00:00:00
DSC: 100% [====================================================] 8 7.1/s in 00:00:01
simulate_1+estimate_1+mse_1: 100% [===========================] 3 34.3/s in 00:00:00
simulate_1+estimate_2+mse_1: 100% [===========================] 3 32.9/s in 00:00:00
simulate_2+estimate_1+mse_1: 100% [===========================] 3 33.7/s in 00:00:00
simulate_2+estimate_2+mse_1: 100% [===========================] 3 33.8/s in 00:00:00
DSC: 100% [====================================================] 4 9.3/s in 00:00:00
INFO: Building output database dsc_result.rds ...
INFO: DSC complete!
INFO: Elapsed time 37.049 seconds.
```
It can be recognized from the output that two DSC sequence are executed, as expected.

## Performance of `mean` Method

*FIXME: obsolete text below because the output format has since changed; need to update the content with the new `shinydsc` output*

For demonstration, we focus on Cauchy data location parameter estimation using mean method where `true_loc = 0` and `seed = 1`

```
dsc query dsc_result.db -i true_loc__rcauchy_r seed__rcauchy_r loc__mean_r mse__mse_r -f "true_loc__rcauchy_r = 0" "seed__rcauchy_r = 1"
```

```
  true_loc__rcauchy_r	seed__rcauchy_r	loc__mean_r	mse__mse_r
  0	1	-0.6418044917297597	0.41191300560449523
  0	1	0.18807067859389393	0.03537058014676775
  0	1	0.2974280983040085	0.08846347366073895
```

There are 3 lines of output: one corresponds to no Winsorization on data, and the other two correspond to two methods of Winsorization.

### No Winsorization
To view result without Winsorization:

```
dsc query dsc_result.db -i true_loc__rcauchy_r seed__rcauchy_r loc__mean_r mse__mse_r -f "true_loc__rcauchy_r = 0" "seed__rcauchy_r = 1" "fraction__winsor1_r is null" "multiple__winsor2_r is null"
```

```
  true_loc__rcauchy_r	seed__rcauchy_r	loc__mean_r	mse__mse_r
  0	1	-0.6418044917297597	0.41191300560449523
```

### Replace with limits
This version of Winsorization replaces data points below 5% or beyond 95% percentile with values on these percentiles:

```
dsc query dsc_result.db -i true_loc__rcauchy_r seed__rcauchy_r fraction__winsor1_r loc__mean_r mse__mse_r -f "true_loc__rcauchy_r = 0" "seed__rcauchy_r = 1"
```

```
  true_loc__rcauchy_r	seed__rcauchy_r	fraction__winsor1_r	loc__mean_r	mse__mse_r
  0	1	0.05	0.2974280983040085	0.08846347366073895
```

### Replace with deviations from mean
This version of Winsorization replaces data points outside 3 times absolute deviations with mean with `mean * 3sd`:

```
dsc query dsc_result.db -i true_loc__rcauchy_r seed__rcauchy_r multiple__winsor2_r loc__mean_r mse__mse_r -f "true_loc__rcauchy_r = 0" "seed__rcauchy_r = 1"
```

```
  true_loc__rcauchy_r	seed__rcauchy_r	multiple__winsor2_r	loc__mean_r	mse__mse_r
  0	1	3	0.18807067859389393	0.03537058014676775
```

We see from error scores of the 3 methods that Winsorization 2 performs best.

## Performance of `median` Method
Median method is robust to outliers and is in fact a better method than any mean-based methods for this application. Winsorization did not have an impact on the median of data, as shown below, where estimates are identical with / without any Winsorization, and consequently the error score.

```
dsc query dsc_result.db -i true_loc__rcauchy_r seed__rcauchy_r loc__median_r mse__mse_r -f "true_loc__rcauchy_r = 0" "seed__rcauchy_r = 1"
```

```
  true_loc__rcauchy_r	seed__rcauchy_r	loc__median_r	mse__mse_r
  0	1	0.08146936413332778	0.006637257292288755
  0	1	0.08146936413332778	0.006637257292288755
  0	1	0.08146936413332778	0.006637257292288755
```
## Execute Sequences from Command Line

In order to enforce reproduciblily, DSC disallows passing any input parameters from command line. However it is possible to specify DSC sequence to be executed via command interface, because this wil not change any parameters or files defined in the DSC script. To override default DSC sequence, for example:
```
dsc exec settings.dsc -s 'simulate[1] * estimate[1]'
```

```
INFO: Load command line DSC sequence: simulate[1] * estimate[1]
INFO: Constructing DSC from settings.dsc ...
INFO: Running DSC jobs ...
simulate_1+estimate_1: 100% [=================================] 2 45.2/s in 00:00:00
DSC: 100% [===================================================] 1 17.0/s in 00:00:00
INFO: Building output database dsc_result.rds ...
INFO: DSC complete!
INFO: Elapsed time 0.319 seconds.
```

