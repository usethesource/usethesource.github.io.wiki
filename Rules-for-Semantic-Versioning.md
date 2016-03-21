# Why Semantic Versioning?
__[Work in progress]__

A good [versioning](https://en.wikipedia.org/wiki/Software_versioning)
policy can help to reduce dependency hell and therefore we use [Semantic Versioning](http://semver.org).


Version numbers are intended to identify the development state of a software system but they are also used for
commercial, psychological and cultural purposes and that reduces their effectiveness. 
The key idea of semantic versioning is to change version numbers based on strict criteria:
* the MAJOR version changes when an incompatible API change has been made,
* the MINOR version changes when backwards-compatible functionality has been added, and
* the PATCH version changes when a backwards-compatible bug fix has been made.
Additional labels for pre-release and build meta-data are available as extensions to the MAJOR.MINOR.PATCH format.

# Semantic Versioning for UseTheSource Developers

We recommend the following conventions:

* For prerelease meta-data use strings of the form ``alpha.1``, ``alpha.2``, ``beta.1``, ``beta.2``, ``rc.1``, ``rc.2`` and so on. Make sure that these strings are alphabetically increasing. Remove the prerelease meta-data when you actually release your software.
* For build meta-data use a time stamp of the build, e.g., ``20160215``.

During development version numbers will look like ``1.2.3-alpha2+20160215`` and after deployment ``1.2.3`` (or
 ``1.2.3+20160215`` but only when really needed, for instance on a site with previous releases)

# Frequently asked Questions

* _When do you have to change the version number?_ [TBD]
* _Where can I find the version in the source?_ [TBD]


# Semantic Versioning for Users
[TBD, maybe not necessary]

# Resources for Semantic Versioning
* [Semantic Versioning Home Page](http://semver.org)
* [Wikipedia on versioning](https://en.wikipedia.org/wiki/Software_versioning)
* [semver: semantic versioning in NPM](https://docs.npmjs.com/misc/semver)