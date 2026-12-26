# Foveated Rendering via Quad Views

> [!NOTE]
> Version 2.0 now supports Direct3D 12 (no more crashes with Unreal Engine 5 games!) and comes with its own User Interface to manage settings.

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Steam Frame, Pimax Crystal/Dream Air, Meta Quest Pro, and other headsets supporting eye tracking via OpenXR in games using the [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F) technique like Digital Combat Simulator (DCS) and Pavlov VR on Windows. If your headset does not embed an eye tracking device, you will be getting Fixed Foveated Rendering instead.

**THIS IS NOT A UNIVERSAL INJECTOR TO ADD FOVEATED RENDERING TO APPLICATIONS THAT DO NOT IMPLEMENT IT.**

This software can only be used with applications that implement quad views rendering with assistance from the OpenXR runtime.

Some modern implementations of quad views rendering, like the one in Microsoft Flight Simulator 2024 or iRacing, do not leverage OpenXR helpers, and implement everything in the game engine (and therefore do not leverage this tool).

> DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risk.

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

Nearly every headset capable of eye tracking is supported:

* Apple Vision Pro
* Bigscreen Beyond 2e
* HP Reverb G2 Omnicept
* HTC Vive Focus Vision
* HTC Vive Pro Eye
* HTC Vive XR Elite
* Meta Quest Pro
* Pico 4 Enterprise/Pro
* Pico Space Pro
* Pimax Crystal/Crystal Super
* Pimax Dream Air
* Play for Dream MR
* PlayStation VR2 (PSVR2)
* Samsung Galaxy XR
* Somnium VR1
* Valve Steam Frame
* Varjo Aero
* Varjo VR-3/XR-3/XR-4

Where it gets tricky is that many of these headsets can be used through various platform stacks. See a detailed matrix [[Using Eye Tracking]].

### Headsets without Eye Tracking

The program will operate **in Fixed Foveated Rendering mode** on headsets without eye tracking. Over the years, it has been confirmed to work on many headsets, such as Bigscreen Beyond, HP Reverb, HTC Vive/Vive Pro, MeganeX Superlight, Oculus Quest 2/3, Oculus Rift, Pico Neo 3/4, Pimax 4K/5K/8K, Pimax Crystal Light, and Valve Index.

## GPU compatibility

This software works with any GPU. Unlike the more traditional foveated rendering techniques based on Variable Rate Shading (VRS) and limited to Nvidia cards for Direct3D 11 games, the quad views method works with any GPU.

## Application compatibility

This list is not exhaustive!

Let us know about your experience with games not on these lists! Whether the game works great or not, please let us know by filing an [issue](../issues).

### Games that work great

> [!NOTE]
> Some games might have _multiple launch options_ in Steam: be sure to pick the option mentioning 'OpenXR' if there is one, or 'SteamVR' otherwise.
> 
> <img width="500" alt="Selecting OpenXR mode" src="https://github.com/user-attachments/assets/cdee5433-e87c-4ccc-9470-a9d98ebb91cf" />
>
> In case of doubt, you can also open the game 'Properties', and look under 'Launch Options'.


| Application | Notes |
| --- | --- |
| Assetto Corsa EVO | In 'Settings' > 'Video' > 'VR', turn on 'Eye-Tracked Foveated Rendering' and 'Quad Views Rendering'. |
| Arken Age | |
| Beat Saber | |
| BONELAB | |
| [[DCS World]] | In the DCS World Launcher, under Settings, scroll to the bottom and toggle 'Use Quad Views'.<br>Disable 'Bloom effect' and 'Lens Effects' as they produced poor visuals when using foveated rendering. |
| Dead Hook | |
| Dungeons of Eternity | |
| Escape from Hadrian's Wall | |
| EVERSLAUGHT | |
| G-Rebels | Minor issue: brightness between the foveated/non-foveated regions is slightly off. |
| Green Hell VR | |
| HARD BULLET | |
| I Am Cat | |
| Into Black | |
| Iron Rebellion | |
| Irreversible | |
| Metro: Awakening | Minor issue: non-foveated region is bogus during loading screens. |
| Of Lies and Rain | |
| Pavlov VR | |
| Pistol Whip | Minor issue: brightness between the foveated/non-foveated regions is slightly off. |
| Reach | |
| Riven | |
| Skydance's BEHEMOTH | |
| Spin Rhythm XD | Minor issue: brightness between the foveated/non-foveated regions is slightly off. |
| theBlu | |
| The 7th Guest VR | |
| The Light Brigade | |
| The Midnight Walk | |
| Titan Isles | |
| Underdogs | |
| VAIL | |
| VTOL VR | |
| Walkabout Mini Golf | |
| Wanderer: The Fragments of Fate | |
| Wandering in Space VR | |
| Whitewater VR: Extreme Kayaking Adventure | |

