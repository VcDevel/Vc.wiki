[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# Data-Parallel Programming with Vector Classes (Vc)

[![license](https://img.shields.io/github/license/VcDevel/Vc.svg)](https://github.com/VcDevel/Vc/blob/master/LICENSE)
[![language](https://img.shields.io/badge/language-C%2B%2B11-blue.svg)](https://isocpp.org/)
[![GitHub release](https://img.shields.io/github/release/VcDevel/Vc.svg)](https://github.com/VcDevel/Vc/releases/)

![GCC Support](https://img.shields.io/badge/GCC-%3E=_4.8.1-orange.svg)
![Clang Support](https://img.shields.io/badge/Clang-%3E=_3.5-orange.svg)
![ICC Support](https://img.shields.io/badge/ICC-%3E=_18-orange.svg)
![MSVC Support](https://img.shields.io/badge/MSVC-%3E=_2015-orange.svg)

[![Build Status](https://travis-ci.org/VcDevel/Vc.svg?branch=1.4)](https://travis-ci.org/VcDevel/Vc)
[![Build status](https://ci.appveyor.com/api/projects/status/fg43pmufkxj91n37?svg=true)](https://ci.appveyor.com/project/mattkretz/vc)
[![Build status](https://img.shields.io/badge/build-CDash-3867d1.svg)](https://cdash.gsi.de/?project=Vc)

The following pages document background information on Vc and Vc development.

## Documentation
Users of Vc will find the most important documentation in the API Documentation, which is generated via doxygen from the sources. Here are the most recent doxygen results:
* [master](https://web-docs.gsi.de/~mkretz/Vc-master)
* [1.4.0 release](https://web-docs.gsi.de/~mkretz/Vc-1.4.0)
* [1.3.0 release](https://web-docs.gsi.de/~mkretz/Vc-1.3.0)
* [1.2.0 release](https://web-docs.gsi.de/~mkretz/Vc-1.2.0)
* [1.1.0 release](https://web-docs.gsi.de/~mkretz/Vc-1.1.0)
* [1.0 branch](https://web-docs.gsi.de/~mkretz/Vc-1.0)
* [0.7 branch](https://web-docs.gsi.de/~mkretz/Vc-0.7)

## Communication
There exist two mailinglists:
* [List for users of Vc, i.e. developers that use Vc](https://compeng.uni-frankfurt.de/mailman/listinfo/vc)
* [List to discuss the development of Vc itself](https://compeng.uni-frankfurt.de/mailman/listinfo/vc-devel)

For more interactive discussions use IRC: [##Vc on freenode](irc://chat.freenode.net/##Vc)

You can also post questions in the issue tracker on GitHub.

## Other useful pages
* [Vc Project Entry @ Open HUB](https://www.openhub.net/p/Vc_)

# Hacking Vc

## Repository Layout

### master branch

Development progresses on the master branch. This branch is supposed to be rather stable and usable for developers that target a new release of Vc. The master branch is regularly compiled and tested in nightly builds.

### feature branches

Features and non-trivial bug fixes are developed on branches. A branch name should be prefixed with the user name, a slash, and, if present, an issue number prefixed with `gh-`. E.g. a branch of the user *fred* on issue #13 is named `fred/gh-13_summary_of_the_feature`. Use underscores in place of spaces. I'd like to use no-break spaces (U+00A0 ' '), but that breaks on Windows; most notably AppVeyor CI will fail. (Note that spaces (U+0020) are not allowed in branch names.)

### release branches

#### Naming
Release branches use the version number (including only the minor release number, but not the patch number) as the branch name.

#### Backporting
Since the release branch must diverge from the master branch (because of the different version numbers), backports should not be done via merges. Instead the following pattern can be quite useful (until the branches have diverged too much):
```bash
git checkout 1.0
git reset --hard origin/master
git rebase -i origin/1.0
```

## Coding Style
_TODO_, but look at `clang-format` and the `.clang-format` file in the repository.

## Commit Logs
_TODO_, but take a look here: http://chris.beams.io/posts/git-commit/

## Dashboard & Continuous Builds

A [CDash dashboard](https://cdash.gsi.de/index.php?project=Vc) aggregates all results from nightly and continuous builds.
Through GitHub integration AppVeyor and Travis will build and test the latest commits and pull requests. They submit all data to the CDash dashboard, as well.
