# TextDraw Compatibility, Resolution & Safety Guide

This guide details how **TextDrawFX** achieves pixel-perfect visual fidelity, universal resolution independence, and bulletproof safety protections across GTA San Andreas client environments.

---

## 1. Resolution & Canvas Coordinate Independence

### The Virtual $640 \times 480$ Canvas
In San Andreas Multiplayer, all TextDraw coordinates $(X, Y)$ are mapped by the GTA:SA rendering engine to an internal virtual canvas of $640.0 \times 480.0$ units, regardless of the player's physical monitor resolution:

* $X = 0.0$ is always the extreme left edge of the display.
* $X = 640.0$ is always the extreme right edge of the display.
* $Y = 0.0$ is always the extreme top edge of the display.
* $Y = 480.0$ is always the extreme bottom edge of the display.

When a client runs at 1080p ($1920 \times 1080$), 1440p ($2560 \times 1440$), 4K ($3840 \times 2160$), or on a 21:9 Ultrawide monitor, GTA:SA scales the $640 \times 480$ space across the screen.

---

## 2. 21:9 Letterbox Widescreen Symmetry Calibration

### The Font 1 Box Ascent Phenomenon
In GTA San Andreas, a boxed textdraw (`UseBox = true`) using Font 1 does not start its colored bounding box at coordinate $Y$. Instead, GTA's `CFont::PrintString` adds an internal font ascent top padding proportional to `LetterSize.Y`:

$$\text{Top Padding} \approx 2.0 + (3.42 \cdot \text{LetterSize.Y}) \approx 35.8 \text{ SA-MP units (for LetterSize.Y } = 9.50)$$

If the bottom letterbox bar was positioned naively at $480.0 - \text{barHeight}$ ($415.0$):
* Its visible box would only begin at $415.0 + 35.8 = 450.8$.
* The visible bottom bar would only measure $480.0 - 450.8 = 29.2$ units, while the top bar measured $65.0$ units!

### The TextDrawFX Mathematical Solution
TextDrawFX incorporates the calibrated font ascent offset directly into the easing formula:

$$\text{curBottomY} = 480.0 - ((\text{barHeight} + 35.8) \cdot \text{factor})$$

At full deployment ($\text{factor} = 1.0$), the bottom bar is positioned at $480.0 - \text{barHeight} - 35.8$. The visible top edge of the box begins at exactly $480.0 - \text{barHeight}$ and extends past the bottom edge of the screen, guaranteeing **strictly identical pixel heights for both top and bottom bars on any display resolution**.

### Dynamic Letter Size Resizing
Because visible Font 1 box height in GTA:SA is strictly proportional to `LetterSize.Y` ($\approx \text{LetterSize.Y} \times 9.5$), dynamic scaling is automatically applied to both bars upon invocation:
$$\text{topLetY} = \frac{\text{barHeight}}{9.5}, \quad \text{botLetY} = \frac{\text{barHeight} + 35.8}{9.5}$$
This ensures that whether `barHeight` is set to 30.0, 65.0, 100.0, or any custom value, the visible boxes scale physically to that exact height, completely eliminating gaps at $Y=0$ or cutoffs at $Y=480$ regardless of how the input textdraws were originally constructed.

---

## 3. Proportional Font Kerning & Outline Dilation (`_TDFX_LayoutChars`)

### Why Monospace & Naive Spacing Fails in GTA SA
Fonts 0, 1, 2, and 3 in GTA San Andreas are **proportional fonts**, meaning that each individual glyph possesses its own unique horizontal metric stored in the game client's `fonts.dat` data asset. Furthermore, GTA SA's text engine (`CFont`) adds the active outline thickness directly to character advance spacing:

$$\text{Character Advance Width} = (\text{Width}_{\text{fonts.dat}}[\text{font}][\text{char}] + \text{Outline}) \times \text{letterSizeX}$$

If individual characters in multi-part animations (such as `LetterRain`, `WaveMotion`, and `HopLetter`) are laid out without exact `fonts.dat` metrics and outline dilation:
1. Narrow letters appear unnaturally spaced out, while wide letters collide.
2. The animation letters occupy fewer screen pixels than the consolidated native textdraw.
3. When the effect finishes and restores the original TextDraw, the text visibly snaps or shifts horizontally.

