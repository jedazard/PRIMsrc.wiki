Below are two examples of codes and results used and produced by `PRIMsrc` while carrying out a Survival Bump Hunting (SBH) search in a synthetic and real-world datasets.  
  
First, attach the package `PRIMsrc` with its dependencies:  

```{r, echo=TRUE}
   #===================================================
   # Attaching the library and its dependencies
   #===================================================
   library("PRIMsrc")
```


***
## A simplistic example

Illustration of the Survival Bump Hunting (SBH) search in a synthetic dataset, described in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Synthetic.1`]()**.

#### Data

In this demo example, we simulate a dataset with _n_ = 250 observations in a _p_ = 3 dimensional space. Here, realizations of true survival times, denoted by _t_ = (_t_<sub>_1_</sub>,_t_<sub>_2_</sub>,...,_t_<sub>_n_</sub>)<sup>_T_</sup>, are generated from the exponential survival model: _T_ &#126; Exp(_&lambda;_), where each individual rate _&lambda;_<sub>_i_</sub> can be directly estimated, conditionally on covariates **x<sub>_i_</sub>** = (**x**<sub>_i1_</sub>, **x**<sub>_i2_</sub>, . , **x**<sub>_ip_</sub>)<sup>_T_</sup>, from an exponential regression function, so that hazards will be proportional to covariates main effects:

_t_<sub>_i_</sub> &#126; Exp(_&lambda;_<sub>_i_</sub>),   for _i_ = 1,...,_n_

where _&lambda;_<sub>_i_</sub> = _&lambda;_<sub>0</sub>(_t_) exp(_**&eta;**_<sup>_T_</sup> **x<sub>_i_</sub>**)  
and  _**&eta;**_ = (_&eta;_<sub>_1_</sub>, _&eta;_<sub>_2_</sub>, . , _&eta;_<sub>_p_</sub>)<sup>_T_</sup>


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
##           y delta        X1        X2        X3
## 1 0.1475693     1 0.0724409 0.1571447 0.4693207
## 2 1.0332351     0 0.7698878 0.7521790 0.6536864
## 3 0.9172719     0 0.3254684 0.9866740 0.1781815
## 4 0.3887982     0 0.8385150 0.7635480 0.9189738
## 5 0.8317025     0 0.6424662 0.6666725 0.7454203
## 6 1.7131669     0 0.2640069 0.9361957 0.5129831
```

#### Code

Spefication of the PRSP parameters:

```{r, echo=TRUE}
   alpha <- 0.05
   beta <- 0.05
   minn <- 5
   L <- "NULL"
   peelcriterion <- "lrt"
   cvcriterion <- "lrt"

   cvarg <- paste("alpha=", alpha, ",beta=", beta, ",minn=", minn, ",L=", L, ",peelcriterion=\"", peelcriterion, "\",cvcriterion=\"", cvcriterion, "\"", sep="")
```

