### Goal

Consider a supervised setting, where the function of interest is a univariate response variable (discrete or continuous, censored or not) in a multivariate setting of input explanatory variables (continuous or discrete).

Denote by R^{_p_} a _p_-dimensional Euclidean space and _f_(**x**) the unknown target function of interest of input explanatory variables **x**=(**x**\_{1}, **x**\_{2}, … , **x**\_{p}) of support _S_ \subseteq R^{_p_}.

The goal is three fold :

* Characterize a sub-region _R_ \subseteq _S_ in the input space over which the target function _f_(**x**) is expected to have a local maximum (≠ noise). The region _R_ could be any smooth shape (e.g. a convex hull), possibly disjointed
* Determine which of the input variables (**x**\_{1}, **x**\_{2}, … , **x**\_{p}) are important/relevant in the above task
* Identify corresponding sub-groups of samples within region _R_

***
### Description

We chose to achieve these goals simultaneously by using a "Bump Hunting" approach. PRIMsrc implements a unified treatment of non-parametric Bump Hunting in Survival, Regression and Classification settings (SRC) using an algorithm derived from the Patient Rule Induction Method (PRIM), initially introduced by [Fisher & Friedman in 1999](http://link.springer.com/article/10.1023%2FA%3A1008894516817). PRIMsrc estimates the target region _R_ of interest where the response is larger (or smaller) than its average over the entire space. This is done by generating decision rules delineating an approximation of the region _R_, which is shaped in PRIMsrc as a hyper-dimensional box or hyper-rectangle, possibly disjointed.

***
### Assumptions

Assumptions are that the multivariate input variables can be discrete or continuous and the univariate response variable can be discrete (Classification), continuous (Regression) or a time-to event, possibly censored (Survival). It is intended to handle low and high-dimensional multivariate datasets, including the situation where the number of covariates _p_ exceeds or dominates the number _n_ of samples (_p_ > _n_ or _p_ >> _n_ paradigm).

***
### Applications

The problem of "Bump Hunting" covers mathematical / statistical tasks such as:
* Mode(s) Hunting
* Local/Global Extremum(a) Finding
* Subgroup(s) Identification
* Outlier(s) Detection
* …

Direct applications are multiple, such as:
* characterization and stratification of patient groups with respect to diagnostic and/or prognostic purposes with benefits in personalized and economical medicine
* system reliability analysis in engineering  
* duration analysis/modeling in economics
* event history analysis in sociology
* financial securities return
* insurance risk assessment
* …
