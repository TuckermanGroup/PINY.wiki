## Repository

The code is maintained in a Git repository at:

https://github.com/TuckermanGroup/PINY


## Version control with Git and GitHub

Git is a distributed version control system. Official documentation can be found at http://git-scm.com/doc.

A complete beginner's introduction to Git can be found for example at https://try.github.io.

Documentation on the GitHub service can is available at https://help.github.com.

The site also contains some more general documentation on Git itself. To contribute code, it is highly recommended to use the so-called GitHub Flow. The name comes from the fact that it was suggested and is used by the GitHub people, but is not strictly dependent on the service. An overview can be found here:

https://guides.github.com/introduction/flow/index.html

Always add new features in a separate branch. That way, it can be reviewed and tested before it is merged in the master branch, which should be kept reasonably stable. Use pull requests to merge the code to the master branch. That allows others to comment or help you change the code so that it can be merged safely. You can open a pull request for a particular feature branch early, even before it is ready to be merged. This allows the discussion of the code during the development process. If you do this, tag the pull request as work in progress using the WIP tag and "[WIP]" at the beginning of the name of the pull request. Remove these when you are ready to merge.

If you are new to Git and GitHub, it is a good idea to practice either with a toy repository or with your own smaller project first.


## Viewing differences between commits or branches

You can view differences between commits or branches using the features of the GitHub website. For local clones of the repository, using a suitable diff viewer is recommended. [Meld](http://meldmerge.org/) is a good choice. It can be configured in your `.gitconfig` file. Set your diff tool and GUI diff tool to `meld` using:

```
[diff]
    tool = meld
    guitool = meld
```

To make its use easier, you can set the following alias to view the full diff tree between two commits:

```
[alias]
    dt = difftool --gui --dir-diff
```

With the setup, viewing the difference between the current branch and the master branch is as easy as `git dt master`, for example.