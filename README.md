# Stardew Valley Trainer

**[Direct download – StardewValleyTrainer-1.9.1.zip](https://github.com/Leak1337/stardew-valley-trainer/releases/download/v1.9.1/StardewValleyTrainer-1.9.1.zip)** | [Latest release](https://github.com/Leak1337/stardew-valley-trainer/releases/latest) | [Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/57477)

Extract the ZIP into `Mods` and start Stardew Valley through SMAPI.

[Deutsche Anleitung](README.de.md)

An in-game trainer for Stardew Valley 1.6.15 on Windows. Press **F5** in a single-player save to open the menu. The trainer follows your game language and supports English and German. To change the key, set `MenuKey` in the trainer's `config.json` and restart the game.

| Tab | Features |
| --- | --- |
| Player | Gold, health, energy, backpack slots, a player-only movement speed bonus, and base-game debuff removal |
| World | Teleport to named destinations, return to your last departure point, advance or freeze time, and set tomorrow's weather |
| Items | Search by name or item ID, then select quantity and quality |
| Farm | Water soil, mature crops, refill watering cans, care for animals, repair fences, and finish running machines at your current location |
| Skills | Add XP to the five base-game skills |
| Friendship | Add friendship points for villagers you've already met |
| Gifts | See each villager's location, birthday, hearts, gift counts, and gift preferences. Add individual items to your inventory |
| Recipes | Count learned recipes and unlock cooking or crafting recipes |
| Community | Browse actual Community Center bundles, spawn required items at their required quality, complete a bundle or the center, find missing museum donations, and finish journal quests |
| Mods | See loaded add-ons and their compatibility profiles, save waypoints, and browse expansion content |
| Equipment | Change your selected tool tier, teleport to a chosen mine floor, or place a ladder down |
| Fancy | Random emotes, a light show, nearby villager emotes, and temporary luck and magnetism boosts |

Under **Gifts**, use the top arrows to switch villagers and the bottom arrows to browse items. **Loves** shows their best gifts. Ratings come from the game. Select **+1 to inventory** to get an item you can give to the villager.

Enter your own amounts for gold, items, XP, and friendship points.

Open **Community → Community Center** to browse bundles and get the missing items. Item spawns leave the donation for you. **Complete this bundle** fills the selected bundle immediately, keeps its unclaimed reward available, and unlocks the room when all of its bundles are finished. **Complete the center** asks for confirmation before filling all remaining Community Center bundles. The tracker uses the loaded save's bundle definitions, including remixed bundles. The Joja route does not use these actions.

**Community → Museum** lists missing donations so you can get an item and give it to Gunther. **Community → Quests** can complete a visible journal quest after confirmation, with any available reward left in the quest journal. Under **Equipment**, select a supported tool on your toolbar before changing its tier. The mine controls accept an exact floor and require the Skull Key for Skull Cavern.

Open **World → Fast travel** and choose a **Teleport to …** button to move there immediately. **Return to your last departure point** takes you back if that tile is still accessible. Use **World → Time & weather** to set tomorrow's valley forecast or advance the clock in multiples of 10 minutes. Clock advance stops before the forced end of the day.

Under **Player**, choose a movement speed bonus from 1 to 20 and apply it. The bonus affects only your character and lasts for the current play session until you reset it. Under **Fancy**, you can set the strength and duration of the temporary luck or magnetism boosts.

## Vanilla and modded saves

SMAPI is the only required game add-on. Items, villagers, gift tastes, and recipes are read from the game's loaded data, including content added or edited by compatible mods.

Search **Gifts** by a villager's display name or internal name. When an expansion is loaded, **Items** and **Gifts** offer its own filter as well as **All**. **Recipes** can learn the recipes whose outputs belong to a selected expansion. Other installed add-ons appear by name and version under **Mods → Detected mods**.

### Optional mod compatibility

| Mod | Trainer behavior |
| --- | --- |
| [Stardew Valley Expanded](https://github.com/FlashShifter/StardewValleyExpanded) | Item, villager, and recipe filters. Fast travel to Blue Moon Vineyard, Shearwater Bridge, and Adventurer Summit via the loaded maps. |
| [Ridgeside Village](https://github.com/Rafseazz/Ridgeside-Village-Mod) | Filters namespaced items and recipes and villagers with Ridgeside homes. Full Ridgeside installation testing is pending. |
| [Automate](https://github.com/Pathoschild/StardewMods/tree/develop/Automate) | **Finish running machines** skips machines returned by Automate's group API. If the API is unavailable, this action pauses until the machine groups can be checked. |
| [UI Info Suite 2](https://github.com/Annosz/UIInfoSuite2), [NPC Map Locations](https://github.com/Bouhm/stardew-valley-mods/tree/main/NPCMapLocations), [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541), [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518) | Recognized in **Detected mods**. The trainer uses its own menu and only opens during free play. |
| [DaisyNiko's Earthy Recolour](https://www.nexusmods.com/stardewvalley/mods/5255), [Seasonal Outfits – Slightly Cuter Aesthetic](https://www.nexusmods.com/stardewvalley/mods/5450), [Visible Fish](https://www.nexusmods.com/stardewvalley/mods/8897) | Recognized in **Detected mods**. The trainer reads the live game assets and leaves those mods' rendering to them. |

Recognition is based on the loaded mod's SMAPI manifest. The compatibility profile describes how the trainer interacts with the mod. Check each add-on's own SMAPI and dependency requirements.

Version 1.9.1 adds SMAPI update detection through Nexus Mods and GitHub. Its release ZIP includes the license, attribution and a link to the corresponding source.

Version 1.9.0 was tested with a base-game save and in a separate profile with Expanded 1.15.11, Automate 2.4.5, UI Info Suite 2 2.3.7, Chests Anywhere 1.29.1, and Lookup Anything 1.50.0 loaded together. Ridgeside filters were tested with representative Content Patcher data. The full Ridgeside mod, NPC Map Locations, and the three visual mods were outside this playtest.

You can mark up to three tiles you've reached on persistent maps, including mod maps. Waypoints are stored per save when you save the game. If the map disappears or the tile gets blocked, travel is unavailable.

The clock resumes the next morning. Special days can override the selected weather. Permanent changes take effect in your save when the game next saves normally.

## Build and install

1. Install [SMAPI](https://smapi.io/) for your Stardew Valley version. This trainer was built against Stardew Valley 1.6.15 and SMAPI 4.1.10.
2. With a .NET SDK installed, build the trainer and set `-GamePath` to your game directory.

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\Build.ps1 -GamePath 'C:\Path\to\Stardew Valley'
   ```

3. Copy `dist\StardewValleyTrainer` into the game's `Mods` directory.
4. Start `StardewModdingAPI.exe` and load a single-player save.

## License and attribution

**Original project:** [Leak1337/stardew-valley-trainer](https://github.com/Leak1337/stardew-valley-trainer).

The project's original code at this revision is licensed under [GPL-3.0-only](LICENSE), except where separate terms are stated. Distribution is subject to the GPL's corresponding source requirements. Under section 7(b), preserve the original repository URL in the attribution notice in [NOTICE](NOTICE) when distributing covered code, including copyrightable excerpts. Private use does not require disclosure. Earlier copies made available under [Apache 2.0](LICENSE-APACHE-2.0) retain their existing terms. Third-party material and files expressly licensed separately retain their own terms. This does not license the game or its files.
