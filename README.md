# Stardew Valley Trainer

<div align="center">

**[Download v1.9.1 (ZIP)](https://github.com/Leak1337/stardew-valley-trainer/releases/download/v1.9.1/StardewValleyTrainer-1.9.1.zip)** · [Latest release](https://github.com/Leak1337/stardew-valley-trainer/releases/latest) · [Release notes](https://github.com/Leak1337/stardew-valley-trainer/releases/tag/v1.9.1) · [Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/57477) · [Deutsch](README.de.md)

[Features](#features) · [Installation](#installation--updates) · [Compatibility](#compatibility--troubleshooting) · [Development](#development) · [License](#license--attribution)

</div>

| | Details |
|---|---|
| Trainer version | **1.9.1** |
| Game version | Stardew Valley **1.6.15** |
| Platform | Windows (tested) |
| Mod loader | [SMAPI](https://smapi.io/) 4.1.10 or later; v1.9.1 smoke-tested with 4.5.2 |
| Supported mode | Single-player, loaded save, free play |
| Menu | **F5** (configurable); **Esc** to close |
| Languages | English and German; follows the game's language |

## What it does

A native in-game trainer for Stardew Valley. Open it with **F5** while playing to look up loved gifts and birthdays, find items, manage recipes and help with farm chores without leaving your save. The same menu also includes optional progression tools, travel, equipment and Community Center controls.

No external trainer or extra modding framework is required beyond SMAPI. The trainer reads the live game data rather than relying on a fixed list of vanilla items, recipes or residents.

## Features

All twelve tabs and their available tools are listed below. The detailed explanation, examples and edge cases can be expanded separately.

| Tab | Available tools |
|---|---|
| **Player** | • Add gold (custom amount)<br>• Restore health and energy immediately<br>• Maintain health / maintain energy (separate toggles)<br>• Upgrade backpack to 36 slots<br>• Remove supported base-game debuffs<br>• Apply or reset player-only movement speed bonus (1–20) |
| **World** | • Fast travel: Farm, Pelican Town, Beach, Mine entrance, Railroad, Bus Stop, Cindersap Forest and Mountain (where unlocked/available)<br>• Return to last departure point<br>• Freeze time or advance in ten-minute steps<br>• Set tomorrow's valley weather: sunny, rain, storm or snow<br>• Expanded fast travel destinations when the expansion is detected |
| **Items** | • Browse live game item catalog with icons and qualified IDs<br>• Search by display name, internal name or item ID<br>• Spawn selected quantity<br>• Select Normal, Silver, Gold or Iridium quality (where supported)<br>• Filter by detected expansion |
| **Farm** | • Water planted soil<br>• Mature living crops<br>• Refill watering cans<br>• Feed animals or pet animals<br>• Repair damaged fences<br>• Finish eligible running machines, skipping machines reported by Automate |
| **Skills** | • View current XP<br>• Add custom XP to Farming, Fishing, Mining, Foraging or Combat (base-game cap) |
| **Friendship** | • Browse villagers you have met<br>• View their hearts<br>• Add custom friendship points |
| **Gifts** | • Search villagers by display/internal name and supported expansion<br>• View location, birthday, hearts and gifts given today/this week<br>• Browse Loves, Likes, Neutral, Dislikes and Hates based on the live game data<br>• Add one suggested gift to inventory |
| **Recipes** | • View learned and total cooking/crafting recipe counts<br>• Learn all cooking recipes<br>• Learn all crafting recipes<br>• Learn recipes filtered by detected expansion |
| **Community** | • Browse Community Center bundles, including remixed bundles<br>• View missing ingredients, amounts and required quality<br>• Add a required item or get missing sets for manual donation<br>• Complete selected bundle or confirm completion of the center (not Joja route)<br>• Find missing museum donations and add finds for manual donation<br>• List active journal quests and confirm quest completion |
| **Mods** | • List detected mods, versions and recognized compatibility profiles<br>• Browse supported expansion items and residents<br>• Mark, replace and travel to up to three saved waypoints on persistent maps |
| **Equipment** | • Change selected axe, pickaxe, hoe, watering can or pan tier (supported levels; retains enchantments)<br>• Warp to an exact Mines floor (1–120)<br>• Warp to Skull Cavern floor (1–999; requires Skull Key)<br>• Place a ladder down on a clear adjacent tile where permitted<br>• Return to the mine entrance |
| **Fancy** | • Random emote<br>• Light show<br>• Nearby villager emote party<br>• Lucky streak or Super magnet (temporary boosts; adjustable strength/duration)<br>• Clear temporary effects |

<details>
<summary><strong>Detailed feature guide — player, farming, gifts, quests, travel and more</strong></summary>

### Player, inventory and progression

- Enter your own positive whole-number amounts for gold, items, XP and friendship points. Gold addition is capped to avoid integer overflow.
- Restore health or energy immediately, or toggle maintenance during free play. Maintenance is not an invulnerability guarantee; the maintenance toggles do not guarantee survival or prevent exhaustion.
- Set a player-only movement speed bonus of **1–20**. Reset it from the same tab. This bonus is session-scoped, not a permanent tool or save upgrade.
- The item catalog shows icons and qualified item IDs; it searches display names, internal names and IDs. Pick Normal, Silver, Gold or Iridium quality where the item supports quality. Insertion stops when the inventory cannot accept more items.
- Skill XP additions respect the base-game 15,000 XP cap. Friendship changes go through the game's own friendship method for met villagers.
- **Fancy** offers temporary luck or magnetism boosts with strength **1–20** and duration **1–600 seconds**, plus a clear-effects action.

### Farming and daily chores

The farm actions operate at the current location, except refilling watering cans in the player's inventory.

- Water planted soil or mature living crops. Dead crops are excluded.
- Refill watering cans, repair damaged fences, and feed or pet animals outdoors, in a barn or in a coop.
- Finish eligible running machines. When Automate is present, the action first queries its machine-state API and skips machines it reports. If the API cannot be checked safely, the action does nothing. See [optional mod compatibility](#optional-mod-compatibility).

### Gifts and recipes

Open **Gifts**, search by a villager's displayed or internal name, and use the upper arrows to switch villagers. Choose **Loves**, **Likes**, **Neutral**, **Dislikes** or **Hates** and browse items with the lower arrows. Ratings come from the game, including compatible content-pack changes. **+1 to inventory** gives you the selected item; you still hand it to the villager yourself.

**Recipes** shows learned cooking and crafting recipe counts and lets you learn the remaining recipes. When a supported expansion is loaded, its recipe filter selects recipes whose outputs belong to that expansion.

### Community Center, museum and quests

- **Community → Community Center:** browse bundles from the loaded save, including remixed bundles. See outstanding ingredients, amounts and required quality. Get missing sets and donate them yourself.
- **Complete this bundle:** fill the selected bundle directly. Unclaimed rewards remain available; rooms unlock when all their bundles are complete. Rooms with unrecognized bundle data are not forcibly unlocked.
- **Complete the center:** click once to request completion, then confirm. The Joja route does not use these actions.
- **Community → Museum:** browse missing donations, add an available find to the inventory and donate it to Gunther.
- **Community → Quests:** choose an active journal quest and confirm completion. Available rewards remain in the journal.

### Travel, time and equipment

- **World → Fast travel:** teleport to farm, town, beach, mine entrance, bus stop, forest, mountain or railroad. The railroad respects its first-year spring lock; some destinations depend on map availability.
- **Return to your last departure point** works when the saved tile is accessible. The previous departure is tracked for the play day.
- **Mods → Custom waypoints:** save up to three marked locations on persistent vanilla or mod maps. Waypoints are per-save and persisted when the game saves; missing maps and blocked tiles cannot be used.
- **World → Time & weather:** freeze time during free play or advance by multiples of ten minutes; the clock advance stops before the forced end of day. The freeze resets on the next morning. Choose sun, rain, storm or snow for tomorrow's valley forecast; special days may override it.
- **Equipment → Tools:** select an axe, pickaxe, hoe, watering can or pan in the toolbar. Enter an available tier from 0–4 (pan: 1–4). Enchantments and mod data carry over when the game creates the replacement tool; watering-can water is capped to the new capacity.
- **Equipment → Mines & Skull Cavern:** enter floor 1–120 in the Mines or 1–999 in Skull Cavern. Skull Cavern requires the Skull Key. Place a ladder on an available clear adjacent tile on a supported floor.


</details>

## Installation & updates

1. Install [SMAPI](https://smapi.io/) for your copy of Stardew Valley 1.6.15.
2. [Download the v1.9.1 release ZIP](https://github.com/Leak1337/stardew-valley-trainer/releases/download/v1.9.1/StardewValleyTrainer-1.9.1.zip) and extract it into the game's `Mods` directory. The folder should look like this:

   ```text
   Stardew Valley/
   └── Mods/
       └── StardewValleyTrainer/
           ├── manifest.json
           ├── StardewValleyTrainer.dll
           ├── i18n/
           ├── LICENSE
           ├── NOTICE
           └── SOURCE.txt
   ```

3. Start the game through `StardewModdingAPI.exe` (or your launcher configured to use SMAPI).
4. Load a single-player save, close other menus and press **F5**.

For an update, close the game first and back up your saves. Replace the old trainer files with the new release, keeping your own `config.json` if you customized it. Avoid nesting a second trainer directory inside the original one.

v1.9.1 adds update detection in SMAPI via the Nexus Mods and GitHub update keys, and ships license, attribution and a link to the corresponding source. See [the v1.9.1 release notes](https://github.com/Leak1337/stardew-valley-trainer/releases/tag/v1.9.1).

## Keyboard shortcuts

| Input | Action |
|---|---|
| **F5** | Open trainer during free play (default) |
| **Esc** | Close trainer |
| Mouse wheel | Scroll item, gift and Community lists |
| On-screen tabs/buttons and text fields | Navigate, browse and enter values |

To change the default menu key, edit the existing trainer `config.json` after the first launch, with the game closed. For example:

```json
{
  "MenuKey": "F5"
}
```

Use a valid SMAPI button name and restart. Choose a binding not already used by another mod.

## Screenshots

See the [in-game screenshots on Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/57477).

## Compatibility & troubleshooting

**SMAPI is the only required modding dependency.** The trainer is intended for single-player. It refuses to open during multiplayer, when no save is loaded, or while the player is not free to act. It is not designed to edit a multiplayer farm or another player's character.

### Optional mod compatibility

<details>
<summary><strong>Optional expansions, mod compatibility profiles and tested combinations</strong></summary>

| Mod | Trainer behavior |
|---|---|
| [Stardew Valley Expanded](https://github.com/FlashShifter/StardewValleyExpanded) | Item, villager and recipe filters; fast travel to Blue Moon Vineyard, Shearwater Bridge and Adventurer Summit via loaded map entrances. |
| [Ridgeside Village](https://github.com/Rafseazz/Ridgeside-Village-Mod) | Filters namespaced items/recipes and villagers with Ridgeside homes. Full Ridgeside installation testing is pending. |
| [Automate](https://github.com/Pathoschild/StardewMods/tree/develop/Automate) | **Finish running machines** skips machines returned by Automate's group/state API. If it is unavailable or the query fails, this action pauses rather than touching unverified machines. |
| [UI Info Suite 2](https://github.com/Annosz/UIInfoSuite2), [NPC Map Locations](https://github.com/Bouhm/stardew-valley-mods/tree/main/NPCMapLocations), [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541), [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518) | Recognized in **Mods → Detected mods**. The trainer uses its own menu and opens only during free play. |
| [DaisyNiko's Earthy Recolour](https://www.nexusmods.com/stardewvalley/mods/5255), [Seasonal Outfits – Slightly Cuter Aesthetic](https://www.nexusmods.com/stardewvalley/mods/5450), [Visible Fish](https://www.nexusmods.com/stardewvalley/mods/8897) | Recognized in **Detected mods**. The trainer reads the live game assets and leaves rendering to those mods. |

Detection uses loaded SMAPI manifests and, for recognized mods, selected update keys. A recognizable mod is not a guarantee of full compatibility: check its own installation requirements and test your combination on a backup. Other loaded add-ons are listed by name and version.

### Verified versions

| Validation | Scope |
|---|---|
| **v1.9.1** | Release DLL smoke-tested on Stardew Valley 1.6.15, SMAPI 4.5.2, base-game solo save. Gift spawning and crafting recipe unlocks passed using a MouseMiddle test binding; the release default is F5. |
| **v1.9.0** | Base game and a separate modded profile with Expanded 1.15.11, Automate 2.4.5, UI Info Suite 2 2.3.7, Chests Anywhere 1.29.1 and Lookup Anything 1.50.0 loaded together. |
| Ridgeside filters | Representative Content Patcher data tested, not a complete Ridgeside Village installation. |
| Other recognized mods | NPC Map Locations and the three listed visual mods were outside the above playtest. |

Later game, SMAPI and optional-mod versions are not automatically certified by these tests.

</details>

### Common problems

<details>
<summary><strong>Troubleshooting checklist</strong></summary>

| Symptom | Check |
|---|---|
| F5 does nothing | Launch through SMAPI, ensure the manifest and DLL sit inside a single mod folder, load a solo save, close any active menu, and verify `MenuKey`. Check SMAPI's console/log for load errors or a conflicting key. |
| No matching item or villager | Clear the search and select the **All** filter. Expansion filters are available only when the corresponding mod is detected. |
| Some items are missing from the inventory | Check available slots/stack space. The amount actually inserted is reported by the trainer. |
| Machine completion stops | If Automate is loaded, check its compatibility and SMAPI log. The action deliberately stops when the group/state API is unavailable. |
| Fast travel unavailable | The destination map must be loaded and the destination tile usable; the railroad and Skull Cavern also have game-specific requirements. |
| Save behavior seems different | Permanent changes persist when the game next saves normally; session toggles and previous departure are not permanent save upgrades. Test with a disposable or backed-up save. |

</details>

## Development

<a id="build-and-install"></a>

The trainer is a C# SMAPI mod with an integrated in-game menu. Source code and build scripts are included in this repository; no game binaries are distributed.

<details>
<summary><strong>Build, test and package from source</strong></summary>

### Build from source

**Requirements:** Windows with PowerShell and an installed .NET SDK, a local Stardew Valley 1.6.15 installation and compatible SMAPI (build baseline 4.1.10). The script uses the SDK's C# compiler with the game's bundled .NET 6 assemblies.

```powershell
git clone https://github.com/Leak1337/stardew-valley-trainer.git
cd stardew-valley-trainer

# Build the published version (omit checkout for current source).
git checkout v1.9.1

powershell -NoProfile -ExecutionPolicy Bypass -File .\Build.ps1 -GamePath 'C:\Path\to\Stardew Valley'
```

The optional `-SmapiAssembly` parameter points to the SMAPI DLL if it lives elsewhere. `Build.ps1` checks the required references before compiling.

| Output | Use |
|---|---|
| `dist\StardewValleyTrainer\` | Ready-to-install mod folder; copy into the game's `Mods`. |
| `dist\StardewValleyTrainer.zip` | Distribution archive; distinct from the versioned release filename. |

The archive is staged fresh and includes the manifest, DLL, both language files, license, attribution and matching source link.

### Source overview

- [`ModEntry.cs`](ModEntry.cs) and [`TrainerMenu.cs`](TrainerMenu.cs) and its companion source files — mod code and in-game tools.
- [`manifest.json`](manifest.json) — mod identity and version information.
- [`i18n/`](i18n) — English and German language files.
- [`Build.ps1`](Build.ps1) — build and package script.
- [`AGENTS.md`](AGENTS.md) — project contribution guidance.

### Verification before a release

There is no standalone automated test suite in this revision. A successful build alone does not establish in-game compatibility.

1. Inspect the built ZIP for the mod folder, DLL, manifest, both locale files and attribution/source notices.
2. Test in a disposable solo save: menu open and close, key configuration, EN/DE labels, item quantities and quality, gift ratings and recipe unlock.
3. For affected features, check invalid input, full inventory, blocked destinations, confirmations and normal save/reload.
4. Verify optional mods separately; record the exact game, SMAPI and mod versions tested. In particular, check isolated and Automate-reported machines when changing farm controls.
5. Keep the release version, source tag and archive consistent, preserve the SMAPI ID and update keys, and make sure `SOURCE.txt` points to the corresponding source. Update the English/German READMEs when changing visible behavior.

</details>

## Contributing & support

Report reproducible problems or suggestions through [GitHub Issues](https://github.com/Leak1337/stardew-valley-trainer/issues). Include the trainer version, exact game and SMAPI versions, affected menu/action, expected vs. actual result and relevant loaded optional mods. A relevant excerpt from your SMAPI log can help; redact personal paths or data before posting publicly.

Pull requests are welcome. Keep changes focused, preserve base-game behavior when optional mods are absent, maintain English/German text parity, and document which scenarios were actually verified.

## License & attribution

<a id="license-and-attribution"></a>

**Original project:** [Leak1337/stardew-valley-trainer](https://github.com/Leak1337/stardew-valley-trainer).

The project's original code at this revision is licensed under [GPL-3.0-only](LICENSE), except where separate terms are stated. Distribution is subject to the GPL's corresponding source requirements. Under section 7(b), preserve the original repository URL in the attribution notice in [NOTICE](NOTICE) when distributing covered code, including copyrightable excerpts. Private use does not require disclosure. Earlier copies made available under [Apache 2.0](LICENSE-APACHE-2.0) retain their existing terms. Third-party material and files expressly licensed separately retain their own terms. This does not license the game or its files.
