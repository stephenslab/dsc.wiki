We demonstrate through this tutorial features of DSC2 including:

*  Inline code
*  Alias
 *  Executable alias
 *  Parameter alias and R list alias (a special form of parameter alias)
 *  Return alias
*  Use of R libraries

## DSC Problem
The DSC problem is based on the [ASH example](https://github.com/stephens999/dscr/blob/master/vignettes/dsc_shrink.rmd) of DSCR (description below is copied from the DSCR vignette). Material to run this tutorial can be found in [DSC2 vignettes repo](https://github.com/stephenslab/dsc2/tree/master/vignettes/ash).

To illustrate we consider the problem of shrinkage, which is tackled by the [ashr package](http://www.github.com/stephens999/ashr). The input to this DSC is a set of estimates \(\hat\beta\), with associated standard errors \(s\). These values are estimates of actual (true) values for \(\beta\), so the meta-data in this case are the true values of beta. Methods must take\(\hat\beta\) and \(s\) as input, and provide as output "shrunk" estimates for \(\beta\) (so output is a list with one element, called beta_est, which is a vector of estimates for beta). The score function then scores methods on their RMSE comparing `beta_est` with `beta`.

First define a datamaker which simulates true values of \(\beta\) from a user-specified normal mixture, where one of the components is a point mass at 0 of mass \(\pi_0\), which is a user-specified parameter. It then simulates \(\hat\beta \sim N(\beta_j,s_j)\) (where \(s_j\) is again user-specified). It returns the true \(\beta\) values as meta-data, and the estimates \(\hat\beta\) and \(s\) as input-data.

```r
  #' @title datamaker for shrink DSC
  #'
  #' @description Simulates data for a DSC for methods to shrink estimates values
  #' @details None
  #'
  #' @param seed The seed for the pseudo-rng set before generating the parameters
  #' @param args A list of the remaining arguments, which in this case is
  #' \item{nsamp}{The number of samples to create}
  #' \item{g}{An object of class normalmix specifying the mixture distribution from which non-null beta values
  #' are to be simulated}
  #' \item{min_pi0}{The minimum value of pi0, the proportion of true nulls}
  #' \item{max_pi0}{The maximum value of pi0, the proportion of true null}
  #' \item{betahatsd}{The standard deviation of betahat to use}
  #'
  #' @return a list with the following elements
  #' \item{meta}{A list containing the meta data. In this case beta}
  #' \item{input}{A list containing the input data; in this case the set of betahat values and their standard errors}
  #'
  library('ashr')
  rnormmix_datamaker = function(args){
  
    #here is the meat of the function that needs to be defined for each dsc to be done
    pi0 = runif(1,args$min_pi0,args$max_pi0) #generate the proportion of true nulls randomly
  
    k = ncomp(args$g)
    comp = sample(1:k,args$nsamp,mixprop(args$g),replace=TRUE) #randomly draw a component
    isnull = (runif(args$nsamp,0,1) < pi0)
    beta = ifelse(isnull, 0,rnorm(args$nsamp,comp_mean(args$g)[comp],comp_sd(args$g)[comp]))
    sebetahat = args$betahatsd
    betahat = beta + rnorm(args$nsamp,0,sebetahat)
    meta=list(beta=beta,pi0=pi0)
    input=list(betahat=betahat,sebetahat=sebetahat)
  
    #end of meat of function
  
    data = list(meta=meta,input=input)
  
    return(data)
  
  }
  data = rnormmix_datamaker(args)
```

Now define a method wrapper for the `ash` function from the `ashr` package. Notice that this wrapper does not return output in the required format - it simply returns the entire ash output.

```r
  library(ashr)
  ash.wrapper=function(input,args=NULL){
    if(is.null(args)){
      args=list(mixcompdist="halfuniform",method="fdr")
    }
    args$optmethod = "mixEM"
    res = do.call(ash, args=c(list(betahat=input$betahat,sebetahat=input$sebetahat),args))
    return(res)
  }
  ash_data = ash.wrapper(input$input, args)
```

Then add a score function

```r
  score = function(est, truth){
    return(sqrt(mean((est-truth)^2)))
  }
  result = score(est, truth)
```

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

**FIXME: explain the use of various alias ... for now please refer to relevant text in [documentation](DSC2-Syntax)**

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
