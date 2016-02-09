=================
### Documentation

All the codes are in the R folder and a manual (PRIMsrc.pdf) details the end-user functions. At this stage and for simplicity in the master branch, there is a unique end-user main function for fitting a cross-validated Survival Bump Hunting model (sbh(...)). There are 4 end-user specific plotting functions (`plot_****(...)`) along with 4 S3-generic functions: `summary(...)`, `predict(...)`, `plot(...)` and `print(...)`. 
Available are also 5 synthetic datasets and 2 real datasets including altogether low and high-dimensional situations (for p < n, p > n and p >> n cases). See the "PRIMsrc-package" introduction section of the manual for more details and examples.

=========
### Usage

* To load the PRIMsrc library in an R session and start using it:

`library("PRIMsrc")`

* Check the package news with the R command:

`PRIMsrc.news()`

* Check on how to cite the package with the R command:

`citation("PRIMsrc")`

etc...

============
### Examples