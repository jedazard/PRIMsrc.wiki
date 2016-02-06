***
Welcome to Wiki PRIMsrc!

This is the future place that will lay out the roadmap of my project, show the current status, document usage with examples, illustrate with publications and case studies that used [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) and provide support. It is currently under initial setup/construction, so come back soon, but if you are interested in improving PRIMsrc right now, start editing it and thanks for your contribution!
;-)
***
_Acknowledgements_: I want to thank Hadley Wickham for his package [`ggplo2`](https://github.com/hadley/ggplot2) and contributors on his Wiki pages.

Thanks also to [Bill Wight] (http://pixdaus.com/files/items/pics/8/93/169893_4e83b219eb3ade3348cc11f7cb81bff3_large.jpg) for this picture below (that I've edited a bit). The sunshine over the mountain picks illustrates how light can uncover structures or extreme heights just like we do with PRIMsrc in data bump hunting.
![Bump/Heights Hunting](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/pic/Purple_Mountain_Magesties.jpg)
***

* [[Why use PRIMsrc]]? 
* [[Ways to support PRIMsrc]]
* [[How to improve PRIMsrc documentation|Improving the PRIMsrc documentation]]
* [[Publications with PRIMsrc|Publications]]
* [[PRIMsrc case studies|Cases]]
* [[Roadmap|Roadmap]]
* [[FAQ]]

===============
### Description

PRIMsrc performs a unified treatment of Bump Hunting by Patient Rule Induction Method (PRIM) in Survival, Regression and Classification settings (SRC). The method generates decision rules delineating a region in the predictor space, where the response is larger than its average over the entire space. The region is shaped as a hyper-dimensional box or hyper-rectangle that is not necessarily contiguous. 

Assumptions are that the multivariate input covariates can be discrete or continuous and the univariate response variable can be discrete (Classification), continuous (Regression) or a time-to event, possibly censored (Survival). It is intended to handle low and high-dimensional multivariate datasets, including the situation where the number of covariates exceeds or dominates that of samples (p > n or p >> n paradigm). 

============
### Branches

The default branch (master) hosts the current development release (version 
0.6.3) of the survival bump hunting procedure that implements the case of a 
survival response. At this point, this version is also restricted to a 
directed peeling search of the first box covered by the recursive coverage 
(outer) loop of our Patient Recursive Survival Peeling (PRSP) algorithm. New 
features will be added soon as they are available. 

The main function relies on an optional variable pre-selection procedure that is run before the PRSP algorithm. 
At this point, this is done by a cross-validated penalization of the partial likelihood using the R package [`glmnet`](https://cran.r-project.org/web/packages/glmnet/index.html).

In this version, the bump hunting procedure and the cross-validation procedures that control the model size and model peeling length are carried out by two separate procedures within a single main function `sbh()` that generates a unique S3-class object 'PRSP'.  

============================
### Documentation and Manual

All the codes are in the R folder and a manual (PRIMsrc.pdf) details the end-user functions. At this stage and for simplicity, there is a unique end-user main function for fitting a cross-validated Survival Bump Hunting model (sbh(...)). There are 4 end-user specific plotting functions (`plot_****(...)`) along with 4 S3-generic functions: `summary(...)`, `predict(...)`, `plot(...)` and `print(...)`. 
Available are also 5 synthetic datasets and 2 real datasets including altogether low and high-dimensional situations (for p < n, p > n and p >> n cases). See the "PRIMsrc-package" introduction section of the manual for more details and examples.

============================
### Documentation and Manual

All the codes are in the R folder and a manual (PRIMsrc.pdf) details the end-user functions. At this stage and for simplicity, there is a unique end-user main function for fitting a cross-validated Survival Bump Hunting model (sbh(...)). There are 4 end-user specific plotting functions (`plot_****(...)`) along with 4 S3-generic functions: `summary(...)`, `predict(...)`, `plot(...)` and `print(...)`. 
Available are also 5 synthetic datasets and 2 real datasets including altogether low and high-dimensional situations (for p < n, p > n and p >> n cases). See the "PRIMsrc-package" introduction section of the manual for more details and examples.

================
### Installation

- To install PRIMsrc from CRAN, simply download and install the current version (0.6.3) from the CRAN repository:

install.packages("PRIMsrc")

- Alternatively, you can install the most up-to-date version (0.6.3) from GitHub, using devtools:

install.packages("devtools")

library("devtools")

devtools::install_github("jedazard/PRIMsrc")

================
### Requirements

PRIMsrc 0.6.3 requires R-3.0.2 (2013-09-25). It was built and tested under R-devel (2015-11-04 r69597) and Travis CI. 

Installation has been tested on Windows, Linux, OSX and Solaris platforms. 
See [CRAN Package Check Results](https://cran.r-project.org/web/checks/check_results_PRIMsrc.html).

=========
### Usage

- To load the PRIMsrc library in an R session and start using it:

library("PRIMsrc")

- Check the package news with the R command:

PRIMsrc.news()

- Check on how to cite the package with the R command:

citation("PRIMsrc")

etc...
