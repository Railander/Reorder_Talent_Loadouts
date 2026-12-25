# Reorder Talent Loadouts Changelog

## Unreleased

- Fixed: opening the talent loadout dropdown right after the game resets the list order now refreshes the menu immediately instead of showing the unsorted order until reopened.

## v1.10.4

- Fixed: if the talent loadout dropdown only partially initializes on first load, retrying now completes setup cleanly without duplicating dropdown behavior.

## v1.10.3

- Fixed: an unreadable mouse position during a drag can no longer cause an error while reordering loadouts.
- Fixed: a rare error when updating the reset button highlight if its icon is unavailable.

## v1.10.2

- Updated for World of Warcraft: Midnight (12.1.7).

## v1.10.1
- Saved loadout positions are kept when the game briefly cannot report a loadout's name (for example right after a patch or server transfer), instead of losing the name needed to restore them later.
- A name-based recovery no longer discards a loadout's saved position while the game's loadout list is temporarily unreadable.
- Fixed a damaged saved order being able to drop other saved loadouts from the list.

## v1.10.0
- Fixed the player cast bar occasionally disappearing until the interface was reloaded after changing loadouts (World of Warcraft: Midnight).
- Fixed the Starter Build losing its saved position after a temporary glitch in the loadout list.
- Fixed loadout positions shifting when one of two identically named loadouts was deleted.
- Fixed a rare case where a loadout could be dropped at a stale position if the list became unreadable mid-drag.
- Fixed drag-and-drop sometimes stopping after a few reorders until the interface was reloaded.
- Fixed "Reset Order" not always clearing an older saved order.
- Reworked how the loadout order is applied and the dropdown refreshed, for better compatibility and stability.

## v1.9.0
- Your saved order no longer forgets loadouts that briefly go missing from the list — they return to their spot.
- New loadouts now appear above Starter Build, like the default list.
- The reset button only appears when your order actually differs from the default.
- Clicking entries in other dropdown menus no longer wakes the addon.
- Renamed loadouts keep their saved position more reliably.

## v1.8.2
- The addon now does no work at all between drags (it used to run a tiny check every frame).

## v1.8.1
- Loadouts now work in World of Warcraft: Midnight (12.1.5). Nothing changes in game.

## v1.8.0
- Dragging and reset now work everywhere, including combat, Mythic+, and PvP — no more pausing while protected, no chat notices.

## v1.7.0
- Fixed drag-and-drop reordering and saved loadout order not being applied — dragging works again and your saved order is used on every open.
- Reordering now pauses automatically while protected (combat, Mythic+, PvP encounters) with a single chat notice, and resumes by itself afterwards — including if you reload mid-combat.
- The reset button hides while protected instead of taking clicks that cannot apply.
- Previously saved orders carry over untouched; damaged saved data is safely ignored instead of causing errors.

## v1.6.0
- Maintenance release: packaging cleanup, no player-facing changes.
