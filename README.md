# Week 6 Example 2 — Werewolf VS BossBlob!

## Setup and Interaction Instructions

To run the sketch locally, open `index.html` in Google Chrome using Live Server.

**Controls:**
- Move: WASD
- Shoot: Spacebar (shoots in the direction you last moved)
- B: Skip to boss fight (testing only)
- Restart: R (after win or game over)

Explore the world, survive enemy waves as you move north, then enter the glowing boss zone to fight the giant orange blob. Watch the minimap to track enemies off screen.

**Adding Your Own Sounds**
1. Add your sound files to `assets/sounds/`
2. In `preload()`, uncomment the `loadSound()` lines and update the file paths
3. Uncomment the `play()` or `loop()` calls in the relevant functions — there are hooks for the boss music transition too

**Editing the Waves and Boss**
Open `data/enemies.json` to change when waves spawn, how many enemies appear, their speed, and the boss stats. Each wave has a `spawnAt` world Y value — lower values trigger later since the player starts at the bottom of the world.

**Opening the Chrome Console**
- **Windows:** Press `F12` or `Ctrl + Shift + J`, then click the **Console** tab
- **Mac:** Press `Cmd + Option + J`

## Assets

| File | Source |
|------|--------|
| `assets/images/302-wolf.jpg`[1] | Morin, V., 4K Fantasy Wolves: Guardians of the Dark Realm. Wallpaper Abyss - wall.alphacoders.com|
| `assets/images/302-NEWwolfsprite.png`[2] | Wolf sprite mod by Reedflower101 on DeviantArt — https://www.deviantart.com/reedflower101/art/Wolf-sprite-mod-153847281|
| `assets/sound/302-hitsound.mp3` [3] | Thud Impact Sound SFX | Royalty-free Music. — pixabay.com. |
| `assets/sound/302-sbmusic.mp3` [4] | Scary Background Music | Royalty-free Music | Royalty-free Music. — pixabay.com. |
| `assets/sound/shot1.mp3` [5] | Gun Shot | Royalty-free Music | Royalty-free Music. — pixabay.com. |

## References

[1] Vincent Morin. 2023. 4K Fantasy Wolves: Guardians of the Dark Realm. Wallpaper Abyss. Retrieved June 17, 2026 from https://wall.alphacoders.com/big.php?i=1090136
‌
[2] 2010. Wolf sprite mod by Reedflower101 on DeviantArt. Deviantart.com. Retrieved June 17, 2026 from https://www.deviantart.com/reedflower101/art/Wolf-sprite-mod-153847281
‌
[3] Virtual_Vibes. 2025. Thud Impact Sound SFX | Royalty-free Music. Pixabay.com. Retrieved June 17, 2026 from https://pixabay.com/sound-effects/film-special-effects-thud-impact-sound-sfx-379990/
‌
[4] VibeHorn. 2026. Scary Background Music | Royalty-free Music. Pixabay.com. Retrieved June 17, 2026 from https://pixabay.com/music/suspense-scary-background-music-495563/
‌
[5] u_62htdrvg4y. 2025. Gun Shot | Royalty-free Music. Pixabay.com. Retrieved June 17, 2026 from https://pixabay.com/sound-effects/film-special-effects-gun-shot-359196/
‌