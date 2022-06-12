# Welcome to the PimaxXR wiki!

This program is an unofficial OpenXR runtime for Pimax headsets with minimal functionality. It is not produced by Pimax.

It is built on top of the official Pimax PVR native SDK and aims to provide a very fast and efficient implementation of the OpenXR standard for Pimax headsets. This runtime is not compliant and only implement what is necessary to run common OpenXR applications.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

# Compatibility

See the [[Compatibility list]].

**Make sure to use the latest version of OpenXR Toolkit and OpenComposite** if you use them.

Only the [official OpenXR branch of OpenComposite](https://gitlab.com/znixian/OpenOVR/-/tree/openxr) is supported (the legacy OpenComposite-ACC is not supported).

# Installing

Download and run the installer (`PimaxXR-x.y.z.msi`) from the [Releases page](https://github.com/mbucchia/Pimax-OpenXR/releases).

Once installed, the _PimaxXR Control Center_ application (shortcut on the Desktop and available from the Start Menu) can be used to switch between PimaxXR and the StreamVR runtime.

# Removal

To uninstall, please use _Add or remove programs_ and search for "PimaxXR". Make sure to re-enable SteamVR as your OpenXR runtime from the SteamVR _Settings_ -> _Developer_ -> _Set SteamVR as OpenXR runtime_.
