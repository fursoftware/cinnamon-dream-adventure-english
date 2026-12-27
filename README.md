# Cinnamon: Dream Adventure: English translation

A fan-made English translation of **Cinnamon: Yume no Daibouken**
("Great Dream Adventure"), a Japan-only Game Boy Advance game from 2004 starring Sanrio's Cinnamoroll.

| Title screen | World Map | Story | Stage start |
|:---:|:---:|:---:|:---:|
| ![Title screen](images/01-title.png) | ![The World Map with Sweets Land selected](images/02-world-map.png) | ![Espresso thanking Cinnamon in a story scene](images/03-story.png) | ![Flower Field, stage 1, starting](images/04-stage-start.png) |
| **Flower Field** | **Clock Room** | **Theme Park** | **Sweets Land** |
| ![Linking sweets in the Flower Field](images/05-flower-field.png) | ![A three-sweet link in the Clock Room](images/06-clock-room.png) | ![Flying past sweets in the Theme Park](images/07-theme-park.png) | ![Cinnamon on a cake platform in Sweets Land](images/08-sweets-land.png) |
| **Hints** | **Stage Clear** | **Results** | **Sweets Album** |
| ![A hint sign about breaking blocks](images/09-hint.png) | ![The Stage Clear banner](images/10-stage-clear.png) | ![The results screen with a new high score](images/11-results.png) | ![Mont Blanc in the Sweets Album](images/12-sweets-album.png) |

## What is translated

- **Story:** every scene, from the opening to the ending, and the credits.
- **Gameplay:** stage names, hint signs, techniques, the pause menu, results and Game Over.
- **Side content:** every sweet in the Sweets Album, with its description, and the High Score book.
- **Graphics:** the title logo, menus, map labels, banners and buttons, redrawn to match the original style.

## How to play

You need your own copy of the Japanese game. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 4,194,304 bytes |
| CRC32 | `5A2CADA1` |
| SHA-1 | `ffa0b28b9cf3e3a96713b41abca4c076123702ea` |

1. Download the `.bps` file from the [latest release](../../releases/latest).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a GBA emulator, or on real hardware with a flashcart (not tested).

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Yume no Daibouken (Japan).gba" patch/cinnamon-dream-adventure-english-v1.0.bps "Dream Adventure (English).gba"

The patched ROM should be 8,388,608 bytes with CRC32 `7400095D`. It is bigger than the original to make room for the English text and graphics.

## Known issues

- The whole game has not been played through in English yet, so later stages may have problems.
- The staff names in the credits are best-guess readings, so some spellings may be wrong.
- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## More Cinnamoroll in English

- [Cinnamon: Fluffy Mission](https://github.com/fursoftware/cinnamon-fluffy-mission-english)
- [Cinnamoroll: Here I Am!](https://github.com/fursoftware/cinnamoroll-here-i-am-english)

## Changes

- **v1.0:** First public release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** translation, programming and testing
- **Fredoka** (SIL Open Font License), used for lettering in the graphics
- **mGBA**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Sanrio or Imagineer.
Cinnamoroll and the original game belong to their respective owners.
