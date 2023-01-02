![PimaxXR Runtime](https://raw.githubusercontent.com/wiki/mbucchia/Pimax-OpenXR/banner.png)
# Welcome to the PimaxXR wiki!

This program is an unofficial OpenXR runtime for Pimax headsets with minimal functionality. It is not produced by Pimax.

It is built on top of the official Pimax PVR native SDK and aims to provide a very fast and efficient implementation of the OpenXR standard for Pimax headsets. This runtime is not compliant and only implement what is necessary to run common OpenXR applications.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

# Compatibility

See the [[Compatibility list]].

**Make sure to use the latest version of OpenXR Toolkit and OpenComposite** if you use them.

Only the [official OpenXR branch of OpenComposite](https://gitlab.com/znixian/OpenOVR/-/tree/openxr) is supported (the legacy OpenComposite-ACC is not supported).

# Prerequisites

PimaxXR requires the latest [Visual C++ Redistributables](https://aka.ms/vs/17/release/vc_redist.x64.exe).

PimaxXR requires Pitool 1.0.1.284 (or above) or the Pimax Client 1.7.0.2 (or above). Older versions of Pitool may or may not work, there is no guarantee, and compatibility is only assumed with the versions aforementioned.

# Installing

**Latest download: [0.2.8](https://github.com/mbucchia/Pimax-OpenXR/releases/download/0.2.8/PimaxXR-0.2.8.msi)**

Download and run the installer (`PimaxXR-x.y.z.msi`) from the [Releases page](https://github.com/mbucchia/Pimax-OpenXR/releases), under **Assets**.

Once installed, the _PimaxXR Control Center_ application (shortcut on the Desktop and available from the Start Menu) can be used to switch between PimaxXR and the SteamVR runtime.

![control-center](https://user-images.githubusercontent.com/69611560/189784947-735510dd-fae4-475c-8c06-9725f6d91c59.png)


# Removal

To uninstall, please use _Add or remove programs_ and search for "PimaxXR". Make sure to re-enable SteamVR as your OpenXR runtime from the SteamVR _Settings_ -> _Developer_ -> _Set SteamVR as OpenXR runtime_.

# Having issues?

If you are having issues, please visit the [Issues page](https://github.com/mbucchia/Pimax-OpenXR/issues) to look at existing support requests or to file a new one.

**IMPORTANT**: When filing issues, please make sure to include the `pimax-openxr.log` log file. It can be opened from the _PimaxXR Control Center_ application (shortcut on the Desktop and available from the Start Menu). Additionally, providing a [[full capture trace|Capturing debug traces]] is greatly helpful. Issues filed without sufficient information will not be addressed.

# Join the discussions

Join the [OpenXR Toolkit's #pimax-technical](https://discord.gg/cTZ3pjuXpk) channel on Discord.

# Contributors

Logo and icons designed by Smitty.

Special thanks to the following individuals for their contributions:

- Vladimir Dranyonkov
- Pavel Skakov
- DJSlane

# Very special thanks

Very special thanks to Pimax for providing me with a Pimax 8KX for development.
