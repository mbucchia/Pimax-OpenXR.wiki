# Games

This list is based on games supporting OpenXR natively (not through OpenComposite) and on games currently listed in the [OpenComposite compatibility list](https://docs.google.com/spreadsheets/d/1s2SSuRt0oHm91RUZB-R-ef5BrfOtvP_jwDwb6FuMF9Q/edit#gid=2068512515).

More games might be compatible, this is just a list of things confirmed to work!

| Game | PimaxXR? | OpenXR Toolkit? | Need OpenComposite? | Need parallel projection? |
| --- | --- | --- | --- | --- |
| Flight Simulator 2020 | Yes | Yes | No | No |
| Digital Combat Simulator | Yes | Yes | Yes | No |
| Assetto Corsa Competizione | Yes | Yes [1] | Yes | No |
| Assetto Corsa | Yes | Yes [3] | Yes | No |
| IL-2 Sturmovik | Yes | Yes [1] | Yes | No |
| War Thunder | Yes | Yes [2] | No | No |
| R.E.A.L mod (CP2077, RDR2)  | Yes | Yes | No | No |
| Project Cars 2 | Yes | Yes | Yes | Yes |
| Subnautica | Yes | Yes | Yes | No |
| rFactor 2 | Yes | Yes | Yes | Yes |
| Automobilista 2 | Yes | Yes | Yes | Yes |
| Euro Truck Simulator 2 | Yes | Yes | Yes | No |
| Dirt Rally 2.0 | Yes | No | Yes | Yes |
| Pavlov VR | Yes | Yes | Yes | No |
| Into the Radius | Yes | No | Yes | No |
| iRacing | Yes | No [4] | No [4] | No |
| X-Plane 11 | Yes | No | Yes | Yes |
| X-Plane 12 | Yes | No | Yes | Yes |

[1] Does not support Fixed Foveated Rendering

[2] Does not support NIS/FSR upscaling

[3] OpenXR Toolkit is not supported with CSP

[4] OpenXR Toolkit is not supported with iRacing in native mode, but can be used with OpenComposite.

Do you have a game working but it's not in the list? Please file an [Issue](https://github.com/mbucchia/Pimax-OpenXR/issues) to let us know!

# Engines

Compatibility may vary from an app to another - see the list above first. This list assumes that the engine is used directly with OpenXR, and not through  OpenComposite.

| Engine | PimaxXR? | OpenXR Toolkit? |
| --- | --- | --- |
| Unity 2021 | Yes | Yes [5] |
| Unreal 4 | Yes | No |
| StereoKit | Yes | Yes |

[5] Does not support NIS/FSR upscaling
