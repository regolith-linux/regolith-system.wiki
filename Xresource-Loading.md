# Overview

This page describes how Regolith 2.0 loads Xresource files upon session init.

# Xresource Loading

1. User logs in, `regolith-session-init` is called, following logic implemented there.
2. All files in `/etc/regolith/Xresources.d` are merged in alpha descending order.
3. `~/.Xresources` is merged (Not used by Regolith, simply for users that already have general Xresources setup)
4. `~/.config/regolith/Xresources` is loaded
5. If `regolith.look` is defined and is a valid file path to an Xresource file it is loaded.  Else, hard-coded Xresource file `/usr/share/regolith-look/minimal/root` is loaded.
6. `gnome-session` and window manager are loaded.

# Files and logic being deprecated
1. Deprecate `~/.Xresource-regolith`
2. Deprecate `/etc/regolith/styles/root`

