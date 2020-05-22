## Overview

The Regolith Greeter is an application that is launched automatically on the user's first login as part of the _First Time User Experience_ (FTUE) and orients the user to the main operating system features.

## Goals

The Regolith Greeter is meant to provide an onboarding to the user with key information to get him/her productive quickly.

- Welcome the user
- Thank him/her for installing Regolith
- Introduce the basic operating system features to make the user productive quickly. Ex: switch workspaces, open firefox, open terminal, open control center.
  - *[KG] This I think is the core, and the challenging part.  Mobile apps often employ [clever overlays](https://www.pinterest.com/Johnsenmc/app-overlay-examples/) to guide users through common workflows.*
  - *[GD] These look nice indeed. We could explore how to achieve this but I am wondering how many things would we have to highlight: the workspaces, the bar and remontoire (that's all there is on a fresh desktop)? If so, I'd use zoomed-in screenshots to make things easier.*
  - *[KG] I realize I'm out on a limb here, but if the greeter were interactive, then users could be presented on-screen with key combos to try (for example, toggling horizontal/vertical window layout) and the overlay could respond (potentially) to show the effect of the user's keypress.
- Highlight of the latest features that make Regolith special
  - *[KG] Does this imply the greeter runs on every update, point release updates, major version updates, or just at install time?*
  - *[GD] I would say for every v1.3, v1.4 if you update (not for a v1.4.2) and at install time.*
  - [KG] +1.  This gets into [symver](https://github.com/regolith-linux/regolith-desktop/issues/414) as well.

## Tenets

- The user should be able to skip the greeter easily.
- The onboarding experience should be quick and simple.
- [KG] Do we favor providing the most up-to-date info or the robustness of the app (ie no network access)

## Design

The Greeter is a simple slideshow. [Example template](https://app.moqups.com/Mnq4cV8LuR/view/page/ad64222d5).
- *[GD]: We could decide to make something more complex along the lines of what Budgie or Mint do but I would be more in favor of keeping it lightweight.* 
- *[KG] I'm unaware of Budgie and Mint's approach, do you have a link to share?*
- *[GD] [Elementary](https://thumbor.forbes.com/thumbor/960x0/https%3A%2F%2Fblogs-images.forbes.com%2Fjasonevangelho%2Ffiles%2F2019%2F07%2FUntitled-design-1200x675.jpg), [Mint](https://www.numetopia.fr/wp-content/uploads/2018/12/changement-theme-dans-panneau-bienvenue-linux-mint-19-1.png), [Budgie](https://github.com/BrannAR/brannar-welcome)*

## Content

In no particular order:

- Welcome & thanks for installing
- Navigation tips and Remontoire
- Link to documentation and what you can find there
- List of main new features
- [KG] Notes about breaking changes from previous version?  (i3 config changes, i3xrocks, etc.)
- [KG] What about asking the user for preferences like default look, default meta key, etc.?
  - *[GD] I like this idea a lot. I'd focus on similar Regolith specific config tweaks as you mention, instead of going for a full on Gnome Initial Setup. The former is similar to what Elementary does which I think is a good balance.* 
 - ~~Tell the user where their gsettings backup is and how to restore them should they remove regolith.~~

## Other Notes

- This is the dialog that GNOME has that Ubuntu customizes for this purpose: https://wiki.gnome.org/Design/OS/InitialSetup  It's interesting to note that this is an interactive UI. Questions are asked changes are made to the system as a result.
- It will need a name taken from the Alastair Reynolds Revelation Space fiction.
  - *[GD] Recommended read?*  [KG] :smile: It depends on your taste. I liked the books but favor this writer simply because I like the proper nouns he comes up with.
- This feature should fix https://github.com/regolith-linux/regolith-desktop/issues/3