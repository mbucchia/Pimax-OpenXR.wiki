# Games

This list is based on games supporting OpenXR natively (not through OpenComposite) and on games currently listed in the [OpenComposite compatibility list](https://docs.google.com/spreadsheets/d/1s2SSuRt0oHm91RUZB-R-ef5BrfOtvP_jwDwb6FuMF9Q/edit#gid=2068512515).

More games might be compatible, this is just a list of things confirmed to work!

| Game | PimaxXR? | OpenXR Toolkit? | Need OpenComposite? | Need parallel projection? [1] |
| --- | --- | --- | --- | --- |
| Bear Saber | Yes | Yes | No | Yes |
| BeamNG.drive | Yes | No | No | Yes |
| Bonelab | Yes | Yes | No | No |
| Brink Traveler | Yes | Yes | No | No |
| Contractors | Yes [2] | Yes | No | No |
| Digital Combat Simulator | Yes | Yes | No [3] | No |
| Flight Simulator 2020 | Yes | Yes | No | No |
| Ghosts of Tabor | Yes | Yes | No | No |
| Hubris | Yes | Yes | No | Yes |
| iRacing | Yes | Yes | No | No |
| Minecraft for Windows | No [4] | - | - | - |
| Pavlov VR | Yes | Yes | No | No |
| Phasmophobia | Yes | Yes | No | No |
| PLAY'A VR Video Player | Yes | Yes | No | No |
| War Thunder | Yes | Yes | No | No |
| Whirligig | Yes | Yes | No | No |
| X-Plane 12 | Yes | Yes | No [4] | No |
| Assetto Corsa | Yes | Yes | Yes | No |
| Assetto Corsa Competizione | Yes | Yes | Yes | No |
| Automobilista 2 | Yes | Yes | Yes | Yes |
| Dirt Rally 2.0 | Yes | No | Yes | Yes |
| Elite Dangerous | Yes | Yes | Yes | Yes |
| Euro Truck Simulator 2 | Yes | Yes | Yes | No |
| Fallout 4 VR | Yes | Yes | Yes | No |
| IL-2 Sturmovik | Yes | Yes | Yes | No |
| Into the Radius | Yes | No | Yes | No |
| Overload | Yes | Yes | Yes | No |
| Project Cars 2 | Yes | Yes | Yes | Yes |
| rFactor 2 | Yes | Yes | Yes | Yes |
| Subnautica | Yes | Yes | Yes | No |
| The Elder Scrolls V: Skyrim VR | Yes | Yes | Yes | Yes |
| X-Plane 11 | Yes | No | Yes | Yes |

[1] "Need parallel projection?" is provided as a hint based on reports for certain users. You are encouraged to experiment without parallel projection when in doubt!

[2] Contractors can use OpenXR when using `-hmd=openxr` from the command-line.

[3] DCS has support for OpenXR without OpenComposite when using the multi-threaded version or by using `--force_OpenXR` from the command-line with the single-threaded version.

[4] Minecraft for Windows from the Microsoft Store is not supported.

[5] X-Plane 12 has support for OpenXR without OpenComposite starting version 12.06 when using `--open_xr` from the command-line.

Do you have a game working but it's not in the list? Please file an [Issue](https://github.com/mbucchia/Pimax-OpenXR/issues) to let us know!

# Engines

Compatibility may vary from an app to another - see the list above first. This list assumes that the engine is used directly with OpenXR, and not through  OpenComposite.

| Engine | PimaxXR? | OpenXR Toolkit? |
| --- | --- | --- |
| Unity 2021 | Yes | Yes |
| Unreal 4 | Yes | Yes |
| StereoKit | Yes | Yes |
| Godot 4 | Yes | No |
