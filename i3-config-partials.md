# Overview

This page describes an approach to the decomposition of an i3-gaps config file into partials that are combined at session init.

# Motivation

i3 and it's variations do not allow for the ability to discover and load configuration partials at start time.  Rather, a complete file is defaulted or specified via command-line parameters.  The i3 project [does not see this as a feature they care about at this time](https://github.com/i3/i3/issues/4192), however for a project such as Regolith, a single config file presents problems at the packaging level.  Linux package managers such as Debian's `dpkg` maintain consistency among packages partly by ensuring that only one given installed package "owns" a given file on the root file system.  This means that multiple packages cannot contribute to a single file.  There is a direct relationship between any installed file in the root filesystem and a package that installed it.  However, as a single-file, Regolith integrates several smaller components to provide functionality such as color themes, advanced workspace management, and other features.  Any feature that requires integration in the i3 config file essentially becomes a hard dependency in Regolith.  A single config file must be provided by a single Debian package, and that package's control file must expose the dependency relationships found in that i3 config file.  

A better approach from a package management perspective is to allow for configuration partials, or simply small pieces of a config file that can be composed together at runtime to form a single, complete file.  This approach breaks the one-config-file, one-package problem.  Any package may contribute a partial which can be managed independently from others.  A nuance to this is that no single file can be relied upon as a top level description of all sub-files.  For example, shipping a file w/ `#include <>` directives would suffer the same scaling issues as that file itself would need to be modified by multiple packages.  Rather, a convention such as a `conf.d` directory is required. Discovery is enabled by simply specifying that all files within a `conf.d` directory shall be considered partials.  Any package is free then to contribute it's file into this directory and not require further work to integrate into the host system.

# Requirements

1. Traditional configuration forms should not regress functionally in any way.  
2. Vanilla i3 users should not require knowledge of any new abstractions or procedures to configure (baseline i3 config files continue to work as expected, no surprises)
3. Users have a clear understanding of the "concrete" i3 config file in all cases.  In no case is the configuration obfuscated from the user.
4. Config mode is either-or.  i3 always consumes just a single config file, but where that config file comes from is based on the presence/absence of files in specific places on the file system.  (`i3 --moreversion`) should be all it takes to know which "mode" a user is in.)
5. In the config partial mode, the composite config file should contain comments (or other metadata) such that the exact set of partials used in the composite can be known in the config file itself.
6. In the case that there is a unrecoverable error in a config partial, a package provided default is used. (opposed to omitting some partials if they fail, etc..  meaning: the partial evaluation is all-or-nothing)

# Files

* `/etc/regolith/i3/config`: The i3 config file used in Regolith versions 1.2 - 1.5.1.
* `/etc/i3/config`: The default i3 config file used by vanilla i3.
* `~/.config/regolith/i3/config`: The user-staged copy of the i3 config file in Regolith 1.2 - 1.5.1
* `~/.config/regolith/i3/config-generated`: The proposed config file generated at session init with partial mode on.
* `/etc/regolith/i3/config-baseline`: A proposed default i3 config file for Regolith to fallback to in the case that an error occurs when generating the partial-versioned i3 config file.  (This file would only exist if it's possible to catch a majority of user configuration issues such that the fallback would be useful.)

# Heuristics

This section describes at a high level how the i3 config partial system works.

## Mode Determination

* By default, the i3 config partial mode is `off`.
* The existence of a file at `/etc/regolith/i3/config` shall mean that the config partial mode is `off`. (`S1`)
* The existence of an Xresource key/value pair of `i3-wm.config.mode: default` shall mean that the config partial mode is `off`. (`S2`)
* The existence of an Xresource key/value pair of `i3-wm.config.mode: partial` shall mean that the config partial mode is `on`.
* The existence of files within the directory (`/etc/regolith/i3/conf.d` || `~/.config/regolith/i3/conf.d`) && `!S1` && `!S2` shall mean that the config partial mode is `on`.
* Any ambiguity of states mentioned above shall result in i3 config partial mode as being `off`.

If partial config mode is off, the config file `/etc/regolith/i3/config` is passed to i3 in session init.
If partial config mode is on, the complete config file is "compiled" from it's partials and staged in a user directory (`~/.config/regolith/i3/config-generated`).

## Partial Combination

* `~/.config/regolith/i3/conf.d` is evaluated first, if files do not exist here then `/etc/regolith/i3/conf.d` is evaluated.  Either the user or the etc variant is used.  They are not combined in any way.
* If the file `~/.config/regolith/i3/config-generated` exists, it is deleted.
* A static header is written to `~/.config/regolith/i3/config-generated` describing that the file is generated and any manual edits will be lost, with links to the website for common desires such as disabling partial configs, where to put changes that stick, etc..
* All files within the `conf.d` directory are read in filename descending sort order.  The path of the file and a timestamp are appended as a comment to `~/.config/regolith/i3/config-generated` and then the entire contents of the file is appended to `~/.config/regolith/i3/config-generated`.
* After all files in the `conf.d` directory have been processed, i3 is loaded w/ the config file `~/.config/regolith/i3/config-generated`.

TODO: Consider possible ways of detecting configuration failure and if detection is possible, load i3 w/ the baseline config file.

## Observability

It should be obvious to users how a generated i3 config file was composed. In order to facilitate this (as described above), each partial, when appended to the generated config file will add it's full file path name and timestamp of when it was appended.  The comment should use a unique string such that grepping the config file w/ said string would give a linear view of how the file was composed.

## Debugging (TBD)

In cases where the generated config file is somehow invalid (assuming such cases can be determined somehow), i3 errors will be written to `syslog`.  The baseline i3 config file will then be used to load i3. 

## Error Handling (TBD)

# Capabilities this Feature Enables
* Ability to swap notification systems by installing packages
* Ability to swap bar UI providers by installing packages
* Collapse the "init script" in the compositor packages to just i3 config partials.
* The `regolith-desktop-minimal` metapackage should be able to remove several dependencies such as rofication and i3-snapshot.

# Proposed Changes in Regolith

* The logic described in the `Heuristics` section will live in `regolith-gnome-session` which provides the session init logic, however this package name no longer accurately describes it's purpose.  The package should be deprecated and another, named `regolith-session` should take it's place.
* The package `regolith-i3-gaps` will no longer ship `/etc/regolith/i3/config` but rather `/etc/regolith/i3/config-baseline` as well as the subset of partials necessary for a working i3 install, but offering no functionality provided by other packages in `regolith` (for example rofication or the compositors).  The granularity and structure of the partials is TBD.
* Other packages that contribute some functionality that integrates into i3 will begin shipping their own partials (for example `/etc/regolith/i3/conf.d/30_rofication`).
* `regolith-desktop*` meta packages will be refactored to remove hard dependencies given the new structure.  `regolith-desktop-minimal` should require almost nothing beyond `regolith-i3-gaps-config`.

