# Foveated Rendering via Quad Views

> [!WARNING]
> IF YOU ARE READING THIS IN 2025 OR AFTER - THIS TOOL IS CAUSING ISSUE WITH MODERN UNREAL ENGINE D3D12 GAMES.
> 
> There are versions of Unreal Engine that **incorrectly** enable Quad Views without game developer's knowledge. Without the ability to QA their games with Quad Views (because most developers are not aware of what OpenXR Quad Views is), these developers will release games that completely break with Quad-Views-Foveated.
> 
> This will manifest with a hang or a black screen, with the log reading (see [[Troubleshooting]]):<br>
>   ```2025-12-06 12:31:32 -0800: Session is using an unsupported graphics API```<br>
>   ```2025-12-06 12:31:32 -0800: xrBeginSession failed with XR_ERROR_VIEW_CONFIGURATION_TYPE_UNSUPPORTED```
> 
> Avoid this problems by disabling Quad-Views-Foveated or using the configuration file to `unadvertise` with certain apps (see [[Advanced Configuration]]).

In layperson's terms:

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Pimax Crystal, Meta Quest Pro, and other headsets supporting eye tracking via OpenXR in games using the [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F) technique like Digital Combat Simulation (DCS) and Pavlov VR. If your headset does not embed an eye tracking device, you will be getting Fixed Foveated Rendering instead.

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

### Headsets with Eye Tracking

