# Meta Foveated Rendering via Quad Views

In layperson's terms:

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Meta Quest Pro headset in Digital Combat Simulation (DCS) World when using OpenXR.

If you are using a Varjo headset, do not use this software, but instead use [Varjo-Foveated](https://github.com/mbucchia/Varjo-Foveated/wiki).

In technical terms:

This software enables OpenXR apps developed with [XR_VARJO_quad_views](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_quad_views) and optionally [XR_VARJO_foveated_rendering](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_foveated_rendering) to be used on Meta Quest Pro. It translates each quad view projection layer into two separate stereo projection layers, and uses the eye tracking support on the device to make the inner projection views follow the eye gaze.

Read more about it: [What is Quad Views rendering?](wiki/What-is-Quad-Views-rendering%3F).

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

##### Table of Contents

1. [Setup](#setup)
1. [Configuration](#configuration)
1. [Troubleshooting](#troubleshooting)
1. [Special thanks](#special-thanks)

# Setup

## Prerequisites

- This software only works with Meta Quest Pro headsets.

- You must use the Oculus OpenXR support. SteamVR OpenXR (and therefore Virtual Desktop) is not supported, due to its lack of eye tracking support. To make sure you are using the Oculus OpenXR runtime, open the Oculus application on your PC, then under 'Settings' -> 'General' click 'Set Oculus as active'. The option may be greyed out/not visible if you are already using the Oculus OpenXR runtime.

  <img width="545" alt="image" src="https://github.com/mbucchia/Meta-Foveated/assets/69611560/42a843cf-3782-4f51-9c33-68fc7ff2581d">

- Foveated Rendering with Quad Views is **incompatible** with OpenXR Toolkit. You must disable OpenXR Toolkit first. You can use the 'OpenXR Toolkit Companion app' (available from your Desktop or the Start Menu) to either disable it specifically for 'DCS World - dcs.exe' or disable it for the whole system.

- Meta chose to not expose the eye tracking features of the Quest Pro to end users at this time. As a result:
  - **You must create a [developer account](https://developer.oculus.com/sign-up/)**.
  - Open the Oculus application on your PC, then under 'Settings' -> 'Beta' make sure both 'Developer Runtime Features' and 'Eye tracking over Oculus Link' are toggled on.

  <img width="545" alt="image" src="https://github.com/mbucchia/Meta-Foveated/assets/69611560/b2d50865-4491-497d-97ca-9a1076e6f604">


### DCS World

- DCS World has two modes of operation: the single-threaded mode, and the new experimental multi-threaded mode. Due to a bug in the game with single-threaded mode (cursor renders double), **you must use the multi-threaded mode**.

- In the DCS World settings, you must disable 'VR' -> 'Bloom effect' and 'System' -> 'Lens Effects' as they produced poor visuals when using foveated rendering.

## Download & installation

**Quick download link:** [Meta-Foveated-0.1.0.msi](https://github.com/mbucchia/Meta-Foveated/releases/download/0.1.0/Meta-Foveated-0.1.0.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/Meta-Foveated/releases). Find the installer program under **Assets**, file `Meta-Foveated-<version>.msi`.

Run the installer and follow the instructions to complete the installation.

## Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'Meta-Foveated' from there.

# Configuration

## Before you start

**The default configuration should be sufficient for most users.** You probably do not need to modify the configuration file.

**Read carefully the instructions below.**

It is important to understand that the resolution settings in the configuration file are multipliers for the resolution configured in the Oculus software or Oculus Tray Tool. Changing the settings in the Oculus software or Oculus Tray Tool will alter the final resolutions used by the application.

**Get familiar with how [quad views rendering works](wiki/What-is-Quad-Views-rendering%3F).**

## Locations

In order of look-up:

1) `%LocalAppData%\XR_APILAYER_MBUCCHIA_meta_foveated\settings.cfg` (you may have to create this folder and the file yourself, or copy from the fallback path below)

2) `%ProgramFiles%\Meta-Foveated\settings.cfg`

First file that is found is used!

## Syntax

```
peripheral_multiplier=0.5
focus_multiplier=1
horizontal_focus_section=0.5
vertical_focus_section=0.5
vertical_focus_bias=0
turbo_mode=1
sharpen_focus_view=0.7
```

- `peripheral_multiplier`
- `focus_multiplier`
- `horizontal_focus_section`
- `vertical_focus_section`
- `vertical_focus_bias` is a decimal value between -0.5 and 0.5 controlling the vertical offset added to the eye tracker data. This can be used if you prefer the foveated region to be slightly higher or slightly lower than your gaze.
- `turbo_mode` is a value 0 or 1, where 1 enables [Turbo Mode](https://mbucchia.github.io/OpenXR-Toolkit/other-features.html#turbo-mode), a signature feature from [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/).
- `sharpen_focus_view` is a decimal value between 0 and 1 controlling the sharpening of the foveated region, where 0 is no sharpening and 1 is maximum sharpening.

# Troubleshooting

**Location of the log file:** `%LocalAppData%\XR_APILAYER_MBUCCHIA_meta_foveated\XR_APILAYER_MBUCCHIA_meta_foveated.log`

# Special thanks

Thanks to my beta testers for helping throughout development and release (in alphabetical order):

- BARRACUDAS
- xMcCARYx
