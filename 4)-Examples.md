(work in progress)




# A more realistic example

Illustration of the Survival Bump Hunting (SBH) search in a real dataset (WIHS data also found in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Real.1`]()**)

## Here is my data set
```{r}
#===================================================
# Loading the library and its dependencies
#===================================================
library("PRIMsrc")
#===================================================
# Use help for descriptions
#===================================================
data("Real.1", package="PRIMsrc")
?Real.1
head(Real.1)
```

## Original code for running a complete SBH procedure:
```{r}
#=====================================================
# Parameters
#=====================================================
A <- 1024
B <- 128
K <- 5
peelcriterion <- "lr"
L <- "NULL"
alpha <- 0.10
beta <- 0.05
minn <- 10

arg <- paste("beta=", beta, ",alpha=", alpha, ",minn=", minn, ",L=", L, ",peelcriterion=\"", peelcriterion, "\"", sep="")
```
Note that the parameters in `arg` come as a string of characters between double quotes, and that all parameter evaluations are separated by comas (see example).

```{r}
x <- dataset.17[ , -c(1,2), drop=F]
n <- nrow(x)
p <- ncol(x)
seed <- 777

#=====================================================
# Computation of combined CV statistics and p-values of the WIHS clinical dataset.
#=====================================================
CVCOMBREP.17 <- sbh(dataset=dataset.17,
                    cvtype="combined", cvcriterion="lrt", decimals=2,
                    B=B, K=K, A=A, vs=FALSE, cpv=TRUE, arg=arg,
                    parallel=TRUE, conf=conf, seed=seed)
summary(object=CVCOMBREP.17)
print(x=CVCOMBREP.17)
```
The `PRSP` object `CVCOMBREP.17` contains a number of values including the cross-validated fitted SBH model: a `list` with with 10 fields of cross-validated estimates:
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

See examples below: 

```{r,echo=FALSE}
# Cross-validated covariate traces
CVCOMBREP.17$cvfit$cv.trace

# Cross-validated decision rules
CVCOMBREP.17$cvfit$cv.rules$frame

# Cross-validated highest-risk box/group statistics
CVCOMBREP.17$cvfit$cv.stats
```

## Plots:
```{r,fig.width=4,fig.height=3}
#=====================================================
# Plot of CV tuning profiles of the WIHS clinical dataset.
#=====================================================
plot_profile(object=CVCOMBREP.17,
             main=paste("Replicated combined CV tuning profiles for dataset #17", sep=""),
             xlab="Peeling Steps", ylab="Mean Profiles",
             device="PS", file="Replicated combined CV tuning profiles for dataset #17",
             path=paste(HOME.path, RESULT.path, sep=""),
             horizontal=FALSE, width=8.5, height=5.0)
```
This code will generate the following tuning profiles plot:
![Replicated combined CV tuning profiles for dataset #17](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Tuning_dataset_17.jpg)

```{r,fig.width=5,fig.height=5}
#=====================================================
# Plot of replicated CV peeling trajectories
#=====================================================
plot_boxtraj(object=CVCOMBREP.17,
             main=paste("Replicated combined CV peeling trajectories for dataset #17", sep=""),
             toplot=c(1,4),
             device="PS", file="Replicated combined CV peeling trajectories for dataset #17",
             path=paste(HOME.path, RESULT.path, sep=""),
             horizontal=FALSE, width=8.5, height=8.5)
```
This code will generate the following peeling trajectories plot:
![Replicated combined CV peeling trajectories for dataset #17](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Peeling_dataset_17.jpg)

```{r,fig.width=5,fig.height=5}
#=====================================================
# Plot of replicated combined CV trace plots of covariate importance
#=====================================================
plot_boxtrace(object=CVCOMBREP.17,
              center=TRUE, scale=FALSE,
              main=paste("Replicated combined CV trace plots of covariate importance for dataset #17", sep=""),
              toplot=c(1,4),
              ylab="(centered) Covariate Range",
              device="PS", file="Replicated combined CV trace plots of covariate importance for dataset #17",
              path=paste(HOME.path, RESULT.path, sep=""),
              horizontal=FALSE, width=8.5, height=8.5)
```
This code will generate the following trace plots of covariate importance:
![Replicated combined CV trace plots of covariate importance for dataset #17](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Trace_dataset_17.jpg)

```{r,fig.width=5,fig.height=3}
#=====================================================
# Plot of replicated combined CV survival probability curves with p-values
#=====================================================
plot_boxkm(object=CVCOMBREP.17,
           main=paste("Replicated combined CV survival probability curves for dataset #17", sep=""),
           xlab="Survival Time", ylab="Survival Probability",
           device="PS", file="Replicated combined CV survival probability curves for dataset #17",
           path=paste(HOME.path, RESULT.path, sep=""),
           horizontal=TRUE, width=11, height=8.5)
```
This code will generate the following survival probability curves plot:
![Replicated combined CV survival probability curves for dataset #17](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Survival_dataset_17.jpg)