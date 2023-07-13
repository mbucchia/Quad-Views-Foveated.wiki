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

Before installing, check the compatibility tables below for both headset and application support:

| Headset | Supported? | Requirements | Notes |
| --- | --- | --- | --- |
| [Meta Quest Pro](#meta-quest-pro) | Yes | Oculus OpenXR (not SteamVR/Virtual Desktop) | |
| Pimax Crystal | Coming soon | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) (not SteamVR) | |
| Pimax 5K/8K (w/ Droolon Pi1) | Coming soon | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) (not SteamVR) | |
| Varjo Aero | Coming soon | Varjo OpenXR (not SteamVR) | You may also use Varjo's own implementation of quad views (included in Varjo Base) |
| Varjo VR-3/XR-3 | Coming soon | Varjo OpenXR (not SteamVR) | This implementation does not support Bionic Display: you may instead use Varjo's own implementation of quad views (included in Varjo Base) |
| Vive Pro Eye | Coming soon | [Vive Console](https://store.steampowered.com/app/1635730/VIVE_Console_for_SteamVR/) | |
| Pico Neo Pro 3/4 | No | | |
| HP G2 Omnicept Edition | No | | |
| Somnium VR-1 | Coming | | Somnium will also provide their own implementation (like Varjo) |

| Application | Supported? | Notes |
| --- | --- | --- |
| DCS World | Yes | Must use OpenXR; See [Application notes](#dcs-world) for quirks |
| Pavlov VR | Yes | |

**Why using Quad-Views-Foveated (this project) instead of Varjo's own implementation in Varjo Base?**

Both Quad-Views-Foveated and Varjo Base provide similar functionality, however Quad-Views-Foveated has advantages over Varjo's implementation:
- It allows the peripheral/focus resolutions to be fully customized; 
- It forces applications with quad views rendering but not foveated rendering support to use foveated rendering. This was originally achieved through [Varjo-Foveated](https://github.com/mbucchia/Varjo-Foveated/wiki);
- It provides AMD [Contrast Adaptive Sharpening (CAS)](https://gpuopen.com/fidelityfx-cas/) for the focus region for a crisper image;
- It provides customizable transition (alpha-blending) from the focus region to the peripheral region;
- (Future) It is compatible with [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit).

# Setup

## Prerequisites

- This software may work with any GPU. Unlike the more traditional foveated rendering techniques based on Variable Rate Shading (VRS) and requiring Nvidia cards, the quad views method works with any GPU.

- Foveated Rendering with Quad Views is **incompatible** with OpenXR Toolkit. You must disable OpenXR Toolkit first. You can use the 'OpenXR Toolkit Companion app' (available from your Desktop or the Start Menu) to either disable it specifically for 'DCS World - dcs.exe' or disable it for the whole system.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/3c484bff-7ef5-43e6-bff6-e56369081f51)

### Meta Quest Pro

- You must use the Oculus OpenXR support. SteamVR OpenXR (and therefore Virtual Desktop) is not supported, due to its lack of eye tracking support. To make sure you are using the Oculus OpenXR runtime, open the Oculus application on your PC, then under 'Settings' -> 'General' click 'Set Oculus as active'. The option may be greyed out/not visible if you are already using the Oculus OpenXR runtime.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/f2b704c8-7915-413b-9398-1fa8f88faa8d)

- Meta chose to not expose the eye tracking features of the Quest Pro to end users at this time. As a result:
  - **You must create a [developer account](https://developer.oculus.com/sign-up/)**.
  - Open the Oculus application on your PC, then under 'Settings' -> 'Beta' make sure both 'Developer Runtime Features' and 'Eye tracking over Oculus Link' are toggled on.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/173a70f9-e511-43a6-86d9-7ba0a101771a)

  - Open the Meta Quest app on your phone, then under 'Headset Settings' -> 'Developer Mode' make sure to 'Developer Mode' is toggled on.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/f694691f-456c-418f-a722-377d8f6fb4a2)

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/7f58cd36-b8fe-4490-ac0f-a1aa7a142709)

