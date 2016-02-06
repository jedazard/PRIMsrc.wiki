***
Welcome to Wiki PRIMsrc!

This is the future place that will lay out the roadmap of my project, show the current status, document usage with examples, illustrate with publications and case studies that used [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) and provide support. It is currently under initial setup/construction, so come back soon, but if you are interested in improving PRIMsrc right now, start editing it and thanks for your contribution!
;-)
***
_Acknowledgements_: I want to thank Hadley Wickham for his package [`ggplo2`](https://github.com/hadley/ggplot2) and contributors on his Wiki pages.

Thanks also to [Bill Wight] (http://pixdaus.com/files/items/pics/8/93/169893_4e83b219eb3ade3348cc11f7cb81bff3_large.jpg) for this picture below (that I've edited a bit). The sunshine over the mountain picks illustrates how light can uncover structures or extreme heights just like we do with PRIMsrc in data bump hunting.
***

![Bump/Heights Hunting](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/pic/Purple_Mountain_Magesties.jpg)

# PRIMsrc: 

* [[Why use PRIMsrc]]? 
* [[Ways to support PRIMsrc]]
* [[How to improve PRIMsrc documentation|Improving the PRIMsrc documentation]]
* [[Publications with PRIMsrc|Publication-list]]
* [[PRIMsrc case studies|Cases-list]]
* [[Roadmap]]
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


### Publications using PRIMsrc

[CRAN release (2015-07-28)](https://cran.r-project.org/web/packages/PRIMsrc/index.html) with change log [here](https://cran.r-project.org/web/packages/PRIMsrc/NEWS).

Open access to companion papers (accepted for publication):

- [Statistical Analysis and Data Mining (2015-12-09)](http://onlinelibrary.wiley.com/journal/10.1002/(ISSN)1932-1872). 
The American Statistical Association (ASA) Affiliated Data Science Journal (to appear).

- [arXiv v1:v8 (2015-01-16 : 2015-11-20)](http://arxiv.org/abs/1501.03856). 
The Cornell University Library Archives.

- [JSM (2015)](https://www.amstat.org/membersonly/proceedings/2015/data/assets/pdf/233927.pdf). 
The ASA Proceedings of the annual Joint Statistical Meetings (Seattle, WA, USA).

- [JSM (2014)](https://www.amstat.org/membersonly/proceedings/2014/data/assets/pdf/312982_90342.pdf). 
The ASA Proceedings of the annual Joint Statistical Meetings (Boston, MA, USA).


### PRIMsrc case studies
