## DSC implementation in Python
DSC2 can plug and run both R and Python codes. It also supports interaction between the two languages. Here we show a re-implementation of the [Quick Start example](01-Quick-Start) in Python. Resource to run this example can be found [here](https://github.com/stephenslab/dsc2/tree/master/vignettes/one_sample_location_python).

The DSC script is almost identical to the Quick Start example:
```yaml
simulate:
    exec: rnorm.py, rt.py
    seed: R(1:10)
    params:
        n: 1000
        true_mean: 0, 1
    return: x, true_mean

estimate:
    exec: mean.py, median.py
    params:
        x: $x
    return: mean

mse:
    exec: MSE.py
    params:
        mean_est: $mean
        true_mean: $true_mean
    return: mse

DSC:
    run: simulate *
         estimate *
         mse
    exec_path: PY/scenarios, PY/methods, PY/scores
    output: dsc_result
```
You may notice the only difference are the executables (and search path): the are now written in Python. 
```python
==> ../vignettes/one_sample_location_python/PY/methods/mean.py <==
import numpy
mean = numpy.mean(x)

==> ../vignettes/one_sample_location_python/PY/methods/median.py <==
import numpy
mean = numpy.median(x)

==> ../vignettes/one_sample_location_python/PY/scores/MSE.py <==
mse = (mean_est-true_mean)**2

==> ../vignettes/one_sample_location_python/PY/scenarios/rnorm.py <==
# produces n random numbers from normal with specified mean
import numpy
x=numpy.random.normal(loc=true_mean, size=n)

==> ../vignettes/one_sample_location_python/PY/scenarios/rt.py <==
# produces n random numbers from t with df=2 and  with specified mean
import numpy
x=true_mean+numpy.random.standard_t(df=2,size=n)
```
To run the DSC,
```bash
dsc execute settings.yaml -j8
```
```
INFO: Constructing DSC from settings.yaml ...
INFO: Running DSC jobs ...
simulate_1+estimate_1+mse_1: 100% [====================] 3 0.2/s in 00:00:14
simulate_1+estimate_2+mse_1: 100% [====================] 3 0.3/s in 00:00:09
simulate_2+estimate_1+mse_1: 100% [====================] 3 0.2/s in 00:00:14
simulate_2+estimate_2+mse_1: 100% [====================] 3 0.3/s in 00:00:09
DSC: 100% [============================================] 4 0.1/s in 00:00:47
INFO: Building summary database dsc_result.csv.gz & dsc_result.db ...
INFO: DSC complete!
INFO: Elapsed time 48.790 seconds.
```
Notice that time consumed for Python version is much longer than the Quick Start example. This is mainly due to a compromise to R users. We anticipate the majority of DSC2 users program in R, and as a result we adopt RDS file as the standard format to cache output data. In order for Python to communicate with R, we have implemented interface for Python to read and write RDS files. The interface is less efficient than R's native RDS support, thus increasing the execution time.

## Mixing Python and R codes
The example below shows mix-match style Python and R routines in the same DSC script:
```yaml
simulate:
    exec: rnorm.py, rt.R
    seed: R(1:10)
    params:
        n: 1000
        true_mean: 0, 1
    return: x, true_mean

estimate:
    exec: mean.R, median.py
    params:
        x: $x
    return: mean

mse:
    exec: MSE.py
    params:
        mean_est: $mean
        true_mean: $true_mean
    return: mse

DSC:
    run: simulate *
         estimate *
         mse
    R_libs: psych
    exec_path: PY/scenarios, PY/methods, PY/scores,
               R/scenarios, R/methods
    output: dsc_result
```
To execute:
```bash
dsc execute settings_mix.yaml -j8
```
```
INFO: Constructing DSC from settings_mix.yaml ...
INFO: R library psych (1.5.8) is available
INFO: Running DSC jobs ...
simulate_1+estimate_1+mse_1: 100% [====================] 3 0.5/s in 00:00:05
simulate_1+estimate_2+mse_1: 100% [====================] 3 0.6/s in 00:00:04
simulate_2+estimate_1+mse_1: 100% [====================] 3 0.5/s in 00:00:06
simulate_2+estimate_2+mse_1: 100% [====================] 3 0.3/s in 00:00:09
DSC: 100% [============================================] 4 0.2/s in 00:00:26
INFO: Building summary database dsc_result.csv.gz & dsc_result.db ...
INFO: DSC complete!
INFO: Elapsed time 27.687 seconds.
```