<u>Disclaimer</u>:   These instructions are a work in progress. If you have any confusion, please email [me](https://github.com/jedazard).
<u>Credits</u>:   This page was adapted from the Wiki page of the [`ggplo2`](https://github.com/hadley/ggplot2) package by [Hadley Wickham](http://had.co.nz/)

Thanks for being interested in developing PRIMsrc! There are two possible setups to contribute, described below:

* Basic Setup.
* Advanced Setup.


### Basic Setup

If you just want to track the development of [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) and do work on your own local branch, just clone my repository:

```{r}
git clone https://github.com/jedazard/PRIMsrc.git
```

That's it. You don't even have to set up an account on GitHub. To get the latest updates, run:

```{r}
git pull
```

Once you've cloned the repository, you can branch, change, and commit. You just won't be able to publish your changes to GitHub. However, if you later want to publish these changes to GitHub, it is still possible.


### Advanced Setup

If you want to develop [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) and share the changes with other people, you'll have to set up an account on GitHub. You'll make a fork of the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) repository and store it on GitHub. You'll also make a copy of your repository on your local machine.

* [Set up an account](https://github.com/) on GitHub and set up SSH keys as described in their instructions.
* Make a fork of the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) repository by clicking the Fork button in the upper right (for more info, see the [GitHub page](http://help.github.com/fork-a-repo/) on forking).
* Clone your GitHub repository to your local computer (change `myname` to your account name):

```{r}
git clone git@github.com:myname/PRIMsrc.git
cd PRIMsrc
```

Once you've done that, you'll probably want to add the [`PRIMsrc`](https://github.com/jedazard/PRIMsrc) repository as a remote repository:

```{r}
git remote add jedazard git://github.com/jedazard/PRIMsrc.git
git fetch jedazard
```

Now on your local machine you have the local repository and two remote repositories: `origin` (the default), which is your personal `PRIMsrc` repo at GitHub, and `jedazard` which is mine. You'll be able to push changes to your own repository only.

Next, you can set up your `master` branch to track `jedazard/master`. This isn't strictly necessary, but it can make things simpler. Do the following:

```{r}
git checkout master
git branch --set-upstream master jedazard/master
```

Then, each time you want to get it up to date, run:

```{r}
git checkout master
git pull
```

Or, equivalently:

```{r}
git checkout master
git fetch jedazard
git merge jedazard/master
```