In this simple example, parameters for running the PRSP algorithm are taken as:  
+ Peeling quantile (Patience/Greediness trade-off): `alpha=0.05`  
+ Minimal Box support (Stopping Rule \#1): `beta=0.05`  
+ Minimal Box sample size (Stopping Rule \#2): `minn=5`  
+ Automatically calculated peeling length (depth): `L=NULL`  
+ Peeling criterion is Log-Rank Test; `peelcriterion="lrt"`  
+ Cross-validation criterion is Log-Rank Test: `cvcriterion = "lrt"`  

Note that the parameters in `cvarg` come as a string of characters between double quotes, with comas separated values without white spaces. In the abover example, it will look like this:

`cvarg="alpha=0.01,beta=0.05,minn=5,L=NULL,peelcriterion=\"lrt\",cvcriterion=\"lrt\""`

To run the PRSP algorithm, we use (`cv = TRUE`) cross-validation with a Replicated Combined Cross-Validation (RCCV) technique (`cvtype = "combined"`) that is replicated (`B = 32`) times with 5-fold cross-validation (`K = 5`). Here, the SBH search is carried out without variable pre-selection (`vs = FALSE`) and without computation of p-values (`cpv = FALSE`). Other parameters are: 2 decimals precision of outputs (`decimals = 2`), usage of extremum cross-validation rule for tuning/optimizing model parameters (`onese = FALSE`), median survival probability at which we want to get the endpoint box survival time (`probval = 0.5`), maximal survival time at which we want to get the endpoint box survival probability(`timeval = NULL`), without any parallelization (`parallel.vs = FALSE`, `parallel.rep = FALSE`, `parallel.cv = FALSE`, `conf=NULL`), verbose option (``verbose = FALSE`) and a seed (`seed = 123`).

 The code and output are shown below.


```{r, echo=TRUE}
   #=====================================================
   # Computation of PRSP object
   #=====================================================
   synt1 <- sbh(X = Synthetic.1[ , -c(1,2), drop=FALSE],
                y = Synthetic.1[ ,1, drop=TRUE],
                delta = Synthetic.1[ ,2, drop=TRUE],
                B = 32,
                K = 5,
                vs = FALSE,
                cv = TRUE,
                cvtype = "combined",
                cvarg = cvarg,
                pv = FALSE,
                decimals = 2,
                onese = FALSE,
                probval = 0.5,
                timeval = NULL,
                parallel.vs = FALSE,
                parallel.rep = FALSE,
                parallel.pv = FALSE,
                conf = NULL,
                verbose = FALSE,
                seed = 123)
```
```
## Requested serial replicated 5-fold cross-validated procedure with 32 replications. 
## Variable screening:  FALSE 
## Cross-validation:  TRUE 
## Cross-validation technique:  COMBINED 
## PRSP cross-validation criterion:  LRT 
## PRSP Peeling criterion:  LRT 
## PRSP Peeling percentile:  5 %
## PRSP Minimal box support:  5 %
## PRSP Minimal box sample size:  5 
## PRSP Maximum peeling length:  AUTOMATIC 
## Computation of p-values:  FALSE 
## Decision rule:  EXTREMUM 
## Parallelization of computation of PRSP: FALSE 
## No screening of covariates. 
## Fitting the Survival Bump Hunting model using the PRSP algorithm ... 
## Generating cross-validated profiles of peeling steps and optimal peeling lengths from all replicates ...
## Generating box memberships ...
## Successfully completed PRSP algorithm. 
## Covariates used:
## X1 X2 X3 
##  1  2  3 
## Directions of directed peeling of used covariates :
## X1 X2 X3 
##  1 -1 -1 
## Generating box rules of used covariates ...
## Generating box statistics ...
## No computation of p-values. 
## Finished!
```

#### Results

The `sbh` function generates a `sbh` object called `synt1` that is used for other functions.  
  
There is a S3-method `summary` function to summarize the main parameters used to generate the `sbh` object:

```{r, echo=TRUE}
   summary(synt1)
```
```
## S3-class object: ' sbh ' 
## 
## Replicated 5-fold cross-validated procedure with 32 replications. 
## 
## VARIABLE SCREENING:
## 	 Variable screening:  FALSE 
## 	 Variable screening technique:  NA 
## 
## CROSS-VALIDATION:
## 	 Cross-validation:  TRUE 
## 	 Cross-validation technique:  COMBINED 
## 
## PRSP PARAMETERS:
## 	 Cross-validation criterion:  LRT 
## 	 Peeling criterion:  LRT 
## 	 Peeling percentile:  5 %
## 	 Minimal box support:  5 %
## 	 Minimal box sample size:  5 
## 	 Maximum peeling length:  AUTOMATIC 
## 
## REPORTING:
## 	 Decision rule:  EXTREMUM 
## 	 Number of decimals:  2 
## 	 Computation of p-values:  FALSE
```

The `sbh` object `synt1` contains a number of values including the cross-validated fitted SBH model (`synt1$cvfit`), that is gathered in a `list` with 12 fields:

+ `cv.maxsteps`: numeric scalar of maximal number of peeling steps over the replicates.
+ `cv.nsteps`: numeric scalar of optimal number of peeling steps according to the optimization criterion.
+ `cv.boxind`: logical matrix in TRUE, FALSE of individual observation box membership indicator (columns) for all peeling steps (rows).
+ `cv.boxind.size`: numeric vector of box sample size for all peeling steps.
+ `cv.boxind.support`: numeric vector of box support for all peeling steps.
+ `cv.rules`: data.frame of decision rules on the covariates (columns) for all peeling steps (rows).
+ `cv.screened`: numeric vector of screened (pre-selected) covariates, indexed in reference to original index.
+ `cv.trace`: numeric vector of the modal trace values of covariate usage for all peeling steps.
+ `cv.sign`: numeric vector in {-1,+1} of directions of peeling for all used (selected) covariates.
+ `cv.used`: numeric vector of covariates used (selected) for peeling, indexed in reference to original index.
+ `cv.stats`: numeric matrix of box endpoint quantities of interest (columns) for all peeling steps (rows).
+ `cv.pval`: list with 2 fields of two vectors. The first `cv.pval$pval` is a numeric vector for log-rank p-values of separation of survival distributions, The second `cv.pval$seed` is is an integer scalar if parallelization is used, or an integer vector of A values, one for each permutation, if parallelization is not used.

There is also a S3-method `print` function to display all the cross-validated estimated values of the `sbh` object _at once_, including the sought-after cross-validated SBH estimates:


```{r, echo=TRUE, eval=FALSE}
   print(synt1)
```

Or, they can be accessed _one-at-a-time_. See examples below: 

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated maximal and optimal numbers of peeling steps
   #=====================================================
   synt1$cvfit$cv.maxsteps
```
```
## [1] 48
```

```{r, echo=TRUE}
   synt1$cvfit$cv.nsteps
```
```
## step28 
##     29
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated box size, support and membership indicator
   #=====================================================
   synt1$cvfit$cv.boxind.size
```
```
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##    250    236    226    213    206    189    181    173    163    149 
## step10 step11 step12 step13 step14 step15 step16 step17 step18 step19 
##    142    136    125    123    115    112    103     98     89     85 
## step20 step21 step22 step23 step24 step25 step26 step27 step28 
##     80     76     71     65     65     59     54     51     49
```

```{r, echo=TRUE}
   synt1$cvfit$cv.boxind.support
```
```
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##   1.00   0.94   0.90   0.85   0.82   0.76   0.72   0.69   0.65   0.60 
## step10 step11 step12 step13 step14 step15 step16 step17 step18 step19 
##   0.57   0.54   0.50   0.49   0.46   0.45   0.41   0.39   0.36   0.34 
## step20 step21 step22 step23 step24 step25 step26 step27 step28 
##   0.32   0.30   0.28   0.26   0.26   0.24   0.22   0.20   0.20
```

```{r, echo=TRUE}
   synt1$cvfit$cv.boxind[synt1$cvfit$cv.nsteps,]
```
```
##     1     2     3     4     5     6     7     8     9    10    11    12 
## FALSE FALSE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE 
##    13    14    15    16    17    18    19    20    21    22    23    24 
## FALSE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE 
##    25    26    27    28    29    30    31    32    33    34    35    36 
##  TRUE FALSE FALSE FALSE  TRUE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE 
##    37    38    39    40    41    42    43    44    45    46    47    48 
## FALSE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE 
##    49    50    51    52    53    54    55    56    57    58    59    60 
##  TRUE FALSE FALSE  TRUE  TRUE FALSE  TRUE FALSE FALSE  TRUE FALSE FALSE 
##    61    62    63    64    65    66    67    68    69    70    71    72 
## FALSE FALSE FALSE  TRUE FALSE  TRUE FALSE FALSE FALSE FALSE  TRUE FALSE 
##    73    74    75    76    77    78    79    80    81    82    83    84 
##  TRUE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE 
##    85    86    87    88    89    90    91    92    93    94    95    96 
## FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE 
##    97    98    99   100   101   102   103   104   105   106   107   108 
## FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE 
##   109   110   111   112   113   114   115   116   117   118   119   120 
## FALSE FALSE  TRUE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE 
##   121   122   123   124   125   126   127   128   129   130   131   132 
##  TRUE FALSE FALSE  TRUE FALSE FALSE FALSE  TRUE  TRUE  TRUE FALSE FALSE 
##   133   134   135   136   137   138   139   140   141   142   143   144 
## FALSE FALSE FALSE  TRUE FALSE FALSE FALSE  TRUE  TRUE  TRUE FALSE  TRUE 
##   145   146   147   148   149   150   151   152   153   154   155   156 
## FALSE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE  TRUE 
##   157   158   159   160   161   162   163   164   165   166   167   168 
##  TRUE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE 
##   169   170   171   172   173   174   175   176   177   178   179   180 
##  TRUE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE 
##   181   182   183   184   185   186   187   188   189   190   191   192 
## FALSE  TRUE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE 
##   193   194   195   196   197   198   199   200   201   202   203   204 
## FALSE FALSE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE 
##   205   206   207   208   209   210   211   212   213   214   215   216 
## FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE  TRUE 
##   217   218   219   220   221   222   223   224   225   226   227   228 
## FALSE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE 
##   229   230   231   232   233   234   235   236   237   238   239   240 
## FALSE FALSE  TRUE FALSE FALSE FALSE FALSE  TRUE  TRUE FALSE  TRUE FALSE 
##   241   242   243   244   245   246   247   248   249   250 
## FALSE FALSE  TRUE FALSE FALSE FALSE FALSE  TRUE FALSE  TRUE
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated pre-selected and used covariates
   #=====================================================
   synt1$cvfit$cv.screened
```
```
## X1 X2 X3 
##  1  2  3
```

```{r, echo=TRUE}
   synt1$cvfit$cv.used
```
```
## X1 X2 X3 
##  1  2  3
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated covariate traces
   #=====================================================
   synt1$cvfit$cv.trace
```
```
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##      0      2      2      1      2      1      1      1      1      2 
## step10 step11 step12 step13 step14 step15 step16 step17 step18 step19 
##      2      2      2      1      1      1      1      1      1      1 
## step20 step21 step22 step23 step24 step25 step26 step27 step28 
##      1      1      1      3      1      2      1      2      2
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated decision rules
   #=====================================================
   synt1$cvfit$cv.rules$frame
```
```
##                       X1                X2                X3
## step0  X1>=0.00 +/- 0.00 X2<=1.00 +/- 0.00 X3<=1.00 +/- 0.00
## step1  X1>=0.03 +/- 0.00 X2<=0.94 +/- 0.02 X3<=1.00 +/- 0.00
## step2  X1>=0.03 +/- 0.00 X2<=0.89 +/- 0.01 X3<=1.00 +/- 0.00
## step3  X1>=0.04 +/- 0.02 X2<=0.89 +/- 0.00 X3<=1.00 +/- 0.00
## step4  X1>=0.06 +/- 0.02 X2<=0.87 +/- 0.01 X3<=1.00 +/- 0.00
## step5  X1>=0.07 +/- 0.02 X2<=0.87 +/- 0.02 X3<=1.00 +/- 0.01
## step6  X1>=0.09 +/- 0.03 X2<=0.86 +/- 0.02 X3<=1.00 +/- 0.01
## step7  X1>=0.11 +/- 0.04 X2<=0.85 +/- 0.02 X3<=0.99 +/- 0.01
## step8  X1>=0.12 +/- 0.05 X2<=0.84 +/- 0.02 X3<=0.99 +/- 0.01
## step9  X1>=0.13 +/- 0.05 X2<=0.82 +/- 0.03 X3<=0.99 +/- 0.01
## step10 X1>=0.14 +/- 0.05 X2<=0.79 +/- 0.03 X3<=0.99 +/- 0.02
## step11 X1>=0.15 +/- 0.05 X2<=0.78 +/- 0.04 X3<=0.97 +/- 0.03
## step12 X1>=0.17 +/- 0.06 X2<=0.76 +/- 0.04 X3<=0.97 +/- 0.03
## step13 X1>=0.18 +/- 0.06 X2<=0.74 +/- 0.05 X3<=0.96 +/- 0.04
## step14 X1>=0.19 +/- 0.06 X2<=0.73 +/- 0.05 X3<=0.95 +/- 0.04
## step15 X1>=0.21 +/- 0.06 X2<=0.71 +/- 0.05 X3<=0.95 +/- 0.04
## step16 X1>=0.23 +/- 0.06 X2<=0.70 +/- 0.04 X3<=0.94 +/- 0.05
## step17 X1>=0.27 +/- 0.06 X2<=0.68 +/- 0.04 X3<=0.93 +/- 0.05
## step18 X1>=0.28 +/- 0.05 X2<=0.67 +/- 0.04 X3<=0.92 +/- 0.05
## step19 X1>=0.30 +/- 0.06 X2<=0.65 +/- 0.04 X3<=0.91 +/- 0.05
## step20 X1>=0.32 +/- 0.07 X2<=0.65 +/- 0.04 X3<=0.91 +/- 0.05
## step21 X1>=0.34 +/- 0.06 X2<=0.62 +/- 0.05 X3<=0.91 +/- 0.05
## step22 X1>=0.37 +/- 0.06 X2<=0.61 +/- 0.04 X3<=0.89 +/- 0.04
## step23 X1>=0.38 +/- 0.05 X2<=0.60 +/- 0.04 X3<=0.86 +/- 0.03
## step24 X1>=0.39 +/- 0.05 X2<=0.58 +/- 0.04 X3<=0.86 +/- 0.02
## step25 X1>=0.41 +/- 0.05 X2<=0.56 +/- 0.03 X3<=0.85 +/- 0.02
## step26 X1>=0.44 +/- 0.05 X2<=0.55 +/- 0.03 X3<=0.85 +/- 0.03
## step27 X1>=0.45 +/- 0.05 X2<=0.53 +/- 0.03 X3<=0.83 +/- 0.04
## step28 X1>=0.46 +/- 0.05 X2<=0.52 +/- 0.03 X3<=0.83 +/- 0.05
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated highest-risk box/group statistics
   #=====================================================
   synt1$cvfit$cv.stats
```
```
## $mean
##        Support Size  LHR    LRT  CER  EFT EFP MEFT MEFP
## step0     1.00  250 0.00   0.00 1.00 0.62 0.5 3.00 0.42
## step1     0.94  236 0.87   7.40 0.47 0.43 0.5 3.00 0.40
## step2     0.90  226 1.04  18.07 0.44 0.32 0.5 3.00 0.37
## step3     0.85  213 0.99  21.35 0.42 0.27 0.5 3.00 0.35
## step4     0.82  206 1.01  26.17 0.40 0.19 0.5 3.00 0.34
## step5     0.76  189 1.02  29.51 0.39 0.16 0.5 3.00 0.32
## step6     0.72  181 1.07  35.64 0.37 0.14 0.5 3.00 0.30
## step7     0.69  173 1.15  42.80 0.36 0.10 0.5 3.00 0.28
## step8     0.65  163 1.23  49.54 0.34 0.07 0.5 2.99 0.26
## step9     0.60  149 1.30  55.48 0.33 0.05 0.5 2.99 0.24
## step10    0.57  142 1.43  66.46 0.32 0.04 0.5 2.99 0.22
## step11    0.54  136 1.54  75.68 0.31 0.03 0.5 2.99 0.20
## step12    0.50  125 1.64  82.62 0.30 0.02 0.5 2.96 0.19
## step13    0.49  123 1.75  89.72 0.29 0.01 0.5 2.91 0.17
## step14    0.46  115 1.87  97.68 0.29 0.01 0.5 2.84 0.16
## step15    0.45  112 2.01 105.51 0.28 0.01 0.5 2.80 0.15
## step16    0.41  103 2.15 113.56 0.28 0.01 0.5 2.75 0.13
## step17    0.39   98 2.32 123.14 0.28 0.00 0.5 2.66 0.12
## step18    0.36   89 2.49 130.91 0.28 0.00 0.5 2.60 0.11
## step19    0.34   85 2.70 141.13 0.28 0.00 0.5 2.53 0.09
## step20    0.32   80 2.97 155.05 0.28 0.00 0.5 2.43 0.07
## step21    0.30   76 3.21 165.19 0.28 0.00 0.5 2.28 0.06
## step22    0.28   71 3.41 170.07 0.29 0.00 0.5 2.17 0.05
## step23    0.26   65 3.67 177.53 0.29 0.00 0.5 1.87 0.04
## step24    0.26   65 3.97 187.66 0.30 0.00 0.5 1.51 0.03
## step25    0.24   59 4.26 194.45 0.30 0.00 0.5 1.14 0.02
## step26    0.22   54 4.57 200.76 0.31 0.00 0.5 0.75 0.01
## step27    0.20   51 4.83 203.20 0.31 0.00 0.5 0.69 0.01
## step28    0.20   49 5.18 209.00 0.32 0.00 0.5 0.53 0.01
## 
## $sd
##        Support Size  LHR   LRT  CER  EFT EFP MEFT MEFP
## step0     0.00 0.00 0.00  0.00 0.00 0.00   0 0.00 0.00
## step1     0.01 1.50 0.10  1.98 0.01 0.03   0 0.00 0.01
## step2     0.01 1.98 0.06  2.62 0.01 0.03   0 0.00 0.01
## step3     0.01 2.29 0.06  3.10 0.01 0.04   0 0.00 0.01
## step4     0.01 3.14 0.07  4.00 0.01 0.02   0 0.00 0.01
## step5     0.02 3.76 0.07  4.51 0.01 0.01   0 0.00 0.01
## step6     0.01 3.75 0.11  7.40 0.01 0.02   0 0.00 0.02
## step7     0.02 4.43 0.13  9.65 0.02 0.02   0 0.00 0.02
## step8     0.02 5.01 0.13  9.86 0.01 0.02   0 0.02 0.02
## step9     0.02 4.91 0.12 10.07 0.01 0.01   0 0.02 0.02
## step10    0.02 4.65 0.12 10.58 0.01 0.01   0 0.02 0.02
## step11    0.02 3.77 0.12 10.77 0.01 0.01   0 0.03 0.02
## step12    0.02 4.25 0.13 11.98 0.01 0.01   0 0.09 0.02
## step13    0.01 3.74 0.16 14.57 0.01 0.00   0 0.13 0.02
## step14    0.02 4.27 0.15 13.90 0.01 0.00   0 0.15 0.02
## step15    0.02 4.05 0.15 13.54 0.01 0.00   0 0.15 0.02
## step16    0.02 3.92 0.16 14.64 0.01 0.00   0 0.16 0.02
## step17    0.02 3.95 0.23 20.08 0.01 0.00   0 0.20 0.02
## step18    0.02 4.26 0.26 20.51 0.01 0.00   0 0.21 0.03
## step19    0.01 3.71 0.26 19.37 0.01 0.00   0 0.20 0.02
## step20    0.01 3.26 0.32 23.57 0.01 0.00   0 0.25 0.02
## step21    0.01 3.66 0.40 25.90 0.01 0.00   0 0.31 0.02
## step22    0.02 3.76 0.39 24.20 0.01 0.00   0 0.44 0.02
## step23    0.01 3.02 0.41 25.24 0.01 0.00   0 0.67 0.02
## step24    0.01 3.11 0.43 24.57 0.01 0.00   0 0.78 0.02
## step25    0.01 2.33 0.29 13.79 0.01 0.00   0 0.66 0.02
## step26    0.01 2.49 0.36 18.02 0.01 0.00   0 0.35 0.01
## step27    0.01 2.94 0.37 15.52 0.01 0.00   0 0.29 0.01
## step28    0.01 2.73 0.46 17.71 0.01 0.00   0 0.20 0.01
```


#### Plots

The following codes will generate plots on the standard output or screen (`device=NULL`) or in an output file depending on the specified graphical device  (`device="PS"`):  

```{r, echo=TRUE}
   #=====================================================
   # Scatter plot of the data in {x_1,x_2} plane
   # Synthetic dataset
   #=====================================================
   plot(x = synt1,
        main = paste("Scatter plot projection of data in {x_1,x_2} plane \n (synthetic dataset)", sep=""),
        proj = c(1,2), 
        splom = TRUE, 
        boxes = TRUE,
        steps = synt1$cvfit$cv.nsteps,
        pch = 16, 
        cex = 0.5, 
        col = 2,
        col.box = 2, 
        lty.box = 2, 
        lwd.box = 1,
        add.legend = TRUE, 
        device = NULL,
        horizontal = FALSE)
```
![Scatter plot projection of data for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/Scatter_plot_projection_of_data_synthetic_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Scatter plot of the data in {x_1,x_2} plane
   # Synthetic dataset
   #=====================================================
   plot(x = synt1,
        main = paste("Scatter plot projection of data in {x_1,x_2} plane \n (synthetic dataset)", sep=""),
        proj = c(1,2), 
        splom = TRUE, 
        boxes = TRUE,
        steps = synt1$cvfit$cv.nsteps,
        pch = 16, 
        cex = 0.5, 
        col = 2,
        col.box = 2, 
        lty.box = 2, 
        lwd.box = 1,
        add.legend = TRUE, 
        device = "PS",
        file = "Scatter_plot_projection_of_data_synthetic_dataset", 
        path=getwd(), 
        horizontal = FALSE, width = 5, height = 5)
```

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV tuning profiles
   # Synthetic dataset
   #=====================================================
   plot_profile(object = synt1,
                main = "CV tuning profiles \n (synthetic dataset)",
                pch=20, col=1, lty=1, lwd=0.5, cex=0.5,
                add.sd = TRUE, add.legend = TRUE, add.profiles = TRUE,
                device = NULL, 
                horizontal = FALSE)
```
![CV tuning profiles for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_tuning_profiles_synthetic_dataset.png)

```r
   #=====================================================
   # Plot of CV tuning profiles
   # Synthetic dataset
   #=====================================================
   plot_profile(object = synt1,
                main = "CV tuning profiles \n (synthetic dataset)",
                pch=20, col=1, lty=1, lwd=0.5, cex=0.5,
                add.sd = TRUE, add.legend = TRUE, add.profiles = TRUE,
                device = "PS", 
                file = "CV_tuning_profiles_synthetic_dataset", 
                path=getwd(),
                horizontal = FALSE, width = 5, height = 5)
```

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV peeling trajectories (used covariates only)
   # Synthetic dataset
   #=====================================================
   plot_boxtraj(object = synt1,
             main = "CV peeling trajectories \n (synthetic dataset - used covariates only)",
             col=1, lty=1, lwd=0.5, cex=0.5,
             toplot = synt1$cvfit$cv.used,
             device = NULL, 
             horizontal = FALSE)
```
![CV peeling trajectories for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_peeling trajectories_synthetic_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV peeling trajectories (used covariates only)
   # Synthetic dataset
   #=====================================================
   plot_boxtraj(object = synt1,
             main = "CV peeling trajectories \n (synthetic dataset - used covariates only)",
             col=1, lty=1, lwd=0.5, cex=0.5,
             toplot = synt1$cvfit$cv.used,
             device = "PS", 
             file = "CV_peeling_trajectories_synthetic_dataset", 
             path = getwd(),
             horizontal = FALSE, width = 7, height = 7)
```

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV trace plots of covariate importance (used covariates only)
   # Synthetic dataset
   #=====================================================
   plot_boxtrace(object = synt1,
                 main = "CV trace plots \n (synthetic dataset - used covariates only)",
                 xlab = "Box Mass", ylab = "Covariate Range (centered)",
                 col=1, lty=1, lwd=0.5, cex=0.5,
                 toplot = synt1$cvfit$cv.used,
                 center = TRUE, scale = FALSE,
                 device = NULL, 
                 horizontal = FALSE)
```
![CV peeling trace plots for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_trace plots_synthetic_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV trace plots of covariate importance (used covariates only)
   # Synthetic dataset
   #=====================================================
   plot_boxtrace(object = synt1,
                 main = "CV trace plots \n (synthetic dataset - used covariates only)",
                 xlab = "Box Mass", ylab = "Covariate Range (centered)",
                 col=1, lty=1, lwd=0.5, cex=0.5,
                 toplot = synt1$cvfit$cv.used,
                 center = TRUE, scale = FALSE,
                 device = "PS", 
                 file = "CV_trace_plots_synthetic_dataset", 
                 path=getwd(),
                 horizontal = FALSE, width = 5, height = 5)
```

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV survival probability curves (without) p-values
   # Synthetic dataset
   #=====================================================
   plot_boxkm(object = synt1,
              main = "CV survival probability curves \n (synthetic dataset - without p-values)",
              xlab = "Time", ylab = "Probability",
              nr=3, nc=5,
              col=2, lty=1, lwd=0.5, cex=0.5,
              device = NULL, 
              horizontal = TRUE)
```
![CV peeling survival probability curves for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_survival probability curves_synthetic_dataset-1.png)
![CV peeling survival probability curves for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_survival probability curves_synthetic_dataset-2.png)
![CV peeling survival probability curves for synthetic dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_survival probability curves_synthetic_dataset-3.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV survival probability curves (without p-values)
   # Synthetic dataset
   #=====================================================
   plot_boxkm(object = synt1,
              main = "CV survival probability curves \n (synthetic dataset - without p-values)",
              xlab = "Time", ylab = "Probability",
              nr=3, nc=5,
              col=2, lty=1, lwd=0.5, cex=0.5,
              device = "PS", 
              file = "CV_survival_probability_curves_synthetic_dataset", 
              path=getwd(),
              horizontal = TRUE, width = 9, height = 7)
```


***
## A real-world example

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
##      y delta Age IDU Race CD4.count
## 1 0.02     1  48   0    1      6.95
## 2 0.02     1  35   1    1      2.51
## 3 0.02     1  28   0    1      0.18
## 4 0.02     1  46   1    0      4.65
## 5 0.02     1  31   0    1      0.08
## 6 0.02     1  45   1    1      2.05
```

#### Code

Spefication of the cluster parameters for setting-up a parallel backend on a local machine (Quad core PC platform running WINDOWS) with SOCKET communication:

```{r, echo=TRUE}
   if (require("parallel")) {
      print("'parallel' is attached correctly \n")
   } else {
      stop("'parallel' must be attached first \n")
   }
```
```
## Loading required package: parallel
## [1] "'parallel' is attached correctly \n"
```

```{r, echo=TRUE}
   cpus <- detectCores(logical = TRUE)
   conf <- list("spec" = rep("localhost", cpus),
                "type" = "SOCKET",
                "homo" = TRUE,
                "verbose" = TRUE,
                "outfile" = paste(getwd(), "/real.log", sep=""))
```

Spefication of the Penalized Partial Likelihood (PPL) parameters for variable pre-selection:

```{r, echo=TRUE}
   alpha <- 1
   nalpha <- 1
   nlambda <- 100
   vscons <- 0.5

   vsarg <- paste("alpha=", alpha, ",nalpha=", nalpha, ",nlambda=", nlambda, ",vscons=", vscons, ", sep="")
```

Spefication of the PRSP parameters:

```{r, echo=TRUE}
   alpha <- 0.05
   beta <- 0.05
   minn <- 5
   L <- "NULL"
   peelcriterion <- "lrt"
   cvcriterion <- "lrt"

   cvarg <- paste("alpha=", alpha, ",beta=", beta, ",minn=", minn, ",L=", L, ",peelcriterion=\"", peelcriterion, "\",cvcriterion=\"", cvcriterion, "\"", sep="")
```

In this instance, parameters are taken as:  
+ Peeling quantile (Patience/Greediness trade-off): `alpha=0.05`  
+ Minimal Box support (Stopping Rule \#1): `beta=0.05`  
+ Minimal Box sample size (Stopping Rule \#2): `minn=5`  
+ Automatically calculated peeling length (depth): `L=NULL`  
+ Peeling criterion is Log-Rank Test; `peelcriterion="lrt"`  
+ Cross-validation criterion is Log-Rank Test: `cvcriterion = "lrt"`  

Note that the parameters in `cvarg` come as a string of characters between double quotes, with comas separated values without white spaces. In the abover example, it will look like this:

`cvarg="alpha=0.01,beta=0.05,minn=5,L=NULL,peelcriterion=\"lrt\",cvcriterion=\"lrt\""`

Here, we use (`cv = TRUE`) cross-validation with a Replicated Combined Cross-Validation (RCCV) technique (`cvtype = "combined"`) that is replicated (`B = 32`) times with 5-fold cross-validation (`K = 5`). Also, the SBH search is carried out here with variable pre-selection and default Penalized Partial Likelihood variable pre-selection method (`vs = TRUE`, `vstype = "ppl"`). Other parameters are: no computation of p-values (`cpv = FALSE`), 2 decimals precision of outputs (`decimals = 2`), usage of extremum cross-validation rule for tuning/optimizing model parameters (`onese = FALSE`), median survival probability at which we want to get the endpoint box survival time (`probval = 0.5`), maximal survival time at which we want to get the endpoint box survival probability(`timeval = NULL`), with parallelization of replications (`parallel.vs = FALSE`, `parallel.rep = TRUE`, `parallel.cv = FALSE`, `conf=NULL`), verbose option (``verbose = FALSE`) and a seed (`seed = 123`).
 
The code and output are shown below.


```{r, echo=TRUE}
   #=====================================================
   # Computation of PRSP object
   #=====================================================
   real1 <- sbh(X = Real.1[ , -c(1,2), drop=FALSE],
                y = Real.1[ ,1, drop=TRUE],
                delta = Real.1[ ,2, drop=TRUE],
                B = 32,
                K = 5,
                vs = TRUE,
                cv = TRUE,
                vstype = "ppl",
                vsarg = vsarg,
                cvtype = "combined",
                cvarg = cvarg,
                pv = FALSE,
                decimals = 2,
                onese = FALSE,
                probval = 0.5,
                timeval = NULL,
                parallel.vs = FALSE,
                parallel.rep = TRUE,
                parallel.pv = FALSE,
                conf = conf,
                verbose = FALSE,
                seed = 123)
```
```
## 
## Requested parallel replicated 5-fold cross-validated procedure with 32 replications. 
## Variable screening:  TRUE 
## Variable screening technique:  PPL 
## Cross-validation:  TRUE 
## Cross-validation technique:  COMBINED 
## PRSP cross-validation criterion:  LRT 
## PRSP Peeling criterion:  LRT 
## PRSP Peeling percentile:  5 %
## PRSP Minimal box support:  5 %
## PRSP Minimal box sample size:  5 
## PRSP Maximum peeling length:  AUTOMATIC 
## Computation of p-values:  FALSE 
## Decision rule:  EXTREMUM 
## Parallelization of computation of variable screening: FALSE 
## Parallelization of computation of PRSP: TRUE 
## Screening of informative covariates ... 
## Successfully completed screening of covariates. 
## Covariates screened: 
##       Age       IDU      Race CD4.count 
##         1         2         3         4 
## Directions of directed peeling of screened covariates: 
##       Age       IDU      Race CD4.count 
##         1         1        -1        -1 
## Fitting the Survival Bump Hunting model using the PRSP algorithm ... 
## Generating cross-validated profiles of peeling steps and optimal peeling lengths from all replicates ...
## Generating box memberships ...
## Successfully completed PRSP algorithm. 
## Covariates used:
##       Age CD4.count 
##         1         4 
## Directions of directed peeling of used covariates :
##       Age CD4.count 
##         1        -1 
## Generating box rules of used covariates ...
## Generating box statistics ...
## No computation of p-values. 
## Finished!
```

#### Results

The generated `sbh` object is `real1`, that is used for other functions.  
  
S3-method `summary` function to summarize the main parameters used to generate the `sbh` object:


```{r, echo=TRUE}
   summary(real1)
```
```
## 
## S3-class object: ' sbh ' 
## 
## Replicated 5-fold cross-validated procedure with 32 replications. 
## 
## VARIABLE SCREENING:
## 	 Variable screening:  TRUE 
## 	 Variable screening technique:  PPL 
## 
## CROSS-VALIDATION:
## 	 Cross-validation:  TRUE 
## 	 Cross-validation technique:  COMBINED 
## 
## PRSP PARAMETERS:
## 	 Cross-validation criterion:  LRT 
## 	 Peeling criterion:  LRT 
## 	 Peeling percentile:  5 %
## 	 Minimal box support:  5 %
## 	 Minimal box sample size:  5 
## 	 Maximum peeling length:  AUTOMATIC 
## 
## REPORTING:
## 	 Decision rule:  EXTREMUM 
## 	 Number of decimals:  2 
## 	 Computation of p-values:  FALSE
```

S3-method `print` function to display all the cross-validated estimated values of the `sbh` object _at once_:

```{r, echo=TRUE, eval=FALSE}
   print(real1)
```

Or, they can be accessed _one-at-a-time_. See examples below: 

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated maximal and optimal numbers of peeling steps
   #=====================================================
   real1$cvfit$cv.maxsteps
```
```
## [1] 19
```

```{r, echo=TRUE}
   real1$cvfit$cv.nsteps
```
```
## step10 
##     11
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated box size, support and membership indicator
   #=====================================================
   real1$cvfit$cv.boxind.size
```
```
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##    485    459    436    418    407    383    368    338    311    302 
## step10 
##    264
```

```{r, echo=TRUE}
   real1$cvfit$cv.boxind.support
```
```
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##   1.00   0.95   0.90   0.86   0.84   0.79   0.76   0.70   0.64   0.62 
## step10 
##   0.54
```

```{r, echo=TRUE}
   real1$cvfit$cv.boxind[real1$cvfit$cv.nsteps,]
```
```
##     1     2     3     4     5     6     7     8     9    10    11    12 
## FALSE  TRUE FALSE  TRUE  TRUE  TRUE FALSE FALSE  TRUE  TRUE  TRUE  TRUE 
##    13    14    15    16    17    18    19    20    21    22    23    24 
## FALSE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE FALSE 
##    25    26    27    28    29    30    31    32    33    34    35    36 
##  TRUE FALSE  TRUE FALSE FALSE  TRUE FALSE  TRUE  TRUE  TRUE FALSE  TRUE 
##    37    38    39    40    41    42    43    44    45    46    47    48 
##  TRUE  TRUE FALSE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE 
##    49    50    51    52    53    54    55    56    57    58    59    60 
##  TRUE FALSE  TRUE  TRUE FALSE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE 
##    61    62    63    64    65    66    67    68    69    70    71    72 
##  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE 
##    73    74    75    76    77    78    79    80    81    82    83    84 
##  TRUE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE FALSE FALSE FALSE FALSE 
##    85    86    87    88    89    90    91    92    93    94    95    96 
##  TRUE FALSE  TRUE FALSE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE 
##    97    98    99   100   101   102   103   104   105   106   107   108 
##  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE FALSE  TRUE FALSE  TRUE 
##   109   110   111   112   113   114   115   116   117   118   119   120 
## FALSE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE FALSE  TRUE FALSE FALSE  TRUE 
##   121   122   123   124   125   126   127   128   129   130   131   132 
##  TRUE  TRUE FALSE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE 
##   133   134   135   136   137   138   139   140   141   142   143   144 
##  TRUE FALSE FALSE FALSE  TRUE  TRUE FALSE  TRUE FALSE  TRUE  TRUE FALSE 
##   145   146   147   148   149   150   151   152   153   154   155   156 
## FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE FALSE  TRUE  TRUE  TRUE 
##   157   158   159   160   161   162   163   164   165   166   167   168 
##  TRUE  TRUE FALSE  TRUE FALSE  TRUE  TRUE FALSE FALSE  TRUE FALSE  TRUE 
##   169   170   171   172   173   174   175   176   177   178   179   180 
##  TRUE  TRUE FALSE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE 
##   181   182   183   184   185   186   187   188   189   190   191   192 
##  TRUE  TRUE FALSE FALSE FALSE FALSE  TRUE  TRUE FALSE  TRUE FALSE  TRUE 
##   193   194   195   196   197   198   199   200   201   202   203   204 
## FALSE  TRUE FALSE  TRUE FALSE  TRUE FALSE FALSE  TRUE FALSE  TRUE  TRUE 
##   205   206   207   208   209   210   211   212   213   214   215   216 
##  TRUE  TRUE FALSE FALSE FALSE  TRUE  TRUE FALSE  TRUE  TRUE FALSE  TRUE 
##   217   218   219   220   221   222   223   224   225   226   227   228 
## FALSE  TRUE FALSE  TRUE  TRUE  TRUE FALSE FALSE FALSE FALSE  TRUE  TRUE 
##   229   230   231   232   233   234   235   236   237   238   239   240 
## FALSE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE 
##   241   242   243   244   245   246   247   248   249   250   251   252 
## FALSE  TRUE  TRUE FALSE FALSE  TRUE FALSE  TRUE FALSE FALSE  TRUE FALSE 
##   253   254   255   256   257   258   259   260   261   262   263   264 
##  TRUE FALSE  TRUE FALSE  TRUE  TRUE FALSE  TRUE FALSE FALSE FALSE FALSE 
##   265   266   267   268   269   270   271   272   273   274   275   276 
##  TRUE FALSE  TRUE  TRUE FALSE FALSE  TRUE  TRUE FALSE  TRUE  TRUE FALSE 
##   277   278   279   280   281   282   283   284   285   286   287   288 
## FALSE FALSE  TRUE FALSE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE FALSE 
##   289   290   291   292   293   294   295   296   297   298   299   300 
##  TRUE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE  TRUE 
##   301   302   303   304   305   306   307   308   309   310   311   312 
## FALSE FALSE FALSE FALSE FALSE  TRUE  TRUE FALSE  TRUE  TRUE FALSE  TRUE 
##   313   314   315   316   317   318   319   320   321   322   323   324 
## FALSE  TRUE  TRUE  TRUE  TRUE FALSE FALSE FALSE  TRUE  TRUE  TRUE  TRUE 
##   325   326   327   328   329   330   331   332   333   334   335   336 
## FALSE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE 
##   337   338   339   340   341   342   343   344   345   346   347   348 
##  TRUE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE FALSE FALSE  TRUE FALSE 
##   349   350   351   352   353   354   355   356   357   358   359   360 
##  TRUE  TRUE  TRUE FALSE FALSE FALSE  TRUE FALSE FALSE  TRUE FALSE FALSE 
##   361   362   363   364   365   366   367   368   369   370   371   372 
## FALSE FALSE  TRUE FALSE  TRUE FALSE  TRUE  TRUE FALSE FALSE FALSE  TRUE 
##   373   374   375   376   377   378   379   380   381   382   383   384 
##  TRUE  TRUE FALSE FALSE  TRUE FALSE  TRUE FALSE FALSE FALSE FALSE FALSE 
##   385   386   387   388   389   390   391   392   393   394   395   396 
## FALSE FALSE  TRUE  TRUE  TRUE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE 
##   397   398   399   400   401   402   403   404   405   406   407   408 
##  TRUE FALSE FALSE FALSE  TRUE FALSE  TRUE FALSE FALSE  TRUE FALSE  TRUE 
##   409   410   411   412   413   414   415   416   417   418   419   420 
##  TRUE FALSE  TRUE FALSE  TRUE FALSE FALSE FALSE  TRUE FALSE FALSE  TRUE 
##   421   422   423   424   425   426   427   428   429   430   431   432 
##  TRUE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE 
##   433   434   435   436   437   438   439   440   441   442   443   444 
## FALSE FALSE  TRUE  TRUE  TRUE FALSE FALSE  TRUE FALSE FALSE FALSE FALSE 
##   445   446   447   448   449   450   451   452   453   454   455   456 
##  TRUE  TRUE FALSE FALSE  TRUE  TRUE FALSE FALSE FALSE FALSE  TRUE  TRUE 
##   457   458   459   460   461   462   463   464   465   466   467   468 
## FALSE FALSE  TRUE  TRUE FALSE FALSE  TRUE FALSE  TRUE FALSE  TRUE  TRUE 
##   469   470   471   472   473   474   475   476   477   478   479   480 
## FALSE FALSE FALSE FALSE FALSE  TRUE  TRUE FALSE FALSE FALSE FALSE FALSE 
##   481   482   483   484   485 
##  TRUE FALSE FALSE FALSE FALSE
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated pre-selected and used covariates
   #=====================================================
   real1$cvfit$cv.screened
```
```
##       Age       IDU      Race CD4.count 
##         1         2         3         4
```

```{r, echo=TRUE}
   real1$cvfit$cv.used
```
```
##       Age CD4.count 
##         1         4
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated covariate traces
   #=====================================================
   real1$cvfit$cv.trace
```
```
##  step0  step1  step2  step3  step4  step5  step6  step7  step8  step9 
##      0      4      4      1      1      1      4      1      4      4 
## step10 
##      1
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated decision rules
   #=====================================================
   real1$cvfit$cv.rules$frame
```
```
##                        Age                 CD4.count
## step0  Age>=19.00 +/- 0.00 CD4.count<=19.33 +/- 0.00
## step1  Age>=19.00 +/- 0.00 CD4.count<=11.60 +/- 2.76
## step2  Age>=19.06 +/- 0.35 CD4.count<= 9.75 +/- 2.00
## step3  Age>=22.91 +/- 2.98 CD4.count<= 9.44 +/- 1.99
## step4  Age>=26.94 +/- 0.62 CD4.count<= 8.94 +/- 0.87
## step5  Age>=27.88 +/- 0.75 CD4.count<= 8.64 +/- 0.46
## step6  Age>=28.56 +/- 0.80 CD4.count<= 8.00 +/- 0.44
## step7  Age>=28.81 +/- 0.59 CD4.count<= 7.66 +/- 0.43
## step8  Age>=28.94 +/- 0.50 CD4.count<= 7.31 +/- 0.43
## step9  Age>=29.44 +/- 0.50 CD4.count<= 6.80 +/- 0.52
## step10 Age>=29.97 +/- 0.54 CD4.count<= 6.50 +/- 0.62
```

```{r, echo=TRUE}
   #=====================================================
   # Cross-validated highest-risk box/group statistics
   #=====================================================
   real1$cvfit$cv.stats
```
```
## $mean
##        Support Size  LHR   LRT  CER  EFT EFP MEFT MEFP
## step0     1.00  485 0.00  0.00 1.00 2.20 0.5 10.8 0.17
## step1     0.95  459 0.49  6.40 0.48 1.99 0.5 10.8 0.18
## step2     0.90  436 0.55 13.90 0.46 1.88 0.5 10.8 0.17
## step3     0.86  418 0.47 12.91 0.46 1.80 0.5 10.8 0.17
## step4     0.84  407 0.36 10.14 0.46 1.76 0.5 10.8 0.17
## step5     0.79  383 0.40 13.92 0.45 1.61 0.5 10.8 0.15
## step6     0.76  368 0.46 18.63 0.44 1.53 0.5 10.8 0.14
## step7     0.70  338 0.47 19.83 0.44 1.51 0.5 10.8 0.14
## step8     0.64  311 0.49 21.35 0.44 1.49 0.5 10.8 0.13
## step9     0.62  302 0.49 21.99 0.44 1.46 0.5 10.8 0.12
## step10    0.54  264 0.51 22.28 0.44 1.43 0.5 10.8 0.11
## 
## $sd
##        Support  Size  LHR   LRT  CER  EFT EFP MEFT MEFP
## step0     0.00  0.00 0.00  0.00 0.00 0.00   0    0 0.00
## step1     0.00  1.82 0.10  2.38 0.00 0.08   0    0 0.01
## step2     0.02  9.93 0.08  3.89 0.01 0.04   0    0 0.01
## step3     0.04 20.48 0.09  4.31 0.01 0.06   0    0 0.01
## step4     0.06 27.73 0.12  5.60 0.01 0.12   0    0 0.01
## step5     0.07 31.61 0.10  6.15 0.01 0.10   0    0 0.01
## step6     0.07 33.66 0.09  6.51 0.01 0.06   0    0 0.01
## step7     0.07 34.96 0.10  7.70 0.01 0.06   0    0 0.01
## step8     0.09 42.55 0.10  8.78 0.01 0.09   0    0 0.01
## step9     0.09 44.76 0.13 11.50 0.02 0.09   0    0 0.01
## step10    0.09 45.59 0.13 12.62 0.02 0.14   0    0 0.02
```

#### Plots

The following codes will generate plots on the standard output or screen (`device=NULL`) or in an output file depending on the specified graphical device (`device="PS"`):  


```{r, echo=TRUE}
   #=====================================================
   # Scatter plot of the data in {x_1,x_2} plane
   # WIHS clinical dataset
   #=====================================================
   plot(x = real1,
        main = paste("Scatter plot projection of data in {x_1,x_2} plane \n (clinical dataset)", sep=""),
        proj = c(1,2), 
        splom = TRUE, 
        boxes = TRUE,
        steps = real1$cvfit$cv.nsteps,
        pch = 16, 
        cex = 0.5, 
        col = 2,
        col.box = 2, 
        lty.box = 2, 
        lwd.box = 1,
        add.legend = TRUE, 
        device = NULL,
        horizontal = FALSE)
```
![Scatter plot projection of data for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/Scatter_plot_projection_of_data_clinical_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Scatter plot of the data in {x_1,x_2} plane
   # WIHS clinical dataset
   #=====================================================
   plot(x = real1,
        main = paste("Scatter plot projection of data in {x_1,x_2} plane \n (clinical dataset)", sep=""),
        proj = c(1,2), 
        splom = TRUE, 
        boxes = TRUE,
        steps = real1$cvfit$cv.nsteps,
        pch = 16, 
        cex = 0.5, 
        col = 2,
        col.box = 2, 
        lty.box = 2, 
        lwd.box = 1,
        add.legend = TRUE, 
        device = "PS",
        file = "Scatter_plot_projection_of_data_clinical_dataset", 
        path=getwd(), 
        horizontal = FALSE, width = 5, height = 5)
```

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV tuning profiles
   # WIHS clinical dataset
   #=====================================================
   plot_profile(object = real1,
                main = "CV tuning profiles \n (clinical dataset)",
                pch=20, col=1, lty=1, lwd=0.5, cex=0.5,
                add.sd = TRUE, add.legend = TRUE, add.profiles = TRUE,
                device = NULL, 
                horizontal = FALSE)
```
![CV tuning profiles for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_tuning_profiles_clinical_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV tuning profiles
   # WIHS clinical dataset
   #=====================================================
   plot_profile(object = real1,
                main = "CV tuning profiles \n (clinical dataset)",
                pch=20, col=1, lty=1, lwd=0.5, cex=0.5,
                add.sd = TRUE, add.legend = TRUE, add.profiles = TRUE,
                device = "PS", 
                file = "CV_tuning_profiles_clinical_dataset", 
                path=getwd(),
                horizontal = FALSE, width = 5, height = 5)
```


```{r, echo=TRUE}
   #=====================================================
   # Plot of CV peeling trajectories (used covariates only)
   # WIHS clinical dataset
   #=====================================================
   plot_boxtraj(object = real1,
             main = "CV peeling trajectories \n (clinical dataset - used covariates only)",
             col=1, lty=1, lwd=0.5, cex=0.5,
             toplot = real1$cvfit$cv.used,
             device = NULL, 
             horizontal = FALSE)
```
![CV peeling trajectories for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_peeling trajectories_clinical_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV peeling trajectories (used covariates only)
   # WIHS clinical dataset
   #=====================================================
   plot_boxtraj(object = real1,
             main = "CV peeling trajectories \n (clinical dataset - used covariates only)",
             col=1, lty=1, lwd=0.5, cex=0.5,
             toplot = real1$cvfit$cv.used,
             device = "PS", 
             file = "CV_peeling_trajectories_clinical_dataset", 
             path = getwd(),
             horizontal = FALSE, width = 7, height = 7)
```


```{r, echo=TRUE}
   #=====================================================
   # Plot of CV trace plots of covariate importance (used covariates only)
   # WIHS clinical dataset
   #=====================================================
   plot_boxtrace(object = real1,
                 main = "CV trace plots \n (clinical dataset - used covariates only)",
                 xlab = "Box Mass", ylab = "Covariate Range (centered)",
                 col=1, lty=1, lwd=0.5, cex=0.5,
                 toplot = real1$cvfit$cv.used,
                 center = TRUE, scale = FALSE,
                 device = NULL, 
                 horizontal = FALSE)
```
![CV peeling trace plots for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_trace plots_clinical_dataset.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV trace plots of covariate importance (used covariates only)
   # WIHS clinical dataset
   #=====================================================
   plot_boxtrace(object = real1,
                 main = "CV trace plots \n (clinical dataset - used covariates only)",
                 xlab = "Box Mass", ylab = "Covariate Range (centered)",
                 col=1, lty=1, lwd=0.5, cex=0.5,
                 toplot = real1$cvfit$cv.used,
                 center = TRUE, scale = FALSE,
                 device = "PS", 
                 file = "CV_trace_plots_clinical_dataset", 
                 path=getwd(),
                 horizontal = FALSE, width = 5, height = 5)
```


```{r, echo=TRUE}
   #=====================================================
   # Plot of CV survival probability curves (without) p-values
   # WIHS clinical dataset
   #=====================================================
   plot_boxkm(object = real1,
              main = "CV survival probability curves \n (clinical dataset - without p-values)",
              xlab = "Time", ylab = "Probability",
              nr=3, nc=5,
              col=2, lty=1, lwd=0.5, cex=0.5,
              device = NULL, 
              horizontal = TRUE)
```
![CV peeling survival probability curves for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_survival probability curves_clinical_dataset-1.png)
![CV peeling survival probability curves for clinical dataset](https://github.com/jedazard/PRIMsrc/blob/master/inst/doc/Wiki/CV_survival probability curves_clinical_dataset-2.png)

```{r, echo=TRUE}
   #=====================================================
   # Plot of CV survival probability curves (without p-values)
   # WIHS clinical dataset
   #=====================================================
   plot_boxkm(object = real1,
              main = "CV survival probability curves \n (clinical dataset - without p-values)",
              xlab = "Time", ylab = "Probability",
              nr=3, nc=5,
              col=2, lty=1, lwd=0.5, cex=0.5,
              device = "PS", 
              file = "CV_survival_probability_curves_clinical_dataset", 
              path=getwd(),
              horizontal = TRUE, width = 9, height = 7)
```