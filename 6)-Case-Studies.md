Here is the place to put case studies illustrating some possible applications of the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package. Below, we show some benchmarking of computational performance. Other ideas of case studies (in synthetic or real-world data) include, but are not limited to: (i) Mode(s) Hunting, (ii) Local/Global Extremum(a) Finding, (iii) Subgroup(s) Identification, (iv) Outlier(s) Detection.

In this computational performance benchmarking case study, we focused on Computational Complexity, Code Profiling, Computational Parallelization and Computational Scalability. Codes and results shown below are those used and produced by the main function `sbh()` of the package `PRIMsrc` to carry out a Survival Bump Hunting (SBH) search in a synthetic dataset. We simulated the data with _n_ observations in a _p_ dimensional space from an exponential survival model where hazards are proportional to covariates main effects as detailed in the Wiki [[Examples | 4) Examples]].


***
## Computational Complexity Considerations

The "Patient Recursive Survival Peeling" (PRSP) algorithm, being based on PRIM, is by design a less "greedy" recursive (peeling) algorithm as compared to a similar recursive (partitioning) algorithm as CART. The reason is that, in CART, the data reduces at an exponential rate as the space undergo partitioning (typically by binary splits) as opposed to a more patient rate in decision boxes (typically by a controlled quantile). In this sense, bump hunting by recursive peeling may be a more efficient way to learn from the data.

