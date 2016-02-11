(in progress)




# A more realistic example

Illustration of the Survival Bump Hunting search in a real dataset (WIHS data also found in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Real.1`]()**)

```r
A <- 1024
B <- 128
K <- 5

# SBH
peelcriterion <- "lr"
L <- "NULL"
alpha <- 0.10
beta <- 0.05
minn <- 10
fdr <- NULL
thr <- NULL

arg <- paste("beta=", beta, ",alpha=", alpha, ",minn=", minn, ",L=", L, ",peelcriterion=\"", peelcriterion, "\"", sep="")
x <- dataset.17[ , -c(1,2), drop=F]
n <- nrow(x)
p <- ncol(x)
seed <- 777

#=====================================================
# Computation of combined CV statistics and p-values
#=====================================================
CVCOMBREP.17 <- sbh(dataset=dataset.17,
                    cvtype="combined", cvcriterion="lrt", decimals=2,
                    B=B, K=K, A=A, vs=FALSE, cpv=TRUE, arg=arg,
                    parallel=TRUE, conf=conf, seed=seed)
summary(object=CVCOMBREP.17)
print(x=CVCOMBREP.17)

#=====================================================
# Plot of replicated CV peeling trajectories
#=====================================================
plot_boxtraj(object=CVCOMBREP.17,
             main=paste("Replicated combined CV peeling trajectories for dataset #17", sep=""),
             toplot=c(1,4),
             device="PS", file="Replicated combined CV peeling trajectories for dataset #17",
             path=paste(HOME.path, RESULT.path, sep=""),
             horizontal=FALSE, width=8.5, height=8.5)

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

#=====================================================
# Plot of replicated combined CV survival probability curves with p-values
#=====================================================
plot_boxkm(object=CVCOMBREP.17,
           main=paste("Replicated combined CV survival probability curves for dataset #17", sep=""),
           xlab="Survival Time", ylab="Survival Probability",
           device="PS", file="Replicated combined CV survival probability curves for dataset #17",
           path=paste(HOME.path, RESULT.path, sep=""),
           horizontal=TRUE, width=11, height=8.5)

#=====================================================
# Plot of CV tuning profiles
#=====================================================
plot_profile(object=CVCOMBREP.17,
             main=paste("Replicated combined CV tuning profiles for dataset #17", sep=""),
             xlab="Peeling Steps", ylab="Mean Profiles",
             device="PS", file="Replicated combined CV tuning profiles for dataset #17",
             path=paste(HOME.path, RESULT.path, sep=""),
             horizontal=FALSE, width=8.5, height=5.0)

# Cross-validated decision rules (top) and highest-risk box/group statistics (bottom) of the WIHS clinical dataset.
CVCOMBREP.17$cvfit$cv.trace
CVCOMBREP.17$cvfit$cv.rules$frame
CVCOMBREP.17$cvfit$cv.stats
```


## Original code:
```{r,echo=FALSE}
# Cross-validated tuning profile of the WIHS clinical dataset.
plot_profile(object=CVCOMBREP.17,
             main=NULL,
             xlab="Peeling Steps", ylab="Mean Profiles",
             add.legend=FALSE,
             device="PS", file=paste("/Figure09", sep=""),
             path=paste(HOME.path, SADM.path, sep=""),
             horizontal=FALSE, width=6.0, height=4.0, paper="special")
```
## Plot:
This code will generate the following plot:
![real](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Real.ps)
