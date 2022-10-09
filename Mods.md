# Mods

Mods are special effects you can enable in a modchart. You can adjust the intensity, speed, and easing of a mod.

Below are the mods that you can currently use as of Average4k b11.2.3.
Most mods will have an example video. Note that these are not accurate to the gameplay in Average4k.

## Non-Column-Specific Mods
These mods affect all columns in gameplay.

These mods are activated using `activateMod(modName, beat, beatLength, easing, amount)`

`modName` - The name of the mod.

`beat` - The time the mod begins in beats.

`beatLength` - The amount of time in beats it takes to tween to the `amount`.

`easing` - The ease function used to tween to the `amount`. For a list of easings, [use this link.](https://easings.net) Make sure this value is all lowercase.

`amount` - The amount the value tweens to. The way this works varies between mods, so be careful.

## Column-Specific Mods
These mods affect certain columns.

These mods are activated using `activateModMap(modName, beat, beatLength, easing, amount, col)`

`modName` - Same as above. Make sure the column-specific variant is being used here.

`beat` - Same as above.

`beatLength` - Same as above.

`easing` - Same as above.

`amount` - Same as above.

`col` - Which column you're applying the mod to. `0` is left, `1` is down, `2` is up, `3` is right.

All mods will display their column-specific variant next to the name `like this`. If there is no column specific variant, it is not available.

## Mod List

### drunk `drunkCol`
Affects the X-axis and waviness of the notes as they travel up.

[Click here to see the example video.](https://craftedcart.gitlab.io/notitg_docs/_static/video/mod/Drunk.webm)

### tipsy `tipsyCol`
Affects the Y-axis. Columns move up and down.

[Click here to see the example video.](https://craftedcart.gitlab.io/notitg_docs/_static/video/mod/Tipsy.webm)

### aconfusion `confusion`
Receptors and notes rotate. Unlike other mods, the amount is the angle the notes rotate to.

[Click here to see the example video.](https://craftedcart.gitlab.io/notitg_docs/_static/video/mod/Confusion.webm)

### wave `waveCol`
Moves all notes in a wave-like action across the Y-axis. It is recommended that this should be used for slower scroll speeds.

[Click here to see the example video.](https://craftedcart.gitlab.io/notitg_docs/_static/video/mod/Wave.webm)

### dizzy
Rotates the notes depending on how far they are.

[Click here to see the example video.](https://craftedcart.gitlab.io/notitg_docs/_static/video/mod/Dizzy.webm)

### amovex `movex`

Moves the playfield along the X-axis.

### amovey `movey`

Same as `amovex`, but it moves the playfield along the Y-axis.

### mini `miniCol`

Scales the playfield. Set to `0.5` by default. `1` is half the size and `0` is double of the current size.

### reverse

**This mod is only available on column-specific mods.**

Reverses the column's scrollspeed.

## Stealth
**This mod is only available on column-specific mods.**

Stealth is a mod that has multiple properties that can be adjusted. 

For an example of stealth, [click here.](https://craftedcart.gitlab.io/notitg_docs/_static/video/mod/Stealth.webm)

The following are:

### stealthOpacity

Sets a column's transparency.

### stealthWhite

Sets how white a column is.

### stealthReceptorOpacity

Same as `stealthOpacity`, but only affects the receptor of the column.

# Current Global Stuff
- config.downscroll
- config.noteSize
- setScrollSpeed(speed)
- setNoteSize(size)
- (???) setNoteSkin(skin) // i swear this was a thing, it's not on the mod docs tho