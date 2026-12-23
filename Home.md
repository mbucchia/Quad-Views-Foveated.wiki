# Foveated Rendering via Quad Views

> [!NOTE]
> Version 2.0 now supports Direct3D 12 (no more crashes with Unreal Engine 5 games!) and comes with its own User Interface to manage settings.

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Steam Frame, Pimax Crystal/Dream Air, Meta Quest Pro, and other headsets supporting eye tracking via OpenXR in games using the [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F) technique like Digital Combat Simulation (DCS) and Pavlov VR. If your headset does not embed an eye tracking device, you will be getting Fixed Foveated Rendering instead.

**THIS IS NOT A UNIVERSAL INJECTOR TO ADD FOVEATED RENDERING TO APPLICATIONS THAT DO NOT IMPLEMENT IT.**

This software can only be used with applications that implement quad views rendering with assistance from the OpenXR runtime.

Some modern implementations of quad views rendering, like the one in Microsoft Flight Simulator 2024 or iRacing, do not leverage OpenXR helpers, and implement everything in the game engine (and therefore do not leverage this tool).

> DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

## Overview for developers

This software enables OpenXR apps developed with [`XR_VARJO_quad_views`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_quad_views) and optionally [`XR_VARJO_foveated_rendering`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_foveated_rendering), or with the OpenXR 1.1 [`XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO_WITH_FOVEATED_INSET`](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO_WITH_FOVEATED_INSET) view configuration, to be used on platforms that do not typically support them. It composes each quad view projection layer into a stereo projection layer, and uses the eye tracking support on the device to make the inner projection views follow the eye gaze.

Read more about it: [What is Quad Views rendering?](wiki/What-is-Quad-Views-rendering%3F).

