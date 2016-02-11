### Goal

Consider a supervised setting, where the function of interest is a univariate response variable (discrete or continuous, censored or not) in a multivariate setting of input explanatory variables (continuous or discrete).

Denote by R^{_p_} a _p_-dimensional Euclidean space and _f_(**x**) the unknown target function of interest of input explanatory variables **X**=(**x**\_{1}, **x**\_{2}, … , **x**\_{p}) of support _S_ \subseteq R^{_p_}.

The goal is three fold :

* Characterize a sub-region _R_ \subseteq _S_ (nor necessarily contiguous) over which the target function _f_(**x**) is expected to have a ‘real’ local maximum (≠ noise). The region _R_ could be any smooth shape (e.g. a convex hull), possibly disjointed
* Determine which of the input variables (**x**\_{1}, **x**\_{2}, … , **x**\_{p}) are important/relevant in the above task
* Identify corresponding sub-groups of samples within region _R_

### Description

We chose to achieve these goals simultaneously using an non-parametric approach known as Bump Hunting. To do so, PRIMsrc implements a unified treatment of Bump Hunting in Survival, Regression and Classification settings (SRC) by an algorithmic method derived from the Patient Rule Induction Method (PRIM), initially introduced by [Fisher & Friedman in 1999](http://link.springer.com/article/10.1023%2FA%3A1008894516817). The method approximates the target region _R_ of interest in the input space, where the response is larger than its average over the entire space. This is done by generating decision rules delineating the region _R_, where the region is shaped as a hyper-dimensional box or hyper-rectangle, possibly disjointed.

### Assumptions

Assumptions are that the multivariate input covariates can be discrete or continuous and the univariate response variable can be discrete (Classification), continuous (Regression) or a time-to event, possibly censored (Survival). It is intended to handle low and high-dimensional multivariate datasets, including the situation where the number of covariates _p_ exceeds or dominates the number _n_ of samples (_p_ > _n_ or _p_ >> _n_ paradigm).

### Applications

Direct applications are in:
* characterization and stratification of patient groups with respect to diagnostic and/or prognostic purposes
* system reliability analysis in engineering with benefits in personalized and economic medicine 
* duration analysis/modeling in economics
* event history analysis in sociology
* financial securities return
* insurance risk assessment
…