### Games that work in non-standard modes

> [!WARNING]
> These games seem to work great, but require the game to be launched with non-standard options (typically from game `Properties` in Steam, or by creating a shortcut in Windows File Explorer). This usually implies that the developer never intended you to run this mode, and have performed no QA in this mode.
>
> <img width="700" alt="Setting Launch Options" src="https://github.com/user-attachments/assets/651af637-5229-4db1-8dfa-bbf0221972e9" />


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
| Ghost Town | Foveated region is not rendered. |
| Hellsweeper VR | Foveated region is not rendered. |
| Into The Radius 2 | Geometry culling is incorrect - some objects, parts of meshes, do not appear. |
| Phasmophobia | Foveated region is not rendered. |
| Thief VR: Legacy of Shadow| Foveated region is not rendered. |
| Uberlaufer | Foveated region is rendered incorrectly. |

### Special Notes

| Application | Notes |
| --- | --- |
| Microsoft Flight Simulator 2024 | This game **does not use** OpenXR Quad Views, but instead implements their own flavor in-engine.<br>The Quad-Views-Foveated tool and settings **are not used**. |
| iRacing | This game **does not use** OpenXR Quad Views, but instead implements their own flavor in-engine.<br>The Quad-Views-Foveated tool and settings **are not used**. |
| Richard Burns Rally | This game ships its own fork of Quad-Views-Foveated, meaning that you do not need the Quad-Views-Foveated tool. |

# Setup

## Download & installation