For computational complexity details, see the Wiki [[reference #3 | 5) Publications]]. 


***
## Code Profiling

First, attach the package `PRIMsrc` with its dependencies and three additional packages `MASS`, `lineprof` and `shiny` for synthetic data generation and code profiling:


```{r, echo = TRUE}
   #==============================================================
   # Attaching the `PRIMsrc` library with its dependencies
   #==============================================================
   library("PRIMsrc")

   #==============================================================
   # Attaching additional libraries
   #==============================================================
   library("MASS")
   library("lineprof")
   library("shiny")
```

Code profiling can be used to identify bottlenecks in R code that could benefit e.g. from being replaced by compiled code. 

Below are serial computation times of the main function `sbh()` (`parallel = FALSE`), for a mid-size synthetic dataset, similarly to the one used in the simulation design used in the Wiki [[Examples | 4) Examples]], with variable pre-selection (`vs = TRUE`), without replications (`B = 1`) or computation of permutation _p_-values (`pv = FALSE`).

Modeling survival response in a synthetic dataset:
Constant _n_ = 200
Constant _p_ = 100
Constant `B = 1`


#### Data

```{r, echo = TRUE}
   seed <- 12345
   set.seed(seed)

   n <- 200
   p <- 100
   X <- matrix(data=mvrnorm(n=n, mu=rep(0, p), Sigma=diag(1, p)),
               nrow=n, ncol=p, byrow=FALSE,
               dimnames=list(1:n, paste("X", 1:p, sep="")))

   coe <- rnorm(n=p, mean=0, sd=1)                               # coefficients of informative covariates
   eta <- X %*% coe                                              # regression function
   lambda0 <- 1
   lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function

   tt <- rexp(n=n, rate=lambda)                                  # true (uncensored) failure/event times
   tc <- runif(n=n, min=0, max=2)                                # true (censored) failure/event times
   y <- pmin(tt, tc)                                             # observed failure/event times
   delta <- 1 * (tt <= tc)                                       # observed failure/event indicator
```


#### Code

Spefication of the Penalized Partial Likelihood (PPL) parameters for variable pre-selection:

```{r, echo = TRUE}
   alpha <- 1
   nalpha <- 1
   nlambda <- 100
   vscons <- 0.5

   vsarg <- paste("alpha=", alpha, ",nalpha=", nalpha, ",nlambda=", nlambda, ",vscons=", vscons, sep="")
```

Spefication of the PRSP parameters:

```{r, echo = TRUE}
   alpha <- 0.10
   beta <- 0.05
   peelcriterion <- "lrt"
   cvcriterion <- "cer"

   cvarg <- paste("alpha=", alpha, ",beta=", beta, ",peelcriterion=\"", peelcriterion, "\",cvcriterion=\"", cvcriterion, "\"", sep="")
```

The command `utils::Rprof()` is used to control R code profiling (including compiled code) on Windows, OSX and most Unix-alike platforms. Below are code profiling results using `utils::Rprof()`.

```{r, echo = TRUE}
   # cleaning up memory usage for memory profiling
   gc()
```
```
##           used (Mb) gc trigger  (Mb) max used  (Mb)
## Ncells 1822743 97.4    3205452 171.2  2569206 137.3
## Vcells 2888571 22.1    4701432  35.9  3684976  28.2
```

```{r, echo = TRUE}
   Rprof(filename=paste(getwd(),"/Rprof.out",sep=""), append=F, interval=0.01)
   sbh(X = X, y = y, delta = delta,
       B = 1, K = 5, 
       vs = TRUE, cv = TRUE, pv = FALSE,
       cvtype = "combined", vstype = "ppl", 
       vsarg = vsarg, cvarg = cvarg,
       groups = NULL, probval = 0.5, timeval = NULL,
       parallel.rep = FALSE, conf = NULL, 
       verbose = FALSE, seed = seed)
   Rprof(NULL)
   Rprof <- summaryRprof(filename=paste(getwd(), "/Rprof.out", sep=""))$by.total
   file.remove(paste(getwd(), "/Rprof.out", sep=""))
```

Results are broken down by total CPU times of internal subroutines, including R and compiled codes, ordered by (self.time) decreasing CPU times:

```{r, echo = TRUE}
   Rprof[order(Rprof[,"self.time"], decreasing = TRUE),]
```
```
##                            total.time total.pct self.time self.pct
## ".Fortran"                      31.62     70.82     31.62    70.82
## "as.character"                   1.90      4.26      1.90     4.26
## "unique"                         1.34      3.00      0.58     1.30
## "order"                          1.33      2.98      0.36     0.81
## "match.arg"                      1.03      2.31      0.36     0.81
## "model.response"                 0.45      1.01      0.36     0.81
## "unique.default"                 0.57      1.28      0.33     0.74
## "eval"                          44.62     99.93      0.29     0.65
## "factor"                         3.22      7.21      0.27     0.60
## "%in%"                           0.40      0.90      0.22     0.49
## "NextMethod"                     0.21      0.47      0.21     0.47
## "model.extract"                  0.82      1.84      0.19     0.43
## "[.data.frame"                   0.47      1.05      0.18     0.40
## "is.factor"                      0.18      0.40      0.18     0.40
## "lapply"                         0.81      1.81      0.17     0.38
## "vapply"                         0.35      0.78      0.17     0.38
## "strata"                         3.14      7.03      0.16     0.36
## "paste"                          0.73      1.63      0.16     0.36
## "survival::Surv"                 0.35      0.78      0.16     0.36
## "formals"                        0.29      0.65      0.14     0.31
## "dim"                            0.20      0.45      0.14     0.31
## "survival::survdiff"             9.42     21.10      0.13     0.29
## "sort.int"                       0.68      1.52      0.13     0.29
## "as.list"                        0.15      0.34      0.13     0.29
## "c"                              0.13      0.29      0.13     0.29
## "length"                         0.13      0.29      0.13     0.29
## "ifelse"                         0.14      0.31      0.12     0.27
## "survdiff.fit"                   2.25      5.04      0.11     0.25
## "model.frame.default"            2.24      5.02      0.11     0.25
## "structure"                      0.15      0.34      0.11     0.25
## "match.fun"                      0.11      0.25      0.11     0.25
## "sort"                           1.11      2.49      0.10     0.22
## "table"                          0.33      0.74      0.10     0.22
## "[.Surv"                         0.32      0.72      0.10     0.22
## "mean"                           0.20      0.45      0.10     0.22
## "anyDuplicated"                  0.10      0.22      0.10     0.22
## "is.matrix"                      0.10      0.22      0.10     0.22
## "list"                           0.10      0.22      0.10     0.22
## "mean.default"                   0.10      0.22      0.10     0.22
## "sys.parent"                     0.10      0.22      0.10     0.22
## "prsp"                          12.08     27.05      0.09     0.20
## "FUN"                            1.42      3.18      0.09     0.20
## "deparse"                        0.40      0.90      0.09     0.20
## "sys.function"                   0.19      0.43      0.09     0.20
## "$"                              0.09      0.20      0.09     0.20
## "sapply"                         0.92      2.06      0.08     0.18
## ".deparseOpts"                   0.19      0.43      0.08     0.18
## "getExportedValue"               0.18      0.40      0.08     0.18
## "pmatch"                         0.10      0.22      0.08     0.18
## "solve.default"                  0.10      0.22      0.08     0.18
## ".External"                      0.08      0.18      0.08     0.18
## "apply"                          0.80      1.79      0.07     0.16
## "attr.all.equal"                 0.64      1.43      0.07     0.16
## "sort.list"                      0.64      1.43      0.07     0.16
## "match.call"                     0.17      0.38      0.07     0.16
## "pmax"                           0.13      0.29      0.07     0.16
## "diff.default"                   0.07      0.16      0.07     0.16
## "stats::model.frame"             2.30      5.15      0.06     0.13
## "quantile.default"               0.56      1.25      0.06     0.13
## "mode"                           0.41      0.92      0.06     0.13
## "paste0"                         0.25      0.56      0.06     0.13
## "as.single"                      0.24      0.54      0.06     0.13
## "unlist"                         0.24      0.54      0.06     0.13
## "is.na"                          0.16      0.36      0.06     0.13
## "levels"                         0.08      0.18      0.06     0.13
## "attr"                           0.06      0.13      0.06     0.13
## "[[.data.frame"                  0.14      0.31      0.05     0.11
## "makepredictcall"                0.09      0.20      0.05     0.11
## "stopifnot"                      0.08      0.18      0.05     0.11
## "=="                             0.05      0.11      0.05     0.11
## "prettyNum"                      0.05      0.11      0.05     0.11
## "sys.call"                       0.05      0.11      0.05     0.11
## "all.equal"                      1.12      2.51      0.04     0.09
## "all.equal.numeric"              0.98      2.19      0.04     0.09
## "["                              0.77      1.72      0.04     0.09
## "formatC"                        0.18      0.40      0.04     0.09
## "rowSums"                        0.08      0.18      0.04     0.09
## "data.class"                     0.07      0.16      0.04     0.09
## "any"                            0.04      0.09      0.04     0.09
## "cbind"                          0.04      0.09      0.04     0.09
## "matrix"                         0.04      0.09      0.04     0.09
## "parent.frame"                   0.04      0.09      0.04     0.09
## "na.omit.data.frame"             0.63      1.41      0.03     0.07
## "cmpCall"                        0.43      0.96      0.03     0.07
## "as.single.default"              0.18      0.40      0.03     0.07
## "[["                             0.17      0.38      0.03     0.07
## "findCenvVar"                    0.17      0.38      0.03     0.07
## "simplify2array"                 0.16      0.36      0.03     0.07
## "format.default"                 0.15      0.34      0.03     0.07
## "as.vector"                      0.14      0.31      0.03     0.07
## "solve"                          0.13      0.29      0.03     0.07
## "terms.formula"                  0.11      0.25      0.03     0.07
## "logical"                        0.06      0.13      0.03     0.07
## "all.equal.character"            0.05      0.11      0.03     0.07
## "is.data.frame"                  0.05      0.11      0.03     0.07
## "force"                          0.04      0.09      0.03     0.07
## ".C"                             0.03      0.07      0.03     0.07
## "all"                            0.03      0.07      0.03     0.07
## "as.integer"                     0.03      0.07      0.03     0.07
## "attributes"                     0.03      0.07      0.03     0.07
## "dimnames"                       0.03      0.07      0.03     0.07
## "dimnames<-"                     0.03      0.07      0.03     0.07
## "getNamespace"                   0.03      0.07      0.03     0.07
## "is.numeric"                     0.03      0.07      0.03     0.07
## "isNamespace"                    0.03      0.07      0.03     0.07
## "sort.default"                   0.70      1.57      0.02     0.04
## ".External2"                     0.67      1.50      0.02     0.04
## "na.omit"                        0.65      1.46      0.02     0.04
## "doTryCatch"                     0.51      1.14      0.02     0.04
## "getInlineInfo"                  0.18      0.40      0.02     0.04
## "format"                         0.17      0.38      0.02     0.04
## "nrow"                           0.16      0.36      0.02     0.04
## "all.equal.default"              0.11      0.25      0.02     0.04
## "list.names"                     0.09      0.20      0.02     0.04
## "dim.data.frame"                 0.06      0.13      0.02     0.04
## "is"                             0.04      0.09      0.02     0.04
## "array"                          0.03      0.07      0.02     0.04
## "cb$putcode"                     0.03      0.07      0.02     0.04
## ".getNamespaceInfo"              0.02      0.04      0.02     0.04
## "as.list.default"                0.02      0.04      0.02     0.04
## "as.name"                        0.02      0.04      0.02     0.04
## "as.numeric"                     0.02      0.04      0.02     0.04
## "double"                         0.02      0.04      0.02     0.04
## "exists"                         0.02      0.04      0.02     0.04
## "fitter"                         0.02      0.04      0.02     0.04
## "is.call"                        0.02      0.04      0.02     0.04
## "is.expression"                  0.02      0.04      0.02     0.04
## "is.pairlist"                    0.02      0.04      0.02     0.04
## "lengths"                        0.02      0.04      0.02     0.04
## "names"                          0.02      0.04      0.02     0.04
## "prod"                           0.02      0.04      0.02     0.04
## "Rprof"                          0.02      0.04      0.02     0.04
## "sum"                            0.02      0.04      0.02     0.04
## "unclass"                        0.02      0.04      0.02     0.04
## "cv.ppl"                        32.14     71.98      0.01     0.02
## "cv.comb.box"                   12.35     27.66      0.01     0.02
## "updatecut"                      2.16      4.84      0.01     0.02
## "isTRUE"                         1.13      2.53      0.01     0.02
## "as.factor"                      1.09      2.44      0.01     0.02
## "tryCatchList"                   0.52      1.16      0.01     0.02
## "all.equal.list"                 0.23      0.52      0.01     0.02
## "format_perc"                    0.20      0.45      0.01     0.02
## "::"                             0.19      0.43      0.01     0.02
## "is.na.Surv"                     0.11      0.25      0.01     0.02
## "callNextMethod"                 0.10      0.22      0.01     0.02
## "cb$putconst"                    0.10      0.22      0.01     0.02
## "all.equal.raw"                  0.09      0.20      0.01     0.02
## "diff"                           0.08      0.18      0.01     0.02
## "list2array"                     0.08      0.18      0.01     0.02
## "is.empty"                       0.06      0.13      0.01     0.02
## "+"                              0.05      0.11      0.01     0.02
## "as"                             0.04      0.09      0.01     0.02
## "makepredictcall.default"        0.04      0.09      0.01     0.02
## "survival::coxph"                0.04      0.09      0.01     0.02
## "as.matrix"                      0.03      0.07      0.01     0.02
## "constantFoldCall"               0.03      0.07      0.01     0.02
## "findVar"                        0.03      0.07      0.01     0.02
## "<Anonymous>"                    0.02      0.04      0.01     0.02
## "make.codeBuf"                   0.02      0.04      0.01     0.02
## "nsName"                         0.02      0.04      0.01     0.02
## ".getGeneric"                    0.01      0.02      0.01     0.02
## ".mergeAttrs"                    0.01      0.02      0.01     0.02
## "@<-"                            0.01      0.02      0.01     0.02
## "any.dots"                       0.01      0.02      0.01     0.02
## "anyNA"                          0.01      0.02      0.01     0.02
## "as.formula"                     0.01      0.02      0.01     0.02
## "as.logical"                     0.01      0.02      0.01     0.02
## "as.matrix.default"              0.01      0.02      0.01     0.02
## "baseenv"                        0.01      0.02      0.01     0.02
## "cb$restorecurloc"               0.01      0.02      0.01     0.02
## "cb$savecurloc"                  0.01      0.02      0.01     0.02
## "cmpTag"                         0.01      0.02      0.01     0.02
## "delayedAssign"                  0.01      0.02      0.01     0.02
## "doWithOneRestart"               0.01      0.02      0.01     0.02
## "findHomeNS"                     0.01      0.02      0.01     0.02
## "floor"                          0.01      0.02      0.01     0.02
## "get0"                           0.01      0.02      0.01     0.02
## "getAssignedVar"                 0.01      0.02      0.01     0.02
## "getOption"                      0.01      0.02      0.01     0.02
## "is.finite"                      0.01      0.02      0.01     0.02
## "is.ordered"                     0.01      0.02      0.01     0.02
## "isBaseNamespace"                0.01      0.02      0.01     0.02
## "lazyLoadDBfetch"                0.01      0.02      0.01     0.02
## "oldClass"                       0.01      0.02      0.01     0.02
## "seq"                            0.01      0.02      0.01     0.02
## "tabulate"                       0.01      0.02      0.01     0.02
## "which"                          0.01      0.02      0.01     0.02
## "block_exec"                    44.65    100.00      0.00     0.00
## "call_block"                    44.65    100.00      0.00     0.00
## "evaluate"                      44.65    100.00      0.00     0.00
## "evaluate_call"                 44.65    100.00      0.00     0.00
## "handle"                        44.65    100.00      0.00     0.00
## "in_dir"                        44.65    100.00      0.00     0.00
## "knitr::knit"                   44.65    100.00      0.00     0.00
## "process_file"                  44.65    100.00      0.00     0.00
## "process_group"                 44.65    100.00      0.00     0.00
## "process_group.block"           44.65    100.00      0.00     0.00
## "rmarkdown::render"             44.65    100.00      0.00     0.00
## "withCallingHandlers"           44.65    100.00      0.00     0.00
## "withVisible"                   44.65    100.00      0.00     0.00
## "timing_fn"                     44.62     99.93      0.00     0.00
## "sbh"                           44.60     99.89      0.00     0.00
## "cv.presel"                     32.14     71.98      0.00     0.00
## "cv.type.presel"                32.14     71.98      0.00     0.00
## "coxnet"                        31.66     70.91      0.00     0.00
## "glmnet::cv.glmnet"             25.66     57.47      0.00     0.00
## "glmnet"                        25.30     56.66      0.00     0.00
## "cv.box"                        12.35     27.66      0.00     0.00
## "cv.type.box"                   12.35     27.66      0.00     0.00
## "cv.comb.peel"                  12.09     27.08      0.00     0.00
## "glmnet::glmnet"                 6.43     14.40      0.00     0.00
## "tryCatch"                       0.52      1.16      0.00     0.00
## "cmpfun"                         0.51      1.14      0.00     0.00
## "compiler:::tryCmpfun"           0.51      1.14      0.00     0.00
## "tryCatchOne"                    0.51      1.14      0.00     0.00
## "cmp"                            0.43      0.96      0.00     0.00
## "genCode"                        0.43      0.96      0.00     0.00
## "h"                              0.42      0.94      0.00     0.00
## "tryInline"                      0.42      0.94      0.00     0.00
## "cv.coxnet"                      0.21      0.47      0.00     0.00
## "do.call"                        0.21      0.47      0.00     0.00
## "cmpSymbolAssign"                0.17      0.38      0.00     0.00
## "predict"                        0.14      0.31      0.00     0.00
## "predict.coxnet"                 0.14      0.31      0.00     0.00
## "cmpCallSymFun"                  0.11      0.25      0.00     0.00
## "initialize"                     0.11      0.25      0.00     0.00
## "new"                            0.11      0.25      0.00     0.00
## "terms"                          0.11      0.25      0.00     0.00
## "cmpCallArgs"                    0.10      0.22      0.00     0.00
## "lapply.array"                   0.10      0.22      0.00     0.00
## "findLocalsList"                 0.08      0.18      0.00     0.00
## "funEnv"                         0.08      0.18      0.00     0.00
## "make.functionContext"           0.08      0.18      0.00     0.00
## "coxnet.deviance"                0.07      0.16      0.00     0.00
## "findLocalsList1"                0.07      0.16      0.00     0.00
## "survfit.formula"                0.07      0.16      0.00     0.00
## "survival::survfit"              0.07      0.16      0.00     0.00
## ".nextMethod"                    0.06      0.13      0.00     0.00
## "asNamespace"                    0.06      0.13      0.00     0.00
## "cmpForBody"                     0.06      0.13      0.00     0.00
## "getcoef"                        0.06      0.13      0.00     0.00
## "cmpPrim2"                       0.05      0.11      0.00     0.00
## "validObject"                    0.05      0.11      0.00     0.00
## ".Arith.Csparse"                 0.04      0.09      0.00     0.00
## "anyStrings"                     0.04      0.09      0.00     0.00
## "cmpBuiltinArgs"                 0.04      0.09      0.00     0.00
## "cmpWhileBody"                   0.04      0.09      0.00     0.00
## "cv.folds"                       0.04      0.09      0.00     0.00
## "Diagonal"                       0.04      0.09      0.00     0.00
## "ncol"                           0.04      0.09      0.00     0.00
## "survfitKM"                      0.04      0.09      0.00     0.00
## "validityMethod"                 0.04      0.09      0.00     0.00
## "cmpComplexAssign"               0.03      0.07      0.00     0.00
## "cmpPrim1"                       0.03      0.07      0.00     0.00
## "cmpSym"                         0.03      0.07      0.00     0.00
## "constantFold"                   0.03      0.07      0.00     0.00
## "fun"                            0.03      0.07      0.00     0.00
## "knit_print"                     0.03      0.07      0.00     0.00
## "newTMat"                        0.03      0.07      0.00     0.00
## "value_fun"                      0.03      0.07      0.00     0.00
## ">"                              0.02      0.04      0.00     0.00
## "checkCall"                      0.02      0.04      0.00     0.00
## "cmpDispatch"                    0.02      0.04      0.00     0.00
## "cmpSubsetDispatch"              0.02      0.04      0.00     0.00
## "drop0"                          0.02      0.04      0.00     0.00
## "findLocVar"                     0.02      0.04      0.00     0.00
## "getFoldFun"                     0.02      0.04      0.00     0.00
## "isBaseVar"                      0.02      0.04      0.00     0.00
## "levels.default"                 0.02      0.04      0.00     0.00
## "need_screenshot"                0.02      0.04      0.00     0.00
## "nlevels"                        0.02      0.04      0.00     0.00
## "nonzeroCoef"                    0.02      0.04      0.00     0.00
## "%*%"                            0.01      0.02      0.00     0.00
## ".asCoerceMethod"                0.01      0.02      0.00     0.00
## ".findMethodInTable"             0.01      0.02      0.00     0.00
## ".findNextFromTable"             0.01      0.02      0.00     0.00
## ".getXlevels"                    0.01      0.02      0.00     0.00
## ".quickCoerceSelect"             0.01      0.02      0.00     0.00
## ".signalSimpleWarning"           0.01      0.02      0.00     0.00
## "[<-"                            0.01      0.02      0.00     0.00
## "[<-.data.frame"                 0.01      0.02      0.00     0.00
## "addNextMethod"                  0.01      0.02      0.00     0.00
## "aeqSurv"                        0.01      0.02      0.00     0.00
## "as<-"                           0.01      0.02      0.00     0.00
## "asMethod"                       0.01      0.02      0.00     0.00
## "cbindlist"                      0.01      0.02      0.00     0.00
## "checkSkipLoopCntxt"             0.01      0.02      0.00     0.00
## "cmpIs"                          0.01      0.02      0.00     0.00
## "coef"                           0.01      0.02      0.00     0.00
## "coef.glmnet"                    0.01      0.02      0.00     0.00
## "Cspdiagprod"                    0.01      0.02      0.00     0.00
## "endpoints"                      0.01      0.02      0.00     0.00
## "eval.parent"                    0.01      0.02      0.00     0.00
## "Filter"                         0.01      0.02      0.00     0.00
## "format.data.frame"              0.01      0.02      0.00     0.00
## "getGeneric"                     0.01      0.02      0.00     0.00
## "getInlineHandler"               0.01      0.02      0.00     0.00
## "Hmisc::rcorr.cens"              0.01      0.02      0.00     0.00
## "inlineSimpleInternalCall"       0.01      0.02      0.00     0.00
## "isLoopTopFun"                   0.01      0.02      0.00     0.00
## "knit_print.default"             0.01      0.02      0.00     0.00
## "lapply.mat"                     0.01      0.02      0.00     0.00
## "loadMethod"                     0.01      0.02      0.00     0.00
## "make.argContext"                0.01      0.02      0.00     0.00
## "non0ind"                        0.01      0.02      0.00     0.00
## "normal_print"                   0.01      0.02      0.00     0.00
## "print"                          0.01      0.02      0.00     0.00
## "print.data.frame"               0.01      0.02      0.00     0.00
## "print.sbh"                      0.01      0.02      0.00     0.00
## "rownames"                       0.01      0.02      0.00     0.00
## "sd"                             0.01      0.02      0.00     0.00
## "setDataPart"                    0.01      0.02      0.00     0.00
## "tapply"                         0.01      0.02      0.00     0.00
## "try"                            0.01      0.02      0.00     0.00
## "var"                            0.01      0.02      0.00     0.00
## "warning"                        0.01      0.02      0.00     0.00
## "withOneRestart"                 0.01      0.02      0.00     0.00
## "withRestarts"                   0.01      0.02      0.00     0.00
```

Clearly, code profiling reveals that the most expensive computation is from the R subroutine function `cv.presel()` for covariates pre-selection (> 70\%), which is done, in this example, by calling the internal subroutine `cv.glmnet()` dependent of the `glmnet` R package (see documentation of `PRIMsrc` for details and the Wiki [[reference #3 | 5) Publications]])).

Alternatively, [Hadley Wickham](http://had.co.nz/) wrote the package `lineprof` as a simpler way to visualize profiling data on Windows and most Unix-alike platforms. The command `lineprof::lineprof()` is used to control R code profiling (not including compiled code, though).  

```{r, echo = TRUE}
   # cleaning up memory usage for memory profiling
   gc()
```
```
##           used  (Mb) gc trigger  (Mb) max used  (Mb)
## Ncells 1899856 101.5    3205452 171.2  3205452 171.2
## Vcells 3032436  23.2    4701432  35.9  4701432  35.9
```

```{r, echo = TRUE}
   prof.obj <- lineprof(
      sbh(X = X, y = y, delta = delta,
          B = 1, K = 5, 
          vs = TRUE, cv = TRUE, pv = FALSE,
          vstype = "ppl", vsarg = vsarg, cvarg = cvarg,
          groups = NULL, parallel.rep = FALSE, conf = NULL, 
          probval = 0.5, timeval = NULL,
          verbose = FALSE, seed = seed), 
      interval=0.01)
```

One can also generate an interactive (shiny) GUI explorer for outputing the line profiling using the package `lineprof`. The command `lineprof::shine()` will open a new web page (or if you're using RStudio, a new pane) that shows your source code annotated with information about how long each line took to run:

```{r, echo = TRUE}
   shine(prof.obj)
```
![](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/Computational_Profiling.jpg)

where
+ t: the amount of time spent on that line (in seconds)
+ r: the amount of memory released by that call (in megabytes)
+ a: the amount of memory allocated by that call (in megabytes)
+ d: the number of duplications performed by that call

Or, one can print the line profiling, collapsed to two levels deep: 

```{r, echo = TRUE}
   print(prof.obj, digits = 3, depth = 2)
```
```
## Reducing depth to 2 (from 91)
##
##    time    alloc  release    dups                              ref
## 1  0.02    6.713    0.000       0                     character(0)
## 2  0.16   74.848   66.444   35491 c("sbh", "compiler:::tryCmpfun")
## 3 30.72  184.607  183.295   84177            c("sbh", "cv.presel")
## 4 11.88 4207.409 4174.259 2560906               c("sbh", "cv.box")
## 5  0.06   23.187   65.447   12016         c("sbh", "lapply.array")
## 6  0.01    5.824    0.000    3383           c("sbh", "lapply.mat")
## 7  0.02    5.072    0.000    5462              c("sbh", "cv.pval")
##                        src
## 1                         
## 2 sbh/compiler:::tryCmpfun
## 3 sbh/cv.presel           
## 4 sbh/cv.box              
## 5 sbh/lapply.array        
## 6 sbh/lapply.mat          
## 7 sbh/cv.pval
```


***
## Computational Parallelization

R is single threaded, but with a cluster and/or a computer with multiple cores, one can parallelize the code execution by running several replicated R session simultaneously on more than one core. This is simply done by distributing the tasks to multiple cores on a local or remote machine. Our unique end-user function `sbh()` uses the R package `parallel` to build real and virtual clusters and allow users to create a parallel backend, enabling parallel execution and scaling up with the number of available cores (denoted `C`).

R package `parallel` also allows our R package `PRIMsrc` to include a user-defined choice of type of job communication mechanisms (MPI, SOCKET and PVM) and to implement parallel Random Number Generation (RNG) with seed management, which requires the creation of separate streams of parallel RNG per core, that is done internally by distributing the stream states to the cores (see documentation of `PRIMsrc` for details and examples as well as the Wiki [[reference #2 | 5) Publications]])).

Parallel computing is ideal for embarrassingly parallel tasks such as resampling loops. Computational considerations indicate that the number of replications `B` can easily be parallelized by distributing one (or more) replication by core. In case replications _and_ permutation _p_-values are desired, the use of the cluster is definitely recommended.


***
## Computational Scalability

The easiest way to quantify the performance of an R function on Windows, OSX and most Unix-alike platforms is to use the command `base::system.time()`. Here, we compared computation times of parallel and serial calculations of the main function `sbh()` on various sample size (_n_ = 200, 300, 400, 500) and dimensionality (_p_ = 10, 10<sup>2</sup>, 10<sup>3</sup>, 10<sup>4</sup>) of synthetic datasets (similarly to the one above with varying numbers of replications (`B = 8, 16, 32, 64, 128, 256, 512, 1024`) and numbers of spawned cores (`C = 1, 8, 16, 32, 64, 128`), without computation of permutation _p_-values, keeping the same spefications of the Penalized Partial Likelihood (PPL) parameters for variable pre-selection and of the PRSP parameters.

Spefication of the Penalized Partial Likelihood (PPL) parameters for variable pre-selection:

```{r, echo=TRUE}
   alpha <- 1
   nalpha <- 1
   nlambda <- 100
   vscons <- 0.5

   vsarg <- paste("alpha=", alpha, ",nalpha=", nalpha, ",nlambda=", nlambda, ",vscons=", vscons, sep="")
```

Spefication of the PRSP parameters:

```{r, echo=TRUE}
   alpha <- 0.10
   beta <- 0.05
   minn <- 10
   L <- "NULL"
   peelcriterion <- "lrt"
   cvcriterion <- "cer"

   cvarg <- paste("alpha=", alpha, ",beta=", beta, ",minn=", minn, ",L=", L, ",peelcriterion=\"", peelcriterion, "\",cvcriterion=\"", cvcriterion, "\"", sep="")
```

Specification of the cluster parameters for setting-up a parallel backend on a remote machine, (e.g. a Multinode of multicore per node cluster running LINUX with SLURM scheduler and SOCKET communication). Below, parameter `spec` of the `conf` list is the total number of requested core CPUs, which is specified in each case below.

```{r, echo=TRUE}
   if (require("parallel")) {
      print("'parallel' is attached correctly \n")
   } else {
      stop("'parallel' must be attached first \n")
   }
   conf <- list("spec" = NULL,
                "type" = "SOCKET",
                "homo" = TRUE,
                "verbose" = TRUE,
                "outfile" = NULL)
```

First, we specify the ranges of sample sizes, dimensionalities, replications, and spanned cores:

```{r, echo = TRUE}
   n.vec <- seq(from=100, to=500, by=100)
   p.vec <- 10^c(seq(from=1, to=4, by=1))
   B.vec <- 2^c(seq(from=3, to=10, by=1))
   C.vec <- 2^c(0, 3:7)
```

From the computation times outputs, we get the amount of scalability while keeping balanced loads. Generally, using configuration with larger number of CPU cores does not necessarily result in better parallel computing performance due to threshold effects and computation/memory overhead issues.

Performance/scalability tests:

```{r, echo=TRUE}
   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Varying B in {8, 16, 32, 64, 128, 256, 512, 1024}
   # Constant n = 200
   # Constant p = 10
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   X <- matrix(data=mvrnorm(n=n.vec[2], mu=rep(0, p.vec[1]), Sigma=diag(1, p.vec[1])),
               nrow=n.vec[2], ncol=p, byrow=FALSE,
               dimnames=list(1:n.vec[2], paste("X", 1:p.vec[1], sep="")))

   coe <- rnorm(n=p.vec[1], mean=0, sd=1)                        # coefficients of informative covariates
   eta <- X %*% coe                                              # regression function
   lambda0 <- 1
   lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function

   tt <- rexp(n=n.vec[2], rate=lambda)                           # true (uncensored) failure/event times
   tc <- runif(n=n.vec[2], min=0, max=2)                         # true (censored) failure/event times
   y <- pmin(tt, tc)                                             # observed failure/event times
   delta <- 1 * (tt <= tc)                                       # observed failure/event indicator

   #=====================================================
   # Without parallelization
   # With variable screening
   #=====================================================
   # C = 1
   comp.B1 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B1[i] <- system.time(
         sbh(X = X, y = y, delta = delta, B = B.vec[i], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = FALSE, conf = NULL, verbose = FALSE, seed = seed)
         )[3]
   }
   #=====================================================
   # With parallelization
   # With variable screening
   #=====================================================
   # C = 8
   conf$spec <- 8
   comp.B8 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B8[i] <- system.time(
         sbh(X = X, y = y, delta = delta, B = B.vec[i], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype="combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 16
   conf$spec <- 16
   comp.B16 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B16[i] <- system.time(
         sbh(X = X, y = y, delta = delta, B = B.vec[i], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype="combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 32
   conf$spec <- 32
   comp.B32 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B32[i] <- system.time(
         sbh(X = X, y = y, delta = delta, B = B.vec[i], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype="combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 64
   conf$spec <- 64
   comp.B64 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B64[i] <- system.time(
         sbh(X = X, y = y, delta = delta, B = B.vec[i], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype="combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 128
   conf$spec <- 128
   comp.B128 <- numeric(length(B.vec))
   for (i in 1 : length(B.vec)) {
      cat("i:", i, "\n")
      comp.B128[i] <- system.time(
         sbh(X = X, y = y, delta = delta, B = B.vec[i], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype="combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }

   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Varying n in {100, 200, 300, 400, 500}
   # Constant p = 10
   # Constant B = 32
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   X <- vector(mode="list", length=length(n.vec))
   y <- vector(mode="list", length=length(n.vec))
   delta <- vector(mode="list", length=length(n.vec))
   
   for (i in 1 : length(n.vec)) {
     X[[i]] <- matrix(data=mvrnorm(n=n.vec[i]*p.vec[1], mu=rep(0, p.vec[1]), Sigma=diag(1, p.vec[1])),
                      nrow=n.vec[i], ncol=p.vec[1], byrow=FALSE,
                      dimnames=list(1:n.vec[i], paste("X", 1:p.vec[1], sep="")))
     
     coe <- rnorm(n=p.vec[1], mean=0, sd=1)                        # coefficients of informative covariates
     eta <- X %*% coe                                              # regression function
     lambda0 <- 1
     lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function
     
     tt <- rexp(n=n.vec[i], rate=lambda)                           # true (uncensored) failure/event times
     tc <- runif(n=n.vec[i], min=0, max=2)                         # true (censored) failure/event times
     y[[i]] <- pmin(tt, tc)                                        # observed failure/event times
     delta[[i]] <- 1 * (tt <= tc)                                  # observed failure/event indicator
   }

   #=====================================================
   # Without parallelization
   # With variable screening
   #=====================================================
   # C = 1
   comp.N1 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N1[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = FALSE, conf = NULL, verbose = FALSE, seed = seed)
         )[3]
   }
   #=====================================================
   # With parallelization
   # With variable screening
   #=====================================================
   # C = 8
   conf$spec <- 8
   comp.N8 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N8[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 16
   conf$spec <- 16
   comp.N16 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N16[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 32
   conf$spec <- 32
   comp.N32 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N32[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 64
   conf$spec <- 64
   comp.N64 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
      comp.N64[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 128
   conf$spec <- 128
   comp.N128 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
   }

   #==========================================================================================
   # Modeling survival response with synthetic dataset
   # Constant n = 200
   # Varying p in {10, 100, 1000, 10000}
   # Constant B = 32
   #==========================================================================================
   seed <- 12345
   set.seed(seed)

   X <- vector(mode="list", length=length(p.vec))
   y <- vector(mode="list", length=length(p.vec))
   delta <- vector(mode="list", length=length(p.vec))
   
   for (i in 1 : length(p.vec)) {
     X[[i]] <- matrix(data=mvrnorm(n=n.vec[2]*p.vec[i], mu=rep(0, p.vec[i]), Sigma=diag(1, p.vec[i])),
                      nrow=n.vec[2], ncol=p.vec[i], byrow=FALSE,
                      dimnames=list(1:n.vec[2], paste("X", 1:p.vec[i], sep="")))
     
     coe <- rnorm(n=p.vec[i], mean=0, sd=1)                        # coefficients of informative covariates
     eta <- X %*% coe                                              # regression function
     lambda0 <- 1
     lambda <- lambda0 * exp(eta - mean(eta))                      # hazards function
     
     tt <- rexp(n=n.vec[2], rate=lambda)                           # true (uncensored) failure/event times
     tc <- runif(n=n.vec[2], min=0, max=2)                         # true (censored) failure/event times
     y[[i]] <- pmin(tt, tc)                                        # observed failure/event times
     delta[[i]] <- 1 * (tt <= tc)                                  # observed failure/event indicator
   }
   
   #=====================================================
   # Without parallelization
   # With variable screening
   #=====================================================
   # C = 1
   comp.P1T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P1T[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = FALSE, conf = NULL, verbose = FALSE, seed = seed)
         )[3]
   }
   #=====================================================
   # With parallelization
   # With variable screening
   #=====================================================
   # C = 8
   conf$spec <- 8
   comp.P8T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P8T[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 16
   conf$spec <- 16
   comp.P16T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P16T[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 32
   conf$spec <- 32
   comp.P32T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P32T[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 64
   conf$spec <- 64
   comp.P64T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P64T[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 128
   conf$spec <- 128
   comp.P128T <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P128T[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   #=====================================================
   # Without parallelization
   # Without variable screening
   #=====================================================
   # C = 1
   comp.P1F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P1F[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = FALSE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = FALSE, conf = NULL, verbose = FALSE, seed = seed)
      )[3]
   }
   #=====================================================
   # With parallelization
   # Without variable screening
   #=====================================================
   # C = 8
   conf$spec <- 8
   comp.P8F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P8F[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = FALSE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 16
   conf$spec <- 16
   comp.P16F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P16F[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = FALSE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 32
   conf$spec <- 32
   comp.P32F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P32F[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = FALSE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 64
   conf$spec <- 64
   comp.P64F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P64F[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = FALSE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 128
   conf$spec <- 128
   comp.P128F <- numeric(length(p.vec))
   for (i in 1 : length(p.vec)) {
      cat("i:", i, "\n")
      comp.P128F[i] <- system.time(
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = FALSE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, groups = NULL, probval = 0.5, timeval = NULL,
             parallel.rep = TRUE, conf = conf, verbose = FALSE, seed = seed)
         )[3]
   }
```

The following code will generate a series of three plots on the standard output (screen) of the total computation time plotted as function of: (i) the number of replications _B_, for fixed sample size _n_ = 200 and dimensionality _p_ = 10 (left), or (ii) the sample size _n_ for fixed replications _B_ = 32 and dimensionality _p_ = 10 (center), or the dimensionality _p_ for fixed sample size _n_ = 200 and replications _B_ = 32 (right), for various configuration of cluster size (number _C_ of spawned cores). Here, "vs" stands for variable selection. All axes are on a log scale.

```{r, echo=TRUE}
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
          legend=c("serial (C=1)", "multicore (C=8)", 
                   "cluster (C=16)", "cluster (C=32)", 
                   "cluster (C=64)", "cluster (C=128)"),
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

![](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/Computational_Scalability.jpg)  

A threshold effect is encountered as an effect of distributing processes (parallelization of a number of tasks) relatively to the number of cores. See the observed scaling threshold due to the requested number `B` of replications relative to the number `C` of spawned cores in the above figure (left). Here, with the parallelization done on the number of replications `B` and for a given number of sample _n_ and covariates _p_, the total elapsed time is divided proportionally to the number of spawned CPU cores (`C`). However, once the number of spawned cores `C` exceeds the number of replications (one per core), adding more cores will not reduce the computation time any further. For instance, given a large number of spawned cores `C = 128` and a number of replications `B = 64`, that is, less than the number of spawned cores `C`, one sees that the computation time decreases from `C = 1` to `C = 64`, but not any further from `C = 64 to `C = 128`.

Overhead issues generally arise when the individual task to parallelize does not take a significant amount of time and memory (RAM) in the first place. With individual tasks requiring little computation and memory, the overhead of: (i) scheduling and distributing the tasks to processing units, (ii) communicating between processes, and (iii) gathering and returning the results, can be greater than the time to execute the tasks in a serial manner. This is illustrated in the scalability performance plots of the above figure: given a fixed number of replications (e.g. `B = 32`), scaling up from `C = 32` to `C = 64` or even `C = 128` degrades performance gains if the individual task size is relatively small, e.g. _n_ = 100 and _p_ = 10 (above figure, center), or e.g. _n_ = 200 and _p_ = 10-100 (above figure, right).

Dimension reduction by variable selection significantly improves the computation time: compare for instance the solid versus dashed lines of the same color in the above figure (right). But the implemented variable selection procedure seems to plateau at _p_ &#126; 100 selected variables.
