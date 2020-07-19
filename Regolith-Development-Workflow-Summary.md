This page describes the maintenance and development of Regolith from a task perspective.  The objective of this document is to allow others the ability to maintain and develop Regolith.

# Tasks

## Triage Bugs, Feature Requests

This task is essentially adding a first layer of organization from inputs from users.

* Notice of bugs and feature requests come as email/slack notifications when the bugs are created.
* Review each incoming gh issue within two days, determine if there is an easy fix.  (best effort) 
* For issues without an easy fix, add relevant tags, provide some suggestions, give some time for community members to respond with suggestions.
* For issues that result in a code change (feature/bug fix), make reference to GH URL for issue in commit so that GH will link to it from isssue
* Fix/Feature first goes to `unstable` (see steps below that describe this process).  When feature ready, add note to original github issue stating that feature/fix is ready for testing.
* If no response or no issue reported after a few weeks, change is eligible for promotion to `stable`.

## Take user-contributed PR

We accept user contributions with the following steps:

* Get notified of PR from email
* Identify if code change results in general utility for most users, or is more of a personal concern.  If the latter, inform the user politely as such and that the PR will not be merged.  Also consider the complexity and volatility of the change.  Does the change make maintaining Regolith more difficult (things like version specific changes, changes that require Ubuntu-only packages or behavior, changes that are difficult to test, features that rely on specific hw configurations, etc.)
* Assuming PR passes these tests, do a PR review.  Iterate until the changes is ready for inclusion.
* Merge the change, publish package to `unstable` (see below), inform user in PR that package is available for testing.

## Publish Package Version to `unstable`

This task describes how code sitting on a computer makes it into a package that can be distributed to other users via the package manager facility.

* Pull commits locally if from others, or whatever local commits if from me.
* `gbp dch` to update changelog with git commits.
* Edit `/debian/changelog` with correct version and Ubuntu Release (See Rule 1 below).
* `gbp buildpackage` to locally test package build.  Address all lintian errors and warnings.  Some warnings cannot be fixed, or at least I don't yet understand how to fix them.
* If during package build testing, changes are required, add them to existing commit (`git commit --amend`)
* Once package build is ready, push package changes to GitHub
* Go to local clone of `regolith-builder` repo, run `build.sh` script to generate source package and upload to launchpad (this step utilizes Launchpad PKI and as of 7/2/2020 only kgilmer has access to publish packages to Regolith PPAs).  Example invocation: `./build.sh package-model-R1.4.2.json ppa:regolith-linux/ubuntu/unstable /tmp/bb56 regolith-compositor-compton-glx`
* Once package is uploaded, monitor email for build error notifications.  Iterate on package dev if errors.
* Once package has built in `unstable`, sync package versions (see below)

## Synchronize Package Versions Across Ubuntu Releases


## Promote Packages from `unstable` to `stable`.

## Plan a Subsequent Regolith Release

## Test a Snapshot of Regolith for a Release

## Perform a Regolith Release

## Add a New Package to Regolith

* Update Package Model

# Rules

## R1: Packages should be published with changelog entry of oldest supported Ubuntu release (`bionic` as of 7/2/2020).