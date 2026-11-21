# Command Search demo captures

Captured 2026-11-21 from integrated commit `03bf7277d` on upstream `f499b24d4`, with Command Search enabled by default. All captures use offline demo mode and synthetic inventory and environment fixtures. These are native viewer captures. The Command Search demo scenarios are documented in [docs/TESTING.md](https://github.com/jumpinmimi/Aurora-Viewer/blob/feat/command-search/docs/TESTING.md).

| Scenario | Search | Outcome |
| --- | --- | --- |
| Menu command | ![World map search](01-command-640.png) | ![World map opened](01-command-740.png) |
| Favorite link | ![Favorite search](02-favorites-640.png) | ![Teleport confirmation](02-favorites-760.png) |
| Saved destination on map | Show on Map Aurora Lagoon | ![Saved destination selected](03-map.png) |
| Preferences page | ![Privacy search](04-preferences-640.png) | ![Privacy opened](04-preferences-740.png) |
| Local sky | ![Coastal Sunset search](05-sky-640.png) | ![Coastal Sunset applied](05-sky-1080.png) |
| Local water | ![Murky Water search](06-water-640.png) | ![Murky Water selected](06-water-1080.png) |
| Local day cycle | ![Dynamic Day search](07-day-cycle-640.png) | ![Dynamic Day selected](07-day-cycle-1080.png) |
| Toolbar action | ![Library search](10-toolbar-640.png) | ![Library opened](10-toolbar-740.png) |
| Legacy bars | ![Legacy bars palette](08-legacy.png) | Same menu result |
| French, high contrast, 150% text | ![French palette](09-french.png) | Translated command search |

These are offline demonstrations, including teleport confirmation and map selection. Human feature validation is recorded in [PR #4512](https://github.com/Aurora-Viewer/Aurora-Viewer/pull/4512).