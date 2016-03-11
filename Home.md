***
Welcome to the Wiki webpage of PRIMsrc! This Wiki webpage introduces what "Bump Hunting" is about and describes its current implementation in the software [`PRIMsrc`](https://github.com/jedazard/PRIMsrc). It lays out the roadmap of the project, shows the current development status, provides support (for usage and development), documents the software with manual and examples and illustrates usage with publications and case studies. 

The Wiki page is currently is under initial construction, so come back soon. If you are interested in improving PRIMsrc right now, please start editing it as you see fit (If you don't see an [Edit] button on the top right, you need to Sign in/up to Github).   

The Wiki page can be edited in any format supported by [GitHub Markup](https://github.com/github/markup) including Markdown (default). See the "Edit mode" drop-down menu in the editor. You can use the Wiki toolbar to create and include content on a page. To add a new page simply reference it within brackets, e.g.: [SamplePage]. Use the [Wiki GitHub Guide](https://guides.github.com/features/wikis/) for help.

Thanks for your contribution!
;-)


***
### _Description of Bump Hunting_

"Bump Hunting" refers to the procedure of mapping out local regions of the input (attribute/feature/predictor) space where a target function of interest, usually unknown, assumes larger (or smaller) values than its average over the entire space. [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) implements a generic rule-induction method to perform a "Bump Hunting" search in high-dimensional space. The method is derived from the Patient Rule Induction Method (PRIM), original introduced by Fisher and Friedman in 1999 ([[see Wiki References | 5) Publications]]). It generates simple decision rules delineating a region in the multi-dimensional input space, where the target function is unusually larger (or smaller).</p>
   
The problem of "Bump Hunting" covers mathematical / statistical tasks such as:
* Mode(s) Hunting
* Local/Global Extremum(a) Finding in Survival, Regression and Classification settings
* Subgroup(s) Identification
* Outlier(s) Detection
* …


***
### _Formal Goal of Bump Hunting_

Consider a supervised setting, where the unknown target function of interest is a response vector of a multivariate vector of input explanatory variables (attributes/features/predictors).

Denote by R<sup>_p_</sup> a _p_-dimensional Euclidean space and _f_(**x**) the target function of input explanatory variables **x**=(**x**<sub>1</sub>, **x**<sub>2</sub>, … , **x**<sub>_p_</sub>) of support _S_ \subseteq R<sup>_p_</sup>.

Considering a set of observations of (**x**,_f_(**x**)), the goal in Bump Hunting can be considered as one of function optimization.  It is three fold :

* Characterize a sub-region _R_ \subseteq _S_ in the input space over which the target function _f_(**x**) is expected to have a local and/or global maximum (minimum). This is broader than finding the modal (anti-modal) regions, because _f_(**x**) can be e.g. a regression function, that is, not necessarily a probability distribution function. The region _R_ could be any smooth shape (e.g. a convex hull), possibly disjointed
* Determine which of the input variables (**x**<sub>1</sub>, **x**<sub>2</sub>, … , **x**<sub>_p_</sub>) are important/relevant in the process
* Identify corresponding sub-groups of samples within region _R_

Examples below in the one-dimensional case of a regression function and two-dimensional case of a probability distribution function:    
![Goal](https://github.com/jedazard/PRIMsrc/blob/master/Wiki/Goal.jpg)   
<u>Left</u>: Schematic representation of a target function _f_(**x**) that is a regression function (line) in _p_ = 1.  The solution region _R_ (shown in red) corresponds to an interval where _f_(**x**) assumes larger average values (\bar _f_<sub>_R_</sub>) than over the entire support (\bar _f_<sub>_S_</sub>). <u>Right</u>: Example where the target function is a joint density probability function _pdf_(**x**<sub>1</sub>, **x**<sub>2</sub>) (surface) simulated from a mixture of bivariate normal distributions in _p_ = 2. In higher-dimensional spaces, it is not uncommon to find a solution region _R_ that can be complex, possibly disjointed.   


***
### _Estimation_

We [[(see authors) | 1) Authors]] chose to achieve these goals simultaneously by using a supervised non-parametric Bump Hunting approach. PRIMsrc implements a unified treatment of Bump Hunting in Survival, Regression and Classification settings (SRC) using a rule-induction algorithm derived from the Patient Rule Induction Method (PRIM), initially introduced by Fisher & Friedman in 1999 [[(see publications) | 5) Publications]]. 

PRIMsrc estimates the target region _R_ of interest by generating decision rules delineating a local region (possibly disjointed) in the multi-dimensional input space where the response is larger (or smaller) than its average over the entire space. In PRIMsrc, the approximation of the region _R_ is shaped as low-dimensional hyper-rectangle(s), parallel to the coordinate axes. Each of these is called a "box" and is defined by conjunctions ('AND'-rules) involving a usually restricted set of inputs, such as:

