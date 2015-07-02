# Repository Layout

## master branch

Development progresses on the master branch. This branch is supposed to be rather stable and usable for developers that target a new release of Vc. The master branch is regularly compiled and tested in nightly builds.

## feature branches

Features and non-trivial bug fixes are developed on branches. A branch name should be prefixed with the user name, a slash, and, if present, an issue number prefixed with `gh-`. E.g. a branch of the user *fred* on issue #13 is named `fred/gh-13 summary of the feature`. Use either underscores or no-break spaces (U+00A0 ' '). Note that spaces (U+0020) are not allowed in branch names.

## release branches

*TODO*

## current reality

At this point (July 2015), there exists a *staging* branch which is meant to enable nightly builds before hitting *master*. This effectively made development more complicated rather than improve the quality.

Furthermore, feature branches did not use the prefixing scheme documented above.