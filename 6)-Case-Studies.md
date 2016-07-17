Here, we show some computational considerations for the package `PRIMsrc`. Codes and results shown are those used and produced by `PRIMsrc` while carrying out a Survival Bump Hunting (SBH) search in a synthetic dataset.

In this case study, we simulate the data with _n_ observations in a _p_ dimensional space as in  [[Examples | 4) Examples]], from an exponential survival model where hazards are proportional to covariates main effects.

***
## Computational Complexity Considerations
***
The "Patient Recursive Survival Peeling" (PRSP) algorithm, being based on PRIM, is by design a less "greedy" recursive (peeling) algorithm as compared to a similar recursive (partitioning) algorithm as CART ([[see reference #1 in | 5) Publications]]). The reason is that, in CART, the data reduces at an exponential rate as the space undergo partitioning (typically by binary splits) as opposed to a more patient rate in decision boxes (typically by a controlled quantile). In this sense, bump hunting by recursive peeling may be a more efficient way to learn from the data.

Specifically, using previous notations, CART takes $L_{CART}(n) = \log_{2}(n)-1$ split steps with splits of equal size, whereas PRIM takes at most $L_{PRIM}(\alpha_{0},\beta_{0}) = \left\lceil \frac{\log(\beta_{0})}{\log(1-\alpha_{0})} \right\rceil$ peeling steps for peeling meta-parameters $\alpha_{0}$ and $\beta_{0}$ (see section \ref{estimation} and \cite{Friedman_1999} for details). In fact, the maximal number of peeling steps is achieved when one observation is peeled at each step, i.e. when $\alpha_{0} = \frac{1}{n}$ and when the box support reduces to a single data point, i.e. when $\beta_{0} = \frac{1}{n}$; in which case, $L_{PRIM}(n) = \left\lceil \frac{\log(\frac{1}{n})}{\log(1-\frac{1}{n})} \right\rceil$. For example, with $n=128$, $L_{CART}(n) = 6 \ll L_{PRIM}(n) = 619$.

Considering the trained box $\hat{B}_{m,l(k)}$ at step $(m,l)$ of the box covering/induction sequence that is constructed from training set $\mathcal{L}_{(k)}$ of sample size, denoted here $n$ (see sections \ref{resampling}), where $M,L$ are the number of covering and peeling/pasting steps of the backfitting algorithm, respectively (see section \ref{survestimation}), it can be shown that the computational complexity of finding the complete box sequence $\{\{\hat{B}_{m,l}\}_{l=1}^{L}\}_{m=1}^{M}$ by PRIM is of the order $O(MLpn\log(n))$ \cite{Friedman_1999, Hastie_2009, Dazard_2010a}. So, the overall complexity of a $B$-replicated Survival Bump Hunting by our PRSP algorithm is of the order $O(BMLpn\log(n))$, which can be prohibitive for large $B$.

***
## Code Profiling
***
First, load the package `PRIMsrc` with two additional packages `lineprof` and `microbenchmark` for code profiling:  

```{r, echo = TRUE}
   #==============================================================
   # Loading the `PRIMsrc` library and two more for code profiling
   #==============================================================
   library("PRIMsrc")
   library("lineprof")
   library("microbenchmark")
```