Rule of box (sub-region) 1:   
_t_<sub>11</sub><sup>-</sup> < **x**<sub>1</sub> < _t_<sub>11</sub><sup>+</sup>   
_t_<sub>21</sub><sup>-</sup> < **x**<sub>2</sub> < _t_<sub>21</sub><sup>+</sup>   
...   
_t_<sub>p1</sub><sup>-</sup> < **x**<sub>p</sub> < _t_<sub>p1</sub><sup>+</sup>   
   
Rule of box (sub-region) 2:   
_t_<sub>12</sub><sup>-</sup> < **x**<sub>1</sub> < _t_<sub>12</sub><sup>+</sup>   
_t_<sub>22</sub><sup>-</sup> < **x**<sub>2</sub> < _t_<sub>22</sub><sup>+</sup>   
...   
_t_<sub>p2</sub><sup>-</sup> < **x**<sub>p</sub> < _t_<sub>p2</sub><sup>+</sup>   

etc...   


***
### _Assumptions_

Assumptions are that the multivariate inputs are assumed to be real-valued, discrete or continuous variables, and the response variable is assumed to be a univariate real-valued, bounded function that can take on discrete, continuous or a censored time-to event values. 

It is intended to handle low and high-dimensional multivariate datasets, including the situation where the number of inputs _p_ exceeds or dominates the number _n_ of samples (_p_ > _n_ or _p_ >> _n_ paradigm).


***
### _Strengths and Weaknesses_

* 	Makes minimal assumptions about the data: PRIMsrc can handle continuous and categorical variables, along with missing values and high-dimensional situations.
* 	Supervised: PRIMsrc can target _desired_ responses including discrete (Classification), continuous (Regression) or a censored time-to event (Survival).
* 	Patient: PRIMsrc is less greedy than other rule-induction methods such as partitioning methods (e.g., CART).
* 	Interpretable: PRIMsrc generates simple conjunctive rules.   

However   
* 	In high-dimension, rules defining boxes may have many conditions making them less interpretable.
* 	If a single rule discovers a local optimum, it could get stuck in a sub-optimal region.
* 	Final disjunction (unions) of rules covering wider regions can be more tedious to interpret.


***
### _Why Use PRIMsrc?_

The fact that the method makes minimal assumptions about the date, gives the user easily interpretable rules and can target for desired responses (being supervised), makes it highly attractive to the user.
   
Unlike classical regression, classification and clustering problems, "Bump Hunting" is interested in:

* Understanding and characterizing newly identified sub-groups of samples and homogeneous sub-populations
* Discovering and describing sub-groups of samples and sub-populations with extreme behaviors
* Identifying and predicting future sub-groups of samples and sub-populations with extreme behaviors
* Customizing and/or targeting sub-groups of samples and sub-populations with extreme behaviors
* …

Multiple applications exist in an increasing range of problems spanning from medical, engineering, marketing, business analysis and materials research:

* personalized medicine (improved accuracy of diagnostication and/or prognostication)
* economical medicine (hot spotting)
* alternative drug/treatment indication (re-purposing)
* system reliability analysis in engineering
* duration analysis/modeling in economics
* event history analysis in sociology
* financial securities return
* insurance risk assessment
* …


***
### _Map_

* [[1) Authors | 1) Authors]]
* [[2) Roadmap | 2) Roadmap]]
* [[3) Documentation and Manual | 3) Documentation and Manual]]
* [[4) Examples | 4) Examples]]
* [[5) Publications | 5) Publications]]
* [[6) Case Studies | 6) Case Studies]]
* [[7) FAQ | 7) FAQ]]
* [[8) How to Improve PRIMsrc | 8) How to Improve PRIMsrc]]
* [[9) Ways to support PRIMsrc | 9) Ways to support PRIMsrc]]


***
### _Acknowledgements_

Project funded in part by the National Institute of Health - National Cancer Institute, Grant: [R01-CA160593](https://projectreporter.nih.gov/project_info_description.cfm?aid=8815105&icde=28511097&ddparam=&ddvalue=&ddsub=&cr=1&csb=default&cs=ASC) awarded to J.Sunil Rao/J-E. Dazard (co-PIs). This work was also made possible thanks to the help of [Alberto Santana, MBA](http://epbiwww.case.edu/index.php/people/staff/108-alberto) \(Analyst Programmer, CWRU\) and the [High Performance Computing Resource](https://sites.google.com/a/case.edu/hpc-upgraded-cluster/home) in the Core Facility for Advanced Research Computing at Case Western Reserve University. Thanks also to Wiki contributors of the [`ggplo2`](https://github.com/hadley/ggplot2) package by [Hadley Wickham](http://had.co.nz/).