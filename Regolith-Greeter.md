## Overview

The Regolith Greeter is an application that is launched automatically on the user's first login as part of the _First Time User Experience_ (FTUE) and orients the user to the main operating system features.

## Goals

The Regolith Greeter is meant to provide an onboarding to the user with key information to get him/her productive quickly.

- Welcome the user
- Thank him/her for installing Regolith
- Introduce the basic operating system features to make the user productive quickly. Ex: switch workspaces, open firefox, open terminal, open control center. *[KG] This I think is the core, and the challenging part.  Mobile apps often employ [clever overlays](https://www.pinterest.com/Johnsenmc/app-overlay-examples/) to guide users through common workflows.*
- Highlight of the latest features that make Regolith special *[KG] Does this imply the greeter runs on every update, point release updates, major version updates, or just at install time?*

## Tenets

- The user should be able to skip the greeter easily.
- The onboarding experience should be quick and simple.
- [KG] Do we favor providing the most up-to-date info or the robustness of the app (ie no network access)

## Design

The Greeter is a simple slideshow. [Example template](https://app.moqups.com/Mnq4cV8LuR/view/page/ad64222d5).

_Guillaume: We could decide to make something more complex along the lines of what Budgie or Mint do but I would be more in favor of keeping it lightweight._  

[KG] I'm unaware of Budgie and Mint's approach, do you have a link to share?

## Content

In no particular order:

- Welcome & thanks for installing
- Navigation tips and Remontoire
- Link to documentation and what you can find there
- List of main new features
- [KG] What about asking the user for preferences like default look, default meta key, etc.?
## Other Notes

- This is the dialog that GNOME has that Ubuntu customizes for this purpose: https://wiki.gnome.org/Design/OS/InitialSetup  It's interesting to note that this is an interactive UI. Questions are asked changes are made to the system as a result.
- It will need a name taken from the Alastair Reynolds Revelation Space fiction.