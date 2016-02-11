(in progress)



## Original code:

```r
library(ggplot2)
p <- ggplot(mtcars, aes(mpg, wt, colour = factor(cyl))) + geom_point() + facet_grid(vs ~ am, scales = "free") +
  opts(title="Title",  panel.margin=unit(2, "line"), plot.margin = unit(rep(3, 4), "lines"))

vp <- viewport(width=0.9, height=0.9)
grid.newpage()
print(p, vp=vp)
grid.rect(vp=vp, gp=gpar(lty=2))
```



# A more realistic example

Illustration of the Survival Bump Hunting search in a real dataset (WIHS data also found in the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) package as demo dataset **[`Real.1`]()**)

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
This code will generate the following plot:
![real](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Real.ps)