### Pimax Crystal and Pimax 5K/8K w/ Droolon Pi1

Coming soon!

### Varjo Aero/VR-3/XR-3

Coming soon!

### Vive Pro Eye

Looking for testers will to share setup steps and settings.

## Application notes

### DCS World

- DCS World has two modes of operation: the single-threaded mode, and the new experimental multi-threaded mode. Due to a bug in the game with single-threaded mode (cursor renders double), **you must use the multi-threaded mode**.

- In the DCS World settings, you must disable 'VR' -> 'Bloom effect' and 'System' -> 'Lens Effects' as they produced poor visuals when using foveated rendering.

- A bug in DCS World causes bothersome visual glitches when using NVG. You may use [Tacca's NVG mod](https://www.digitalcombatsimulator.com/en/files/3321955/) for a more usable experience.

## Download & installation

**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU**

**Quick download link:** [Meta-Foveated-1.0.0.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.0.0/Meta-Foveated-1.0.0.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/Quad-Views-Foveated/releases). Find the installer program under **Assets**, file `Meta-Foveated-<version>.msi`.

You might need to install the latest [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

Run the installer and follow the instructions to complete the installation.

## Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'OpenXR-Meta-Foveated' from there.

![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/a230f80e-3629-4142-bfcd-f5356b51235f)

# Configuration

## Before you start

**The default configuration should be sufficient for most users.** You probably do not need to modify the configuration file.

**Read carefully the instructions below.**

It is important to understand that the resolution settings in the configuration file are multipliers for the resolution configured in the Oculus software or Oculus Tray Tool. Changing the settings in the Oculus software or Oculus Tray Tool will alter the final resolutions used by the application.

**Get familiar with [how quad views rendering works](wiki/What-is-Quad-Views-rendering%3F).**

## Locations

In order of look-up:

1) `%LocalAppData%\XR_APILAYER_MBUCCHIA_meta_foveated\settings.cfg` (you may have to create this folder and the file yourself, or copy from the fallback path below)

2) `%ProgramFiles%\OpenXR-Meta-Foveated\settings.cfg`

First file that is found is used!

## Syntax

```
peripheral_multiplier=0.4
focus_multiplier=1.1
horizontal_focus_section=0.5
vertical_focus_section=0.5
vertical_focus_bias=0.25
turbo_mode=1
smoothen_focus_view_edges=0.2
sharpen_focus_view=0.7
```

- Decimal values may have as many digits of precision as you wish. 
- `peripheral_multiplier` and `focus_multiplier` are positive decimal values controlling the resolution of the peripheral and foveated regions. A value of 1.0 means full resolution. A value above 1.0 may be used for supersampling. Defaults are 0.4 for the peripheral region and 1.1 for the foveated region.
  - Note: the ratio of the resolution is not expressed in number of pixels, but rather as a ratio of the dimensions. For example, a multiplier of 2.0 with a resolution of 1000x500 will result in a resolution of 2000x1000 (each dimension multiplied by 2).