| Headset | I use... | Support eye tracking? | Notes |
| --- | --- | --- | --- |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | Oculus OpenXR | Yes | |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki) | Yes | |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | SteamVR with Virtual Desktop | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | Steam Link | Yes | |
| Meta Quest Pro | SteamVR with Oculus Link | No [1] | |
| [Play For Dream MR](../wiki/Play-For-Dream-MR) | [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki) | Yes | |
| [Play For Dream MR](../wiki/Play-For-Dream-MR) | SteamVR with Virtual Desktop | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| Play For Dream MR | SteamLink | Yes | |
| Play For Dream MR | PCVR Stream | No | |
| [Samsung Galaxy XR](../wiki/Samsung-Galaxy-XR) | [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki) | Yes | |
| [Samsung Galaxy XR](../wiki/Samsung-Galaxy-XR) | SteamVR with Virtual Desktop | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| Samsung Galaxy XR | Galaxy Link | No | |
| [Pimax Crystal/Crystal Super](../wiki/Pimax-Crystal) | Pimax Play OpenXR | Yes | |
| [Pimax Crystal](../wiki/Pimax-Crystal) | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) | Yes | |
| Pimax Crystal Super | PimaxXR | No | PimaxXR is too old and lacks Crystal Super support |
| [Pimax Crystal/Crystal Super](../wiki/Pimax-Crystal) | SteamVR OpenXR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [Pimax 5K/8K (w/ Droolon Pi1)](../wiki/Pimax-5K-8K-with-Droolon-Pi1) | [PimaxXR](https://github.com/mbucchia/Pimax-OpenXR/wiki) | Yes | |
| Pimax 5K/8K (w/ Droolon Pi1) | SteamVR OpenXR | No | |
| [Varjo Aero](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | Varjo OpenXR | Yes | You may also use Varjo's own implementation of quad views (included in Varjo Base) [2] |
| [Varjo Aero](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | SteamVR OpenXR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [Varjo VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | Varjo OpenXR | Yes | This implementation does not support Bionic Display: you may instead use Varjo's own implementation of quad views (included in Varjo Base) [2] |
| [Varjo VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | SteamVR OpenXR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | SteamVR with Oasis | Yes | |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | WMR OpenXR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | SteamVR with WMR | Yes | Requires [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki) |
| [Vive Pro Eye](../wiki/Vive-Pro-Eye) | SteamVR OpenXR | Yes | Requires [Vive Console for SteamVR](https://store.steampowered.com/app/1635730/VIVE_Console_for_SteamVR/) |
| Pico Neo Pro 3/4 | SteamVR OpenXR | No | |
| [PlayStation VR2](../wiki/PlayStation-VR2) | SteamVR OpenXR | Yes | Requires [PSVR2 Toolkit](https://github.com/BnuuySolutions/PSVR2Toolkit/tree/main) |
| Bigscreen Beyond 2e | SteamVR OpenXR | Yes | |

[1] Support in SteamVR for Oculus would require Oculus to provide a public OVR API to retrieve eye tracking data, which they currently do not offer.

**[2] Why using Quad-Views-Foveated (this project) instead of Varjo/Somnium's own implementation?**

Both _Quad-Views-Foveated_ and the platform software for Varjo and Somnium provide similar functionality, however _Quad-Views-Foveated_ has advantages over the other implementations:
- It allows the peripheral/focus resolutions to be fully customized; 
- It forces applications with quad views rendering but not foveated rendering support to use foveated rendering. This was originally achieved through [_Varjo-Foveated_](https://github.com/mbucchia/Varjo-Foveated/wiki);
- It provides AMD [Contrast Adaptive Sharpening (CAS)](https://gpuopen.com/fidelityfx-cas/) for the focus region for a crisper image;
- It provides customizable transition (alpha-blending) from the focus region to the peripheral region;
- It is compatible with [_OpenXR Toolkit_](https://mbucchia.github.io/OpenXR-Toolkit).

### Headsets without Eye Tracking

The program will operate **in Fixed Foveated Rendering mode**.

| Headset | Tested? |
| --- | --- |
| HP Reverb G2 | Yes |
| Oculus Quest 2/3 | Yes |
| Oculus Rift | Yes |
| Pimax 4K/5K/8K | Yes |
| Pimax Crystal Light | Yes |
| HTC Vive | Yes |
| HTC Vive Pro | Yes |
| HTC Vive Cosmos | Yes |
| HTC Vive Focus | Yes |
| Valve Index | Yes | |
| Pico Neo 3/4 | Yes |
| Bigscreen Beyond | Yes |

## GPU compatibility

This software works with any GPU. Unlike the more traditional foveated rendering techniques based on Variable Rate Shading (VRS) and requiring Nvidia cards, the quad views method works with any GPU.

## Application compatibility

| Application | Supported? | Notes |
| --- | --- | --- |
| DCS World | Yes | Must use OpenXR; See [application notes](#dcs-world) below for quirks |
| Pavlov VR | Yes | Nothing special - works out-of-the-box |
| The 7th Guest VR | Yes | Must run with Direct3D 11, add the following command-line argument: `-d3d11` |
| VAIL | Yes | Must run with Direct3D 11 when prompted in Steam ("Launch VAIL DX11 in OpenXR Mode") |

Other OpenXR tools are supported as well. List of what is known to work or not work so far:

| Application | Supported? | Notes |
| --- | --- | --- |
| OpenXR Toolkit | Yes | See [application notes](#openxr-toolkit) below for quirks |
| OpenKneeboard | Yes | |
| Hand Tracking Cockpit Clicking | Yes | |
| OpenXR OBSMirror | Yes | |
| XRNeckSafer | Not tested | |
| OpenXR-MotionCompensation | Yes | |

### DCS World

- DCS World has two modes of operation: the single-threaded mode, and the new experimental multi-threaded mode. Due to a bug in the game with single-threaded mode (cursor renders double), **you must use the multi-threaded (MT) mode**.

  - If you are using DCS OpenBeta, create a shortcut to the `dcs.exe` file under the `bim-mt` folder where DCS is installed.

  ![image](https://user-images.githubusercontent.com/69611560/267233829-0d3b71d9-4905-46f5-bd92-84eaebff389d.png)

  - If you are using DCS Steam Edition - running the executable from the `bin-mt` folder **does not work**, instead you must go to DCS World 'Properties' in Steam, then under 'General', make sure 'Launch options' is set to 'Play MT Preview'. You must then run the game from within your Steam library.

  ![image](https://user-images.githubusercontent.com/69611560/267233300-2316c62e-b3f0-4d9b-a8cf-3997549d3e9d.png)

- Contrary to popular beliefs, you do not need the `--force_OpenXR` launch parameter when using DCS MT.

- In the DCS World settings, you must disable 'VR' -> 'Bloom effect' and 'System' -> 'Lens Effects' as they produced poor visuals when using foveated rendering.

### OpenXR Toolkit

This program is compatible with _OpenXR Toolkit_, however with the current version of _OpenXR Toolkit_ (1.3.2), certain precautions must be taken:

- _Quad-View-Foveated_ must be installed after _OpenXR Toolkit_. This is because the installer program for _OpenXR Toolkit_ has not been updated to recognize _Quad-View-Foveated_. The installer for _Quad-View-Foveated_ will ensure that _Quad-View-Foveated_ and _OpenXR Tookkit_ are loaded in the correct order. **If unsure, uninstall then reinstall _Quad-View-Foveated_ in order to establish the correct loading order.**

- If you previously used _OpenXR Toolkit_, certain settings that you may have enabled can be incompatible with _Quad-View-Foveated_. You must clear the _OpenXR Toolkit_ settings for your application prior to using it with _Quad-View-Foveated_. 

  - In the 'OpenXR Toolkit Compation app' (launched from the desktop or the 'Start Menu'), tick the 'Enable safe mode' option.

  ![image](https://user-images.githubusercontent.com/69611560/254185837-984641fe-f5c8-409a-a4dd-2bbcd12055d7.png)

  - Run your application with _OpenXR Toolkit_ in safe mode. Once the application enters VR, open the _OpenXR Toolkit_ menu, then navigate to the 'Menu' tab, then to 'Restore defaults'. Use the left or right action to trigger the restore, and the left or right action once more to 'Confirm' at the prompt.

  ![image](https://user-images.githubusercontent.com/69611560/254186420-d7361a2d-8060-4e10-b925-19402ef39889.png)

  - In the 'OpenXR Toolkit Compation app' (launched from the desktop or the 'Start Menu'), untick the 'Enable safe mode' option.

- Be mindful of the settings you enable in _OpenXR Toolkit_! Several settings are incompatible and should not be used:

  - 'Foveated Rendering' - You are already doing this through _Quad-Views-Foveated_, and better!.
  - 'Field of view' override and 'Zoom'.
  - 'Turbo mode' may only be used if it is not already enabled through _Quad-Views-Foveated_'s configuration.

# Setup

## Download & installation

**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU**

**YOU MUST COMPLETE ALL THE STEPS BELOW - IN ADDITION TO INSTALLING THE TOOL, YOU MUST FOLLOW THE INSTRUCTIONS SPECIFIC TO YOUR HEADSET AND SPECIFIC TO YOUR APPLICATION (IF ANY)**

**Quick download link:** [Quad-Views-Foveated-1.1.3.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.1.3/Quad-Views-Foveated-1.1.3.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/Quad-Views-Foveated/releases). Find the installer program under **Assets**, file `Quad-Views-Foveated-<version>.msi`.

You might need to install the latest [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

Run the installer and follow the instructions to complete the installation.

Follow the additional steps **specific to your headset** in order to enable eye tracking (when applicable):

- [Meta Quest Pro](../wiki/Meta-Quest-Pro)
- [Play For Dream MR](../wiki/Play-For-Dream-MR)
- [Samsung Galaxy XR](../wiki/Samsung-Galaxy-XR)
- [Pimax Crystal](../wiki/Pimax-Crystal)
- [Pimax 5K/8K (w/ Droolon Pi1)](../wiki/Pimax-5K-8K-with-Droolon-Pi1)
- [Varjo Aero/Varjo VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903)
- [Vive Pro Eye](../wiki/Vive-Pro-Eye)
- [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition)
- [PlayStation VR2](../wiki/PlayStation-VR2)

Take a look at [additional notes](#application-compatibility) **specific to your applications,** such as recommended settings or incompatible settings.

You may watch [Str\]\[kerTV](https://www.youtube.com/@StrIIker-TV)'s tutorial video for a visual walkthrough for Digital Combat Simulator:

  [![Watch the video](https://img.youtube.com/vi/NZVp7Ya1GZM/hqdefault.jpg)](https://youtu.be/NZVp7Ya1GZM)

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

Please refer to [this page](../wiki/Troubleshooting) for troubleshooting issues.

You can also join the [OpenXR Toolkit Discord](https://discord.gg/WXFshwMnke) for support, specifically the `#foveated-rendering` channel.

**IF YOU DON'T INCLUDE YOUR LOG FILE AND A CLEAR EXPLANATION OF YOUR ISSUE, YOUR MESSAGE WILL BE IGNORED.**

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
