<u>Disclaimer</u>:   These instructions are a work in progress. If you have any confusion, please email
[me](https://github.com/jedazard).
<u>Credits</u>:   This page was adapted from the Wiki page of the [`ggplo2`](https://github.com/hadley/ggplot2) package by [Hadley
Wickham](http://had.co.nz/)

Thanks for being interested in improving `PRIMsrc`!  To get started, you first need to have a GitHub account, so before you get
started, make sure to [sign up for a free account](https://github.com/signup/free).

There are two ways to contribute, described below:

* A few small changes.
* Many, bigger changes.


### A Few Small Changes

If you want to make a small change to the documentation (like fixing a typo), you can edit the comments in the code itself or in the
manual directly online. For the code, go to the master branch folder [R](https://github.com/jedazard/PRIMsrc/tree/master/R). For the
manual, go to the master branch folder [man](https://github.com/jedazard/PRIMsrc/tree/master/man), find the file that corresponds to
the function or dataset you want to modify. Then:

1. Click "fork and edit this file"
2. Edit the file in your web browser
3. Click "propose file change"
4. Write a brief description of your changes (e.g. fix typos)
5. Click "send pull request"


### A Bigger Commitment

If you'd like to make more or bigger changes, you'll need to get set up with a `PRIMsrc` development environment. This is quite a
lot of work, but you can always get in touch via email and I'll help you if you get stuck.

Firstly, you need to make sure you're set up to develop packages. This is platform specific:

* On Windows, download and install [`Rtools`](http://www.murdoch-sutherland.com/Rtools/)
* On Mac, make sure you have [`Xcode`] (https://developer.apple.com/xcode/download/) installed
* On Linux, install the R development package, usually called `r-devel` or `r-base-dev`

You can check everything is installed correctly with the `has_devel` function from the `devtools` package. You'll also need this for
other development tasks, so install it and check that you're good to go:

```{r}
    install.packages(c("devtools"))
    library(devtools)
    has_devel()
```

If everything is installed correctly, the function will print some output and then return `TRUE`.

After installing devtools from CRAN (version .3) you'll need to use `devtools` to upgrade to the development version:

```{r}
    install_github("devtools")
```

Restart R and recheck devtools with

```{r}
    library(devtools)
    has_devel()
```

Next, you'll need to fork a copy of the [`PRIMsrc` repository](https://github.com/jedazard/PRIMsrc/). A fork gives you your own
version of all the `PRIMsrc` source code - here you can make changes and then submit them to the `PRIMsrc` development team for
inclusion in the released version.

Once you have a fork, you need to get a copy of the source code on your local computer. If you haven't used git before, I'd
recommend starting with a GUI that comes comes with a Git-Flow, a SSH-client and a File Compare/Merge. I use [GitHub
Desktop](https://desktop.github.com/), which is a free GUI for non-commercial use, available for Mac and Windows, but others are
available such as [smartgit](http://www.syntevo.com/smartgit/index.html). You then need to `clone` your fork on your local computer,
and make sure that you're in the `develop` branch.

I also recommend using a GitHub integration service to test your code before deploying. I use [Travis
CI](https://github.com/integrations/travis-ci), which is the leading hosted continuous integration system.

Next, you need to install the development version of `roxygen`, the tool used to convert code comments into the Rd files needed for
R packages. You also need the `scales` package which is not yet on CRAN.  Installing both is easy with `devtools`:

```{r}
    library(devtools)
    install_github("roxygen", "klutometis")
    install_github("scales")
```

Check that you're all set up by running

```{r}
    document("path/to/PRIMsrc")
```

which will rebuild the documentation.  Install the development version by first turning `dev_mode()` on (so this install of
`PRIMsrc` doesn't interfere with your current install) and then running `install`:

```{r}
    dev_mode() # only need to do once per session
    document("path/to/PRIMsrc") # make sure docs are up-to-date
    install("path/to/PRIMsrc")
```

You'll repeat these steps multiple times so when you modify the documentation you can check that your changes look ok.
