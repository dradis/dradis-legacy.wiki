This page contains information on how to prepare a new release from the source repositories.

We will assume you have an understanding of [[Dradis git structure]] and are comfortable [[Working with git]]. It will be handy if you are familiar with [[Dradis versioning scheme]] as well.


Before you begin
----------------
A few sanity checks before we push the new branch:

* Check the current version number in **master** (in `./lib/core/version.rb`) to make sure it is up-to-date.
* Update the `CHANGELOG` in **master**
* Review the Wizard pages (`./app/views/wizard/**`) to see if some tweaks are required
* Review the first-time content in `./db/seeds.rb`
* Review the _What's new in this version_ content in `./app/views/home/_first_render.rhtml`

Creating a release branch
-------------------------
If a minor release branch (e.g. RB-2.7) already exists for the release you're working on, skip to the next section.

So we have been developing in **master** for some time and we are happy with what we have and want to push a new release. 

Create a new branch and push it to the repo:

    git checkout master
    git pull origin master
    git branch RB-X.Y
    git push -u origin RB-X.Y

That was easy enough. If you browse to <http://github.com/dradis/dradisframework/> the new **RB-X.Y** branch should be available in the drop-down list.

Tagging a new release
---------------------

This section applies both when releasing the first version of a new minor release (e.g. 2.7.0) and when releasing a bug-fixing release (e.g. 2.7.6).

By now a minor branch for the current version should already exist in the repo. If it doesn't exist, go back to the previous step. You can check the available branches with:

    git branch -a

Switch to the release branch and pull any changes that may be pending:

    git checkout RB-X.Y
    git pull origin RB-X.Y

Before you tag a new release, make sure that the version number in `./lib/core/version.rb` matches the new release and that the `CHANGELOG` is up-to-date.

    git tag -a vX.Y.Z -m 'Dradis Framework vX.Y.Z'
    git push --tags

And that should be it. All done.

Updating the _meta_ info
------------------------

Before every release you need to make sure that the `RELEASE_NOTES` are up to date. It is also worth reviewing the script files used to reset the environment and start the server (`reset.sh` and `start.sh`). All this files exist in a separate git repo:

    cd /tmp/
    git clone git@github.com:dradis/meta.git

Edit, edit, update, commit, etc.

    git push origin master
    # if a release branch doesn't exist yet, create it
    git branch RB-X.Y
    git push -u origin RB-X.Y
    # review, version numbers and dates
    git tag -a vX.Y.Z -m 'Dradis Framework vX.Y.Z'
    git push --tags

Preparing the source packages
-----------------------------

We need to grab some bits and pieces from the [dradis/dradisframework](http://github.com/dradis/dradisframework) and [dradis/meta](http://github.com/dradis/meta) repos:

    mkdir /tmp/dradis-X.Y
    cd /tmp/dradis-X.Y
    curl -L https://github.com/dradis/dradisframework/tarball/vX.Y.Z| tar zx
    mv dradis-dradisframework* server
    curl -L https://github.com/dradis/meta/tarball/vX.Y.Z | tar zx
    mv dradis-meta*/* .
    rmdir dradis-meta*

Starting on v2.9 we are running on Rails 3.x which means we have to precompile the assets:

    cd server/
    cp config/database.yml.template config/database.yml
    RAILS_ENV=production bundle exec rake db:create
    RAILS_ENV=production bundle exec rake db:migrate
    RAILS_ENV=production bundle exec rake assets:precompile
    rm config/database.yml log/production.log db/production.sqlite3

Create the packages:

    cd ../
    tar -cvvzf dradis-vX.Y.Z.tar.gz dradis-X.Y/
    tar -cvvjf dradis-vX.Y.Z.tar.bz2 dradis-X.Y/ 

Remeber to take the SHA256 sum of the archives for the website:

    sha256sum dradis-vX.Y.Z.tar.* 

Preparing the windows installer
-------------------------------

See the README information at 

https://github.com/dradis/w32installer

Update the website
------------------

* ./public/sha256sum
* Edit announcement on the home page and a new blog post
* ./app/views/pages/download.html.erb [check SF.net links and "latest release"]
* ./app/views/pages/CHANGELOG.html.erb
* ./app/views/pages/release_timeline.html.erb
* ./app/views/pages/roadmap.html.erb (Have we closed some of the pending issues?)


Update the version information in the repository
------------------------------------------------

If needed, update the server version number in **master**:

    cd /your/dradis/server/repo
    git checkout master
    # edit lib/core/version.rb
    git commit lib/core/version.rb -m 'We just released version X.Y.Z, master is now the development branch for X.(Y+1)'

TODO
----
  * Howto upload to SourceForge
  * Howto release in Freshmeat