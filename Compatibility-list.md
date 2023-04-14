# Games

This list is based on games supporting OpenXR natively (not through OpenComposite) and on games currently listed in the [OpenComposite compatibility list](https://docs.google.com/spreadsheets/d/1s2SSuRt0oHm91RUZB-R-ef5BrfOtvP_jwDwb6FuMF9Q/edit#gid=2068512515).

More games might be compatible, this is just a list of things confirmed to work!

| Game | PimaxXR? | OpenXR Toolkit? | Need OpenComposite? | Need parallel projection? |
| --- | --- | --- | --- | --- |
| Bonelab | Yes | Yes | No | No |
| Digital Combat Simulator | Yes | Yes | No [1] | No |
| Flight Simulator 2020 | Yes | Yes | No | No |
| Hubris | Yes | Yes | No | Yes |
| iRacing | Yes | Yes | No | No |
| War Thunder | Yes [3] | Yes | No | No |
| Assetto Corsa | Yes | Yes | Yes | No |
| Assetto Corsa Competizione | Yes | Yes | Yes | No |
| Automobilista 2 | Yes | Yes | Yes | Yes |
| Dirt Rally 2.0 | Yes | No | Yes | Yes |
| Elite Dangerous | Yes | Yes | Yes | Yes |
| Euro Truck Simulator 2 | Yes | Yes | Yes | No |
| IL-2 Sturmovik | Yes | Yes | Yes | No |
| Into the Radius | Yes | No | Yes | No |
| Pavlov VR | Yes [3] | Yes | No [2] | No |
| Project Cars 2 | Yes | Yes | Yes | Yes |
| rFactor 2 | Yes | Yes | Yes | Yes |
| Subnautica | Yes | Yes | Yes | No |
| X-Plane 11 | Yes | No | Yes | Yes |
| X-Plane 12 | Yes | No | Yes | Yes |
| PLAY'A VR Video Player | Yes | Yes | No | No |

[1] DCS OpenBeta has support for OpenXR without OpenComposite.

[2] Pavlov VR Beta has support for OpenXR without OpenComposite.

[3] Easy Anti-Cheat will flag the Pimax `libpvrclient64.dll` as untrusted. You must download a [signed Pimax client DLL](Signed-Pimax-client-DLLs).

Do you have a game working but it's not in the list? Please file an [Issue](https://github.com/mbucchia/Pimax-OpenXR/issues) to let us know!

# Engines

Compatibility may vary from an app to another - see the list above first. This list assumes that the engine is used directly with OpenXR, and not through  OpenComposite.

| Engine | PimaxXR? | OpenXR Toolkit? |
| --- | --- | --- |
| Unity 2021 | Yes | Yes |
| Unreal 4 | Yes | Yes |
| StereoKit | Yes | Yes |
| Godot 4 | Yes | No |
