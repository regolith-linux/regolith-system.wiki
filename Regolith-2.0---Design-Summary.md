# Overview

This page describes new and refactored functionality proposed for the next major version of Regolith.

# Themes

* Make Regolith easier to maintain (Automation, consistency, simplicity) [[Package Build Automation Design](https://github.com/regolith-linux/regolith-system/wiki/Package-Build-Automation)] [Designs TBD]
* Make Regolith easier to port (Package topology, coupling, dependencies) [Design TBD]
* Make Regolith more composable (Simpler user extension, more options for customization, smaller set of required dependencies) [Design TBD]

# Breaking Changes

1. i3 config partials [[Design](https://github.com/regolith-linux/regolith-system/wiki/i3-Config-Partials)]
2. decompose `regolith-styles` into `regolith-look-` packages [[Design](https://github.com/regolith-linux/regolith-system/wiki/Rewrite-of-regolith-styles)]
3. Xresource loading changes  [[Xresource Loading](https://github.com/regolith-linux/regolith-system/wiki/Xresource-Loading)] [[regolith-look Design](https://github.com/regolith-linux/regolith-system/wiki/Rewrite-of-regolith-styles)]
4. Distro Support [[Details](https://github.com/regolith-linux/regolith-system/wiki/regolith-2.0-system-requirements)]

# Non-breaking Changes

1. Update `regolith-desktop` versioning scheme to be consistent w/ other packages. (`X.Y` -> `X.Y.Z`)