# Games

This list is based on games supporting OpenXR natively (not through OpenComposite) and on games currently listed in the [OpenComposite compatibility list](https://docs.google.com/spreadsheets/d/1s2SSuRt0oHm91RUZB-R-ef5BrfOtvP_jwDwb6FuMF9Q/edit#gid=2068512515).

More games might be compatible, this is just a list of things confirmed to work!

| Game | PimaxXR? | OpenXR Toolkit? | Need parallel projection? [1] |
| --- | --- | --- | --- |
| Bear Saber | Yes | Yes | Yes |
| BeamNG.drive | Yes | No | Yes |
| Blender | Yes | No | No |
| Bonelab | Yes | Yes | No |
| Brink Traveler | Yes | Yes | No |
| Contractors | Yes [2] | Yes | No |
| Digital Combat Simulator | Yes [3] | Yes | No |
| Enscape 3D | Yes | No | No |
| Flight Simulator 2020 | Yes | Yes | No |
| Hubris | Yes | Yes | Yes |
| iRacing | Yes | Yes | No |
| Minecraft for Windows | No [4] | - | - |
| OpenBrush | Yes | Yes | No |
| Pavlov VR | Yes | Yes | No |
| Phasmophobia | Yes | Yes | No |
| PLAY'A VR Video Player | Yes | Yes | No |
| The 7th Guest VR | Yes | No | No |
| theBlu | Yes | Yes | No |
| VAIL | Yes | No | No |
| War Thunder | Yes | Yes | No |
| Whirligig | Yes | Yes | No |
| X-Plane 12 | Yes [5] | Yes | No |

[1] "Need parallel projection?" is provided as a hint based on reports for certain users. You are encouraged to experiment without parallel projection when in doubt!

[2] Contractors can use OpenXR when using `-hmd=openxr` from the command-line.

[3] DCS has support for OpenXR when using the multi-threaded version or by using `--force_OpenXR` from the command-line with the single-threaded version.

[4] Minecraft for Windows from the Microsoft Store is not supported.

[5] X-Plane 12 has support for OpenXR starting version 12.07 when using `--open_xr` from the command-line.

Do you have a game working but it's not in the list? Please file an [Issue](https://github.com/mbucchia/Pimax-OpenXR/issues) to let us know!

# OpenComposite

**OPENCOMPOSITE IS NOT OFFICIALLY SUPPORTED - USE IT AT YOUR OWN EXPENSE.**
**REQUEST FOR TROUBLESHOOTING/SUPPORT FOR OPENCOMPOSITE WILL BE IGNORED.**

# Engines

Compatibility may vary from an app to another - see the list above first.

| Engine | PimaxXR? | OpenXR Toolkit? |
| --- | --- | --- |
| Unity 2021 | Yes | Yes |
| Unreal 4 | Yes | Yes |
| StereoKit | Yes | Yes |
| Godot 4 | Yes | No |
