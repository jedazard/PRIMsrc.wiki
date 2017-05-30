The current version of `PRIMsrc` is a development release that only implements the case of a survival response, or "Survival Bump
Hunting" (SBH). See the corresponding [[publications | 5) Publications]] by Dazard _et al_. At this point, SBH is also restricted to
a directed peeling search of the first box covered by the recursive coverage (outer) loop of our Patient Recursive Survival Peeling
(PRSP) algorithm. New features will be added soon as they are available.

The package relies on an optional variable screening (pre-selection) procedure that is run before the PRSP algorithm and final variable usage (selection) procedure is done. 
This is done by four possible cross-validated variable screening (pre-selection) procedures offered to the user from the main end-user survival Bump Hunting function `sbh()`. 
At this point, the user can choose between:

   + Univariate Patient Recursive Survival Peeling algorithm (default of package `PRIMsrc`)
   + Penalized Censored Quantile Regression (by Semismooth Newton Coordinate Descent algorithm adapted from package `hqreg`)
   + Penalized Partial Likelihood (adapted from package `glmnet`)
   + Supervised Principal Component Analysis (adapted from package `superpc`)

In this version, the Cross-Validation (CV) procedure and Bump Hunting procedures that control model size (#covariates) and model complexity (#peeling steps), respectively, 
to fit the Survival Bump Hunting model, are carried out internally by two consecutive tasks within a single main end-user survival Bump Hunting function `sbh()`. 
The returned S3-class `sbh` object contains cross-validated estimates of all the decision-rules of used covariates and all other statistical quantities of interest 
at each iteration of the peeling sequence (inner loop of the PRSP algorithm). This enables the graphical display of results of profiling curves for model selection/tuning, 
peeling trajectories, covariate traces and survival distributions (See the corresponding [[publication | 5) Publications]] by Dazard _et al_ for details). 

The package `PRIMsrc` offers a number of options for the number of replications of the fitting procedure to be perfomed: _B_; 
the type of _K_-fold cross-validation desired: (replicated)-averaged or-combined; as well as the peeling and cross-validation critera 
for model selection/tuning, and a few more parameters for the PRSP algorithm. The package takes advantage of the 
R packages `parallel` and `snow`, which allows users to create a parallel backend within an R session, enabling access to a cluster 
of compute cores and/or nodes on a local and/or remote machine(s) with either. 
The package supports two types of communication mechanisms between master and worker processes: 'Socket' or  'Message-Passing Interface' ('MPI').


***
### Branches

This branch (master) is the  default one, that hosts the current development release (version 0.7.0) of the survival bump hunting procedure that implements the case of a survival response. 

The second branch (unified) will host the future complete version of the code (version 1.0.0), including undirected peeling search derived from the 
Patient Rule Induction Method (PRIM), that will allow the unified treatment of bump hunting for every type of common response: Survival, Regression and Classification (SRC).