You may embed this project in your application as an [explicit OpenXR API layer](https://registry.khronos.org/OpenXR/specs/1.1/loader.html#implicit-vs-explicit-api-layers). See [[Developers: Embedding in your project]] for detailed steps.

# Table of Contents

1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Troubleshooting](#troubleshooting)
1. [Understanding the trade-offs of Quad Views](#understanding-the-trade-offs-of-quad-views)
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

Let us know about your experience with games not on these lists! Whether the game works great or not, please let us know by filing an [issue](../issues).

### Games that work great

> [!NOTE]
> These games seem to work great.

| Application | Notes |
| --- | --- |
| Assetto Corsa EVO | In 'Settings' > 'Video' > 'VR', turn on 'Eye-Tracked Foveated Rendering' and 'Quad Views Rendering'. |
| [[DCS World]] | In the DCS World Launcher, under Settings, scroll to the bottom and toggle 'Use Quad Views'.<br>Disable 'Bloom effect' and 'Lens Effects' as they produced poor visuals when using foveated rendering. |
| Escape from Hadrian's Wall | |
| Metro: Awakening | Minor issue: non-foveated region is bogus during loading screens. |
| Of Lies and Rain | |
| Pavlov VR | |
| Riven | |
| Skydance's BEHEMOTH | |
| The 7th Guest VR | |
| The Midnight Walk | |
| VAIL | |
| Wanderer: The Fragments of Fate | |
| Wandering in Space VR | |
| Whitewater VR: Extreme Kayaking Adventure | |

### Games that work in non-standard modes

> [!WARNING]
> These games seem to work great, but require the game to be launched with non-standard options, typically implying that the developer never intended you to run this mode, and have performed no QA in this mode.

| Application | Notes |
| --- | --- |
| Kayak VR: Mirage | Requires launch option `-hmd=openxr` (in the game Properties). |
| Project Wingman | Requires launch option `-vr -hmd=openxr` (in the game Properties). |

### Games having issues

> [!WARNING]
> For these games, you *may* want to [Disable quad views](#disabling-quad-views), but give them a try first to see whether you can handle the known issue instead.

| Application | Notes |
| --- | --- |
| Alien: Rogue Incursion | Playable: some lighting effects are visible in the foveated/non-foveated transition. |
| Grimlord | Severe: brightness between the foveated/non-foveated regions is significantly off. |
| Myst | Playable: brightness between the foveated/non-foveated regions is mildly off. |

### Games unplayable

> [!WARNING]
> For these games, you will want to [Disable quad views](#disabling-quad-views).

| Application | Notes |
| --- | --- |
| Contractors Showdown: Exfilzone | Blocked by BattlEye. |
| EA WRC | Foveated region is not rendered. |
| EXD - Extra Dimensional | Foveated region is not rendered. |
| Into The Radius 2 | Geometry culling is incorrect - some objects, parts of meshes, do not appear. |

#### Special Notes

| Application | Notes |
| --- | --- |
| Microsoft Flight Simulator 2024 | This game **does not use** OpenXR Quad Views, but instead implement their own flavor in-engine.<br>The Quad-Views-Foveated tool and settings **are not used**. |
| iRacing | This game **does not use** OpenXR Quad Views, but instead implement their own flavor in-engine.<br>The Quad-Views-Foveated tool and settings **are not used**. |
| Richard Burns Rally | This game ships its own fork of Quad-Views-Foveated, meaning that you do not need the Quad-Views-Foveated tool. |

# Setup

## Download & installation

**Quick download link:** [Latest version](https://github.com/mbucchia/Quad-Views-Foveated/releases/latest)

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

## Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'OpenXR-Quad-Views-Foveated' from there.

<img width="800" alt="Add or remove programs" src="https://user-images.githubusercontent.com/69611560/254175053-70e971ca-5d28-4876-aa92-2abf390270d6.png" />

## Opening the Quad-Views-Foveated user interface

Open the Start Menu and navigate to 'Quad-Views-Foveated'.

<img width="800" alt="Start Menu, search Quad-Views-Foveated" src="https://github.com/user-attachments/assets/8ce0594c-7ab3-4b16-a298-c841bf673ab7" />

Here is a quick overview of the User Interface:

(1) The currently running (or previously running) game is listed. It is the **Windows executable name** of the application, sometimes, it can be a little cryptic to decode.

(2) Whether the game is actually leveraging Quad Views for foveated rendering.

(3). Whether eye tracking is available to use dynamic foveated rendering.

Settings can be changed, but most of them **require restarting the game**.

<img width="600" alt="Overview of the application" src="https://github.com/user-attachments/assets/62929889-ae98-4cef-b977-2abcc948a529" />

When a game is not using Quad Views, the settings will remain disabled.

<img width="600" alt="Application running in Stereo Mode" src="https://github.com/user-attachments/assets/c705a757-2fe0-4ae8-af65-90973b213669" />

# Disabling Quad Views

Some games will not render correctly when Quad Views is enabled. Most often, the foveated region will appear as a black square, or there will be significant visual artifacts in the foveated region, or between the foveated and non-foveated region.

<img width="600" alt="Bad rendering with quad views" src="https://github.com/user-attachments/assets/6769863a-5094-4c12-84a9-64874f96466d" /><br>_Image courtesy of Varjo._

You may disable Quad Views for one application at a time from the User Interface:

<img width="600" alt="Disable Quad Views for the current game" src="https://github.com/user-attachments/assets/f01dbbf3-d81c-492a-bda8-b1f49da3726b" />

Upon restarting the game, you can verify that Quad Views is no longer user:

<img width="600" alt="Application is using stereo instead of Quad Views" src="https://github.com/user-attachments/assets/02004b24-11b9-4cc0-afc7-5faf21720c24" />

# Troubleshooting

The most common issue is incompatibility with other 3rd party tools (OpenXR API layer). Please use [OpenXR-API-Layers-GUI](https://github.com/fredemmott/OpenXR-API-Layers-GUI/releases/latest) to disable other OpenXR API layers and identify the incompatibility.

Additionally, you may completely disable Quad Views system-wide: no code will be loaded in your games, which is as effective as completely uninstalling the application.

<img width="600" alt="Disable the layer" src="https://github.com/user-attachments/assets/3061ff80-a486-4ef7-b488-5966b8cae7f9" />

The layer can be re-enabled at any time once the button shows "Enable Layer".

# Understanding the trade-offs of Quad Views

Like other foveated rendering techniques, Quad Views is only effective at reducing the work done by your GPU. If a game is limited by CPU (meaning that the work it does on the CPU is heavier and takes longer than the work done on the GPU), then foveated rendering will not help with performance.

Additionally, Quad Views will often trade GPU optimizations for increased CPU workload. This means that when using Quad Views, the game will do more work on the CPU than without it. In certain situations, the gains from reduced GPU workload might be offset or cancelled by this added work on the CPU. The game effectively goes from being limited by GPU to being limited by CPU, and no performance gains are recorded (sometimes, a loss of performance is even observed).

This is not inherently an issue with the Quad Views technique, but rather a lack of optimizations in the game engine when drawing the additional views. Games can be optimized for Quad Views: an example is iRacing. While iRacing uses a different flavor of Quad Views that does not use the OpenXR extensions, it also implement true [Multi-View Rendering](https://developer.nvidia.com/vrworks/graphics/multiview), allowing the game to draw the additional views as no CPU cost.

While Quad Views is a great way of doing foveated rendering, it has seen very low adoption by game developers. This means that only a few games properly implement it. Since 2023, we have seen "happy accidents", with developers, primarily using Unreal Engine, unknowingly turning on support for OpenXR Quad Views in their game. In the best case scenario, this is great for users: one more game with foveated rendering! But in many scenarios, the game was never properly designed and tested with Quad Views, and things will break. Most often, the foveated region is just a black void. Often, some post-processing effects or lighting effects are broken, causing severe glitches. For these games, Quad Views support must be disabled in the tool.

Finally, when using Quad Views, most games will not properly display in their mirror window. Unreal Engine, for example, will only display the inner view, which is not suitable for capture and streaming. This is a limitation of the application. Some methods, like OBS Mirror, can still capture the high-fidelity mirror directly from the game VR submission.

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
