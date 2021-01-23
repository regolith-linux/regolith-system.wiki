# Problem Statement

As-is Debian source packages in Regolith are built on local development machines and pushed to launchpad.net via `dput`.  Then launchpad.net builds the binary packages and hosts them in one of the Regolith PPAs.  There are scripts in the `regolith-builder` repository that are meant to make this job simple, however for those not familiar with Debian packaging, the scripts are not user-friendly enough (nor general-pupose) for usage.  Additionally, users must be configured to have rights to submit to launchpad under the Regolith account with gpg keys.

# Proposed Solution

Rather that relying on local development machines to submit source packages to launchpad.net (or other repository platforms in the future, possibly), the process can be automated such that a user only needs to make thier changes, update the `debian/changelog` file with a new version and distro nickname specifier, and from there the package staging into a repository is automated.

# Heuristics

1. In GitHub, upon a commit into the main branch, the `debian/changelog` entry is checked.  If it specifies a new (unbuilt) version with a valid distro nickname (anything than "UNRELEASED"), then a script calls debuild to generate the source package and submit to the `unstable` PPA.

# Workflow

1. Developer package local package changes, does whatever testing necessary.
2. When satisfied, developer updates `debian/changelog` with a new version spec (symver-based) and a distro (typically `bionic`).
3. Change may go to PR, or be directly pushed to main depending on use-case.
4. A GitHub action is invoked based on the commit, the source package is built and pushed to launchpad.
5. After some time (~15 mins to 8 hours depending on how launchpad.net is feeling on any particular day) developer updates their package cache, updates their copy of the binary package, and confirms that package works as expected.
6. Developer notes (process TBD) that package has been tested and can be promoted to `stable` PPA.