The default branch (['master'](https://github.com/jedazard/PRIMsrc/tree/master) hosts the current development release (version 0.7.0) 
of the survival bump hunting procedure that implements the case of a survival response.  Note that `PRIMsrc` is still a non-production release 
and that version 0.7.0 implements significant user-visible changes. Check details of new features, changes, and bug fixes in the Release Notes below.

The second branch ['unified'](https://github.com/jedazard/PRIMsrc/tree/unified) will host the future complete version of the code (version 1.0.0), 
including undirected peeling search derived from the Patient Rule Induction Method (PRIM), and unified treatment of bump hunting for every type of common response: 
Survival, Regression and Classification (SRC).


***
### Release Notes Since Initial release to CRAN on 2015-07-28:
(Also available in the log file [NEWS](https://github.com/jedazard/PRIMsrc/blob/master/inst/NEWS))

============
#### Date : 2015-07-28 : RELEASE 0.5.7
* Compliance with new R CMD check, which now checks code usage via 'codetools'.
  Functions and packages from default packages other than base which are used in the package
  code are now imported via the package namespace file (NAMESPACE).
  Added new field 'Imports' in the package description file (DESCRIPTION)
  to match the functions and packages newly imported via NAMESPACE.
* Added Cumulative Hazard Summary statistic (derived from the Nelson-Aalen estimator)
  as new peeling criterion option in the PRSP algorithm.
* Built and tested under R-devel (2015-07-20 r68705).
* Initial release to CRAN and update to GitHub.

============
#### Date : 2015-08-28 : RELEASE 0.5.8
* Removed pre-selection of variables (covariates) by regular Cox-regression
  and made the remaining Elastic-Net pre-selection of variables optional by
  passing an additional argument in the main function sbh().
* Main function `sbh()` now returns the parameters used for configuring the parallelization.
* Replaced real dataset #2 of breast cancer data with lung cancer data for reason of size.
* Added S3-generic `print` function and updated S3-generic `summary` function.
* Created a new internal subroutine cv.presel() for (optional) variable pre-selection.
* Changed main argument of plot functions from `x` to `object`.
* Minor corrections in the manual.
* Built and tested under R-devel (2015-08-02 r68804) and release update to GitHub.

============
#### Date : 2015-09-07 : RELEASE 0.5.9
* Replaced plotting function plot_scatter(...) by S3-generic `plot` function.
* Corrected all plotting functions for the case of a NULL graphical device.
* Cross-validated estimates of box endpoint quantities of interest now contains
  sample size for all peeling steps.
* Minor updates and corrections in the outputs of S3-generic functions.
* Minor updates and corrections in the documentation file and manual.
* Built and tested under R-devel (2015-08-02 r68804) and release update to GitHub.

============
#### Date : 2015-09-15 : RELEASE 0.6.0
* The matrix of original dataset is now returned by the main function sbh()
  and not the submatrix of pre-selected covariates only.
* Corrected bugs in the output of main function sbh():
  . the returned vectors of `pre-selected` and `used` covariates are now in reference
    to the original index of variables.
  . the value of traces and rules are now matched accordingly.
  . plot_boxtraj() and plot_boxtrace() are now corrected accordingly.
* The value of `object$cvfit$cv.trace` of the `PRSP` object that is returned
  by the main function sbh() now only contains the vector of the modal trace values
  of covariate usage at each step.
* Updated S3-generic 'summary' and 'print' functions.
* Minor updates and corrections in the documentation file and manual.
* Built and tested under R-devel (2015-09-14 r69384) and release update to GitHub.

============
#### Date : 2015-10-11 : RELEASE 0.6.2
* Rename example datasets #4 and #5 into #1b and #4, respectively,
  for consistency with companion article.
* Added argument `decimals` to main function sbh() to output results in
  user-specified significant decimals.
* Added examples for all S3-generic functions.
* Corrected output of decision rules in S3-generic `print` function in case `vs=TRUE`.
* Renamed results 'varsign`, `selected` and `used` to 'CV.sign`, `CV.selected` and `CV.used` and
  moved them to `cvfit` field of return `PRSP` object.
* Minor improvement in output plot axes names of plot_boxtrace() function.
* Updates of corresponding modifications in the documentation file and manual.
* Built and tested under R-devel (2015-09-14 r69384) and release update to GitHub.

============
#### Date : 2015-11-16 : RELEASE 0.6.3
* Changed random splitting in the cross-validation step to random stratified splitting
  with/by conservation of events.
* Changed default values of metaparameters `alpha` to 0.05 (instead of 0.10)
                                            `minn` to 5    (instead of 10).
* Modified computation of replicated cross-validated maximal peeling length in order to avoid
  getting below the minimal box support threshold (i.e. the greater of `beta*n` or `minn`)
  that could occur when combining results from the cross-validation loops and replicates.
* Corrected behaviors in case `n` is less than `minn` and `n` is equal to `minn`.
* Corrected minor errors in list2array() and list2mat() internal functions.
* Corrected minor errors in plot() and predict() S3-generic functions.
* Updates in the manual file, including added explanation about the outputs of
  averaged covariate traces, box membership indicators and box decision rules.
* Updates in the CITATION file.
* Built and tested under R-devel (2015-11-04 r69597) and release update to GitHub.

============
#### Date : 2017-05-28 : RELEASE 0.7.0
#### SIGNIFICANT USER-VISIBLE CHANGES
- Renamed class object `PRSP` by `sbh`.
- Renamed input value `arg` by `cvarg`.
- Renamed input value `cpv` by `pv`.
- Renamed input value of `parallel` by `parallel.rep` and added two more parallelization options 
  `parallel.vs` and `parallel.pv` for variable screening (pre-selection) 
  and computation of p-values, respectively.
- Renamed output value `selected` by `screened`.
- Removed input value `cvcriterion`. Now specified in `cvarg` (see below).
- Removed options `NULL` and `none` from cross-validation type `cvtype` and criterion `cvcriterion`.
- Removed argument `thr`. Now done internally.
- Added new user option `cv` in main function `sbh()` for optional cross-validation.
- Added new user option `vs` in main function `sbh()` for optional variable screening (pre-selection) procedure.
- Added new user option `vstype` in main function `sbh()` for variable screening (pre-selection) type.
- Added new user option `vsarg` in main function `sbh()` for variable screening (pre-selection) parameters.
- Added new user option `onese` in main function `sbh()` for using the 1SE rule.
- Added new user option `verbose` in main function `sbh()`.
- Modified user input in main function `sbh()` by using (`X`, `y`, `delta`) instead of `dataset`.
- Modified `sbh()` output values of `object$cvfit$cv.rules` and `object$cvfit$cv.sign` of the `sbh` object. 
  Results now contain `used` (selected) covariates instead of `screened` (pre-selected) ones.
- Changed default value of replications `B` to 30 (instead of 10).
- Changed default value of metaparameter `alpha` to 0.01 (instead of 0.05).
- Changed format and values of argument `conf` for setting up the parallel backend in case a parallel 
  cluster of computers is desired. 
#### NEW FEATURES
- Implemented four variable screening (pre-selection) procedures before variable usage (selection) procedure is done. 
  User can now choose between: 
  1. Univariate Patient Recursive Survival Peeling algorithm (default of our package "PRIMsrc")
  2. Penalized Censored Quantile Regression (by Semismooth Newton Coordinate Descent algorithm adapted from package "hqreg")
  3. Penalized Partial Likelihood (adapted from package "glmnet")
  4. Supervised Principal Component Analysis (adapted from package "superpc"). 
- New `sbh()` output values in `object$cvprofiles` of the `sbh` object (in matrix format) to plot 
  cross-validation criterion as a funtion of both variables screening size profiles 
  and peeling length profiles, as it applies.
#### BUG FIXES
- Improved treatment of no variable pre-selection.
- Removed extraneous codes in main function `sbh()`.
- Corrected rare error in the determination of cross-validated parameter tuning in `cv.ppl()` and `cv.pcqr()` 
  for variable selection procedures 2 and 3 above, respectively.
- Corrected discrepancy in a given step between `object$cvfit$cv.boxind` and `object$cvfit$cv.stats`. 
- Corrected internal function `cv.folds()` to handle degenerate cases of cross-validation and the case 
  when an outcome `y` is not provided (in which case a regular random splitting is performed that is not 
  supervised stratified).
- Simplified management of replications in case of failure: any failed replication is simply removed.
- Corrected number of replications to match the exact same number as user request and not a multiple 
  of the number of available cpus.
- The seed now applies to the computation of permutation p-values.
#### UTILITIES
- Updated real dataset #2 of lung cancer genomic data (miRNA) to inlude 5 additional clinical variables.
#### DEPRECATED AND DEFUNCT
- Management of parallelization is now done by specific user input, independently of `cvtype` 
  and `cvcriterion` options.
- Parallel cluster or communication mechanism now only allows type 'Socket' or 
  'Message-Passing Interface' ('MPI'). "PRIMsrc" no longer supports 'Parallel Virtual Machine' ('PVM').
#### PACKAGE INSTALLATION
- Updated Rd, DESCRIPTION, NEWS and CITATION files.  
- Built and tested under R version 3.4.0 (2017-04-21) and release update to GitHub.
---------------------------------------------------------------------------------
