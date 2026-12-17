[![Download Latest Release](https://img.shields.io/badge/Download-Latest_Release-orange?style=for-the-badge&logo=github)](https://github.com/rittermod/FS25_FenceDistanceHotfix/releases/latest/download/FS25_FenceDistanceHotfix.zip)

# Fence Distance Hotfix

Lets pastures from husbandry mods be placed again after FS25 patch 1.25 changed the validation of the distance between fence posts.

Patch 1.25 added a minimum length for a fence segment, based on the shortest panel of that fence. A pasture with a built-in fence checks every built-in segment while you place it. If one segment is shorter than the minimum, the pasture cannot be placed anywhere: the cursor shows "Distance too short", and nothing appears in the log. This mod lets a built-in segment that is too short for one panel through again, only while you place a pasture.

This is a temporary fix that gives husbandry mod authors time to update their mods without hurry. It will be retired in a while, once authors have had time to update. Once the husbandry mods you use are updated, you no longer need this mod.

## Features

- **Pastures place again** - a pasture whose built-in fence has a segment too short for one panel can be placed, as before patch 1.25
- **Short segments look as before 1.25** - such a segment gets no fence panel, so a visible fence shows a gap there
- **Your own fences keep the new rule** - fences you draw with the fence tool, including a pasture's customizable side, still need the 1.25 minimum length
- **Nothing to set up** - no settings, and no changes to the husbandry mod
- **Nothing is saved** - the mod writes no savegame data, and pastures placed with it still load after you remove it

## Notes

- Only the new minimum length is lifted: a pasture with a near-zero fence segment, or one the game refuses for another reason, still cannot be placed.
- Singleplayer only - this version does not support multiplayer.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Troubleshooting

The log shows one `FALLBACK:` line for each short segment the mod let through, with its length and the fence's panel data. Include those lines when you report a problem.

If the log shows no `FALLBACK:` lines, open the developer console and run:

```
rmSetLoglevel FenceDistanceHotfix DEBUG
```

Then place the pasture again.

## Support

Found a bug or have a feature request? [Open an issue](https://github.com/rittermod/FS25_FenceDistanceHotfix/issues)
