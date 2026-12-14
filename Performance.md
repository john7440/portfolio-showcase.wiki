# Performance

[Français](Performances) · **English**

A full 3D scene has to stay smooth on a computer as well as on a tablet. The site adapts its rendering to the device and avoids any useless work.

## One setting per device

| | Computer | Light computer | Phone | Tablet |
|---|---|---|---|---|
| Frames per second | 60 at most | 30 | 30 | 30 |
| Pixel density | up to 1.35 | 1 at most | 1.25, 780,000-pixel budget | 1.25, 780,000-pixel budget |
| Shadow map | 2048 px | 1024 px | 1024 px | 1024 px |
| Warm lights / street lamps | 8 / 4 | 4 / 2 | 4 / 2 | 4 / 2 |
| Shadow refresh while moving | every 32 ms | every 66 ms | every 66 ms | every 150 ms |
| Tree shadows | yes | small soft rounds | yes | yes |
| Headlight shadow | yes | no | yes | yes |
| Shadow strength | 100% | 60% | 100% | 100% |
| Lake reflection | yes | no | yes | no |

A touch device is treated as a phone or a tablet, whatever its screen width. A tablet is recognised by its shorter side, at least 600 px. It has several times a phone’s pixels: the frames that recomputed shadows or the lake reflection cost it two to three times a normal frame and showed as stutter.

## Light mode for modest computers

A computer without a touch screen is not necessarily powerful. A modest PC switches to **light mode** in three ways:

- **From the start**, if its graphics chip is old or software-based (Intel HD/UHD, SwiftShader, llvmpipe…), if it has 4 GB of memory or less, or 2 processor cores at most.
- **On the way**, if the performance monitor finds it cannot hold 60 frames per second. It then switches live to 30 frames per second, with fewer pixels, less frequent shadow refreshes and trees that cast no shadow. Measurements taken while the window is not focused, or just after a rendering pause, are ignored: a background tab does not push a good PC into light mode.
- **On the next visit**, since the choice is kept in the browser. The site then also starts with the smaller shadow map, fewer lights, no headlight shadow and no lake mirror. These settings only change at start-up: changing them mid-visit would recompile the shaders, a hitch worse than the one being avoided.

Trees make up most of the shadow work, since each one is drawn a second time into the shadow map. In light mode, **a small soft round** at the foot of each tree replaces its shadow, in a single draw call for the whole forest. The other shadows are softened to match these rounds.

To test: `?qualite=leger` forces light mode, `?qualite=complet` goes back to full quality and clears the remembered choice, and `?perf` shows, bottom left, the mode, frames per second, the longest frame, the hitches and the graphics chip.

## A steady rate rather than a maximum one

- **On phones and tablets**, rendering is capped at **30 frames per second**. A steady rate looks smoother than one swinging between 25 and 60, and leaves room for a sharper image.
- **On computers**, it is capped at **60 frames per second**. A 120 Hz screen no longer doubles the GPU’s work for a slow-moving train.
- The capping loop makes up for rounding: it holds 30 frames per second on 60, 90 or 120 Hz screens.

Measured on a phone and a tablet: a steady 30 frames per second, with frames of 31 to 36 ms.

## Drawing only what matters

- The render loop **stops** when the tab is hidden or the journey section leaves the screen.
- **Shadows** and **the lake reflection** are not recomputed every frame: how often depends on the train’s movement and on the device. A stopped train reuses the same shadow. They never land on the same frame: the reflection waits for the next one, which avoids a frame three times heavier than the others.
- **Similar objects** are merged into a single geometry or instanced: voussoirs, trees, houses, winter objects.
- **Warm lights** are limited to a fixed budget, given to the sources near the train.
- **The forest** is cut into 90 m stretches: those outside the camera’s view and the shadow map are not drawn.
- **Beyond the fog**, nothing is drawn: when the arrival at the Refuge looks over the whole valley, the distant stations, viaduct and village cost nothing. Draw calls there drop from 521 to 168.

## A safety net

If rendering stays too slow despite these settings, a performance monitor (drei) switches a computer to light mode, then lowers the canvas resolution further. It only starts once the scene is ready: compiling the first frame does not set it off by mistake.

## Loading

- **A poster** stands in for the scene while it loads, with one version per screen format, and the **boarding window** announces the departure from the very first paint. It has no entrance animation: building the scene keeps the browser busy and would freeze it half-way.
- **The 3D scene** is loaded lazily, after the page shows.
- **Project screenshots** are WebP and only load when they come into view.
- **The font** is served by the site and preloaded.
- **The music** (3.6 MB, 128 kbit/s MP3) is only downloaded when sound is turned on.
- **No background blur** (`backdrop-filter`): panels have opaque backgrounds, much cheaper to draw over an animated 3D scene.
- **WebGL programs** are compiled before the first trip, to avoid stutter the first time an object appears.
