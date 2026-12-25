Settings are changed from the [_Quad-Views-Foveated_ user interface](../wiki#opening-the-quad-views-foveated-user-interface). They apply **to one game at a time**: start the game first, and the settings shown are the ones for that game.

Settings marked _requires restart_ only take effect the next time the game starts. The others change immediately in the headset.

# Resolution (requires restart)

Quad views renders each eye twice: a low-resolution image covering the whole field of view (the _peripheral_ region), and a high-resolution image covering only the area you look at (the _focus_ region). These settings control the size of both. The effective render resolutions are shown next to the slider, and the pixel savings compared with stereo rendering are shown below the sliders.

| Setting | Range | Default | Description |
| --- | --- | --- | --- |
| Peripheral resolution | 10–100% | 40% | Resolution of the peripheral region, relative to the resolution recommended by your headset. Lower values give more performance, but the peripheral region gets blurrier. |
| Focus resolution | 50–200% | 110% | Resolution of the focus region, relative to the resolution recommended by your headset. Values above 100% make the focus region sharper than without foveated rendering. |
| Focus region width | 10–90% | 33%<br>(50% without eye tracking) | Width of the focus region, as a fraction of the field of view. The angle is shown next to the slider. |
| Focus region height | 10–90% | 31%<br>(45% without eye tracking) | Height of the focus region, as a fraction of the field of view. The angle is shown next to the slider. |

# Image and performance

These settings take effect immediately.

| Setting | Range | Default | Description |
| --- | --- | --- | --- |
| Sharpening (FidelityFX CAS) | 0–100% | 20% | Sharpens the focus region. Set it to 0 to turn sharpening off. |
| Focus region vertical offset | -50–50% | -4%<br>(0% without eye tracking) | Moves the focus region down (negative values) or up (positive values). Most people tend to look slightly downwards. |
| Turbo mode | on/off | off | **Experimental.** Prefer performance over latency. It can cause stutter or other issues. In Unreal Engine games it can make the focus region shake until the game is restarted. |
| Show focus region | on/off | off | Shows only the focus region, with the rest of the image black, to see where it is and how large it is. |

# Other options

| Setting | Description |
| --- | --- |
| Disable quad views (requires restart) | Makes the game render in stereo, as if _Quad-Views-Foveated_ was not installed. Use it for games that do not render correctly with quad views. See [Disabling Quad Views](https://github.com/mbucchia/Quad-Views-Foveated/wiki#disabling-quad-views). |
| Enable use of custom Unity Renderer | Applies to all Unity games. Lets _Quad-Views-Foveated_ render the focus region itself in some Unity games that do not otherwise support quad views. On by default. |
| Reset Defaults | Returns all the settings of the current game to their defaults. |
| Record to CSV... | Records the frame rate and the CPU and GPU frame times to a file, to compare settings. |
| Show Log | Shows the log file, which is useful when reporting an issue. |
| Disable Layer | Turns off _Quad-Views-Foveated_ for all games, which is as effective as uninstalling it. |