**Quick download link:** [Latest version](https://github.com/mbucchia/Quad-Views-Foveated/releases/latest)

Run the installer and follow the instructions to complete the installation.

Follow the additional steps **specific to your headset** in order to enable eye tracking (when applicable):

- [[Apple Vision Pro]]
- [[Bigscreen Beyond 2e]]
- [[HP Reverb G2 Omnicept Edition]]
- [HTC Vive Focus Vision](../wiki/HTC-Vive-Focus-Vision-or-XR-Elite)
- [[HTC Vive Pro Eye]]
- [HTC Vive XR Elite Vision](../wiki/HTC-Vive-Focus-Vision-or-XR-Elite)
- [[Meta Quest Pro]]
- [Pico 4 Enterprise/Pro](../wiki/Pico-4-Enterprise---Pro-and-Pico‐Space‐Pro)
- [Pico Space Pro](../wiki/Pico-4-Enterprise---Pro-and-Pico‐Space‐Pro)
- [Pimax Dream Air / Dream Air SE](../wiki/Pimax-Crystal-and-Dream-Air)
- [Pimax Crystal / Crystal Super](../wiki/Pimax-Crystal-and-Dream-Air)
- [Pimax 5K/8K (w/ Droolon Pi1)](../wiki/Pimax-5K-8K-with-Droolon-Pi1)
- [[Play For Dream MR]]
- [[PlayStation VR2]]
- [[Samsung Galaxy XR]]
- [[Somnium VR1]]
- [[Valve Steam Frame]]
- [Varjo Aero/Varjo VR-3/XR-3/XR-4](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903-XR%E2%80%904)

Take a look at [additional notes](#application-compatibility) **specific to your applications,** such as recommended settings or incompatible settings.

## Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'OpenXR-Quad-Views-Foveated' from there.

<img width="650" alt="Add or remove programs" src="https://user-images.githubusercontent.com/69611560/254175053-70e971ca-5d28-4876-aa92-2abf390270d6.png" />

## Opening the Quad-Views-Foveated user interface

Open the Start Menu and navigate to 'Quad-Views-Foveated'.

<img width="650" alt="Start Menu, search Quad-Views-Foveated" src="https://github.com/user-attachments/assets/8ce0594c-7ab3-4b16-a298-c841bf673ab7" />

Here is a quick overview of the User Interface:

(1) The currently running (or previously running) game is listed. It is the **Windows executable name** of the application, sometimes, it can be a little cryptic to decode.

(2) Whether the game is actually leveraging Quad Views for foveated rendering.

(3) Whether eye tracking is available to use dynamic foveated rendering.

Settings can be changed, but most of them **require restarting the game**.

<img width="550" alt="Overview of the application" src="https://github.com/user-attachments/assets/62929889-ae98-4cef-b977-2abcc948a529" />

When a game is not using Quad Views, the settings will remain disabled.

<img width="550" alt="Application running in Stereo Mode" src="https://github.com/user-attachments/assets/c705a757-2fe0-4ae8-af65-90973b213669" />

See [[Settings]] for more details on the various checkboxes, sliders and buttons.

# Disabling Quad Views

Some games will not render correctly when Quad Views is enabled. Most often, the foveated region will appear as a black square, or there will be significant visual artifacts in the foveated region, or between the foveated and non-foveated region.

<img width="550" alt="Bad rendering with quad views" src="https://github.com/user-attachments/assets/6769863a-5094-4c12-84a9-64874f96466d" /><br>_Image courtesy of Varjo._

You may disable Quad Views for one application at a time from the User Interface:

<img width="550" alt="Disable Quad Views for the current game" src="https://github.com/user-attachments/assets/f01dbbf3-d81c-492a-bda8-b1f49da3726b" />

Upon restarting the game, you can verify that Quad Views is no longer used:

<img width="550" alt="Application is using stereo instead of Quad Views" src="https://github.com/user-attachments/assets/02004b24-11b9-4cc0-afc7-5faf21720c24" />

# Troubleshooting

The most common issue is incompatibility with other 3rd party tools (OpenXR API layer). Please use [OpenXR-API-Layers-GUI](https://github.com/fredemmott/OpenXR-API-Layers-GUI/releases/latest) to disable other OpenXR API layers and identify the incompatibility.

Additionally, you may completely disable Quad Views system-wide: no code will be loaded in your games, which is as effective as completely uninstalling the application.

<img width="550" alt="Disable the layer" src="https://github.com/user-attachments/assets/3061ff80-a486-4ef7-b488-5966b8cae7f9" />

The layer can be re-enabled at any time once the button shows "Enable Layer".

# Understanding the trade-offs of Quad Views

Like other foveated rendering techniques, Quad Views is only effective at reducing the work done by your GPU. If a game is limited by CPU (meaning that the work it does on the CPU is heavier and takes longer than the work done on the GPU), then foveated rendering will not help with performance.

Additionally, Quad Views will often trade GPU optimizations for increased CPU workload. This means that when using Quad Views, the game will do more work on the CPU than without it. In certain situations, the gains from reduced GPU workload might be offset or cancelled by this added work on the CPU. The game effectively goes from being limited by GPU to being limited by CPU, and no performance gains are recorded (sometimes, a loss of performance is even observed).

This is not inherently an issue with the Quad Views technique, but rather a lack of optimizations in the game engine when drawing the additional views. Games can be optimized for Quad Views: an example is iRacing. While iRacing uses a different flavor of Quad Views that does not use the OpenXR extensions, it also implement true [Multi-View Rendering](https://developer.nvidia.com/vrworks/graphics/multiview), allowing the game to draw the additional views at no CPU cost.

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
