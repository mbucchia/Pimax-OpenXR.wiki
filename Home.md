![PimaxXR Runtime](https://raw.githubusercontent.com/wiki/mbucchia/Pimax-OpenXR/banner.png)
# Welcome to the PimaxXR wiki!

This program is a Windows OpenXR runtime for Pimax headsets. It allows you to run OpenXR applications without SteamVR. It is not produced by Pimax.

It is built on top of the official Pimax PVR native SDK and aims to provide a very fast and efficient implementation of the OpenXR standard for Pimax headsets.

DISCLAIMER: This runtime is not officially conformant per Khronos standards: it cannot be called "conformant" nor use the OpenXR trademark and logo. However, the runtime passes the majority of OpenXR conformance tests and the reason for not seeking official conformance is the required $30,000 adopter fee.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

##### Table of Contents

1. [Compatibility](#compatibility)
1. [Prerequisites](#prerequisites)
1. [Installing](#installing)
1. [Configuration](#configuration)
1. [Removal](#removal)
1. [Having issues?](#having-issues)
1. [Join the discussions](#join-the-discussions)
1. [Special thanks](#special-thanks)
1. [Donate](#donate)

# Compatibility

See the [[Compatibility list]].

**Make sure to use the latest version of OpenXR Toolkit and OpenComposite** if you use them.

Only the [official OpenXR branch of OpenComposite](https://gitlab.com/znixian/OpenOVR/-/tree/openxr) is supported (the legacy OpenComposite-ACC is not supported).

# Prerequisites

PimaxXR requires the latest [Visual C++ Redistributables](https://aka.ms/vs/17/release/vc_redist.x64.exe).

**PimaxXR works best with Pitool 1.0.1.281**. Unfortunately, this version of Pitool causes an issue with OpenXR Toolkit, where two vertical black lines are visible when the OpenXR Toolkit overlay is enabled.

When using Pitool 1.0.1.283 (or above) or the Pimax Client 1.7.0.2 (or above), you may experience jitter and/or flickering in menus and/or loading screens.

# Installing

**Latest download: [0.3.4](https://github.com/mbucchia/Pimax-OpenXR/releases/download/0.3.4/PimaxXR-0.3.4.msi)**

Download and run the installer (`PimaxXR-x.y.z.msi`) from the [Releases page](https://github.com/mbucchia/Pimax-OpenXR/releases), under **Assets**.

Once installed, the _PimaxXR Control Center_ application (shortcut on the Desktop and available from the Start Menu) can be used to switch between PimaxXR and the SteamVR runtime.

# Configuration

PimaxXR is ready to use out-of-the-box for OpenXR applications. For OpenVR applications, you may use [OpenComposite](https://mbucchia.github.io/OpenXR-Toolkit/opencomposite.html) to bridge them to OpenXR.

A few options can be tweaked from the _PimaxXR Control Center_ application (shortcut on the Desktop and available from the Start Menu).

![control-center](https://user-images.githubusercontent.com/69611560/222077939-5880ea9e-2fc3-43b8-91eb-01a7098caa0d.png)

- _Recenter headset on startup_: whether to recenter the view at VR application startup. The view can also be recentered in-game, by pressing Ctrl+Alt+Space for 2 seconds, or pressing the motion controller's System button and Trigger for 2 seconds (only for applications with motion controller support).

- _Swap aim/grip poses_ (uncommon): this option can fix incorrect orientation of the motion controllers (eg: when using old versions of OpenComposite). **Leave unchecked if unsure.**

- _Controller emulation_ (uncommon): this option can force using Windows Mixed Reality or Oculus motion controllers buttons bindings for applications without correct Vive or Index motion controllers bindings. **Leave blank if unsure.**

- _Joystick deadzone_: the size (in percent) of the motion controller joysticks deadzone to avoid drifting when the joystick is at rest.

- _Enable visual playspace guardian_: whether to display a guardian (visual indicator) when moving close or outside of the playspace boundaries.
  - Guardian _radius_: the radius, in meters, of the playspace, starting from the center position.
  - Guardian _threshold_: the threshold, in meters, for displaying the guardian when moving close to its boundaries.

- _Show mirror window_: whether to open a desktop window that mirrors the view inside the headset. The window opens upon starting an OpenXR application, and can be closed without causing the application to exit.

- _Enable usage telemetry_: whether to enable anonymous telemetry for the developer of PimaxXR.

Other settings may be configured from Pitool or the Pimax client.

# Removal

To uninstall, please use _Add or remove programs_ and search for "PimaxXR". Make sure to re-enable SteamVR as your OpenXR runtime from the SteamVR _Settings_ -> _Developer_ -> _Set SteamVR as OpenXR runtime_ (see [Reverting back to SteamVR](Reverting-back-to-SteamVR)).

# Having issues?

If you are having issues, please visit the [Issues page](https://github.com/mbucchia/Pimax-OpenXR/issues) to look at existing support requests or to file a new one.

**IMPORTANT**: When filing issues, please make sure to include the `pimax-openxr.log` log file. It can be opened from the _PimaxXR Control Center_ application (shortcut on the Desktop and available from the Start Menu). Additionally, providing a [[full capture trace|Capturing debug traces]] is greatly helpful. Issues filed without sufficient information will not be addressed.

# Join the discussions

Join the [OpenXR Toolkit's #pimax-technical](https://discord.gg/cTZ3pjuXpk) channel on Discord.

# Special thanks

Logo and icons designed by Smitty.

Special thanks to the following individuals for their contributions:

- Vladimir Dranyonkov
- Pavel Skakov
- DJSlane
- TommyVR

Very special thanks to Pimax for providing me with a Pimax 8KX and a Pimax Crystal for development.

# Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!
