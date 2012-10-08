This page contains information for Dradis Framework developers and those that want to get involved or contribute code to the project.

All contributions are welcome, but you will make everyone's life easier if you take a few minutes to review the following sections before you send us your code.

New to Dradis development? Maybe you want to review [Dradis development 101 guide](http://guides.dradisframework.org/dradis_development_101.html) and come back here once you're comfortable with Dradis, the Rails console and the *development* environment.

Finally, if you want to start getting involved, signing up for the developers' mailing list is a great idea:

https://lists.sourceforge.net/mailman/listinfo/dradis-devel


General information
-------------------
  * [[Style guide]]: do you want to send us code? Great, but please adhere to this guidelines.
  * [[Contributor's Agreement]]: if you want to send us code, make sure you review and agree to this.
  * [Hacker's guide to Dradis](http://dradisframework.org/hacking.html)


The source repo
---------------
  * [[Working with git]]: very brief introduction to Git.
  * [[Dradis git structure]]: explains how we use branches and tags.
  * [[Dradis versioning scheme]]: TL;DR; we use [Semantic Versioning](http://semver.org/)
  * [[Preparing a new release]]: steps required to push a new version.


Dradis Framework 3.x
--------------------

Ideas for Core:
  * Maybe get rid of the Core::Configurator and use @mattr_accessor@ and then have plugins hook into the framework and have some core initializer that goes through all their module attributes creating Dradis::Configuration entries. See [spree_analytics](https://github.com/spree/spree_analytics/blob/079949fd0e6d9ec87eefd8e3b9c70b5aa3bf25d3/lib/spree_analytics/engine.rb)


Ideas for export plugins:
  * Proof-of-concept plugin [dradis-html_export](https://github.com/dradis/dradis-html_export)
  * Forget about the ExportController. Each plugin is an engine and can define its own controllers / routes.
  * We need some rake task or something that would copy the plugin templates to the final app, similar to @rake dradis:install:migrations@