Here is the place to put case studies illustrating some possible applications of the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package. Below, we show some benchmarking of computational performance. Other ideas of case studies (in synthetic or real-world data) include, but are not limited to: (i) Mode(s) Hunting, (ii) Local/Global Extremum(a) Finding, (iii) Subgroup(s) Identification, (iv) Outlier(s) Detection.

In this computational performance benchmarking case study, we focused on Computational Complexity, Code Profiling, Computational Parallelization and Computational Scalability. Codes and results shown below are those used and produced by the main function `sbh()` of the package `PRIMsrc` to carry out a Survival Bump Hunting (SBH) search in a synthetic dataset. We simulated the data with _n_ observations in a _p_ dimensional space from an exponential survival model where hazards are proportional to covariates main effects as detailed in the Wiki [[Examples | 4) Examples]].


***
## Computational Complexity Considerations

The "Patient Recursive Survival Peeling" (PRSP) algorithm, being based on PRIM, is by design a less "greedy" recursive (peeling) algorithm as compared to a similar recursive (partitioning) algorithm as CART. The reason is that, in CART, the data reduces at an exponential rate as the space undergo partitioning (typically by binary splits) as opposed to a more patient rate in decision boxes (typically by a controlled quantile). In this sense, bump hunting by recursive peeling may be a more efficient way to learn from the data.