### Native GTA:SA Metric Table (`TDFX_FontWidths`)
TextDrawFX embeds the exact 95-character proportional width table for all 4 textdraw fonts (0, 1, 2, and 3) from GTA San Andreas. In addition, `_TDFX_LayoutChars` dynamically retrieves the textdraw's configured outline thickness (`SetOutline`) and factors it into character layout:

* **Font 0 (Diploma / Bank Gothic)**: Complete proportional widths for ASCII 32..126.
* **Font 1 (Bank Gothic / Standard)**: Complete proportional widths for ASCII 32..126.
* **Font 2 (Pricedown)**: Complete proportional widths for ASCII 32..126.
* **Font 3 (Condensed Beckett)**: Complete proportional widths for ASCII 32..126.

This achieves **100% pixel-perfect alignment** between animated individual characters and the restored parent TextDraw across any resolution and alignment mode.

### Clean Background Box & Ghost Text Elimination
When multi-character animations run on a textdraw with `UseBox` enabled, simply setting the text color alpha to 0 (`0x00`) still causes GTA SA to render the solid black outline of the stationary original string underneath the moving glyphs.

TextDrawFX solves this cleanly:
1. When the animation starts, the parent textdraw is temporarily set to a single space (`" "`).
2. A space character has zero glyph pixels and zero outline pixels, eliminating all ghost silhouettes.
3. The background box (`UseBox`) remains rendered at full geometry and opacity behind the moving letters.
4. When the animation concludes or is stopped, the full original string and text color are restored instantaneously.

---

## 4. TextDraw Types & Safety Constraints

TextDrawFX validates and adapts its behaviors depending on the target textdraw's internal type:

