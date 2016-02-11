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


# A slightly more realistic example

```{r,echo=FALSE}
# This block is hidden because it's ugly - generate a data set
n <- 40
set.seed(1)
x <- runif(n)
g <- sample(2, n, replace=TRUE)
y <- rnorm(n, x) + g
d <- data.frame(x, y, group=g)
rm(n, x, y, g)
```
