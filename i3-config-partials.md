# Overview

This page describes an approach to the decomposition of an i3-gaps config file into partials that are combined at session init.

# Motivation

i3 and it's variations do not allow for the ability to discover and load configuration partials at start time.  Rather, a complete file is defaulted or specified via command-line parameters.  The i3 project [does not see this as a feature they care about at this time](https://github.com/i3/i3/issues/4192), however for a project such as Regolith, a single config file presents problems at the packaging level.  Linux package managers such as Debian's `dpkg` maintain consistency among packages partly by ensuring that only one given installed package "owns" a given file on the root file system.  This means that multiple packages cannot contribute to a single file.  There is a direct relationship between any installed file in the root filesystem and a package that installed it.  However, as a single-file, Regolith integrates several smaller components to provide functionality such as color themes, advanced workspace management, and other features.  Any feature that requires integration in the i3 config file essentially becomes a hard dependency in Regolith.  A single config file must be provided by a single Debian package, and that package's control file must expose the dependency relationships found in that i3 config file.  

A better approach from a package management perspective is to allow for configuration partials, or simply small pieces of a config file that can be composed together at runtime to form a single, complete file.  This approach breaks the one-config-file, one-package problem.  Any package may contribute a partial which can be managed independently from others.

# Requirements

1. Traditional configuration forms should not regress functionally in any way.  
2. Vanilla i3 users should not require knowledge of any new abstractions or procedures to configure (baseline i3 config files continue to work as expected, no surprises)
3. Users have a clear understanding of the "concrete" i3 config file in all cases.  In no case is the configuration obfuscated from the user.
4. Config mode is either-or.  i3 always consumes just a single config file, but where that config file comes from is based on the presence/absence of files in specific places on the file system.  (`i3 --moreversion`) should be all it takes to know which "mode" a user is in.)
5. In the config partial mode, the composite config file should contain comments (or other metadata) such that the exact set of partials used in the composite can be known in the config file itself.
6. In the case that there is a unrecoverable error in a config partial, a package provided default is used. (opposed to omitting some partials if they fail, etc..  meaning: the partial evaluation is all-or-nothing)

# Heuristics

This section describes at a high level how the i3 config partial system works.

## Mode Determination

* By default, the i3 config partial mode is `off`.
* The existence of a file at `/etc/regolith/i3/config` shall mean that the config partial mode is `off`. (`S1`)
* The existence of an Xresource key/value pair of `i3-wm.config.mode: default` shall mean that the config partial mode is `off`. (`S2`)
* The existence of files within the directory `/etc/regolith/i3/conf.d` && `!S1` && `!S2` shall mean that the config partial mode is on.
* Any ambiguity of states mentioned above shall result in i3 config partial mode as being `off`.


## Partial Combination

## Error Handling


