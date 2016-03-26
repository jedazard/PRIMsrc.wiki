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

#### How to Make Changes on a New Branch

When you want to make changes, you should work on a new branch. Otherwise things can get a bit confusing when it comes time to merge it into the main branch. You probably want to start with the `master` branch from my repository, although it might be something else, like `devel`. See the [PRIMsrc network page](https://github.com/jedazard/PRIMsrc/network) to see what the latest is.

```{r}
# Fetch the latest version of jedazard/PRIMsrc
git fetch jedazard

# Check out the latest
git checkout jedazard/master
```

At this point it'll give you a warning about being in "detached HEAD" state. Don't worry about it. Just start a new branch with the current state as the starting point:

```{r}
git checkout -b myfix
```

To check what branch you're currently on, run `git branch`.

Now you can make your changes and commit them to this branch on your local repository. If you decide you want to start over, you can just check out `jedazard/master` again, make a new branch, and begin anew.

When you feel like sharing your changes, push them to your GitHub repo:

```{r}
git push origin myfix
```

Then you can submit a pull request if you want it to be integrated in the master branch.


#### Resetting a Branch

If you have made some changes to your master branch and want to get it back in line with jedazard/master, do the following. Before you do this, be sure that you are willing to discard all your commits that diverge from jedazard/master! It is possible to recover the commits using `git reflog`, but it's easier to not discard them in the first place.

```{r}
git checkout master
git reset --hard jedazard/master
```


#### Testing Merges

If your branch has been running parallel to the main branch for a long time, it's possible that it won't merge properly. You can test it out by checking out the main branch and merging yourself.

First, make a new branch called `testmerge`, based off the main branch:

```{r}
git fetch jedazard
git checkout jedazard/master
git checkout -b testmerge
```

Then try merging your branch into testmerge:

```{r}
git merge myfix
```

If there are no errors, great. You can switch back to your `myfix` branch and delete `testmerge`:

```{r}
git checkout myfix
git branch -D testmerge
```

If there are any merge conflicts, you may want to rebase your changes on top of the current master version, or just resolve the conflicts and commit it to your branch. Rebasing may make for a somewhat cleaner commit history, but there is a possibility of messing things up. If you want to be safe, you can just make a new branch and rebase that on top of the current master.


#### Fetching a Branch from Someone else's Repository

Sometimes you will want to fetch a branch from someone's repository, but without going to the trouble of setting it up as a remote. This is handy if you just want to quickly try out someone's work.

This will fetch a branch from someone's remote repository and check it out (replace `username` and `somebranch`):

```{r}
git fetch https://github.com/username/PRIMsrc.git somebranch
git checkout FETCH_HEAD
```

Just doing the above won't create a local branch -- you'll be in "detached HEAD" state. If you'd like to create a local branch to work on, run (you can replace `somebranch` with whatever name you like):

```{r}
git checkout -b somebranch
```


#### Adding Other Repositories as Remotes

If you often work off of someone else's repository, it can be useful to add their repo as a *remote*. This makes it easier to fetch changes in their repository. If the person's GitHub account is `otherdevel`, you would do the following:

```{r}
git remote add otherdevel git://github.com/otherdevel/PRIMsrc.git
git fetch otherdevel
git checkout otherdevel/somebranch
```

If you don't want to follow them anymore, run:

```{r}
git remote rm otherdevel
```


#### Delete a Branch from GitHub

If you pushed a branch to your GitHub repo but it's no longer needed there, you can remove it with:

```{r}
git push origin :mybranch
```


#### Visualizing the Development Tree

GitHub has a very nice [development tree view](https://github.com/jedazard/PRIMsrc/), but it of course only shows commits that have been pushed to GitHub. You may also want to view the tree on your local machine, to see how your local changes relate to the main tree. There are a number of programs out there that will do this.

<u>Mac:</u>

* gitk: Pretty basic, included with git. Run `gitk -a` to view all branches (by default it just shows you the current branch).
* [gitx](http://gitx.laullon.com/): This is a bit nicer than gitk.
* [SourceTree](http://www.sourcetreeapp.com/): This is also a nice program. Normally it costs money, but it is temporarily free from the web page or the [Mac App store](http://itunes.apple.com/us/app/sourcetree/id411678673?mt=12&ls=1).

<u>Linux:</u>

* gitk: (See gitk in Mac section)
* gitg: This is nicer than gitk. By default it only shows the current branch; select "Local Branches" or "All Branches" to view others.

<u>Windows:</u>

*  ??


#### Set up Your Shell to Show the Current Branch


You can view your current branch right at the command prompt, like this:

```{r}
user@mycomputer:PRIMsrc (myfix)$ 
```

This can help you avoid stupid mistakes. If you're running the bash shell you can add this (as well as tab-completion for git-related stuff):


* Download [this script](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) and save it somewhere like `~/git-completion.bash` or `~/bin/git-completion.bash`.

* In your `.bashrc`, add the following (note there's an extra space between the `\` and `[` below, which you must remove. This is because of a weird problem with escape characters on this wiki):

```{bash}
gitmode() {
    source $HOME/bin/git-completion.bash
    PS1="\ [\e]2;\u@\h: \w\a\\]\u@\h:\W\$(__git_ps1)\\$ "
}
```

Then, in a new terminal window, type `gitmode` to enable these features.