For computational complexity details, see the Wiki [[reference #2 | 5) Publications]]. 


***
## Code Profiling

First, load the package `PRIMsrc` with two additional packages `lineprof` and `shiny` for code profiling:  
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
Constant _n_ = 300
Constant _p_ = 100
Constant `B = 1`

#### Data

```{r, echo = TRUE}
   seed <- 12345
   set.seed(seed)

   n <- 300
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

The command `utils::Rprof()` is used to control R code profiling (including compiled code) on Windows, OSX and most Unix-alike platforms. Below are code profiling results using `utils::Rprof()`.

```{r, echo = TRUE}
   # cleaning up memory usage for memory profiling
   gc()
```
```
##           used (Mb) gc trigger  (Mb) max used  (Mb)
## Ncells 1814628   97    3205452 171.2  2637877 140.9
## Vcells 2881140   22    4701432  35.9  3923317  30.0
```

```{r, echo = TRUE}
   Rprof(filename=paste(getwd(),"/Rprof.out",sep=""), append=F, interval=0.01)
   sbh(X = X, y = y, delta = delta,
       B = 1, K = 5, 
       vs = TRUE, cv = TRUE, 
       cvtype = "combined", vstype = "ppl", 
       vsarg = vsarg, cvarg = cvarg,
       parallel = FALSE, conf = NULL, 
       probval = 0.5, timeval = NULL,
       verbose = FALSE, seed = seed)
   Rprof(NULL)
   Rprof <- summaryRprof(filename=paste(getwd(), "/Rprof.out", sep=""))$by.total
   file.remove(paste(getwd(), "/Rprof.out", sep=""))
```

Results are broken down by total CPU times of internal subroutines, including R and compiled codes, ordered by (self.time) decreasing CPU times:

```
##                           total.time total.pct self.time self.pct
## ".Fortran"                     67.61     74.72     67.61    74.72
## "as.character"                  3.94      4.35      3.94     4.35
## "unique"                        1.70      1.88      0.61     0.67
## "model.response"                0.89      0.98      0.59     0.65
## "match.arg"                     1.72      1.90      0.57     0.63
## "model.extract"                 1.60      1.77      0.57     0.63
## "order"                         2.26      2.50      0.55     0.61
## "eval"                         90.47     99.98      0.51     0.56
## "unique.default"                0.86      0.95      0.51     0.56
## "NextMethod"                    0.50      0.55      0.50     0.55
## "factor"                        5.85      6.46      0.47     0.52
## "model.frame.default"           4.13      4.56      0.37     0.41
## "length"                        0.35      0.39      0.35     0.39
## "strata"                        5.38      5.95      0.30     0.33
## "survival::survdiff"           17.52     19.36      0.28     0.31
## "lapply"                        1.26      1.39      0.28     0.31
## "attr.all.equal"                1.10      1.22      0.27     0.30
## "[.data.frame"                  0.86      0.95      0.26     0.29
## "survival::Surv"                0.57      0.63      0.26     0.29
## "[.Surv"                        0.71      0.78      0.25     0.28
## "c"                             0.24      0.27      0.24     0.27
## "%in%"                          0.49      0.54      0.23     0.25
## "levels"                        0.26      0.29      0.23     0.25
## ".External"                     0.23      0.25      0.23     0.25
## "FUN"                           2.16      2.39      0.22     0.24
## "apply"                         1.42      1.57      0.22     0.24
## "table"                         0.61      0.67      0.21     0.23
## "ifelse"                        0.21      0.23      0.21     0.23
## "na.omit"                       1.30      1.44      0.20     0.22
## "sort.int"                      1.15      1.27      0.20     0.22
## "formals"                       0.42      0.46      0.20     0.22
## "as.list"                       0.24      0.27      0.20     0.22
## "paste"                         1.14      1.26      0.19     0.21
## "deparse"                       0.58      0.64      0.19     0.21
## "prsp"                         21.93     24.23      0.18     0.20
## "unlist"                        0.45      0.50      0.18     0.20
## "dim"                           0.30      0.33      0.18     0.20
## "survdiff.fit"                  4.54      5.02      0.17     0.19
## "sys.function"                  0.31      0.34      0.17     0.19
## "is.factor"                     0.17      0.19      0.17     0.19
## "all.equal"                     1.99      2.20      0.16     0.18
## "vapply"                        0.57      0.63      0.16     0.18
## "getExportedValue"              0.30      0.33      0.16     0.18
## "mean"                          0.20      0.22      0.16     0.18
## "stats::model.frame"            4.28      4.73      0.15     0.17
## "sort"                          1.56      1.72      0.15     0.17
## "is.na"                         0.23      0.25      0.15     0.17
## "sys.parent"                    0.15      0.17      0.15     0.17
## ".deparseOpts"                  0.28      0.31      0.13     0.14
## "anyDuplicated"                 0.18      0.20      0.13     0.14
## "paste0"                        0.51      0.56      0.12     0.13
## "mode"                          0.48      0.53      0.12     0.13
## "as.single"                     0.26      0.29      0.12     0.13
## "pmax"                          0.25      0.28      0.12     0.13
## "all.equal.numeric"             1.83      2.02      0.11     0.12
## "sort.list"                     0.90      0.99      0.11     0.12
## "sys.call"                      0.12      0.13      0.11     0.12
## "any"                           0.11      0.12      0.11     0.12
## "sapply"                        1.47      1.62      0.10     0.11
## "quantile.default"              0.88      0.97      0.10     0.11
## "[[.data.frame"                 0.30      0.33      0.10     0.11
## "match.call"                    0.28      0.31      0.10     0.11
## "prettyNum"                     0.12      0.13      0.10     0.11
## "diff.default"                  0.10      0.11      0.10     0.11
## "is.matrix"                     0.10      0.11      0.10     0.11
## "format.default"                0.31      0.34      0.09     0.10
## "coxnet.deviance"               0.21      0.23      0.09     0.10
## "diff"                          0.19      0.21      0.09     0.10
## "pmatch"                        0.12      0.13      0.09     0.10
## "structure"                     0.12      0.13      0.09     0.10
## "attr"                          0.09      0.10      0.09     0.10
## "formatC"                       0.37      0.41      0.08     0.09
## "solve"                         0.14      0.15      0.08     0.09
## "match.fun"                     0.13      0.14      0.08     0.09
## "names"                         0.08      0.09      0.08     0.09
## "["                             1.49      1.65      0.07     0.08
## ".External2"                    1.37      1.51      0.07     0.08
## "format"                        0.38      0.42      0.07     0.08
## "terms.formula"                 0.30      0.33      0.07     0.08
## "$"                             0.07      0.08      0.07     0.08
## "as.numeric"                    0.07      0.08      0.07     0.08
## "dimnames"                      0.07      0.08      0.07     0.08
## "matrix"                        0.07      0.08      0.07     0.08
## "sum"                           0.07      0.08      0.07     0.08
## "simplify2array"                0.37      0.41      0.06     0.07
## "stopifnot"                     0.14      0.15      0.06     0.07
## "<Anonymous>"                   0.10      0.11      0.06     0.07
## "=="                            0.06      0.07      0.06     0.07
## "isNamespace"                   0.06      0.07      0.06     0.07
## "all.equal.list"                0.44      0.49      0.05     0.06
## "terms"                         0.35      0.39      0.05     0.06
## "nrow"                          0.24      0.27      0.05     0.06
## "all.equal.character"           0.15      0.17      0.05     0.06
## "makepredictcall.default"       0.15      0.17      0.05     0.06
## "dim.data.frame"                0.12      0.13      0.05     0.06
## "data.class"                    0.08      0.09      0.05     0.06
## "t"                             0.08      0.09      0.05     0.06
## "all"                           0.05      0.06      0.05     0.06
## "anyDuplicated.default"         0.05      0.06      0.05     0.06
## "as.integer"                    0.05      0.06      0.05     0.06
## "getOption"                     0.05      0.06      0.05     0.06
## "is.function"                   0.05      0.06      0.05     0.06
## "is.numeric"                    0.05      0.06      0.05     0.06
## "cv.comb.box"                  22.25     24.59      0.04     0.04
## "updatecut"                     3.50      3.87      0.04     0.04
## "na.omit.data.frame"            1.10      1.22      0.04     0.04
## "[["                            0.34      0.38      0.04     0.04
## "makepredictcall"               0.19      0.21      0.04     0.04
## "as.matrix"                     0.12      0.13      0.04     0.04
## "findCenvVar"                   0.09      0.10      0.04     0.04
## "force"                         0.08      0.09      0.04     0.04
## "is.data.frame"                 0.08      0.09      0.04     0.04
## "dimnames<-"                    0.04      0.04      0.04     0.04
## "double"                        0.04      0.04      0.04     0.04
## "is.ordered"                    0.04      0.04      0.04     0.04
## "parent.frame"                  0.04      0.04      0.04     0.04
## "unclass"                       0.04      0.04      0.04     0.04
## "::"                            0.34      0.38      0.03     0.03
## "as.vector"                     0.14      0.15      0.03     0.03
## "logical"                       0.11      0.12      0.03     0.03
## "asNamespace"                   0.10      0.11      0.03     0.03
## "ncol"                          0.10      0.11      0.03     0.03
## "exists"                        0.04      0.04      0.03     0.03
## ".C"                            0.03      0.03      0.03     0.03
## ".getNamespaceInfo"             0.03      0.03      0.03     0.03
## ".row_names_info"               0.03      0.03      0.03     0.03
## "as.list.default"               0.03      0.03      0.03     0.03
## "lengths"                       0.03      0.03      0.03     0.03
## "t.default"                     0.03      0.03      0.03     0.03
## "as.factor"                     2.34      2.59      0.02     0.02
## "sort.default"                  1.17      1.29      0.02     0.02
## "as.single.default"             0.14      0.15      0.02     0.02
## "list.names"                    0.12      0.13      0.02     0.02
## "rowSums"                       0.08      0.09      0.02     0.02
## "is"                            0.06      0.07      0.02     0.02
## "solve.default"                 0.06      0.07      0.02     0.02
## "array"                         0.02      0.02      0.02     0.02
## "attributes"                    0.02      0.02      0.02     0.02
## "cb$putcode"                    0.02      0.02      0.02     0.02
## "cbind"                         0.02      0.02      0.02     0.02
## "grep"                          0.02      0.02      0.02     0.02
## "is.list"                       0.02      0.02      0.02     0.02
## "strsplit"                      0.02      0.02      0.02     0.02
## "cv.ppl"                       68.08     75.23      0.01     0.01
## "isTRUE"                        2.00      2.21      0.01     0.01
## "all.equal.default"             0.11      0.12      0.01     0.01
## "is.na.Surv"                    0.11      0.12      0.01     0.01
## "all.equal.raw"                 0.10      0.11      0.01     0.01
## "cb$putconst"                   0.10      0.11      0.01     0.01
## "getInlineInfo"                 0.08      0.09      0.01     0.01
## "nlevels"                       0.08      0.09      0.01     0.01
## "cmpSym"                        0.07      0.08      0.01     0.01
## "is.empty"                      0.07      0.08      0.01     0.01
## ".nextMethod"                   0.06      0.07      0.01     0.01
## "constantFold"                  0.04      0.04      0.01     0.01
## "mean.default"                  0.04      0.04      0.01     0.01
## "levels.default"                0.03      0.03      0.01     0.01
## "addCenvFrame"                  0.02      0.02      0.01     0.01
## "model.matrix"                  0.02      0.02      0.01     0.01
## "NROW"                          0.02      0.02      0.01     0.01
## "var"                           0.02      0.02      0.01     0.01
## "!"                             0.01      0.01      0.01     0.01
## "$<-"                           0.01      0.01      0.01     0.01
## ".getClassesFromCache"          0.01      0.01      0.01     0.01
## ".identC"                       0.01      0.01      0.01     0.01
## ".requirePackage"               0.01      0.01      0.01     0.01
## ".subset2"                      0.01      0.01      0.01     0.01
## "<"                             0.01      0.01      0.01     0.01
## "addCenvVars"                   0.01      0.01      0.01     0.01
## "anyNA"                         0.01      0.01      0.01     0.01
## "aperm.default"                 0.01      0.01      0.01     0.01
## "as.environment"                0.01      0.01      0.01     0.01
## "as.formula"                    0.01      0.01      0.01     0.01
## "as.list.data.frame"            0.01      0.01      0.01     0.01
## "as.logical"                    0.01      0.01      0.01     0.01
## "as.matrix.default"             0.01      0.01      0.01     0.01
## "body"                          0.01      0.01      0.01     0.01
## "btree"                         0.01      0.01      0.01     0.01
## "cb$makelabel"                  0.01      0.01      0.01     0.01
## "cb$restorecurloc"              0.01      0.01      0.01     0.01
## "cb$setcurexpr"                 0.01      0.01      0.01     0.01
## "character"                     0.01      0.01      0.01     0.01
## "environment"                   0.01      0.01      0.01     0.01
## "findLocVar"                    0.01      0.01      0.01     0.01
## "get0"                          0.01      0.01      0.01     0.01
## "getNamespace"                  0.01      0.01      0.01     0.01
## "is.atomic"                     0.01      0.01      0.01     0.01
## "is.call"                       0.01      0.01      0.01     0.01
## "is.expression"                 0.01      0.01      0.01     0.01
## "is.pairlist"                   0.01      0.01      0.01     0.01
## "lambda.interp"                 0.01      0.01      0.01     0.01
## "lazyLoadDBfetch"               0.01      0.01      0.01     0.01
## "list"                          0.01      0.01      0.01     0.01
## "log10"                         0.01      0.01      0.01     0.01
## "make.argContext"               0.01      0.01      0.01     0.01
## "mayCallBrowserList"            0.01      0.01      0.01     0.01
## "min"                           0.01      0.01      0.01     0.01
## "nargs"                         0.01      0.01      0.01     0.01
## "new.env"                       0.01      0.01      0.01     0.01
## "oldClass"                      0.01      0.01      0.01     0.01
## "prod"                          0.01      0.01      0.01     0.01
## "stdin"                         0.01      0.01      0.01     0.01
## "subCsp_cols"                   0.01      0.01      0.01     0.01
## "which"                         0.01      0.01      0.01     0.01
## "block_exec"                   90.49    100.00      0.00     0.00
## "call_block"                   90.49    100.00      0.00     0.00
## "evaluate"                     90.49    100.00      0.00     0.00
## "evaluate_call"                90.49    100.00      0.00     0.00
## "in_dir"                       90.49    100.00      0.00     0.00
## "knitr::knit"                  90.49    100.00      0.00     0.00
## "process_file"                 90.49    100.00      0.00     0.00
## "process_group"                90.49    100.00      0.00     0.00
## "process_group.block"          90.49    100.00      0.00     0.00
## "rmarkdown::render"            90.49    100.00      0.00     0.00
## "withCallingHandlers"          90.49    100.00      0.00     0.00
## "handle"                       90.48     99.99      0.00     0.00
## "withVisible"                  90.48     99.99      0.00     0.00
## "sbh"                          90.47     99.98      0.00     0.00
## "timing_fn"                    90.47     99.98      0.00     0.00
## "cv.presel"                    68.08     75.23      0.00     0.00
## "cv.type.presel"               68.08     75.23      0.00     0.00
## "coxnet"                       67.60     74.70      0.00     0.00
## "glmnet::cv.glmnet"            64.34     71.10      0.00     0.00
## "glmnet"                       63.95     70.67      0.00     0.00
## "cv.box"                       22.25     24.59      0.00     0.00
## "cv.type.box"                  22.25     24.59      0.00     0.00
## "cv.comb.peel"                 21.94     24.25      0.00     0.00
## "glmnet::glmnet"                3.70      4.09      0.00     0.00
## "format_perc"                   0.41      0.45      0.00     0.00
## "cmpfun"                        0.37      0.41      0.00     0.00
## "compiler:::tryCmpfun"          0.37      0.41      0.00     0.00
## "doTryCatch"                    0.37      0.41      0.00     0.00
## "tryCatch"                      0.37      0.41      0.00     0.00
## "tryCatchList"                  0.37      0.41      0.00     0.00
## "tryCatchOne"                   0.37      0.41      0.00     0.00
## "cv.coxnet"                     0.32      0.35      0.00     0.00
## "do.call"                       0.32      0.35      0.00     0.00
## "genCode"                       0.28      0.31      0.00     0.00
## "cmp"                           0.27      0.30      0.00     0.00
## "cmpCall"                       0.27      0.30      0.00     0.00
## "h"                             0.27      0.30      0.00     0.00
## "tryInline"                     0.27      0.30      0.00     0.00
## "cmpSymbolAssign"               0.17      0.19      0.00     0.00
## "predict"                       0.13      0.14      0.00     0.00
## "predict.coxnet"                0.13      0.14      0.00     0.00
## "lapply.array"                  0.12      0.13      0.00     0.00
## "cmpCallArgs"                   0.10      0.11      0.00     0.00
## "cmpCallSymFun"                 0.10      0.11      0.00     0.00
## "funEnv"                        0.10      0.11      0.00     0.00
## "make.functionContext"          0.10      0.11      0.00     0.00
## "callNextMethod"                0.08      0.09      0.00     0.00
## "initialize"                    0.08      0.09      0.00     0.00
## "new"                           0.08      0.09      0.00     0.00
## "findLocalsList"                0.07      0.08      0.00     0.00
## "findLocalsList1"               0.07      0.08      0.00     0.00
## "list2array"                    0.07      0.08      0.00     0.00
## "survfit.formula"               0.07      0.08      0.00     0.00
## "survival::survfit"             0.07      0.08      0.00     0.00
## "cmpBuiltinArgs"                0.06      0.07      0.00     0.00
## "cmpSubsetDispatch"             0.06      0.07      0.00     0.00
## "survfitKM"                     0.06      0.07      0.00     0.00
## "survival::coxph"               0.06      0.07      0.00     0.00
## "cmpForBody"                    0.05      0.06      0.00     0.00
## "Diagonal"                      0.05      0.06      0.00     0.00
## "getcoef"                       0.05      0.06      0.00     0.00
## "anyStrings"                    0.04      0.04      0.00     0.00
## "as"                            0.04      0.04      0.00     0.00
## "cmpPrim2"                      0.04      0.04      0.00     0.00
## "cmpWhileBody"                  0.04      0.04      0.00     0.00
## "rownames"                      0.04      0.04      0.00     0.00
## "tapply"                        0.04      0.04      0.00     0.00
## "validityMethod"                0.04      0.04      0.00     0.00
## "validObject"                   0.04      0.04      0.00     0.00
## "constantFoldCall"              0.03      0.03      0.00     0.00
## "cv.folds"                      0.03      0.03      0.00     0.00
## "findVar"                       0.03      0.03      0.00     0.00
## "getFoldFun"                    0.03      0.03      0.00     0.00
## "isBaseVar"                     0.03      0.03      0.00     0.00
## "nonzeroCoef"                   0.03      0.03      0.00     0.00
## ".asCoerceMethod"               0.02      0.02      0.00     0.00
## ">"                             0.02      0.02      0.00     0.00
## "cmpComplexAssign"              0.02      0.02      0.00     0.00
## "coef"                          0.02      0.02      0.00     0.00
## "coef.glmnet"                   0.02      0.02      0.00     0.00
## "drop0"                         0.02      0.02      0.00     0.00
## "extends"                       0.02      0.02      0.00     0.00
## "fitter"                        0.02      0.02      0.00     0.00
## "is.ddsym"                      0.02      0.02      0.00     0.00
## "loadMethod"                    0.02      0.02      0.00     0.00
## "sd"                            0.02      0.02      0.00     0.00
## ".Arith.Csparse"                0.01      0.01      0.00     0.00
## ".classEnv"                     0.01      0.01      0.00     0.00
## ".findInheritedMethods"         0.01      0.01      0.00     0.00
## ".findMethodInTable"            0.01      0.01      0.00     0.00
## ".getBestMethods"               0.01      0.01      0.00     0.00
## ".getXlevels"                   0.01      0.01      0.00     0.00
## ".quickCoerceSelect"            0.01      0.01      0.00     0.00
## "+"                             0.01      0.01      0.00     0.00
## "aperm"                         0.01      0.01      0.00     0.00
## "cbindlist"                     0.01      0.01      0.00     0.00
## "cmpConst"                      0.01      0.01      0.00     0.00
## "cmpDispatch"                   0.01      0.01      0.00     0.00
## "cmpPrim1"                      0.01      0.01      0.00     0.00
## "dev.cur"                       0.01      0.01      0.00     0.00
## "docount"                       0.01      0.01      0.00     0.00
## "findHomeNS"                    0.01      0.01      0.00     0.00
## "fun"                           0.01      0.01      0.00     0.00
## "get"                           0.01      0.01      0.00     0.00
## "getClassDef"                   0.01      0.01      0.00     0.00
## "getInlineHandler"              0.01      0.01      0.00     0.00
## "handle_output"                 0.01      0.01      0.00     0.00
## "Hmisc::rcorr.cens"             0.01      0.01      0.00     0.00
## "knit_print"                    0.01      0.01      0.00     0.00
## "make.codeBuf"                  0.01      0.01      0.00     0.00
## "mayCallBrowser"                0.01      0.01      0.00     0.00
## "model.matrix.default"          0.01      0.01      0.00     0.00
## "need_screenshot"               0.01      0.01      0.00     0.00
## "non0ind"                       0.01      0.01      0.00     0.00
## "nsName"                        0.01      0.01      0.00     0.00
## "parse"                         0.01      0.01      0.00     0.00
## "survConcordance.fit"           0.01      0.01      0.00     0.00
## "utils::removeSource"           0.01      0.01      0.00     0.00
## "value_fun"                     0.01      0.01      0.00     0.00
```

Clearly, code profiling reveals that the most expensive computation is from the R subroutine function `cv.presel()` for covariates pre-selection (> 70\%), which is done, in this example, by calling the internal subroutine `cv.glmnet()` dependent of the `glmnet` R package (see documentation of `PRIMsrc` for details and the Wiki [[reference #3 | 5) Publications]])).

Alternatively, [Hadley Wickham](http://had.co.nz/) wrote the package `lineprof` as a simpler way to visualize profiling data on Windows and most Unix-alike platforms. The command `lineprof::lineprof()` is used to control R code profiling (not including compiled code, though).  

```{r, echo = TRUE}
   # cleaning up memory usage for memory profiling
   gc()
```
```
##           used  (Mb) gc trigger  (Mb) max used  (Mb)
## Ncells 1890950 101.0    3205452 171.2  3205452 171.2
## Vcells 3026277  23.1    5721718  43.7  5721718  43.7
```

```{r, echo = TRUE}
   prof.obj <- lineprof(
      sbh(X = X, y = y, delta = delta,
          B = 1, K = 5, 
          vs = TRUE, cv = TRUE,
          vstype = "ppl", vsarg = vsarg, cvarg = cvarg,
          parallel = FALSE, conf = NULL, 
          probval = 0.5, timeval = NULL,
          verbose = FALSE, seed = seed), 
      interval=0.01)
```

One can also generate an interactive (shiny) GUI explorer for outputing the line profiling using the package `lineprof`. The command `lineprof::shine()` will open a new web page (or if you're using RStudio, a new pane) that shows your source code annotated with information about how long each line took to run:

```{r, echo = TRUE}
   shine(prof.obj)
```
![](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/Computational_Profiling.png)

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
## 1  0.01    6.503    0.000       0                     character(0)
## 2  0.14   67.444   65.134   34539 c("sbh", "compiler:::tryCmpfun")
## 3 69.20  188.094  183.722   84807            c("sbh", "cv.presel")
## 4  0.01    5.726    0.000    1684                            "sbh"
## 5 22.88 6920.496 6900.267 4268503               c("sbh", "cv.box")
## 6  0.10   37.973   35.173   16044         c("sbh", "lapply.array")
## 7  0.01    4.398    0.000    4660                  c("sbh", "[<-")
## 8  0.01    5.504    0.000    2455           c("sbh", "lapply.mat")
## 9  0.02    5.051    0.000    5227              c("sbh", "cv.pval")
##                        src
## 1                         
## 2 sbh/compiler:::tryCmpfun
## 3 sbh/cv.presel           
## 4 sbh                     
## 5 sbh/cv.box              
## 6 sbh/lapply.array        
## 7 sbh/[<-                 
## 8 sbh/lapply.mat          
## 9 sbh/cv.pval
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=FALSE, conf=NULL, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=FALSE, conf=NULL, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
         )[3]
   }
   # C = 128
   conf$spec <- 128
   comp.N128 <- numeric(length(n.vec))
   for (i in 1 : length(n.vec)) {
      cat("i:", i, "\n")
         sbh(X = X[[i]], y = y[[i]], delta = delta[[i]], B = B.vec[3], K = 5, 
             vs = TRUE, cv = TRUE, pv = FALSE, cvtype = "combined", vstype = "ppl", 
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=FALSE, conf=NULL, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=FALSE, conf=NULL, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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
             vsarg = vsarg, cvarg = cvarg, probval = 0.5, timeval = NULL,
             parallel=TRUE, conf=conf, verbose = FALSE, seed = seed)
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

![](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/Computational_Scalability.png)  

A threshold effect is encountered as an effect of distributing processes (parallelization of a number of tasks) relatively to the number of cores. See the observed scaling threshold due to the requested number `B` of replications relative to the number `C` of spawned cores in the above figure (left). Here, with the parallelization done on the number of replications `B` and for a given number of sample _n_ and covariates _p_, the total elapsed time is divided proportionally to the number of spawned CPU cores (`C`). However, once the number of spawned cores `C` exceeds the number of replications (one per core), adding more cores will not reduce the computation time any further. For instance, given a large number of spawned cores `C = 128` and a number of replications `B = 64`, that is, less than the number of spawned cores `C`, one sees that the computation time decreases from `C = 1` to `C = 64`, but not any further from `C = 64 to `C = 128`.

Overhead issues generally arise when the individual task to parallelize does not take a significant amount of time and memory (RAM) in the first place. With individual tasks requiring little computation and memory, the overhead of: (i) scheduling and distributing the tasks to processing units, (ii) communicating between processes, and (iii) gathering and returning the results, can be greater than the time to execute the tasks in a serial manner. This is illustrated in the scalability performance plots of the above figure: given a fixed number of replications (e.g. `B = 32`), scaling up from `C = 32` to `C = 64` or even `C = 128` degrades performance gains if the individual task size is relatively small, e.g. _n_ = 100 and _p_ = 10 (above figure, center), or e.g. _n_ = 200 and _p_ = 10-100 (above figure, right).

Dimension reduction by variable selection significantly improves the computation time: compare for instance the solid versus dashed lines of the same color in the above figure (right). But the implemented variable selection procedure seems to plateau at _p_ &#126; 100 selected variables.