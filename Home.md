# Foveated Rendering via Quad Views

> [!NOTE]
> Version 2.0 now supports Direct3D 12 and will release in late December.

In layperson's terms:

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Steam Frame, Pimax Crystal/Dream Air, Meta Quest Pro, and other headsets supporting eye tracking via OpenXR in games using the [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F) technique like Digital Combat Simulation (DCS) and Pavlov VR. If your headset does not embed an eye tracking device, you will be getting Fixed Foveated Rendering instead.

**THIS IS NOT A UNIVERSAL INJECTOR TO ADD FOVEATED RENDERING TO APPLICATIONS THAT DO NOT IMPLEMENT IT.**

- This software can only be used with applications that implement quad views rendering with assistance from the OpenXR runtime.
- Some modern implementations of quad views rendering, like the one in Microsoft Flight Simulator 2024 or iRacing, do not leverage OpenXR helpers, and implement everything in the game engine (and therefore do not leverage this tool).

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

## Overview for developers

This software enables OpenXR apps developed with [`XR_VARJO_quad_views`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_quad_views) and optionally [`XR_VARJO_foveated_rendering`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_foveated_rendering), or with the OpenXR 1.1 [`XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO_WITH_FOVEATED_INSET`](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO_WITH_FOVEATED_INSET) view configuration, to be used on platforms that do not typically support them. It composes each quad view projection layer into a stereo projection layer, and uses the eye tracking support on the device to make the inner projection views follow the eye gaze.

Read more about it: [What is Quad Views rendering?](wiki/What-is-Quad-Views-rendering%3F).

