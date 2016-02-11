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


This code will not run, but allows you to include a block of R text in the final document (with pretty syntax highlighting):
```{r,eval=FALSE}
f <- function(x) {
  # code would go here...
}
```


# A more realistic example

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
