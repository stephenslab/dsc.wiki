The [Quick Start](01-Quick-Start) example contains 3 DSC blocks, `simulate`, `estimate` and `mse`. Suppose we now have a new computational routine for location estimate via the *Winsorized* mean. The routine is implemented as `winsor.R`:

```r
  mean = psych::winsor.mean(x, trim = trim, na.rm = TRUE)
```

There are two ways to incorporate this new computational routine into DSC: either by adding it to the existing `estimate` block, or by adding a new block. For `winsor.R` there is an additional parameter `trim` which does not exist in `estimate`. We will show here two flavors to update, both involving minimal changes to the DSC file and result in the same outcome. In practice one should always try to adopt a flavor that is most logically clear and succinct.

## Add Steps to Existing Block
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

where we appended the new executable `winsor.R` to the `exec` entry, along with an executable specific parameter specification in the `params` section to assign two possible values to `trim` which essentially provides two versions of Winsorization for comparison.

To run the new DSC,

```
dsc exec settings_add_method_v1.dsc -j8 
```

```
INFO: Constructing DSC from settings_add_method_v1.dsc ...
INFO: Running DSC jobs ...
simulate_1+estimate_1+mse_1: 100% [=======================] 3 18.0/s in 00:00:00
simulate_1+estimate_2+mse_1: 100% [=======================] 3 17.9/s in 00:00:00
simulate_1+estimate_3+mse_1: 100% [========================] 3 0.8/s in 00:00:03
simulate_2+estimate_1+mse_1: 100% [=======================] 3 18.4/s in 00:00:00
simulate_2+estimate_2+mse_1: 100% [=======================] 3 18.4/s in 00:00:00
simulate_2+estimate_3+mse_1: 100% [========================] 3 0.8/s in 00:00:03
DSC: 100% [================================================] 6 0.7/s in 00:00:08
INFO: Building output database dsc_result.rds ...
INFO: DSC complete!
INFO: Elapsed time 14.290 seconds.
```

Compared to 15.789 seconds in [Quick Start](01-Quick-Start#run-dsc), the updated DSC doubled computational steps in `estimate` (thus `mse` as well) but the elapsed time is 14.290 seconds. This is because DSC2 can make use of cache and execute only the newly added steps. Elapsed time is 30.094 seconds if no cache is used (via `-f` option, command not shown here).

## Add a New Block
Here we show an alternative flavor to update the existing DSC file: we keep the `estimate` block as is but add a new block `estimate_winsor`, and modify the **run** sequence in the DSC section to include this new block:

```yaml
  estimate:
      exec: mean.R, median.R
      params:
          x: $x
      return: mean

  estimate_winsor:
      exec: winsor.R
      params:
          x: $x
          trim: 0.1, 0.2
      return: mean

  ...
  DSC:
      run: simulate *
           (estimate, estimate_winsor) *
           mse

  ...
```

In the **run** sequence, the previous `estimate` and the new `estimate_winsor` blocks will be executed in parallel to each other, both taking input from `simulate` block and generating output for `mse` block.

To run this version,

```
dsc exec settings_add_method_v2.dsc -j8
```

```
INFO: Constructing DSC from settings_add_method_v2.dsc ...
INFO: Running DSC jobs ...
simulate_1+estimate_1+mse_1: 100% [=======================] 3 32.0/s in 00:00:00
simulate_1+estimate_2+mse_1: 100% [=======================] 3 31.2/s in 00:00:00
simulate_2+estimate_1+mse_1: 100% [=======================] 3 31.8/s in 00:00:00
simulate_2+estimate_2+mse_1: 100% [=======================] 3 32.0/s in 00:00:00
DSC: 100% [================================================] 4 9.1/s in 00:00:00
simulate_1+estimate_winsor_1+mse_1: 100% [================] 3 20.7/s in 00:00:00
simulate_2+estimate_winsor_1+mse_1: 100% [================] 3 20.8/s in 00:00:00
DSC: 100% [================================================] 2 6.3/s in 00:00:00
INFO: Building output database dsc_result.rds ...
INFO: DSC complete!
INFO: Elapsed time 4.940 seconds.
```

The result is identical to that from previous section.

*FIXME: visualize results or link to the relevant text*