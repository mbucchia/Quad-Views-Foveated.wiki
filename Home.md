# Foveated Rendering via Quad Views

In layperson's terms:

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Pimax Crystal, Meta Quest Pro, and other headsets supporting eye tracking via OpenXR in games using the [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F) technique like Digital Combat Simulation (DCS) and Pavlov VR.

**THIS IS NOT A UNIVERSAL INJECTOR TO ADD FOVEATED RENDERING TO APPLICATIONS THAT DO NOT IMPLEMENT IT.** This software can only be used with applications that implement [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F).

If you are looking for a universal injector, look into [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) or [vrperfkit](https://github.com/fholger/vrperfkit) (for OpenVR/SteamVR applications).

In technical terms:

This software enables OpenXR apps developed with [`XR_VARJO_quad_views`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_quad_views) and optionally [`XR_VARJO_foveated_rendering`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_foveated_rendering) to be used on platforms that do not typically support those extensions. It composes each quad view projection layer into a stereo projection layer, and uses the eye tracking support on the device to make the inner projection views follow the eye gaze.

Read more about it: [What is Quad Views rendering?](wiki/What-is-Quad-Views-rendering%3F).

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

##### Table of Contents

1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Configuration](#configuration)
1. [Troubleshooting](#troubleshooting)
1. [Special thanks](#special-thanks)
1. [Donate](#donate)

# Compatibility

Before installing, check the compatibility tables below for both hardware and application support.

## Headset compatibility

| Headset | Supported? | Requirements | Notes |
| --- | --- | --- | --- |
| [Meta Quest Pro](wiki/Meta-Quest-Pro) | Yes | Oculus OpenXR (not SteamVR/Virtual Desktop) | |
| [Pimax Crystal](wiki/Pimax-Crystal) | Coming soon | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) (not SteamVR) | |
| [Pimax 5K/8K (w/ Droolon Pi1)](wiki/Pimax-5K-8K-with-Droolon-Pi1) | Coming soon | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) (not SteamVR) | |
| [Varjo Aero](wiki/Varjo-Aero-VR-%E2%80%903-XR%E2%80%903) | Coming soon | Varjo OpenXR (not SteamVR) | You may also use Varjo's own implementation of quad views (included in Varjo Base) [1] |
| [Varjo VR-3/XR-3](wiki/Varjo-Aero-VR-%E2%80%903-XR%E2%80%903)) | Coming soon | Varjo OpenXR (not SteamVR) | This implementation does not support Bionic Display: you may instead use Varjo's own implementation of quad views (included in Varjo Base) [1] |
| [Vive Pro Eye](wiki/Vive-Pro-Eye) | Coming soon | [Vive Console for SteamVR](https://store.steampowered.com/app/1635730/VIVE_Console_for_SteamVR/) | |
| Pico Neo Pro 3/4 | No | | |
| HP G2 Omnicept Edition | No | | |
| Somnium VR-1 | Coming | | Somnium will also provide their own implementation [1] |

**[1] Why using Quad-Views-Foveated (this project) instead of Varjo/Somnium's own implementation?**

Both _Quad-Views-Foveated_ and the platform software for Varjo and Somnium provide similar functionality, however _Quad-Views-Foveated_ has advantages over the other implementations:
- It allows the peripheral/focus resolutions to be fully customized; 
- It forces applications with quad views rendering but not foveated rendering support to use foveated rendering. This was originally achieved through [_Varjo-Foveated_](https://github.com/mbucchia/Varjo-Foveated/wiki);
- It provides AMD [Contrast Adaptive Sharpening (CAS)](https://gpuopen.com/fidelityfx-cas/) for the focus region for a crisper image;
- It provides customizable transition (alpha-blending) from the focus region to the peripheral region;
- It is compatible with [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit).

## GPU compatibility

This software works with any GPU. Unlike the more traditional foveated rendering techniques based on Variable Rate Shading (VRS) and requiring Nvidia cards, the quad views method works with any GPU.

## Application compatibility

| Application | Supported? | Notes |
| --- | --- | --- |
| DCS World | Yes | Must use OpenXR; See [application notes](#dcs-world) below for quirks |
| Pavlov VR | Yes | |

### DCS World

- DCS World has two modes of operation: the single-threaded mode, and the new experimental multi-threaded mode. Due to a bug in the game with single-threaded mode (cursor renders double), **you must use the multi-threaded mode**.

- In the DCS World settings, you must disable 'VR' -> 'Bloom effect' and 'System' -> 'Lens Effects' as they produced poor visuals when using foveated rendering.

- A bug in DCS World causes bothersome visual glitches when using NVG. You may use [Tacca's NVG mod](https://www.digitalcombatsimulator.com/en/files/3321955/) for a more usable experience.

# Setup

## Download & installation

**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU**

**Quick download link:** [Meta-Foveated-1.0.0.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.0.0/Meta-Foveated-1.0.0.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/Quad-Views-Foveated/releases). Find the installer program under **Assets**, file `Meta-Foveated-<version>.msi`.

You might need to install the latest [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

Run the installer and follow the instructions to complete the installation.

Follow the additional steps **specific to your headset.**

- [Meta Quest Pro](wiki/Meta-Quest-Pro)
- [Pimax Crystal](wiki/Pimax-Crystal)
- [Pimax 5K/8K (w/ Droolon Pi1)](wiki/Pimax-5K-8K-with-Droolon-Pi1)
- [Varjo Aero/Varjo VR-3/XR-3](wiki/Varjo-Aero-VR-%E2%80%903-XR%E2%80%903)
- [Vive Pro Eye](wiki/Vive-Pro-Eye)

Take a look at [additional notes](#application-compatibility) **specific to your applications,** such as recommended settings or incompatible settings.

## Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'OpenXR-Meta-Foveated' from there.

![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/70e971ca-5d28-4876-aa92-2abf390270d6)

# Configuration

**The default configuration should be sufficient for most users.** You probably do not need to modify the configuration file.

Please refer to [this page](../wiki/Advanced-Configuration) for advanced configuration.

# Troubleshooting

Please refer to [this page](../wiki/Troubleshooting) for troubleshooting issues.

# Special thanks

Thanks to my beta testers for helping throughout development and release (in alphabetical order):

- BARRACUDAS
- edmuss
- MastahFR
- mfrisby
- Omniwhatever
- xMcCARYx

# Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!