- `horizontal_focus_section` and `vertical_focus_section` are decimal values between 0.1 and 0.9 expressing the size of the foveated region, in fraction of the full FOV of the headset. A value of 0.1 means that the size of the foveated region will be 10% of the headset's FOV (very small). Default is 0.5 for both. 
- `vertical_focus_bias` is a decimal value between -0.5 and 0.5 controlling the vertical offset added to the eye tracker data. This can be used if you prefer the foveated region to be slightly higher or slightly lower than your gaze. Positive values move the foveated region up from your eye gaze. Default is 0.25.
- `turbo_mode` is a value 0 or 1, where 1 enables [Turbo Mode](https://mbucchia.github.io/OpenXR-Toolkit/other-features.html#turbo-mode), a signature feature from [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/). Default is 1.
- `smoothen_focus_view_edges` is a decimal value between 0 and 0.5 controlling the "thickness" of the transition from the foveated region to the peripheral region. A value of 0 means no transition. Default is 0.2.
- `sharpen_focus_view` is a decimal value between 0.0 and 1.0 controlling the sharpening of the foveated region, where 0 is no sharpening and 1.0 is maximum sharpening. Default is 0.7.

# Troubleshooting

**Location of the log file:** `%LocalAppData%\XR_APILAYER_MBUCCHIA_meta_foveated\XR_APILAYER_MBUCCHIA_meta_foveated.log`

## No log file or stale log file

- Make sure to install/update the [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

- Make sure to meet **[all the prerequisites](#prerequisites) listed earlier in this document**.

- Download [OpenXR Explorer](https://github.com/maluoi/openxr-explorer/releases) to confirm that the API layer is loading correctly:

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/5b356f41-a2e0-4796-b22e-7470b8655f53)

## Content of the log file

Here are a few tips for reading the log file.

```
2023-06-18 00:53:06 +0100: Application: DCS World
```

The line above can be used to confirm that your application was started in the correct mode (OpenXR). If you do not see that, make sure you are running the latest version of the application and that you configured it to use OpenXR.

```
2023-06-18 00:53:06 +0100: Using OpenXR runtime: Oculus 1.87.0
```

The line above confirms that Oculus is set as your OpenXR runtime. If you do not see that, please read the [Prerequisites section](#prerequisites) again.

```
2023-06-18 00:53:06 +0100: Trying to locate configuration file at 'C:\Users\<user>\AppData\Local\XR_APILAYER_MBUCCHIA_meta_foveated\settings.cfg'...
2023-06-18 00:53:06 +0100: Not found
2023-06-18 00:53:06 +0100: Trying to locate configuration file at 'D:\VR\settings.cfg'...
2023-06-18 00:53:06 +0100:   Found option 'peripheral_multiplier=0.4'
2023-06-18 00:53:06 +0100:   Found option 'focus_multiplier=0.95'
2023-06-18 00:53:06 +0100:   Found option 'horizontal_focus_section=0.5'
2023-06-18 00:53:06 +0100:   Found option 'vertical_focus_section=0.5'
2023-06-18 00:53:06 +0100:   Found option 'vertical_focus_bias=0'
2023-06-18 00:53:06 +0100:   Found option 'turbo_mode=0'
2023-06-18 00:53:06 +0100:   Found option 'sharpen_focus_view=0.7'
```

The blob above can be used to troubleshoot loading and parsing of your configuration file.

```
2023-06-18 00:53:06 +0100: Using OpenXR system: Meta Quest Pro
2023-06-18 00:53:06 +0100: Eye tracking is supported
```

The lines above confirm that eye tracking can be used on your headset (Developer mode is correctly enabled). If you do not see that, please read the [Prerequisites section](#prerequisites) again.

```
2023-06-18 00:53:06 +0100: Recommended peripheral resolution: 1113x1145 (0.400x density)
2023-06-18 00:53:06 +0100: Recommended focus resolution: 1322x1360 (0.950x density)
```

The lines above can be used to inspect the effective resolutions used for each region.

## Things that can go wrong

### Foveated rendering is not following your eye gaze accurately

Make sure you followed the [Prerequisites section](#prerequisites) and properly calibrated your eye tracker.

### Developer mode is not working properly

```
2023-06-21 22:57:35 +0700: xrBeginSession: XrResult failure [XR_ERROR_RUNTIME_FAILURE]
    Origin: OpenXrApi::xrCreateEyeTrackerFB(session, &createInfo, &m_eyeTrackerFB)
    Source: D:\a\Meta-Foveated\Meta-Foveated\openxr-api-layer\layer.cpp:623
```

If you are seeing the above in your log file, you are victim of the Oculus Developer mode bug. Make sure you followed the [Prerequisites section](#prerequisites) and enabled Developer mode in both the PC application **and the phone application.**

If the issue persist, please file a bug report to Meta. **It is their bug and it has plagued many users of their headsets for several months now.**.

# Special thanks

Thanks to my beta testers for helping throughout development and release (in alphabetical order):

- BARRACUDAS
- Omniwhatever
- xMcCARYx

# Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!
