
This document will describe Dradis git's structure and workflow for maintainers and developers.

## A few rules

* Always commit your fixes to the oldest supported branch that require them. This is typically the previous stable released branch. For instance, if we are developing 2.8, bug fixes should be commited to RB-2.7 and then merged into master.
