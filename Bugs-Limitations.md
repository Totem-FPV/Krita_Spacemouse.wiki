## Bugs and Limitations

- Due to limitations within Krita's API, Krita_SpaceMouse relies on manipulating the viewport scrollbars for canvas motion. As a result it is currently not possible to paint while the canvas is in motion, and wild unpredictable behavior may occur when attempted.

- Much work has gone into giving a feeling of smooth and uniform motion across the different axes, yet much remains to be done. Zoom in particular is difficult to bring into alignment with the other axes with respect to Sensitivity, and fine tuning of Zoom's Sensitivity and Dead Zones will likely result in settings far different from the other axes.

- Favorites and other Brush Preset tags remain inaccessible, and I've chosen to not attempt recreating them to avoid confusion. The [Brush Presets Menu](Brush-Presets-Menu) thus remain unsorted.

- The list of Krita Actions in the [Krita Actions Menu](Krita-Actions-Menu) is drawn directly from the Krita API, and an unknown number of them simply do not work. I will continue blacklisting broken actions as they become known. Beta testers are encouraged to [Submit](https://github.com/Totem-FPV/Krita_Spacemouse/issues) borken actions when run across. 