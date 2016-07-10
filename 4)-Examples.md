Below are two examples of codes and results used and produced by `PRIMsrc` while carrying out a Survival Bump Hunting (SBH) search in a synthetic and real-world datasets.  

First, load the package [`PRIMsrc`](https://github.com/jedazard/PRIMsrc):  

```{r, echo=TRUE}
   #===================================================
   # Loading the library and its dependencies
   #===================================================
   library("PRIMsrc")
```

***
## A simplistic example
***

Illustration of the Survival Bump Hunting (SBH) search in a synthetic dataset, described in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Synthetic.1`]()**.

#### Data
In this demo example, we simulate a dataset with _n_ = 250 observations, in a _p_ = 3 dimensional space. Here, realizations of true survival times, denoted by _T_ = _t_ = (_t_<sub>_1_</sub>,_t_<sub>_2_</sub>, … ,_t_<sub>_n_</sub>)<sup>_T_</sup>, are generated from the exponential survival model: _T_ &#126; Exp(_&lambda;_), where each individual rate _&lambda;_<sub>_i_</sub> can be directly estimated, conditionally on covariates **x<sub>_i_</sub>** = (**x**<sub>_i1_</sub>, **x**<sub>_i2_</sub>, … , **x**<sub>_ip_</sub>)<sup>_T_</sup>, from an exponential regression function, so that hazards will be proportional to covariates main effects:

_t_<sub>_i_</sub> &#126; Exp(_&lambda;_<sub>_i_</sub>),   for _i_ = 1,...,_n_

where _&lambda;_<sub>_i_</sub> = _&lambda;_<sub>0</sub>(_t_) exp(_**&eta;**_<sup>_T_</sup> **x<sub>_i_</sub>**)  
and  _**&eta;**_ = (_&eta;_<sub>_1_</sub>, _&eta;_<sub>_2_</sub>, … , _&eta;_<sub>_p_</sub>)<sup>_T_</sup>

```{r, echo=TRUE}
   #===================================================
   # Demo with a synthetic dataset
   # Use help for descriptions
   #===================================================
   data("Synthetic.1", package="PRIMsrc")
   ?Synthetic.1
   head(Synthetic.1)
```
```
##       stime status        X1        X2        X3
## 1 0.1475693      1 0.0724409 0.1571447 0.4693207
## 2 1.0332351      0 0.7698878 0.7521790 0.6536864
## 3 0.9172719      0 0.3254684 0.9866740 0.1781815
## 4 0.3887982      0 0.8385150 0.7635480 0.9189738
## 5 0.8317025      0 0.6424662 0.6666725 0.7454203
## 6 1.7131669      0 0.2640069 0.9361957 0.5129831
```

#### Code
Parameters for running PRSP algorithm are, in this instance, taken as:  
   1. Peeling criterion = Cumulative Hazard Summary (`peelcriterion=\"ch\"` in the character string `arg`)  
   2. Optimization criterion = Log-Rank Test (`cvcriterion = "lrt"`)  
Note that the parameters in `arg` come as a string of characters between double quotes, and that all parameter evaluations are separated by comas (see example).  

In this simple example, we use a Replicated Combined Cross-Validation (RCCV) technique (`cvtype = "combined"`) that is replicated (`B = 3`) with 5-fold cross-validation (`K = 5`). The SBH search is carried out Without parallelization (`parallel = FALSE`) and Without computation of permutation p-values (`cpv = FALSE`). The code and output are shown below.


```{r, echo=TRUE}
   #=====================================================
   # Computation of PRSP object with combined CV statistics
   #=====================================================
   CVCOMB.synt1 <- sbh(dataset = Synthetic.1,
                       cvtype = "combined", cvcriterion = "lrt",
                       B = 3, K = 5,
                       vs = FALSE, cpv = FALSE,
                       decimals = 2, probval = 0.5,
                       arg = "beta=0.05,
                              alpha=0.05,
                              minn=5,
                              L=NULL,
                              peelcriterion=\"ch\"",
                       parallel = FALSE, conf = NULL, seed = 123)
```
```
## 
## Survival dataset provided.
## 
## Requested replicated 5-fold cross-validation with 3 replications 
## Cross-validation technique:  COMBINED 
## Cross-validation criterion:  LRT 
## Variable pre-selection: FALSE 
## Computation of permutation p-values: FALSE 
## Peeling criterion:  CHS 
## Parallelization: FALSE 
## 
## Determination of directions of peeling... 
## Pre-selected covariates:
## X1 X2 X3 
##  1  2  3 
## Directions of peeling at each step of pre-selected covariates:
## X1 X2 X3 
##  1 -1 -1 
## Fitting and cross-validating the Survival Bump Hunting model using the PRSP algorithm ... 
## replicate : 1
## seed : 123
## Fold : 1
## Fold : 2
## Fold : 3
## Fold : 4
## Fold : 5
## replicate : 2
## seed : 124
## Fold : 1
## Fold : 2
## Fold : 3
## Fold : 4
## Fold : 5
## replicate : 3
## seed : 125
## Fold : 1
## Fold : 2
## Fold : 3
## Fold : 4
## Fold : 5
## Success! 3 (replicated) cross-validation(s) has(ve) completed 
## Generating cross-validated optimal peeling lengths from all replicates ...
## Generating cross-validated box memberships at each step ...
## Generating cross-validated box rules for the pre-selected covariates at each step ...
## Generating cross-validated modal trace values of covariate usage at each step ...
## Covariates used for peeling at each step, based on covariate trace modal values:
## X1 X2 
##  1  2 
## Generating cross-validated box statistics at each step ...
## Finished!
```

#### Results
The `sbh` function generates a `PRSP` object called `CVCOMB.synt1` that is used for other functions.  
  
A S3-generic summary function to summarize the main parameters used to generate the `PRSP` object:

```{r, echo=TRUE}
   summary(CVCOMB.synt1)
```
```
## S3-class object: ` PRSP ` 
## 
## Replicated 5-fold cross-validation with 3 replications 
## 
## Variable pre-selection: FALSE 
## 
## PRSP parameters:
## 	 Peeling criterion:  CHS 
## 	 Peeling percentile:  5 %
## 	 Minimal box support:  5 %
## 	 Minimal box sample size:  5 
## 
## Cross-validation technique:  COMBINED 
## 
## Cross-validation criterion:  LRT 
## 
## Number of decimals:  2 
## 
## Computation of permutation p-values:  FALSE 
## 
## Parallelization:  FALSE
```
A S3-generic print function to display the cross-validated estimated values of the `PRSP` object:

```{r, echo=TRUE}
   print(CVCOMB.synt1)
```
```
## Selected covariates:
## X1 X2 X3 
##  1  2  3 
## 
## Used covariates:
## X1 X2 
##  1  2 
## 
## Maximum number of peeling steps (counting step #0):
## [1] 48
## 
## Optimal number of peeling steps (counting step #0):
## [1] 21
## 
## Modal trace values of covariate usage at each peeling step:
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##      0      2      2      1      1      1      1      1      1      1 
## step10 step11 step12 step13 step14 step15 step16 step17 step18 step19 
##      1      1      1      1      1      1      1      1      1      1 
## step20 
##      1 
## 
## Cross-validated permutation p-values at each peeling step:
## NULL
## 
## Decision rules for the used covariates (columns) at each peeling step (rows):
##                       X1                X2
## step0  X1>=0.00 +/- 0.00 X2<=1.00 +/- 0.00
## step1  X1>=0.03 +/- 0.00 X2<=0.99 +/- 0.01
## step2  X1>=0.03 +/- 0.00 X2<=0.94 +/- 0.01
## step3  X1>=0.06 +/- 0.02 X2<=0.94 +/- 0.01
## step4  X1>=0.08 +/- 0.04 X2<=0.92 +/- 0.01
## step5  X1>=0.11 +/- 0.03 X2<=0.92 +/- 0.02
## step6  X1>=0.11 +/- 0.03 X2<=0.89 +/- 0.00
## step7  X1>=0.15 +/- 0.03 X2<=0.87 +/- 0.01
## step8  X1>=0.20 +/- 0.02 X2<=0.86 +/- 0.02
## step9  X1>=0.22 +/- 0.02 X2<=0.85 +/- 0.03
## step10 X1>=0.23 +/- 0.01 X2<=0.83 +/- 0.00
## step11 X1>=0.24 +/- 0.01 X2<=0.83 +/- 0.00
## step12 X1>=0.28 +/- 0.03 X2<=0.83 +/- 0.00
## step13 X1>=0.31 +/- 0.07 X2<=0.83 +/- 0.00
## step14 X1>=0.32 +/- 0.07 X2<=0.78 +/- 0.04
## step15 X1>=0.33 +/- 0.07 X2<=0.78 +/- 0.03
## step16 X1>=0.39 +/- 0.03 X2<=0.76 +/- 0.02
## step17 X1>=0.43 +/- 0.04 X2<=0.76 +/- 0.02
## step18 X1>=0.44 +/- 0.05 X2<=0.76 +/- 0.02
## step19 X1>=0.45 +/- 0.05 X2<=0.74 +/- 0.06
## step20 X1>=0.46 +/- 0.04 X2<=0.71 +/- 0.06
## 
## Box endpoint quantities of interest (columns) at each peeling step (rows):
##        Support Size  LHR    LRT  CER  EFT EFP MEFT MEFP
## step0     1.00  250 0.00   0.00 1.00 0.62 0.5 3.00 0.42
## step1     0.96  240 0.64   3.47 0.48 0.54 0.5 3.00 0.41
## step2     0.90  225 0.88  12.49 0.44 0.36 0.5 3.00 0.38
## step3     0.86  215 0.97  19.84 0.42 0.29 0.5 3.00 0.36
## step4     0.81  202 0.97  23.64 0.41 0.21 0.5 3.00 0.34
## step5     0.77  192 1.00  28.84 0.39 0.17 0.5 3.00 0.32
## step6     0.71  178 1.08  36.49 0.37 0.14 0.5 3.00 0.30
## step7     0.68  170 1.17  43.81 0.35 0.09 0.5 3.00 0.28
## step8     0.64  160 1.31  56.27 0.33 0.05 0.5 3.00 0.25
## step9     0.61  152 1.43  66.35 0.32 0.04 0.5 3.00 0.23
## step10    0.57  142 1.53  74.82 0.31 0.03 0.5 3.00 0.21
## step11    0.54  135 1.60  79.61 0.30 0.03 0.5 3.00 0.20
## step12    0.51  128 1.75  90.74 0.29 0.01 0.5 3.00 0.19
## step13    0.48  120 1.83  95.62 0.28 0.01 0.5 2.95 0.18
## step14    0.45  112 1.93 100.85 0.28 0.01 0.5 2.90 0.16
## step15    0.43  108 2.07 109.10 0.28 0.01 0.5 2.90 0.15
## step16    0.40  100 2.31 125.33 0.27 0.00 0.5 2.90 0.12
## step17    0.37   92 2.70 151.15 0.26 0.00 0.5 2.59 0.08
## step18    0.36   90 2.82 155.34 0.27 0.00 0.5 2.32 0.07
## step19    0.33   82 3.12 167.66 0.27 0.00 0.5 1.98 0.05
## step20    0.32   80 3.42 185.28 0.27 0.00 0.5 1.72 0.03
## 
## Individual observation box membership indicator (columns) at each peeling step (rows):
##            1     2     3     4    5     6     7    8    9    10    11
## step0   TRUE  TRUE  TRUE  TRUE TRUE  TRUE  TRUE TRUE TRUE  TRUE  TRUE
## step1   TRUE  TRUE  TRUE  TRUE TRUE  TRUE FALSE TRUE TRUE  TRUE  TRUE
## step2   TRUE  TRUE FALSE  TRUE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step3   TRUE  TRUE FALSE  TRUE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step4  FALSE  TRUE FALSE  TRUE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step5  FALSE  TRUE FALSE  TRUE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step6  FALSE  TRUE FALSE  TRUE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step7  FALSE  TRUE FALSE  TRUE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step8  FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step9  FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step10 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE  TRUE
## step11 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step12 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step13 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step14 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step15 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step16 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step17 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step18 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE  TRUE FALSE
## step19 FALSE  TRUE FALSE FALSE TRUE FALSE FALSE TRUE TRUE FALSE FALSE
## step20 FALSE FALSE FALSE FALSE TRUE FALSE FALSE TRUE TRUE FALSE FALSE

... (abbreviated for conciseness)  

##         239  240  241   242  243   244   245   246   247  248   249  250
## step0  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step1  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step2  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step3  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step4  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step5  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step6  TRUE TRUE TRUE  TRUE TRUE FALSE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step7  TRUE TRUE TRUE  TRUE TRUE FALSE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step8  TRUE TRUE TRUE  TRUE TRUE FALSE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step9  TRUE TRUE TRUE  TRUE TRUE FALSE  TRUE  TRUE  TRUE TRUE  TRUE TRUE
## step10 TRUE TRUE TRUE  TRUE TRUE FALSE  TRUE  TRUE FALSE TRUE  TRUE TRUE
## step11 TRUE TRUE TRUE  TRUE TRUE FALSE  TRUE  TRUE FALSE TRUE  TRUE TRUE
## step12 TRUE TRUE TRUE FALSE TRUE FALSE  TRUE  TRUE FALSE TRUE  TRUE TRUE
## step13 TRUE TRUE TRUE FALSE TRUE FALSE  TRUE  TRUE FALSE TRUE  TRUE TRUE
## step14 TRUE TRUE TRUE FALSE TRUE FALSE  TRUE  TRUE FALSE TRUE  TRUE TRUE
## step15 TRUE TRUE TRUE FALSE TRUE FALSE FALSE  TRUE FALSE TRUE  TRUE TRUE
## step16 TRUE TRUE TRUE FALSE TRUE FALSE FALSE  TRUE FALSE TRUE FALSE TRUE
## step17 TRUE TRUE TRUE FALSE TRUE FALSE FALSE  TRUE FALSE TRUE FALSE TRUE
## step18 TRUE TRUE TRUE FALSE TRUE FALSE FALSE  TRUE FALSE TRUE FALSE TRUE
## step19 TRUE TRUE TRUE FALSE TRUE FALSE FALSE FALSE FALSE TRUE FALSE TRUE
## step20 TRUE TRUE TRUE FALSE TRUE FALSE FALSE FALSE FALSE TRUE FALSE TRUE
```


***
## A real-world example
***

Illustration of the Survival Bump Hunting (SBH) search in a publicly available clinical dataset. This data is from the Women's Interagency HIV cohort Study (WIHS) described in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Real.1`]()**.

#### Data
The dataset consists of a numeric data.frame containing _n_ = 485 complete observations (samples) by
rows and _p_ = 4 clinical covariates by columns, not including the censoring indicator and (censored)
time-to-event variables.

```{r, echo=TRUE}
   #===================================================
   # Demo with a real dataset
   # Use help for descriptions
   #===================================================
   data("Real.1", package="PRIMsrc")
   ?Real.1
   head(Real.1)
```
```
##   stime status Age IDU Race CD4.count
## 1  0.02      1  48   0    1      6.95
## 2  0.02      1  35   1    1      2.51
## 3  0.02      1  28   0    1      0.18
## 4  0.02      1  46   1    0      4.65
## 5  0.02      1  31   0    1      0.08
## 6  0.02      1  45   1    1      2.05
```

#### Code
Definition of the parameters 

```{r, echo=TRUE}
  #=====================================================
  # For setting up parallel backend on a local machine
  #=====================================================
  cpus <- detectCores()
  conf <- list("names"=rep("localhost", cpus),
               "cpus"=cpus,
               "type"="SOCK",
               "homo"=TRUE,
               "verbose"=TRUE,
               "outfile"=paste(getwd(), "/PRIMsrc_survival.log", sep=""))

   #=====================================================
   # For running PRSP Algorithm
   #=====================================================
   peelcriterion <- "lr"
   L <- "NULL"
   alpha <- 0.10
   beta <- 0.05
   minn <- 10

   arg <- paste("beta=", beta, ",alpha=", alpha, ",minn=", minn, ",L=", L, ",peelcriterion=\"", peelcriterion, "\"", sep="")
```

Parameters are, in this instance, taken as:  
   1. Peeling criterion = Cumulative Hazard Summary (`peelcriterion=\"", peelcriterion, "\""` in the character string `arg`)  
   2. Optimization criterion = Log-Rank Test (`cvcriterion = "lrt"`)  
Note that the parameters in `arg` come as a string of characters between double quotes, and that all parameter evaluations are separated by comas (see example).  

In this real example, we use a Replicated Combined Cross-Validation (RCCV) technique (`cvtype = "combined"`) that is replicated (`B = 8`) with 5-fold cross-validation (`K = 5`). The SBH search is carried out With parallelization (`parallel = TRUE`) but Without computation of permutation p-values (`cpv = FALSE`). The code and output are shown below.

```{r, echo=TRUE}
   #=====================================================
   # Computation of PRSP object with combined CV statistics
   #=====================================================
   CVCOMB.real1 <- sbh(dataset = Real.1,
                       cvtype = "combined", cvcriterion = "lrt",
                       B = 8, K = 5,
                       vs = TRUE, cpv = FALSE,
                       decimals = 2, probval = 0.5,
                       arg = arg,
                       parallel = TRUE, conf = conf, seed = 123)
```
```
## 
## Survival dataset provided.
## 
## Requested parallel replicated 5-fold cross-validation with 8 replications 
## Cross-validation technique:  COMBINED 
## Cross-validation criterion:  LRT 
## Variable pre-selection: TRUE 
## Computation of permutation p-values: FALSE 
## Peeling criterion:  LRT 
## Parallelization: TRUE 
## 
## Pre-selection of covariates and determination of directions of peeling... 
## Pre-selected covariates:
##       Age       IDU      Race CD4.count 
##         1         2         3         4 
## Directions of peeling at each step of pre-selected covariates:
##       Age       IDU      Race CD4.count 
##         1         1        -1        -1 
## Fitting and cross-validating the Survival Bump Hunting model using the PRSP algorithm ... 
## Success! 8 (replicated) cross-validation(s) has(ve) completed 
## Generating cross-validated optimal peeling lengths from all replicates ...
## Generating cross-validated box memberships at each step ...
## Generating cross-validated box rules for the pre-selected covariates at each step ...
## Generating cross-validated modal trace values of covariate usage at each step ...
## Covariates used for peeling at each step, based on covariate trace modal values:
##       Age CD4.count 
##         1         4 
## Generating cross-validated box statistics at each step ...
## Finished!
```

#### Results
The `sbh` function generates a `PRSP` object called `CVCOMB.real1` that is used for other functions.  
  
A S3-generic summary function to summarize the main parameters used to generate the `PRSP` object:

```{r, echo=TRUE}
   summary(CVCOMB.real1)
```
```
## S3-class object: ` PRSP ` 
## 
## Replicated 5-fold cross-validation with 8 replications 
## 
## Variable pre-selection: TRUE 
## 
## PRSP parameters:
## 	 Peeling criterion:  LRT 
## 	 Peeling percentile:  10 %
## 	 Minimal box support:  5 %
## 	 Minimal box sample size:  10 
## 
## Cross-validation technique:  COMBINED 
## 
## Cross-validation criterion:  LRT 
## 
## Number of decimals:  2 
## 
## Computation of permutation p-values:  FALSE 
## 
## Parallelization:  TRUE
```
The `PRSP` object `CVCOMB.real1` contains a number of values including the cross-validated fitted SBH model: a `list` with with 10 fields of cross-validated estimates:
- `cv.maxsteps`: numeric scalar of maximal number of peeling steps over the replicates.
- `cv.nsteps`: numeric scalar of optimal number of peeling steps according to the optimization criterion.
- `cv.trace`: numeric vector of the modal trace values of covariate usage for all peeling steps.
- `cv.boxind`: logical matrix in TRUE, FALSE of individual observation box membership indicator (columns) for all peeling steps (rows).
- `cv.rules`: data.frame of decision rules on the covariates (columns) for all peeling steps (rows).
- `cv.sign`: numeric vector in {-1,+1} of directions of peeling for all pre-selected covariates.
- `cv.selected`: numeric vector of pre-selected covariates in reference to original index.
- `cv.used`: numeric vector of covariates used for peeling in reference to original index.
- `cv.stats`: numeric matrix of box endpoint quantities of interest (columns) for all peeling steps (rows).
- `cv.pval`: numeric vector of log-rank permutation p-values of separation of survival distributions.  

These cross-validated estimated values of the `PRSP` object can be displayed _at once_ via the S3-generic print function:

```{r, echo=TRUE}
   print(CVCOMB.real1)
```
```
## Selected covariates:
##       Age       IDU      Race CD4.count 
##         1         2         3         4 
## 
## Used covariates:
##       Age CD4.count 
##         1         4 
## 
## Maximum number of peeling steps (counting step #0):
## [1] 14
## 
## Optimal number of peeling steps (counting step #0):
## [1] 7
## 
## Modal trace values of covariate usage at each peeling step:
## step0 step1 step2 step3 step4 step5 step6 
##     0     4     1     1     1     4     1 
## 
## Cross-validated permutation p-values at each peeling step:
## NULL
## 
## Decision rules for the used covariates (columns) at each peeling step (rows):
##                       Age                 CD4.count
## step0 Age>=19.00 +/- 0.00 CD4.count<=19.33 +/- 0.00
## step1 Age>=19.00 +/- 0.00 CD4.count<= 8.61 +/- 0.10
## step2 Age>=21.12 +/- 0.35 CD4.count<= 8.46 +/- 0.06
## step3 Age>=23.62 +/- 2.92 CD4.count<= 8.44 +/- 0.10
## step4 Age>=28.88 +/- 0.35 CD4.count<= 8.21 +/- 0.23
## step5 Age>=29.50 +/- 0.53 CD4.count<= 6.74 +/- 0.42
## step6 Age>=29.88 +/- 0.35 CD4.count<= 6.08 +/- 0.87
## 
## Box endpoint quantities of interest (columns) at each peeling step (rows):
##       Support Size  LHR   LRT  CER  EFT EFP MEFT MEFP
## step0    1.00  485 0.00  0.00 1.00 2.20 0.5 10.8 0.17
## step1    0.90  436 0.62 17.20 0.46 1.86 0.5 10.8 0.17
## step2    0.82  398 0.53 18.67 0.45 1.69 0.5 10.8 0.16
## step3    0.76  369 0.61 28.91 0.43 1.54 0.5 10.8 0.14
## step4    0.66  320 0.59 29.49 0.43 1.50 0.5 10.8 0.13
## step5    0.54  262 0.58 30.31 0.43 1.41 0.5 10.8 0.12
## step6    0.44  213 0.61 31.71 0.43 1.35 0.5 10.8 0.10
## 
## Individual observation box membership indicator (columns) at each peeling step (rows):
##           1    2     3    4    5    6     7     8    9   10    11   12
## step0  TRUE TRUE  TRUE TRUE TRUE TRUE  TRUE  TRUE TRUE TRUE  TRUE TRUE
## step1  TRUE TRUE  TRUE TRUE TRUE TRUE  TRUE  TRUE TRUE TRUE  TRUE TRUE
## step2  TRUE TRUE  TRUE TRUE TRUE TRUE  TRUE  TRUE TRUE TRUE  TRUE TRUE
## step3  TRUE TRUE FALSE TRUE TRUE TRUE  TRUE  TRUE TRUE TRUE  TRUE TRUE
## step4 FALSE TRUE FALSE TRUE TRUE TRUE  TRUE FALSE TRUE TRUE  TRUE TRUE
## step5 FALSE TRUE FALSE TRUE TRUE TRUE  TRUE FALSE TRUE TRUE  TRUE TRUE
## step6 FALSE TRUE FALSE TRUE TRUE TRUE FALSE FALSE TRUE TRUE FALSE TRUE

... (abbreviated for conciseness)  

##         483   484   485
## step0  TRUE  TRUE  TRUE
## step1  TRUE FALSE FALSE
## step2  TRUE FALSE FALSE
## step3  TRUE FALSE FALSE
## step4  TRUE FALSE FALSE
## step5  TRUE FALSE FALSE
## step6 FALSE FALSE FALSE
```

Or, they can be accessed _one-at-a-time_. See examples below: 

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated covariate traces
   #=====================================================
   CVCOMB.real1$cvfit$cv.trace
```
```
## step0 step1 step2 step3 step4 step5 step6 
##     0     4     1     1     1     4     1
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated decision rules
   #=====================================================
   CVCOMB.real1$cvfit$cv.rules$frame
```
```
##                       Age                IDU                Race
## step0 Age>=19.00 +/- 0.00 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
## step1 Age>=19.00 +/- 0.00 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
## step2 Age>=21.12 +/- 0.35 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
## step3 Age>=23.62 +/- 2.92 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
## step4 Age>=28.88 +/- 0.35 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
## step5 Age>=29.50 +/- 0.53 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
## step6 Age>=29.88 +/- 0.35 IDU>=0.00 +/- 0.00 Race<=1.00 +/- 0.00
##                       CD4.count
## step0 CD4.count<=19.33 +/- 0.00
## step1 CD4.count<= 8.61 +/- 0.10
## step2 CD4.count<= 8.46 +/- 0.06
## step3 CD4.count<= 8.44 +/- 0.10
## step4 CD4.count<= 8.21 +/- 0.23
## step5 CD4.count<= 6.74 +/- 0.42
## step6 CD4.count<= 6.08 +/- 0.87
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated highest-risk box/group statistics
   #=====================================================
   CVCOMB.real1$cvfit$cv.stats
```
```
## $mean
##       cv.support cv.size cv.lhr cv.lrt cv.cer cv.time.bar cv.prob.bar
## step0       1.00     485   0.00   0.00   1.00        2.20         0.5
## step1       0.90     436   0.62  17.20   0.46        1.86         0.5
## step2       0.82     398   0.53  18.67   0.45        1.69         0.5
## step3       0.76     369   0.61  28.91   0.43        1.54         0.5
## step4       0.66     320   0.59  29.49   0.43        1.50         0.5
## step5       0.54     262   0.58  30.31   0.43        1.41         0.5
## step6       0.44     213   0.61  31.71   0.43        1.35         0.5
##       cv.max.time.bar cv.min.prob.bar
## step0            10.8            0.17
## step1            10.8            0.17
## step2            10.8            0.16
## step3            10.8            0.14
## step4            10.8            0.13
## step5            10.8            0.12
## step6            10.8            0.10
## 
## $sd
##       cv.support cv.size cv.lhr cv.lrt cv.cer cv.time.bar cv.prob.bar
## step0       0.00    0.00   0.00   0.00   0.00        0.00           0
## step1       0.00    0.00   0.01   0.75   0.00        0.05           0
## step2       0.01    4.85   0.04   3.27   0.01        0.06           0
## step3       0.01    4.85   0.05   5.58   0.01        0.05           0
## step4       0.05   24.25   0.05   4.87   0.00        0.00           0
## step5       0.10   48.50   0.11  11.27   0.02        0.04           0
## step6       0.11   53.35   0.12  13.67   0.02        0.09           0
##       cv.max.time.bar cv.min.prob.bar
## step0               0            0.00
## step1               0            0.00
## step2               0            0.00
## step3               0            0.01
## step4               0            0.00
## step5               0            0.01
## step6               0            0.01
```

#### Plots:
These codes will generate the following plots on the screen or in an output file depending on the specified graphical device (`device=NULL` <=> standard output):  
 
```{r, echo=TRUE,fig.width=5,fig.height=3}
   #=====================================================
   # Plot of CV tuning profiles
   # WIHS clinical dataset
   #=====================================================
   plot_profile(object=CVCOMB.real1,
                main="Replicated combined CV tuning profiles \n (clinical dataset)", 
                xlab="Peeling Steps", ylab="Mean Profiles",
                device="PS", 
                path=getwd(),
                file="Replicated combined CV tuning profiles for clinical dataset",
                horizontal=FALSE, width=5, height=3)
```
![Replicated combined CV tuning profiles for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Replicated_combined_CV_tuning_profiles_for_clinical_dataset.png)


```{r, echo=TRUE,fig.width=7,fig.height=7}
   #=====================================================
   # Plot of replicated CV peeling trajectories (used covariates only)
   # WIHS clinical dataset
   #=====================================================
   plot_boxtraj(object=CVCOMB.real1,
                main="Replicated combined CV peeling trajectories \n (clinical dataset - used covariates only)", 
                toplot=c(1,4),
                device="PS", 
                path=getwd(),
                file="Replicated combined CV peeling trajectories for clinical dataset",
                horizontal=FALSE, width=7, height=7)
```
![Replicated combined CV peeling trajectories for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Replicated_combined_CV_peeling_trajectories_for_clinical_dataset.png)


```{r, echo=TRUE,fig.width=5,fig.height=5}
   #=====================================================
   # Plot of replicated combined CV trace plots of covariate importance (used covariates only)
   # WIHS clinical dataset
   #=====================================================
   plot_boxtrace(object=CVCOMB.real1,
                 main="Replicated combined CV trace plots of covariate importance \n (clinical dataset - used covariates only)", 
                 center=TRUE, scale=FALSE,
                 toplot=c(1,4),
                 ylab="(centered) Covariate Range",
                 device="PS", 
                 path=getwd(),
                 file="Replicated combined CV trace plots of covariate importance for clinical dataset",
                 horizontal=FALSE, width=5, height=5)
```
![Replicated combined CV trace plots of covariate importance for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Replicated_combined_CV_trace_plots_of_covariate_importance_for_clinical_dataset.png)


```{r, echo=TRUE,fig.width=7,fig.height=7}
   #=====================================================
   # Plot of replicated combined CV survival probability curves (without p-values)
   # WIHS clinical dataset
   #=====================================================
   plot_boxkm(object=CVCOMB.real1,
              main="Replicated combined CV survival probability curves \n (clinical dataset - without p-values)", 
              xlab="Survival Time", ylab="Survival Probability",
              device="PS", 
              path=getwd(),
              file="Replicated combined CV survival probability curves for clinical dataset",
              horizontal=TRUE, width=7, height=7)
```
![Replicated combined CV survival probability curves for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Replicated_combined_CV_survival_probability_curves_for_clinical_dataset.png)  
