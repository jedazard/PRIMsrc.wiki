Here, we show some computational considerations for the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package. Codes and results shown are those used and produced by `PRIMsrc` while carrying out a Survival Bump Hunting (SBH) search in a synthetic dataset.

In this case study, we simulate the data with _n_ observations in a _p_ dimensional space from an exponential survival model where hazards are proportional to covariates main effects as detailed in the Wiki [[Examples | 4) Examples]].


***
## Computational Complexity Considerations
***
The "Patient Recursive Survival Peeling" (PRSP) algorithm, being based on PRIM, is by design a less "greedy" recursive (peeling) algorithm as compared to a similar recursive (partitioning) algorithm as CART. The reason is that, in CART, the data reduces at an exponential rate as the space undergo partitioning (typically by binary splits) as opposed to a more patient rate in decision boxes (typically by a controlled quantile). In this sense, bump hunting by recursive peeling may be a more efficient way to learn from the data.

For computational complexity details, see the Wiki [[reference #2 | 5) Publications]]. 


***
## Code Profiling
***

First, load the package `PRIMsrc` with two additional packages `lineprof` and `shiny` for code profiling:  


```r
   #==============================================================
   # Loading the `PRIMsrc` library and two more for code profiling
   #==============================================================
   library("PRIMsrc")
```

Code profiling can be used to identify bottlenecks in R code that could benefit e.g. from being replaced by compiled code. 

Below are serial computation times of the main function `sbh()` (`parallel = FALSE`), for a mid-size synthetic dataset (_n_ = 200, _p_ = 100), similarly to the simulation design used in the Wiki ([[reference #1 | 5) Publications]]), without replications (_B_ = 1) or computation of permutation _p_values (`cpv = FALSE`).

```r
   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Constant n = 200
   # Constant p = 100
   # Constant B = 1
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   x <- matrix(data=rnorm(n=200*100, mean=0, sd=1),
               nrow=200, ncol=100, byrow=FALSE,
               dimnames=list(1:200, paste("X", 1:100, sep="")))

   coe <- rnorm(n=100, mean=0, sd=1)
   eta <- x %*% coe                                              # regression function

   lambda0 <- 1
   lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function

   tt <- rexp(n=200, lambda)                                     # true (uncensored) failure/survival times
   tc <- runif(n=200, min=0, max=2)                              # true (censored) failure/survival times

   stime <- pmin(tt, tc)                                         # observed survival times
   status <- 1 * (tt <= tc)                                      # observed event indicator

   dataset <- data.frame(stime, status, x)

   #=====================================================
   # Parameters for running PRSP Algorithm
   #=====================================================
   peelcriterion <- "lr"
   L <- "NULL"
   alpha <- 0.10
   beta <- 0.05
   minn <- 10
   arg <- paste("beta=", beta, 
                ",alpha=", alpha, 
                ",minn=", minn, 
                ",L=", L, 
                ",peelcriterion=\"", peelcriterion, "\"", sep="")
```

The command `utils::Rprof()` is used to control R code profiling (including compiled code) on Windows, OSX and most Unix-alike platforms. Below are code profiling results using `utils::Rprof()`.

```r
   gc()                        # cleaning up memory usage for memory profiling
   Rprof(filename=paste(getwd(),"/Rprof.out",sep=""), append=F, interval=0.01)
   sbh(dataset=dataset, cvtype="combined", cvcriterion="cer", decimals=2,
       B=1, K=5, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
       parallel=FALSE, conf=NULL, seed=777)
```
```
## 
## Survival dataset provided.
## 
## Requested single 5-fold cross-validation without replications 
## Cross-validation technique:  COMBINED 
## Cross-validation criterion:  CER 
## Variable pre-selection: TRUE 
## Computation of permutation p-values: FALSE 
## Peeling criterion:  LRT 
## Parallelization: FALSE 
## 
## Pre-selection of covariates and determination of directions of peeling...
## Pre-selected covariates:
##   X1   X2   X3   X4   X5   X6   X7   X8   X9  X10  X11  X12  X13  X14  X15 
##    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15 
##  X16  X17  X18  X19  X20  X21  X22  X23  X24  X25  X26  X27  X28  X29  X30 
##   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30 
##  X31  X32  X33  X34  X35  X36  X37  X38  X39  X40  X41  X42  X43  X44  X45 
##   31   32   33   34   35   36   37   38   39   40   41   42   43   44   45 
##  X46  X47  X48  X49  X50  X51  X52  X53  X54  X55  X56  X57  X58  X59  X60 
##   46   47   48   49   50   51   52   53   54   55   56   57   58   59   60 
##  X61  X62  X63  X64  X65  X66  X67  X68  X69  X70  X71  X72  X73  X74  X75 
##   61   62   63   64   65   66   67   68   69   70   71   72   73   74   75 
##  X76  X77  X78  X79  X80  X81  X82  X83  X84  X85  X86  X87  X88  X89  X90 
##   76   77   78   79   80   81   82   83   84   85   86   87   88   89   90 
##  X91  X92  X93  X94  X95  X96  X97  X98  X99 X100 
##   91   92   93   94   95   96   97   98   99  100 
## Directions of peeling at each step of pre-selected covariates:
##   X1   X2   X3   X4   X5   X6   X7   X8   X9  X10  X11  X12  X13  X14  X15 
##   -1    1    1    1    1   -1   -1   -1    1    1    1    1    1    1    1 
##  X16  X17  X18  X19  X20  X21  X22  X23  X24  X25  X26  X27  X28  X29  X30 
##    1   -1   -1    1   -1    1   -1   -1    1    1   -1   -1   -1    1   -1 
##  X31  X32  X33  X34  X35  X36  X37  X38  X39  X40  X41  X42  X43  X44  X45 
##   -1    1    1   -1    1    1   -1   -1   -1    1    1    1    1   -1    1 
##  X46  X47  X48  X49  X50  X51  X52  X53  X54  X55  X56  X57  X58  X59  X60 
##    1    1    1   -1   -1    1   -1   -1   -1   -1    1    1    1   -1    1 
##  X61  X62  X63  X64  X65  X66  X67  X68  X69  X70  X71  X72  X73  X74  X75 
##   -1   -1   -1   -1    1   -1    1   -1   -1   -1    1   -1    1   -1    1 
##  X76  X77  X78  X79  X80  X81  X82  X83  X84  X85  X86  X87  X88  X89  X90 
##   -1    1    1    1   -1   -1    1    1    1    1    1   -1   -1   -1    1 
##  X91  X92  X93  X94  X95  X96  X97  X98  X99 X100 
##    1   -1    1    1   -1    1    1    1    1   -1 
## Fitting and cross-validating the Survival Bump Hunting model using the PRSP algorithm ... 
## replicate : 1
## seed : 777
## Fold : 1
## Fold : 2
## Fold : 3
## Fold : 4
## Fold : 5
## Success! 1 (replicated) cross-validation(s) has(ve) completed 
## Generating cross-validated optimal peeling lengths from all replicates ...
## Generating cross-validated box memberships at each step ...
## Generating cross-validated box rules for the pre-selected covariates at each step ...
## Generating cross-validated modal trace values of covariate usage at each step ...
## Covariates used for peeling at each step, based on covariate trace modal values:
##  X1  X3  X4 X13 X50 
##   1   3   4  13  50 
## Generating cross-validated box statistics at each step ...
## Finished!
```
```
## Selected covariates:
##   X1   X2   X3   X4   X5   X6   X7   X8   X9  X10  X11  X12  X13  X14  X15 
##    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15 
##  X16  X17  X18  X19  X20  X21  X22  X23  X24  X25  X26  X27  X28  X29  X30 
##   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30 
##  X31  X32  X33  X34  X35  X36  X37  X38  X39  X40  X41  X42  X43  X44  X45 
##   31   32   33   34   35   36   37   38   39   40   41   42   43   44   45 
##  X46  X47  X48  X49  X50  X51  X52  X53  X54  X55  X56  X57  X58  X59  X60 
##   46   47   48   49   50   51   52   53   54   55   56   57   58   59   60 
##  X61  X62  X63  X64  X65  X66  X67  X68  X69  X70  X71  X72  X73  X74  X75 
##   61   62   63   64   65   66   67   68   69   70   71   72   73   74   75 
##  X76  X77  X78  X79  X80  X81  X82  X83  X84  X85  X86  X87  X88  X89  X90 
##   76   77   78   79   80   81   82   83   84   85   86   87   88   89   90 
##  X91  X92  X93  X94  X95  X96  X97  X98  X99 X100 
##   91   92   93   94   95   96   97   98   99  100 
## 
## Used covariates:
##  X1  X3  X4 X13 X50 
##   1   3   4  13  50 
## 
## Maximum number of peeling steps (counting step #0):
## [1] 21
## 
## Optimal number of peeling steps (counting step #0):
## [1] 7
## 
## Modal trace values of covariate usage at each peeling step:
## step0 step1 step2 step3 step4 step5 step6 
##     0    50     3     4    13     3     1 
## 
## Cross-validated permutation p-values at each peeling step:
## NULL
## 
## Decision rules for the used covariates (columns) at each peeling step (rows):
##                    X1               X3               X4               X13
## step0 X1<=2.66 +/- NA X3>=-2.56 +/- NA X4>=-2.78 +/- NA X13>=-2.43 +/- NA
## step1 X1<=2.66 +/- NA X3>=-2.56 +/- NA X4>=-2.78 +/- NA X13>=-2.43 +/- NA
## step2 X1<=2.66 +/- NA X3>=-2.56 +/- NA X4>=-2.78 +/- NA X13>=-2.28 +/- NA
## step3 X1<=2.66 +/- NA X3>=-2.56 +/- NA X4>=-2.78 +/- NA X13>=-2.28 +/- NA
## step4 X1<=2.66 +/- NA X3>=-2.56 +/- NA X4>=-2.15 +/- NA X13>=-2.28 +/- NA
## step5 X1<=2.66 +/- NA X3>=-2.29 +/- NA X4>=-2.15 +/- NA X13>=-2.28 +/- NA
## step6 X1<=2.66 +/- NA X3>=-2.29 +/- NA X4>=-2.15 +/- NA X13>=-2.28 +/- NA
##                    X50
## step0 X50<=2.76 +/- NA
## step1 X50<=1.86 +/- NA
## step2 X50<=1.86 +/- NA
## step3 X50<=1.86 +/- NA
## step4 X50<=1.86 +/- NA
## step5 X50<=1.86 +/- NA
## step6 X50<=1.86 +/- NA
## 
## Box endpoint quantities of interest (columns) at each peeling step (rows):
##       Support Size   LHR  LRT  CER  EFT EFP MEFT MEFP
## step0    1.00  200  0.00 0.00 1.00 0.68 0.5    2 0.39
## step1    0.91  182  0.15 0.21 0.49 0.57 0.5    2 0.39
## step2    0.80  160 -0.01 0.00 0.50 0.68 0.5    2 0.39
## step3    0.75  150  0.09 0.15 0.49 0.57 0.5    2 0.37
## step4    0.65  130  0.03 0.03 0.50 0.57 0.5    2 0.38
## step5    0.58  116 -0.11 0.28 0.48 0.72 0.5    2 0.39
## step6    0.49   98 -0.27 1.92 0.46 0.84 0.5    2 0.40
## 
## Individual observation box membership indicator (columns) at each peeling step (rows):
##           1     2    3    4    5     6    7    8    9    10    11    12
## step0  TRUE  TRUE TRUE TRUE TRUE  TRUE TRUE TRUE TRUE  TRUE  TRUE  TRUE
## step1  TRUE FALSE TRUE TRUE TRUE  TRUE TRUE TRUE TRUE  TRUE  TRUE  TRUE
## step2  TRUE FALSE TRUE TRUE TRUE  TRUE TRUE TRUE TRUE  TRUE FALSE  TRUE
## step3 FALSE FALSE TRUE TRUE TRUE FALSE TRUE TRUE TRUE FALSE FALSE  TRUE
## step4 FALSE FALSE TRUE TRUE TRUE FALSE TRUE TRUE TRUE FALSE FALSE  TRUE
## step5 FALSE FALSE TRUE TRUE TRUE FALSE TRUE TRUE TRUE FALSE FALSE  TRUE
## step6 FALSE FALSE TRUE TRUE TRUE FALSE TRUE TRUE TRUE FALSE FALSE FALSE
##         13    14   15   16   17   18    19    20    21   22   23    24

... (abbreviated for conciseness)  

##         194  195  196   197  198   199   200
## step0  TRUE TRUE TRUE  TRUE TRUE  TRUE  TRUE
## step1  TRUE TRUE TRUE FALSE TRUE  TRUE  TRUE
## step2  TRUE TRUE TRUE FALSE TRUE  TRUE  TRUE
## step3  TRUE TRUE TRUE FALSE TRUE  TRUE  TRUE
## step4 FALSE TRUE TRUE FALSE TRUE  TRUE FALSE
## step5 FALSE TRUE TRUE FALSE TRUE FALSE FALSE
## step6 FALSE TRUE TRUE FALSE TRUE FALSE FALSE
```

```r
   Rprof(NULL)
   Rprof <- summaryRprof(filename=paste(getwd(), "/Rprof.out", sep=""))$by.total
   file.remove(paste(getwd(), "/Rprof.out", sep=""))     # cleaning up
```

Results are broken down by total CPU times of internal subroutines, including R and Fortran codes, ordered by decreasing CPU times (reduced to the top 50 for conciseness). 

```r
   Rprof[order(Rprof[,"self.time"], decreasing = TRUE),]
```
```
##                           total.time total.pct self.time self.pct
## ".Fortran"                     70.18     75.44     70.18    75.44
## "as.character"                  2.91      3.13      2.87     3.09
## "order"                         3.30      3.55      0.81     0.87
## "unique"                        1.90      2.04      0.76     0.82
## "match"                         1.01      1.09      0.68     0.73
## "eval"                         93.01     99.98      0.67     0.72
## "model.extract"                 1.55      1.67      0.64     0.69
## "match.arg"                     2.09      2.25      0.60     0.64
## "unique.default"                1.07      1.15      0.57     0.61
## "model.response"                0.73      0.78      0.51     0.55
## "factor"                        5.44      5.85      0.45     0.48
## "levels"                        0.47      0.51      0.40     0.43
## "NextMethod"                    0.35      0.38      0.35     0.38
## "paste"                         1.21      1.30      0.31     0.33
## "Surv"                          0.73      0.78      0.31     0.33
## "vapply"                        0.66      0.71      0.29     0.31
## "table"                         1.18      1.27      0.28     0.30
## "formals"                       0.52      0.56      0.28     0.30
## "model.frame.default"           3.98      4.28      0.27     0.29
## "ifelse"                        0.27      0.29      0.27     0.29
## "strata"                        5.36      5.76      0.25     0.27
## "length"                        0.25      0.27      0.25     0.27
## "survdiff"                     17.30     18.60      0.24     0.26
## "pmatch"                        0.26      0.28      0.24     0.26
## "c"                             0.24      0.26      0.24     0.26
## "dim"                           0.36      0.39      0.23     0.25
## "lapply"                        1.18      1.27      0.22     0.24
## "[.Surv"                        0.51      0.55      0.21     0.23
## "survdiff.fit"                  4.13      4.44      0.20     0.21
## "FUN"                           2.18      2.34      0.20     0.21
## "sort.int"                      2.18      2.34      0.20     0.21
## "attr.all.equal"                1.17      1.26      0.19     0.20
## "is.factor"                     0.19      0.20      0.19     0.20
## "[.data.frame"                  0.90      0.97      0.18     0.19
## "sys.function"                  0.29      0.31      0.17     0.18
## "as.list"                       0.25      0.27      0.17     0.18
## "mean"                          0.22      0.24      0.17     0.18
## "sort"                          2.73      2.93      0.16     0.17
## "unlist"                        0.37      0.40      0.16     0.17
## "any"                           0.16      0.17      0.16     0.17
## "peel.box"                     22.11     23.77      0.15     0.16
## "na.omit"                       1.35      1.45      0.14     0.15
## "%in%"                          0.80      0.86      0.14     0.15
## "rowSums"                       0.25      0.27      0.14     0.15
## "diff"                          0.23      0.25      0.14     0.15
## "sys.call"                      0.14      0.15      0.14     0.15
## "stats::model.frame"            4.11      4.42      0.13     0.14
## "all.equal"                     2.00      2.15      0.12     0.13
## "["                             1.46      1.57      0.12     0.13
## "deparse"                       0.56      0.60      0.12     0.13

(reduced to the top 50 for conciseness)

```

Clearly, code profiling reveals that the most expensive computation is from our R function `cv.presel()` for covariates pre-selection (> 70%), which  is done, at this point, by calling the internal subroutine `cv.glmnet()` dependent of the `glmnet` R package (see documentation of `PRIMsrc` for details and the Wiki [[reference #2 | 5) Publications]])).

Alternatively, [Hadley Wickham](http://had.co.nz/) wrote the package `lineprof` as a simpler way to visualize profiling data on Windows and most Unix-alike platforms. The command `lineprof::lineprof()` is used to control R code profiling (not including compiled code).

```r
   gc()                                       # cleaning up memory usage for memory profiling
   prof.obj <- lineprof(sbh(dataset=dataset, cvtype="combined", cvcriterion="cer", decimals=2,
                            B=1, K=5, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                            parallel=FALSE, conf=NULL, seed=777), interval=0.01)
```
```
## 
## Survival dataset provided.
## 
## Requested single 5-fold cross-validation without replications 
## Cross-validation technique:  COMBINED 
## Cross-validation criterion:  CER 
## Variable pre-selection: TRUE 
## Computation of permutation p-values: FALSE 
## Peeling criterion:  LRT 
## Parallelization: FALSE 
## 
## Pre-selection of covariates and determination of directions of peeling...
## Pre-selected covariates:
##   X1   X2   X3   X4   X5   X6   X7   X8   X9  X10  X11  X12  X13  X14  X15 
##    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15 
##  X16  X17  X18  X19  X20  X21  X22  X23  X24  X25  X26  X27  X28  X29  X30 
##   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30 
##  X31  X32  X33  X34  X35  X36  X37  X38  X39  X40  X41  X42  X43  X44  X45 
##   31   32   33   34   35   36   37   38   39   40   41   42   43   44   45 
##  X46  X47  X48  X49  X50  X51  X52  X53  X54  X55  X56  X57  X58  X59  X60 
##   46   47   48   49   50   51   52   53   54   55   56   57   58   59   60 
##  X61  X62  X63  X64  X65  X66  X67  X68  X69  X70  X71  X72  X73  X74  X75 
##   61   62   63   64   65   66   67   68   69   70   71   72   73   74   75 
##  X76  X77  X78  X79  X80  X81  X82  X83  X84  X85  X86  X87  X88  X89  X90 
##   76   77   78   79   80   81   82   83   84   85   86   87   88   89   90 
##  X91  X92  X93  X94  X95  X96  X97  X98  X99 X100 
##   91   92   93   94   95   96   97   98   99  100 
## Directions of peeling at each step of pre-selected covariates:
##   X1   X2   X3   X4   X5   X6   X7   X8   X9  X10  X11  X12  X13  X14  X15 
##   -1    1    1    1    1   -1   -1   -1    1    1    1    1    1    1    1 
##  X16  X17  X18  X19  X20  X21  X22  X23  X24  X25  X26  X27  X28  X29  X30 
##    1   -1   -1    1   -1    1   -1   -1    1    1   -1   -1   -1    1   -1 
##  X31  X32  X33  X34  X35  X36  X37  X38  X39  X40  X41  X42  X43  X44  X45 
##   -1    1    1   -1    1    1   -1   -1   -1    1    1    1    1   -1    1 
##  X46  X47  X48  X49  X50  X51  X52  X53  X54  X55  X56  X57  X58  X59  X60 
##    1    1    1   -1   -1    1   -1   -1   -1   -1    1    1    1   -1    1 
##  X61  X62  X63  X64  X65  X66  X67  X68  X69  X70  X71  X72  X73  X74  X75 
##   -1   -1   -1   -1    1   -1    1   -1   -1   -1    1   -1    1   -1    1 
##  X76  X77  X78  X79  X80  X81  X82  X83  X84  X85  X86  X87  X88  X89  X90 
##   -1    1    1    1   -1   -1    1    1    1    1    1   -1   -1   -1    1 
##  X91  X92  X93  X94  X95  X96  X97  X98  X99 X100 
##    1   -1    1    1   -1    1    1    1    1   -1 
## Fitting and cross-validating the Survival Bump Hunting model using the PRSP algorithm ... 
## replicate : 1
## seed : 777
## Fold : 1
## Fold : 2
## Fold : 3
## Fold : 4
## Fold : 5
## Success! 1 (replicated) cross-validation(s) has(ve) completed 
## Generating cross-validated optimal peeling lengths from all replicates ...
## Generating cross-validated box memberships at each step ...
## Generating cross-validated box rules for the pre-selected covariates at each step ...
## Generating cross-validated modal trace values of covariate usage at each step ...
## Covariates used for peeling at each step, based on covariate trace modal values:
##  X1  X3  X4 X13 X50 
##   1   3   4  13  50 
## Generating cross-validated box statistics at each step ...
## Finished!
```

One can also generate an interactive (shiny) GUI explorer for line profiling output using the package `shiny`. The command `lineprof::shine()` will open a new web page (or if you're using RStudio, a new pane) that shows your source code annotated with information about how long each line took to run:
```r
   shine(prof.obj)
```
![Computational_Profiling](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Computational_Profiling.png)


***
## Computational Parallelization
***
R is single threaded, but with a cluster and/or a computer with multiple cores, one can parallelize the code execution by running several replicated R session simultaneously on more than one core. This is simply done by distributing the tasks to multiple cores on a local or remote machine. Our unique end-user function `sbh()` uses the R package `parallel` to build real and virtual clusters and allow users to create a parallel backend, enabling parallel execution and scaling up with the number of available cores (denoted _C_).

R package `parallel` also allows our R package `PRIMsrc` to include a user-defined choice of type of job communication mechanisms (MPI, SOCKET and PVM) and to implement parallel Random Number Generation (RNG) with seed management, which requires the creation of separate streams of parallel RNG per core, that is done internally by distributing the stream states to the cores (see documentation of `PRIMsrc` for details and examples as well as the Wiki [[reference #2 | 5) Publications]])).

Parallel computing is ideal for embarrassingly parallel tasks such as resampling loops. Computational considerations indicate that the number of replications _B_ can easily be parallelized by distributing one (or more) replication by core. In case replications _and_ permutation _p_-values are desired (e.g. `A = 1024` and `cpv = TRUE` in the `sbh()` function), the use of the cluster is definitely recommended.


***
## Computational Scalability
***
The easiest way to quantify the performance of an R function on Windows, OSX and most Unix-alike platforms is to use the command `base::system.time()`. Here, we compared computation times of parallel and serial calculations of the main function `sbh()` on various sizes (_n_ = 200, 300, 400, 500, _p_ = 10, 10<sup>2</sup>, 10<sup>3</sup>, 10<sup>4</sup>) of synthetic datasets (similarly to the above simulation design for varying numbers of replications (_B_ =  8, 16, 32, 64, 128) and numbers of spawned cores (_C_ = 1, 8, 16, 32, 64, 128), without computation of permutation _p_-values.

From the computation times output, we get the amount of scalability while keeping balanced loads. Generally, using configuration with larger number of CPU cores does not necessarily result in better parallel computing performance due to threshold effects and computation/memory overhead issues.

First, we generate the data and performance/scalability results :

```r
   #=====================================================
   # Parameters for running PRSP Algorithm
   #=====================================================
   peelcriterion <- "lr"
   L <- "NULL"
   alpha <- 0.10
   beta <- 0.05
   minn <- 10
   arg <- paste("beta=", beta, 
                ",alpha=", alpha, 
                ",minn=", minn, 
                ",L=", L, 
                ",peelcriterion=\"", peelcriterion, "\"", sep="")

   #==========================================================================================
   # Ranges of sample sizes, dimensionalities, replications, and spanned cores
   #==========================================================================================
   n.vec <- seq(from=100, to=500, by=100)
   p.vec <- 10^c(seq(from=1, to=4, by=1))
   B.vec <- 2^c(seq(from=3, to=10, by=1))
   C.vec <- 2^c(0, 3:7)

   conf <- list("cpus"=NULL,    # will be specified in each case below
                "type"="MPI",
                "homo"=TRUE,
                "verbose"=TRUE,
                "outfile"=NULL)

   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Varying B in {8, 16, 32, 64, 128, 256, 512, 1024}
   # Constant n = 200
   # Constant p = 10
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   x <- matrix(data=rnorm(n=n.vec[2]*p.vec[1], mean=0, sd=1),
               nrow=n.vec[2], ncol=p.vec[1], byrow=FALSE,
               dimnames=list(1:n.vec[2], paste("X", 1:p.vec[1], sep="")))

   coe <- rnorm(n=p.vec[1], mean=0, sd=1)
   eta <- x %*% coe                                              # regression function

   lambda0 <- 1
   lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function

   tt <- rexp(n=n.vec[2], lambda)                                # true (uncensored) failure/survival times
   tc <- runif(n=n.vec[2], min=0, max=2)                         # true (censored) failure/survival times

   stime <- pmin(tt, tc)                                         # observed survival times
   status <- 1 * (tt <= tc)                                      # observed event indicator

   dataset.B <- data.frame(stime, status, x)

   comp.B1 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B1[i] <- system.time(sbh(dataset=dataset.B, cvtype="combined", cvcriterion="cer", decimals=2,
                                    B=B.vec[i], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                    parallel=FALSE, conf=NULL, seed=777))[3]
   }
   conf$cpus <- 8
   comp.B8 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B8[i] <- system.time(sbh(dataset=dataset.B, cvtype="combined", cvcriterion="cer", decimals=2,
                                    B=B.vec[i], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                    parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 16
   comp.B16 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B16[i] <- system.time(sbh(dataset=dataset.B, cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[i], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 32
   comp.B32 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B32[i] <- system.time(sbh(dataset=dataset.B, cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[i], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 64
   comp.B64 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B64[i] <- system.time(sbh(dataset=dataset.B, cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[i], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 128
   comp.B128 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B128[i] <- system.time(sbh(dataset=dataset.B, cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[i], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }

   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Varying n in {100, 200, 300, 400, 500}
   # Constant p = 10
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   dataset.N <- vector(mode="list", length=length(n.vec))
   for (i in 1 : length(n.vec)) {
      x <- matrix(data=rnorm(n=n.vec[i]*p.vec[1], mean=0, sd=1),
                  nrow=n.vec[i], ncol=p.vec[1], byrow=FALSE,
                  dimnames=list(1:n.vec[i], paste("X", 1:p.vec[1], sep="")))

     coe <- rnorm(n=p.vec[1], mean=0, sd=1)
     eta <- x %*% coe                                              # regression function

     lambda0 <- 1
     lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function

     tt <- rexp(n=n.vec[i], lambda)                                # true (uncensored) failure/survival times
     tc <- runif(n=n.vec[i], min=0, max=2)                         # true (censored) failure/survival times

     stime <- pmin(tt, tc)                                         # observed survival times
     status <- 1 * (tt <= tc)                                      # observed event indicator

     dataset.N[[i]] <- data.frame(stime, status, x)
   }

   comp.N1 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N1[i] <- system.time(sbh(dataset=dataset.N[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                    B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                    parallel=FALSE, conf=NULL, seed=777))[3]
   }
   conf$cpus <- 8
   comp.N8 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N8[i] <- system.time(sbh(dataset=dataset.N[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                    B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                    parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 16
   comp.N16 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N16[i] <- system.time(sbh(dataset=dataset.N[[i]], cvtype="combined", cvcriterion="cer", decimals=2
                                     B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 32
   comp.N32 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N32[i] <- system.time(sbh(dataset=dataset.N[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 64
   comp.N64 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N64[i] <- system.time(sbh(dataset=dataset.N[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 128
   comp.N128 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N128[i] <- system.time(sbh(dataset=dataset.N[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }

   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Constant n = 200
   # Varying p in {10, 100, 1000, 10000}
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   dataset.P <- vector(mode="list", length=length(p.vec))
   for (i in 1 : length(p.vec)) {
      x <- matrix(data=rnorm(n=n.vec[2]*p.vec[i], mean=0, sd=1),
                  nrow=n.vec[2], ncol=p.vec[i], byrow=FALSE,
                  dimnames=list(1:n.vec[2], paste("X", 1:p.vec[i], sep="")))

     coe <- rnorm(n=p.vec[i], mean=0, sd=1)
     eta <- x %*% coe                                              # regression function

     lambda0 <- 1
     lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function

     tt <- rexp(n=n.vec[2], lambda)                                # true (uncensored) failure/survival times
     tc <- runif(n=n.vec[2], min=0, max=2)                         # true (censored) failure/survival times

     stime <- pmin(tt, tc)                                         # observed survival times
     status <- 1 * (tt <= tc)                                      # observed event indicator

     dataset.P[[i]] <- data.frame(stime, status, x)
   }
   
   comp.P1T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P1T[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=FALSE, conf=NULL, seed=777))[3]
   }
   conf$cpus <- 8
   comp.P8T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P8T[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 16
   comp.P16T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P16T[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 32
   comp.P32T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P32T[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 64
   comp.P64T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P64T[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 128
   comp.P128T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P128T[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                       B=B.vec[3], K=K, vs=TRUE, cpv=FALSE, arg=arg, probval=0.5,
                                       parallel=TRUE, conf=conf, seed=777))[3]
   }
   comp.P1F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P1F[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[3], K=K, vs=FALSE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=FALSE, conf=NULL, seed=777))[3]
   }
   conf$cpus <- 8
   comp.P8F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P8F[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                     B=B.vec[3], K=K, vs=FALSE, cpv=FALSE, arg=arg, probval=0.5,
                                     parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 16
   comp.P16F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P16F[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=FALSE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 32
   comp.P32F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P32F[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=FALSE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 64
   comp.P64F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P64F[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                      B=B.vec[3], K=K, vs=FALSE, cpv=FALSE, arg=arg, probval=0.5,
                                      parallel=TRUE, conf=conf, seed=777))[3]
   }
   conf$cpus <- 128
   comp.P128F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P128F[i] <- system.time(sbh(dataset=dataset.P[[i]], cvtype="combined", cvcriterion="cer", decimals=2,
                                       B=B.vec[3], K=K, vs=FALSE, cpv=FALSE, arg=arg, probval=0.5,
                                       parallel=TRUE, conf=conf, seed=777))[3]
   }
```

The following code will generate a series of three plots on the standard output (screen) of the total computation time plotted as function of: (i) the number of replications _B_, for fixed sample size _n_ = 200 and dimensionality _p_ = 10 (left), or (ii) the sample size _n_ for fixed replications _B_ = 32 and dimensionality _p_ = 10 (center), or the dimensionality _p_ for fixed sample size _n_ = 200 and replications _B_ = 32 (right), for various configuration of cluster size (number _C_ of spawned cores). Here, "vs" stands for variable selection. All axes are on a log scale.

```r
par(mfrow=c(1,3), oma=c(0, 0, 0, 0), mar=c(5.0, 2.5, 5.0, 1.5), mgp=c(1.5, 0.5, 0))

plot(B.vec, comp.B1, type="b", col=1, lty=1, log="xy",
     main=paste("n = ", n.vec[2], "\n p = ", p.vec[1], "\n B = ", B.vec[1], ",...,", B.vec[8], sep=""), cex.main=1,
     xlab="CV Replications (B)", ylab="Total Elapsed Time",
     xlim=range(B.vec), ylim=range(comp.B1, comp.B8, comp.B16, comp.B32, comp.B64, comp.B128))
points(B.vec, comp.B8, type="b", col=2, lty=1)
points(B.vec, comp.B16, type="b", col=4, lty=1)
points(B.vec, comp.B32, type="b", col=5, lty=1)
points(B.vec, comp.B64, type="b", col=6, lty=1)
points(B.vec, comp.B128, type="b", col=3, lty=1)
legend("topleft", inset=0.01,
       legend=c("serial (C=1)", "multicore (C=8)", "cluster (C=16)", "cluster (C=32)", "cluster (C=64)", "cluster (C=128)"),
       cex=0.8, lty=c(1,1,1,1,1,1), col=c(1,2,4,5,6,3))

plot(n.vec, comp.N1, type="b", col=1, lty=1, log="xy",
     main=paste("n = ", n.vec[1], ",...,", n.vec[5], "\n p = ", p.vec[1], "\n B = ", B.vec[3], sep=""), cex.main=1,
     xlab="Sample Size (n)", ylab="Total Elapsed Time",
     xlim=range(n.vec), ylim=range(comp.N1, comp.N8, comp.N16, comp.N32, comp.N64, comp.N128))
points(n.vec, comp.N8, type="b", col=2, lty=1)
points(n.vec, comp.N16, type="b", col=4, lty=1)
points(n.vec, comp.N32, type="b", col=5, lty=1)
points(n.vec, comp.N64, type="b", col=6, lty=1)
points(n.vec, comp.N128, type="b", col=3, lty=1)
legend("left", inset=0.01,
       legend=c("serial (C=1)", "multicore (C=8)", "cluster (C=16)", "cluster (C=32)", "cluster (C=64)", "cluster (C=128)"),
       cex=0.8, lty=c(1,1,1,1,1,1), col=c(1,2,4,5,6,3))

plot(p.vec, comp.P1T, type="b", col=1, lty=1, log="xy",
     main=paste("n = ", n.vec[2], "\n p = ", p.vec[1], ",...,", p.vec[4], "\n B = ", B.vec[3], sep=""), cex.main=1,
     xlab="Dimensionality (p)", ylab="Total Elapsed Time",
     xlim=range(p.vec), ylim=range(comp.P1T,  comp.P1F,  comp.P8T,  comp.P8F,  comp.P16T,  comp.P16F,
                                   comp.P32T, comp.P32F, comp.P64T, comp.P64F, comp.P128T, comp.P128F))
points(p.vec, comp.P1F, type="b", col=1, lty=2)
points(p.vec, comp.P8T, type="b", col=2, lty=1)
points(p.vec, comp.P8F, type="b", col=2, lty=2)
points(p.vec, comp.P16T, type="b", col=4, lty=1)
points(p.vec, comp.P16F, type="b", col=4, lty=2)
points(p.vec, comp.P32T, type="b", col=5, lty=1)
points(p.vec, comp.P32F, type="b", col=5, lty=2)
points(p.vec, comp.P64T, type="b", col=6, lty=1)
points(p.vec, comp.P64F, type="b", col=6, lty=2)
points(p.vec, comp.P128T, type="b", col=3, lty=1)
points(p.vec, comp.P128F, type="b", col=3, lty=2)
legend("topleft", inset=0.01,
       legend=c("serial (C=1) vs", "serial (C=1) no vs",
                "multicore (C=8) vs", "multicore (C=8) no vs",
                "cluster (C=16) vs", "cluster (C=16) no vs",
                "cluster (C=32) vs", "cluster (C=32) no vs",
                "cluster (C=64) vs", "cluster (C=64) no vs",
                "cluster (C=128) vs", "cluster (C=128) no vs"),
       cex=0.8, lty=c(1,2,1,2,1,2,1,2,1,2,1,2), col=c(1,1,2,2,4,4,5,5,6,6,3,3))
```

![Computational_Scalability](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Computational_Scalability.png)


A threshold effect is encountered as an effect of distributing processes (parallelization of a number of tasks) relatively to the number of cores. See the observed scaling threshold due to the requested number _B_ of replications relative to the number _C_ of spawned cores in the above figure (left). Here, with the parallelization done on the number of replications _B_ and for a given number of sample _n_ and covariates _p_, the total elapsed time is divided proportionally to the number of spawned CPU cores (_C_). However, once the number of spawned cores _C_ exceeds the number of replications (one per core), adding more cores will not reduce the computation time any further. For instance, given a large number of spawned cores _C_ = 128 and a number of replications _B_ = 64, that is, less than the number of spawned cores _C_, one sees that the computation time decreases from _C_ = 1 to _C_ = 64, but not any further from _C_ = 64 to _C_ = 128.

Overhead issues generally arise when the individual task to parallelize does not take a significant amount of time and memory (RAM) in the first place. With individual tasks requiring little computation and memory, the overhead of: (i) scheduling and distributing the tasks to processing units, (ii) communicating between processes, and (iii) gathering and returning the results, can be greater than the time to execute the tasks in a serial manner. This is illustrated in the scalability performance plots of the above figure: given a fixed number of replications (e.g. _B_ = 32), scaling up from _C_ = 32 to _C_ = 64 or even _C_ = 128 degrades performance gains if the individual task size is relatively small, e.g. _n_ = 100 and _p_ = 10 (above figure, center), or e.g. _n_ = 200 and _p_ = 10-100 (above figure, right).

Dimension reduction by variable selection significantly improves the computation time: compare for instance the solid versus dashed lines of the same color in the above figure (right). But the implemented variable selection procedure seems to plateau at _p_ &#126 100 selected variables.