You may embed this project in your application as an [explicit OpenXR API layer](https://registry.khronos.org/OpenXR/specs/1.1/loader.html#implicit-vs-explicit-api-layers).

# Table of Contents

1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Configuration](#configuration)
1. [Troubleshooting](#troubleshooting)
1. [Special thanks](#special-thanks)
1. [Donate](#donate)

# Compatibility

Before installing, check the compatibility tables below for both hardware and application support.

## Headset compatibility

### Headsets with Eye Tracking

<details>
<summary>Click to expand</summary>
| Headset | I use... | Support eye tracking? | Notes |
| --- | --- | --- | --- |
| [Bigscreen Beyond 2e](../wiki/Bigscreen-Beyond-2e) | SteamVR OpenXR | Yes | |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | SteamVR with [Oasis](https://store.steampowered.com/app/3824490/Oasis_Driver_for_Windows_Mixed_Reality/) | Yes | |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | WMR OpenXR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | SteamVR with WMR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | Oculus OpenXR | Yes | |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki) | Yes | |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | SteamVR with Virtual Desktop | Yes | |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | Steam Link | Yes | |
| Meta Quest Pro | SteamVR with Oculus Link | No [1] | |
| Pico Neo Pro 3/4 | SteamVR OpenXR | No | |
| [Pimax Dream Air/Dream Air SE](../wiki/Pimax-Crystal---Dream-Air) | Pimax Play OpenXR | Yes | You may also use Pimax's own implementation of quad views (included in Pimax Play) [2] |
| Pimax Dream Air/Dream Air SE | PimaxXR | No | PimaxXR is too old and lacks Dream Air support |
| [Pimax Dream Air/Dream Air SE](../wiki/Pimax-Crystal---Dream-Air) | [Sboys 3](https://github.com/sboys3/CustomHeadsetOpenVR) with SteamVR OpenXR | Yes | |
| [Pimax Dream Air/Dream Air SE](../wiki/Pimax-Crystal---Dream-Air) | SteamVR OpenXR | Yes | |
| [Pimax Crystal/Crystal Super](../wiki/Pimax-Crystal---Dream-Air) | Pimax Play OpenXR | Yes | You may also use Pimax's own implementation of quad views (included in Pimax Play) [2] |
| [Pimax Crystal](../wiki/Pimax-Crystal---Dream-Air) | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) | Yes | |
| Pimax Crystal Super | PimaxXR | No | PimaxXR is too old and lacks Crystal Super support |
| [Pimax Crystal/Crystal Super](../wiki/Pimax-Crystal---Dream-Air) | [Sboys3](https://github.com/sboys3/CustomHeadsetOpenVR) 3 with SteamVR OpenXR | Yes | |
| [Pimax Crystal/Crystal Super](../wiki/Pimax-Crystal---Dream-Air) | SteamVR OpenXR | Yes | |
| [Pimax 5K/8K (w/ Droolon Pi1)](../wiki/Pimax-5K-8K-with-Droolon-Pi1) | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) | Yes | |
| Pimax 5K/8K (w/ Droolon Pi1) | [Sboys3](https://github.com/sboys3/CustomHeadsetOpenVR) with SteamVR OpenXR | No | |
| Pimax 5K/8K (w/ Droolon Pi1) | SteamVR OpenXR | No | |
| [Play For Dream MR](../wiki/Play-For-Dream-MR) | [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki) | Yes | |
| [Play For Dream MR](../wiki/Play-For-Dream-MR) | SteamVR with Virtual Desktop | Yes | |
| [Play For Dream MR](../wiki/Play-For-Dream-MR) | Steam Link | Yes | |
| Play For Dream MR | PCVR Stream | No | |
| [PlayStation VR2](../wiki/PlayStation-VR2) | SteamVR OpenXR | Yes | Requires [PSVR2 Toolkit](https://github.com/BnuuySolutions/PSVR2Toolkit/tree/main) |
| [Samsung Galaxy XR](../wiki/Samsung-Galaxy-XR) | [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki) | Yes | |
| [Samsung Galaxy XR](../wiki/Samsung-Galaxy-XR) | SteamVR with Virtual Desktop | Yes | |
| Samsung Galaxy XR | Galaxy Link | No | |
| [Somnium VR1](../wiki/Somnium-VR1) | Somnium OpenXR | Yes | You may also use Somnium's own implementation of quad views (included in VR tool) [2] |
| [Somnium VR1](../wiki/Somnium-VR1) | SteamVR OpenXR | Yes | |
| [Valve Steam Frame](../wiki/Valve-Steam-Frame) | Steam Link | Yes | |
| [Varjo Aero](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | Varjo OpenXR | Yes | You may also use Varjo's own implementation of quad views (included in Varjo Base) [2] |
| [Varjo Aero](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | SteamVR OpenXR | Yes | Requires [Varjo-EyeTracker-SteamVR](https://github.com/mbucchia/Varjo-EyeTracker-SteamVR/releases/latest) |
| [Varjo VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | Varjo OpenXR | Yes | This implementation does not support Bionic Display: you may instead use Varjo's own implementation of quad views (included in Varjo Base) [2] |
| [Varjo VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | SteamVR OpenXR | Yes | Requires [Varjo-EyeTracker-SteamVR](https://github.com/mbucchia/Varjo-EyeTracker-SteamVR/releases/latest) |
| [Vive Pro Eye](../wiki/Vive-Pro-Eye) | SteamVR OpenXR | Yes | Requires [Vive Console for SteamVR](https://store.steampowered.com/app/1635730/VIVE_Console_for_SteamVR/) |

[1] Support in SteamVR for Oculus would require Oculus to provide a public OVR API to retrieve eye tracking data, which they currently do not offer.

**[2] Why using Quad-Views-Foveated (this project) instead of Pimax/Somnium/Varjo's own implementation?**

Both _Quad-Views-Foveated_ and the platform software for Pimax, Somnium and Varjo provide similar functionality, however _Quad-Views-Foveated_ has advantages over the other implementations:
- It allows the peripheral/focus resolutions to be fully customized; 
- It forces applications with quad views rendering but not foveated rendering support to use foveated rendering. This was originally achieved through [_Varjo-Foveated_](https://github.com/mbucchia/Varjo-Foveated/wiki);
- It provides AMD [Contrast Adaptive Sharpening (CAS)](https://gpuopen.com/fidelityfx-cas/) for the focus region for a crisper image;
- It provides customizable transition (alpha-blending) from the focus region to the peripheral region.
</details>

### Headsets without Eye Tracking

<details>
<summary>Click to expand</summary>
The program will operate **in Fixed Foveated Rendering mode**.

| Headset | Tested? |
| --- | --- |
| Bigscreen Beyond | Yes |
| HP Reverb G2 | Yes |
| HTC Vive | Yes |
| HTC Vive Cosmos | Yes |
| HTC Vive Focus | Yes |
| HTC Vive Pro | Yes |
| MeganeX Superlight | Yes |
| Oculus Quest 2/3 | Yes |
| Oculus Rift | Yes |
| Pico Neo 3/4 | Yes |
| Pimax 4K/5K/8K | Yes |
| Pimax Crystal Light | Yes |
| Valve Index | Yes | |
</details>

## GPU compatibility

This software works with any GPU. Unlike the more traditional foveated rendering techniques based on Variable Rate Shading (VRS) and limited to Nvidia cards for Direct3D 11 games, the quad views method works with any GPU.

## Application compatibility

| Application | Supported? | Notes |
| --- | --- | --- |
| [[DCS World]] | Yes | In the DCS World Launcher, under Settings, scroll to the bottom and toggle 'Use Quad Views'.<br>Disable 'Bloom effect' and 'Lens Effects' as they produced poor visuals when using foveated rendering. |
| Pavlov VR | Yes | |

# Setup

## Download & installation

**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU**

**YOU MUST COMPLETE ALL THE STEPS BELOW - IN ADDITION TO INSTALLING THE TOOL, YOU MUST FOLLOW THE INSTRUCTIONS SPECIFIC TO YOUR HEADSET AND SPECIFIC TO YOUR APPLICATION (IF ANY)**

**Quick download link:** [Quad-Views-Foveated-1.1.3.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.1.3/Quad-Views-Foveated-1.1.3.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/Quad-Views-Foveated/releases). Find the installer program under **Assets**, file `Quad-Views-Foveated-<version>.msi`.

You might need to install the latest [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

Run the installer and follow the instructions to complete the installation.

Follow the additional steps **specific to your headset** in order to enable eye tracking (when applicable):

- [Bigscreen Beyond 2e](../wiki/Bigscreen-Beyond-2e)
- [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition)
- [Meta Quest Pro](../wiki/Meta-Quest-Pro)
- [PlayStation VR2](../wiki/PlayStation-VR2)
- [Pimax Dream Air/ Dream Air SE](../wiki/Pimax-Crystal---Dream-Air)
- [Pimax Crystal / Crystal Super](../wiki/Pimax-Crystal---Dream-Air)
- [Pimax 5K/8K (w/ Droolon Pi1)](../wiki/Pimax-5K-8K-with-Droolon-Pi1)
- [Play For Dream MR](../wiki/Play-For-Dream-MR)
- [Samsung Galaxy XR](../wiki/Samsung-Galaxy-XR)
- [Somnium VR1](../wiki/Somnium-VR1)
- [Valve Steam Frame](../wiki/Valve-Steam-Frame)
- [Varjo Aero/Varjo VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903)
- [Vive Pro Eye](../wiki/Vive-Pro-Eye)

Take a look at [additional notes](#application-compatibility) **specific to your applications,** such as recommended settings or incompatible settings.

## Temporarily disabling

**THESE STEPS WILL WORK EVEN IF YOU ARE NOT USING OPENXR THROUGH STEAMVR!**

You can temporarily disable (without uninstalling) the software. Open _SteamVR_, then in the 'SteamVR Settings', go to the 'OpenXR' tab, then click 'Manage OpenXR API Layers'. Find the 'Emulate quad views foveation support' entry and toggle it off. You may re-enable it at any point by toggling it back on from the same menu.

![image](https://user-images.githubusercontent.com/69611560/254195867-902a77ac-ce21-40c7-8481-39beb6f64297.png)
![image](https://user-images.githubusercontent.com/69611560/254179855-23a09a9b-47f5-4cc6-ae3d-29c9de5fb118.png)

## Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'OpenXR-Quad-Views-Foveated' from there.

![image](https://user-images.githubusercontent.com/69611560/254175053-70e971ca-5d28-4876-aa92-2abf390270d6.png)

# Configuration

**The default configuration should be sufficient for most users.** You probably do not need to modify the configuration file.

Please refer to [this page](../wiki/Advanced-Configuration) for advanced configuration.

# Troubleshooting

The most common issue is incompatibility with other 3rd party tools (OpenXR API layer). Please use [OpenXR-API-Layers-GUI](https://github.com/fredemmott/OpenXR-API-Layers-GUI/releases/latest) to disable other OpenXR API layers and identify the incompatibility.

# Special thanks

Thanks to my beta testers for helping throughout development and release (in alphabetical order):

- BARRACUDAS
- edmuss
- MastahFR
- mfrisby
- Omniwhatever
- xMcCARYx

# Donate

Donations are welcome and totally optional. You may use [GitHub sponsorship](https://github.com/sponsors/mbucchia) or [Ko-fi](https://ko-fi.com/mbucchia#) to make a donation.

Thank you!
