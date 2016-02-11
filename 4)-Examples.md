(in progress)




# A more realistic example

Illustration of the Survival Bump Hunting search in a real dataset (WIHS data also found in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Real.1`]()**)


# Cross-validated decision rules (top) and highest-risk box/group statistics (bottom) of the WIHS clinical dataset.
```r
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
