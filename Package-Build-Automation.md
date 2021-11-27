# Problem Statement

As-is Debian source packages in Regolith are built on local development machines and pushed to launchpad.net via `dput`.  Then launchpad.net builds the binary packages and hosts them in one of the Regolith PPAs.  There are scripts in the `regolith-builder` repository that are meant to make this job simple, however for those not familiar with Debian packaging, the scripts are not user-friendly enough (nor general-purpose) for usage.  Additionally, users must be configured to have rights to submit to launchpad under the Regolith account with gpg keys.

## Terms
* `unstable` repo - A place for packages which have little or no direct testing.
* `stable` repo - A place where packages have gone through some testing and have a reasonable expectation to work as expected.
* `release` repo - A place where the latest published version of Regolith packages live.

# Proposed Solution

Rather that relying on local development machines to submit source packages to launchpad.net (or other repository platforms in the future, possibly), the process can be automated such that a user only needs to make their changes, update the `debian/changelog` file with a new version and distro nickname specifier, and from there the package staging into the `unstable` repository is automated.

# Heuristics

1. In GitHub, upon a commit into the main branch, the `debian/changelog` entry is checked.  If it specifies a new (unbuilt) version with a valid distro nickname (anything other than "UNRELEASED"), then a script calls debuild to generate the source package and submit to the `unstable` repo.
2. Regolith maintainers periodically will promote the super set of packages from `unstable` to the `stable` when enough testing has been performed against the existing set of packages in `unstable`.
3. When working towards a release, packages in `stable` are tested against new features and expected bug fixes.  Regressions are built into `unstable` and promoted up as described in step 2.  Once the scope of the release has been satisfied in `stable`, the packages are promoted to the `release` repo as part of a greater release effort (including docs, PR, etc.)

# Workflow

1. Developer package local package changes, does whatever testing necessary.
2. When satisfied, developer updates `debian/changelog` with a new version spec (symver-based) and a distro (typically `focal` on Ubuntu and `buster` on Debian).
   NOTE: Each distro may take a base package version and copy to newer distro versions as needed.
3. Change may go to PR, or be directly pushed to main depending on use-case.
4. A GitHub action is invoked based on the commit, the source package is built and pushed to https://github.com/regolith-linux/package-repo.
5. After the package is built and integrated into the package repo, the developer updates their package cache, updates their copy of the binary package, and confirms that package works as expected.
6. (Cross-stage testing process TBD)
