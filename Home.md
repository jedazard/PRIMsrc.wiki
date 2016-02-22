***
### _Description_
Welcome to the Wiki webpage of PRIMsrc! This Wiki webpage lays out the roadmap of the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) project, shows the current status, provides support (usage and development), documents with examples and illustrates usage with publications and case studies. It currently is under initial setup/construction, so come back soon. Now, if you are interested in improving PRIMsrc right now, please start editing it as you see fit. 

The Wiki page can be edited in any format supported by [GitHub Markup](https://github.com/github/markup) including Markdown (default). See the "Edit mode" drop-down menu in the editor. You can use the Wiki toolbar to create and include content on a page. To add a new page simply reference it within brackets, e.g.: [SamplePage]. Use the [Wiki GitHub Guide](https://guides.github.com/features/wikis/) for help.

Thanks for your contribution!
;-)

***
### _Formal Goal_

Consider a supervised setting, where the target function of interest is a response vector of a multivariate vector of input explanatory variables.

Denote by R<sup>_p_</sup> a _p_-dimensional Euclidean space and _f_(**x**) the unknown target function of interest of input explanatory variables **x**=(**x**<sub>1</sub>, **x**<sub>2</sub>, … , **x**<sub>_p_</sub>) of support _S_ \subseteq R<sup>_p_</sup>.

The goal is three fold :

* Characterize a sub-region _R_ \subseteq _S_ in the input space over which the target function _f_(**x**) is expected to have a local and/or global maximum (minimum). This is broader than finding the modal (anti-modal) regions, because _f_(**x**) can be e.g. a regression function, that is, not necessarily a probability distribution function. The region _R_ could be any smooth shape (e.g. a convex hull), possibly disjointed
* Determine which of the input variables (**x**<sub>1</sub>, **x**<sub>2</sub>, … , **x**<sub>_p_</sub>) are important/relevant in the process
* Identify corresponding sub-groups of samples within region _R_

Examples below in the case of a one-dimensional or two-dimensional case:    
![Goal](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Goal.jpg)   

   

----------------------------------------------------------- | -----------------------------------------------------------
Schematic representation of a target function _f_(**x**)    | Example where the target function is joint   
that is a regression function (line) in _p_ = 1.  The       | density probability function _pdf_(**x**<sub>1</sub>, **x**<sub>2</sub>)     
solution region _R_ (shown in red) corresponds to an        | (surface) simulated from a mixture of bivariate   
interval where _f_(**x**) assumes larger average values     | normal distributions in _p_ = 2. In   
than over the entire support.                               | higher-dimensional spaces, it is not uncommon    
                                                            | to find a solution region _R_ that can be complex,   
                                                            | i.e. any smooth shape such as a convex hull, 
                                                            | possibly disjointed.  

***
### _Estimation_

We chose to achieve these goals simultaneously by using a non-parametric Bump Hunting approach. PRIMsrc implements a unified treatment of Bump Hunting in Survival, Regression and Classification settings (SRC) using an algorithm derived from the Patient Rule Induction Method (PRIM), initially introduced by Fisher & Friedman in 1999 [(see publications list on the Wiki page)](https://github.com/jedazard/PRIMsrc/wiki/4\)-Publications). PRIMsrc estimates the target region _R_ of interest by generating decision rules delineating a region in the multi-dimensional predictor space where the response is larger (or smaller) than its average over the entire space. In PRIMsrc, the approximation of the region _R_ is shaped as a hyper-dimensional box or hyper-rectangle, parallel to the coordinate axes and possibly disjointed.

***
### _Assumptions_

Assumptions are that the multivariate inputs are assumed to be real-valued, discrete or continuous variables, and the response variable is assumed to be a univariate real-valued, bounded function that can take on discrete (Classification), continuous (Regression) or a censored time-to event (Survival) values. 

It is intended to handle low and high-dimensional multivariate datasets, including the situation where the number of covariates _p_ exceeds or dominates the number _n_ of samples (_p_ > _n_ or _p_ >> _n_ paradigm).

***
### _Map_
* [[1) Roadmap | 1) Roadmap]]
* [[2) Documentation and Manual | 2) Documentation and Manual]]
* [[3) Examples | 3) Examples]]
* [[4) Publications | 4) Publications]]
* [[5) Case Studies | 5) Case Studies]]
* [[6) FAQ | 6) FAQ]]
* [[7) How to Improve PRIMsrc | 7) How to Improve PRIMsrc]]
* [[8) Ways to support PRIMsrc | 8) Ways to support PRIMsrc]]

***
### _Acknowledgements_
I want to thank Wiki contributors of the [`ggplo2`](https://github.com/hadley/ggplot2) package by [Hadley Wickham](http://had.co.nz/). Thanks also to professional photographer [Bill Wight CA] (https://www.flickr.com/photos/wwwca/) for the nice illustration picture on the [Project Website](http://jedazard.github.io/PRIMsrc/). 