This page contains information on how to prepare a new release from the source repositories.

We will assume you have an understanding of [[Dradis git structure]] and are comfortable [[Working with git]]. It will be handy if you are familiar with [[Dradis versioning scheme]] as well.

Creating a release branch
-------------------------
If a minor release branch (e.g. RB-2.7) already exists for the release you're working on, skip to the next section.

So we have been developing in **master** for some time and we are happy with what we have and want to push a new release. A quick sanity check before we push the new branch, check the current version number in **master** (in `./lib/core/version.rb`) to make sure it is up-to-date.

Create a new branch and push it to the repo:

    git checkout master
    git pull origin master
    git branch RB-X.Y
    git push origin RB-X.Y

That was easy enough. If you browse to <http://github.com/dradis/dradisframework/> the new **RB-X.Y** branch should be available in the drop-down list.

Tagging a new release
---------------------

This section applies both when releasing the first version of a new minor release (e.g. 2.7.0) and when releasing a bug-fixing release (e.g. 2.7.6).

By now a minor branch for the current version should already exist in the repo. If it doesn't exist, go back to the previous step. You can check the available branches with:

    git branch -a

Switch to the release branch and pull any changes that may be pending:

    git branch RB-X.Y
    git pull origin RB-X.Y

Before you tag a new release, make sure that the version number in `./lib/core/version.rb` matches the new release and that the `CHANGELOG` is up-to-date.

    git tag -a REL-X.Y.Z -m 'New release tag for version X.Y.Z'
    git push --tags

And that should be it. All done.

Preparing the source packages
-----------------------------


Preparing the windows installer
-------------------------------