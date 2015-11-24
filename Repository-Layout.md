# Repository Layout

## master branch

Development progresses on the master branch. This branch is supposed to be rather stable and usable for developers that target a new release of Vc. The master branch is regularly compiled and tested in nightly builds.

## feature branches

Features and non-trivial bug fixes are developed on branches. A branch name should be prefixed with the user name, a slash, and, if present, an issue number prefixed with `gh-`. E.g. a branch of the user *fred* on issue #13 is named `fred/gh-13 summary of the feature`. Use either underscores or no-break spaces (U+00A0 ' '). Note that spaces (U+0020) are not allowed in branch names.

## release branches

### Naming
Release branches use the version number (including only the minor release number, but not the patch number) as the branch name.

### Backporting
Since the release branch must diverge from the master branch (because of the different version numbers), backports should not be done via merges. Instead the following pattern can be quite useful (until the branches have diverged too much):
```bash
git checkout 1.0
git reset --hard origin/master
git rebase -i origin/1.0
```