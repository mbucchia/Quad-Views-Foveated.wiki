**In addition to [downloading and installing](../wiki/#download--installation) the _Quad-Views-Foveated_ program on your PC, you must complete all of the steps below in order to use eye tracking with your Varjo Aero/VR-3/XR-3/XR-4!**

# Important note about settings

If you have been referring to Varjo's [Getting the perfect image quality](https://varjo.com/use-center/get-to-know-your-headset/getting-the-perfect-image-quality/#resolution-quality) page in order to understand the various resolution settings in Varjo Base, please beware that the values from table 1), 2), 4) and 5) "running a Varjo native application with foveated rendering" and "running a Varjo native application in quad view mode (fixed foveation)" **are not applicable.** When using _Quad-Views-Foveated_'s implementation of quad views rendering, Varjo Base will "see" your application running in Stereo mode, and therefore use the resolution settings from table 3).


***


**THE INSTRUCTIONS BELOW ARE DIFFERENT FOR VARJO OPENXR AND STEAMVR - FOLLOW THE INSTRUCTIONS SPECIFIC TO YOUR USAGE**

- [With Varjo OpenXR](#if-you-use-varjo-openxr)
- [With SteamVR](#if-you-use-steamvr-openxr)

# If you use Varjo OpenXR...

- To make sure you are using the Varjo OpenXR runtime, open the _Varjo Base_ application on your PC, then in the 'System tab', under 'Compatibility' toggle 'OpenXR' to on.

  - While in that tab, ensure that eye tracking in 3rd party applications is enabled, under 'Privacy', toggle 'Allow eye tracking' to on.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/f1ddafe2-ac70-495b-8733-6b2d8d59d661)

- Ensure that your eye tracker is calibrated. In the 'Headset' tab, under 'Foveated Rendering', make sure to select a method for using calibration.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/86b86d4c-1646-4ab5-861b-39ae899db0bc)

# If you use SteamVR OpenXR...

- Follow the instructions to install [Varjo-EyeTracker-SteamVR](https://github.com/mbucchia/Varjo-EyeTracker-SteamVR/releases/latest).
