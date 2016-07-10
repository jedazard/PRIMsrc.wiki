Here, we show some computational considerations for the package `PRIMsrc`. Codes and results shown are those used and produced by `PRIMsrc` while carrying out a Survival Bump Hunting (SBH) search in a synthetic and real-world datasets.

First, load the package `PRIMsrc` with two additional packages `lineprof` and `microbenchmark` for code profiling:  

```{r, echo = TRUE}
   #==============================================================
   # Loading the `PRIMsrc` library and two more for code profiling
   #==============================================================
   library("PRIMsrc")
   library("lineprof")
   library("microbenchmark")
```

#### Data
In this cas study, we simulate the data with _n_ observations in a _p_ dimensional space as in  [[Examples | 4) Examples]], from an exponential survival model where hazards are proportional to covariates main effects.


