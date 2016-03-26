######<u>Credits</u>: This page was adapted from the Wiki page of the [`ggplo2`](https://github.com/hadley/ggplot2) package by [Hadley Wickham](http://had.co.nz/)

######<u>Disclaimer</u>: These instructions are a work in progress. If you have any confusion, please email [me](https://github.com/jedazard).

Thanks for being interested in improving PRIMsrc!  To get started, you first need to have a GitHub account, so before you get started, make sure to [sign up for a free account](https://github.com/signup/free).

There are two ways to contribute, described below:

* A few small changes.
* Many, bigger changes.


### A Few Small Changes

If you want to make a small change to the documentation (like fixing a typo), you can edit the comments in the code itself or in the manual directly online. For the code, go to the master branch folder [R](https://github.com/jedazard/PRIMsrc/tree/master/R). For the manual, go to the master branch folder [man](https://github.com/jedazard/PRIMsrc/tree/master/man), find the file that corresponds to the function or dataset you want to modify. Then:

1. Click "fork and edit this file"
2. Edit the file in your web browser
3. Click "propose file change"
4. Write a brief description of your changes (e.g. fix typos)
5. Click "send pull request"


### A Bigger Commitment

If you'd like to make more or bigger changes, you'll need to get set up with a PRIMsrc development environment. This is quite a lot of work, but you can always get in touch via email and I'll help you if you get stuck.

Firstly, you need to make sure you're set up to develop packages. This is platform specific:

* On windows, download and install [Rtools](http://www.murdoch-sutherland.com/Rtools/)
* On the mac, make sure you have xcode installed
* On linux, make sure you have the R-dev packages installed

You can check everything is installed correctly with the `has_devel` function from the `devtools` package. You'll also need this for other development tasks, so install it and check that you're good to go:

```{r}
install.packages(c("devtools", "RCurl"))    
library(devtools)
has_devel()
```
If everything is installed correctly, the function will print some output and then return `TRUE`.

After installing devtools from CRAN (version .3) you'll need to use devtools to upgrade to the development version:
    
```{r}
install_github("devtools")
```

Restart R and recheck devtools with

```{r}
library(devtools)
has_devel()
```

Next, you'll need to fork a copy of the [PRIMsrc repository](https://github.com/jedazard/PRIMsrc/). A fork gives you your own version of all the PRIMsrc source code - here you can make changes and then submit them to the PRIMsrc development team for inclusion in the released version.

Once you have a fork, you need to get a copy of the source code on your local computer. If you haven't used git before, I'd recommend starting with a GUI that comes comes with a Git-Flow, a SSH-client and a File Compare/Merge. I use [GitHub Desktop](https://desktop.github.com/), which is a free GUI for non-commercial use, available for Mac and Windows, but others are available such as [smartgit](http://www.syntevo.com/smartgit/index.html). You then need to `clone` your fork on your local computer, and make sure that you're in the `develop` branch.

I also recommend using a GitHub integration service to test your code before deploying. I use [Travis CI](https://github.com/integrations/travis-ci), which is the leading hosted continuous integration system.