### 1. Standard Text (Fonts 0 - 3)
* Compatible with all 36 effects (on SA-MP, all but the motion effects: see [section 6](#6-server-support-openmp-and-sa-mp)).
* Full support for background boxes (`UseBox`).

### 2. Texture Sprites (Font 4)
* Compatible with Opacity Fades (`FadeIn`, `FadeOut`, `FadeColor`), Coordinate Sliding (`Slide`), 2D Bounding Box Bounce (`Bounce`), Circular Bounce (`BounceCircle`), and Screen Shake (`Shake`). Slide, Bounce, BounceCircle and Shake are open.mp only.
* Incompatible text effects (such as `Typewriter`, `Scramble`, or `LetterRain`) are safely intercepted and rejected to protect sprite stability.

### 3. 3D Preview Models (Font 5)
* Compatible with 3D Turntable Spin (`Spin3D`), Harmonic Floating Hover (`Hover3D`), Coordinate Slide (`Slide`), Alpha Fading (`FadeIn`, `FadeOut`), and Screen Shake (`Shake`). Slide and Shake are open.mp only.
* In SA-MP, preview models use the `BackgroundColor` property as the model object index/ID. TextDrawFX's color fading hooks preserve the object model ID, preventing preview models from turning into invalid skins or objects.
* **Blinking during `Spin3D` and `Hover3D` (client limit):** the client only applies a new rotation or zoom when it receives the textdraw again, and every time it does, it rebuilds the preview. For about one frame it then draws the textdraw as an ordinary one: the model and its background disappear, and a box with a visible box colour shows as a strip one text line high, because the client reads the preview's width as the right edge of an ordinary box. These effects send the textdraw on every frame (`TDFX_FRAME_INTERVAL`, 40 ms by default), so this happens roughly a quarter to a half of the time and the preview visibly blinks. Measured with the SA-MP 0.3.7-R5 client, alike for vehicles, skins and objects; a preview that is shown once and left alone does not blink. The server cannot avoid the rebuild, so the effects are kept as they are.
* **Hiding the strip:** the preview's background comes from the background colour (`PlayerTextDrawBackgroundColor` / `TextDrawBackgroundColor`), not from the box colour. A box colour with alpha 0 (`0x00000000`) hides the strip and leaves the preview looking the same; the blinking remains.
* **Vehicle colours:** a vehicle preview whose colours were never set (or set to `-1`) gets new random colours every time the client rebuilds it, so during `Spin3D` and `Hover3D` it would change colour on every frame. Pass `vehColour1` / `vehColour2` to these functions, or set the colours yourself before the effect (`PlayerTextDrawSetPreviewVehCol` / `TextDrawSetPreviewVehCol`; on open.mp `PlayerTextDrawSetPreviewVehicleColours` / `TextDrawSetPreviewVehicleColours`).

### 4. Background Box Scaling Safety in 3D Animations
During high-impact scale animations (such as `ShockwaveSlam`), scaling the textdraw down from a $2.4\times$ multiplier causes GTA SA to scale the background box across the entire viewport. TextDrawFX automatically suppresses `UseBox` during the plummet phase and restores it instantaneously upon impact.

---

## 5. GTA SA Formatting Tag Tokenizer

GTA:SA text formatting codes must be parsed atomically to prevent visual corruption:
* Color tags: `~r~`, `~g~`, `~b~`, `~y~`, `~p~`, `~w~`, `~h~`
* Control tags: `~n~` (newline), `~u~` (up arrow), `~d~` (down arrow), `~<~` (left arrow), `~>~` (right arrow)
* Dynamic keybind tags: `~k~~PED_FIREWEAPON~`

TextDrawFX's tokenizer treats multi-character tags as atomic single tokens during Typewriter, Scramble, Glitch, and Shimmer effects, ensuring that tags are never bisected into raw text.

---

## 6. Server Support: open.mp and SA-MP

### Compiler
TextDrawFX requires the **Pawn compiler 3.10 or newer**. The compiler shipped with open.mp also builds SA-MP scripts against the stock SA-MP includes. The pawncc 3.2 bundled with the SA-MP server package is not supported, and the include stops with an `#error` if it is used. With a supported compiler, the include builds with 0 errors and 0 warnings against the open.mp, SA-MP 0.3.7 and SA-MP 0.3.DL includes.

### Motion effects need open.mp
Seventeen effects move the textdraw on screen. Moving an existing textdraw needs the `PlayerTextDrawSetPos` and `TextDrawSetPos` natives: open.mp has both, SA-MP has neither. Recreating the textdraw on every frame was considered and rejected: it flickers, changes the textdraw ID under the script and multiplies network traffic.

| | open.mp | SA-MP 0.3.7 / 0.3.DL |
| :--- | :---: | :---: |
| Motion effects: `Slide`, `Bounce`, `BounceCircle`, `Orbit`, `Shake`, `WaveDrift`, `Firework`, `Pendulum`, `GravityDrop`, `Vortex`, `Letterbox`, `LetterRain`, `ElectricArc`, `Hologram`, `ShockwaveSlam`, `WaveMotion`, `HopLetter` | Yes | No (return `0`) |
| Every other effect, including `SonarPing` | Yes | Yes |

Each motion effect exists in both forms, `<Name>PlayerTextDraw` and `<Name>TextDraw`. On SA-MP:
* the functions still exist, so existing scripts keep compiling;
* a call does nothing: no slot, no timer, no completion callback, and the return value is `0`;
* the compiler prints a warning at every call site: `warning 234: function is deprecated (symbol "SlidePlayerTextDraw") - TextDrawFX motion effect: needs open.mp to move a textdraw; on SA-MP it does nothing and returns 0 (check TDFX_MOTION_SUPPORTED)`.

### `TDFX_MOTION_SUPPORTED`
The include always defines `TDFX_MOTION_SUPPORTED`: `1` when both `PlayerTextDrawSetPos` and `TextDrawSetPos` are declared, `0` otherwise. Test it with `#if TDFX_MOTION_SUPPORTED` to choose a fallback at compile time; calls inside the `#if` produce no warning:

```pawn
#if TDFX_MOTION_SUPPORTED
    ShockwaveSlamPlayerTextDraw(playerid, textid, .centerX = 320.0, .centerY = 240.0);
#else
    ScalePlayerTextDraw(playerid, textid, 0.9, 3.6, 0.45, 1.8, .duration = 600, .easing = TDFX_EASE_OUT_BOUNCE);
#endif
```

A SA-MP plugin that declares both natives before TextDrawFX is included (YSF does) turns the define to `1`. That setup compiles cleanly, but it has not been tested in-game.

### String parameters on SA-MP
The stock SA-MP includes declare the string parameters of `CreatePlayerTextDraw`, `TextDrawCreate`, `PlayerTextDrawSetString`, `TextDrawSetString` and `SetTimerEx` without `const`. When `SAMP_CONST_CORRECT` is not defined, TextDrawFX copies `const` strings into a static buffer before calling those natives, both in its own code and in its hooks, so scripts can pass `const` strings and literals freely. With the open.mp includes nothing changes.

### Font and box of global textdraws on SA-MP
SA-MP cannot read a textdraw's font or box back (open.mp has `TextDrawGetFont` and `TextDrawIsBox`). TextDrawFX therefore hooks `TextDrawFont` and `TextDrawUseBox` on SA-MP and remembers both values, as it already did for PlayerTextDraws. Effects that depend on the font, such as `Spin3DTextDraw` and `Hover3DTextDraw` (Font 5 only) or the text effects that skip sprites, rely on it: set the font and the box after TextDrawFX is included, through these functions.

---

## 7. Global TextDraw Visibility & Player Isolation
In SA-MP, Global TextDraws (`Text:textid`) can be shown either to everyone via `TextDrawShowForAll` or to specific players via `TextDrawShowForPlayer`. 

To prevent global animations from improperly forcing textdraws onto players who should not see them, `TextDrawFX` uses an explicit 6-state visibility machine:
1. **`TDFX_GSTATE_UNTRACKED` (0):** Used for textdraws created before TextDrawFX hook was active. If `TextDrawShowForPlayer` or `TextDrawHideForPlayer` is called while untracked, connected players are snapshotted into the mask, transitioning cleanly to `TDFX_GSTATE_PER_PLAYER` without freezing textdraws or hiding them from everyone.
2. **`TDFX_GSTATE_SHOWN_ALL` (1):** Explicitly shown to all currently connected players via `TextDrawShowForAll`. Animation frames update via `TextDrawShowForPlayer` exclusively for players who were connected when the textdraw was shown, guaranteeing that late joiners who connect mid-animation do not see unrequested textdraws.
3. **`TDFX_GSTATE_PER_PLAYER` (2):** Shown to specific players via `TextDrawShowForPlayer` or hidden from specific players via `TextDrawHideForPlayer`. Animation frames update solely for players whose bit in `TDFX_GShownMask` is active. If the last viewing player is hidden mid-animation, any running effect timer is immediately freed to conserve server resources.
4. **`TDFX_GSTATE_HIDDEN_ALL` (3):** TextDraws created via `TextDrawCreate` start in this state (as newly created textdraws are not shown to anyone). Also entered when explicitly hidden from all players (via `TextDrawHideForAll` or when all viewing players are hidden via `TextDrawHideForPlayer`). When a new animation is triggered on a TextDraw in `TDFX_GSTATE_HIDDEN_ALL`, TextDrawFX automatically wakes the textdraw up to `TDFX_GSTATE_SHOWN_ALL` across currently connected players, allowing repeated global effects to run visibly without requiring manual re-showing.
5. **`TDFX_GSTATE_HIDDEN_PER_PLAYER` (4):** When an effect finishes with auto-hide on a TextDraw that was shown to specific players (e.g. a team or faction), it enters this state. The viewer bitmask is preserved in memory. Starting a new animation re-activates exclusively for that group, while an explicit `TextDrawShowForPlayer` while hidden cleanly clears the previous group before registering the new player.
6. **`TDFX_GSTATE_HIDDEN_SHOWN_ALL` (5):** When an effect finishes with auto-hide on a TextDraw that was shown to all connected players, it enters this state. The audience bitmask is preserved in memory. Repeating the animation shows only to players who were originally viewing (excluding late joiners), strictly honoring native SA-MP visibility. If all players from the original audience have disconnected, starting a new animation automatically refreshes the audience to all currently connected players.
7. **Connection & Teardown Synchrony:** `OnPlayerConnect(playerid)` automatically zeroes the player's bit in `TDFX_GShownMask` across all global textdraws, and natural effect completion or auto-hide uses `_TDFX_HideGlobalTD(textid, true)` to synchronize state and bitmasks without disturbing external view states.

### Global tracking off (`TDFX_MAX_GLOBAL_TD 0`)
With `#define TDFX_MAX_GLOBAL_TD 0` the visibility machine above and the per-textdraw memory are left out:
* each frame of a global effect is shown with `TextDrawShowForAll`, and an auto-hide uses `TextDrawHideForAll`;
* the global effects that need per-textdraw memory do nothing and return `0`: `WaveSweepTextDraw`, `ScannerSweepTextDraw`, `SplitFlapTextDraw`, `LetterRainTextDraw`, `ElectricArcTextDraw`, `HologramTextDraw`, `ShockwaveSlamTextDraw`, `WaveMotionTextDraw` and `HopLetterTextDraw`;
* on SA-MP, which cannot read a textdraw's font back, `Spin3DTextDraw` and `Hover3DTextDraw` return `0` too;
* on SA-MP, which cannot read colours back either, the global colour effects start from white text and a translucent black box instead of the textdraw's own colours, and `BlinkTextDraw` in colour mode needs its `baseColour` argument (without it, it returns `0`);
* `FireworkTextDraw` runs its fuse and shake without particles;
* `TextDrawCreate` and `TextDrawSetString` stay hooked, so running effects keep their text in step and SA-MP scripts can still pass `const` strings.

PlayerTextDraw effects are not affected.

---

## 8. Dynamic Particle & Letter Allocation Safeguards
Multi-element effects (`LetterRain`, `WaveMotion`, `HopLetter`, `Firework`, and `ShockwaveSlam`, all open.mp only: see [section 6](#6-server-support-openmp-and-sa-mp)) dynamically allocate child textdraws:
* **Slot Capacity Validation:** Prior to spawning up to 32 individual characters, 12 firework sparks, or 12 shockwave impact fragments (`TDFX_FW_PARTICLES`), the engine verifies available slots via `TDFX_GetFreePlayerTDCount(playerid)` or `TDFX_GetFreeGlobalTDCount()`. The probe runs exactly once per verification check (`new freeTD = ...`), avoiding duplicate probing overhead.
* **Cross-Environment Reliability:**
  * **open.mp:** Directly interrogates `IsValidPlayerTextDraw` / `IsValidTextDraw`.
  * **SA-MP 0.3.7 / 0.3.DL:** Employs zero-network-traffic real-time dynamic safe probing (creating server-side structures without `Show` and destroying immediately), discovering true allocation headroom without stale 1-second cache delays and independent of include order.
* If insufficient slots remain, the animation safely aborts and logs a descriptive server warning (`printf`), preventing partial glyph leaks.

---

## 9. Automatic Script Unload Resource Recovery
`TextDrawFX` hooks `OnFilterScriptExit` and `OnGameModeExit` via ALS v7:
* When a filterscript or gamemode is reloaded or stopped (`/rcon unloadfs` or server mode change), `TDFX_Exit()` is invoked automatically.
* All running animation timers are killed and all textdraw properties (colors, dimensions, text, positions) are restored cleanly to their base states.
* **Callback Suppression:** Completion callbacks (`OnPlayerTextDrawFXFinish`, `OnTextDrawFXFinish`, and custom callback strings) are **strictly suppressed** (`triggerFinish = false`) during shutdown, ensuring game scripts do not inadvertently trigger new animations or execute logic while unloading.

---

## 10. Other Textdraw Libraries (Include Order)
TextDrawFX hooks the textdraw functions (create, destroy, show, hide, colours, sizes, strings and the like) through ALS, so every call made by code included after it goes through the hooks. Include libraries that draw their own textdraws and need no effects on them, such as ProgressBar, before TextDrawFX:

```pawn
#include <open.mp> // or <a_samp>
#include <ProgressBar>
#include <TextDrawFX>
```

* **Why:** the library then calls the original natives directly. A progress bar can be redrawn several times a second, and each of those calls would otherwise go through the hooks' lookups for nothing.
* **The other order also works:** with ProgressBar included after TextDrawFX, tested in game on SA-MP 0.3.7 and open.mp, the bars update normally, the hooks pass their calls through, and their textdraws take no effect slots, so effects still start.
* **Callbacks:** in either order, ALS chains `OnPlayerDisconnect`, `OnFilterScriptExit` and `OnGameModeExit`, so each library cleans up its own textdraws when a player leaves or the script unloads.
* **Effects on another library's textdraws:** if you run effects on textdraws that the other library also hides, destroys or changes, include that library after TextDrawFX, so that those calls stop or update the effects.
