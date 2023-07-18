# Instructions for Vive Pro Eye

**In addition to [downloading and installing](../wiki/#download--installation) the _Quad-Views-Foveated_ program on your PC, you must complete all of the steps below in order to use eye tracking with your Vive Pro Eye!**

- Download and install the [_Vive Console for SteamVR_](https://store.steampowered.com/app/1635730/VIVE_Console_for_SteamVR/).

- Start up the [_SRanipal runtime_](https://developer.vive.com/resources/openxr/openxr-pcvr/tutorials/how-use-sr_runtime/). It can be found in the location where you installed the _Vive Console for SteamVR_ (for example `C:\Program Files (x86)\Steam\steamapps\common\VIVEDriver`) under the `App\SRanipal` subfolder and is called `sr_runtime.exe`.

- Ensure that SteamVR is set as your active OpenXR runtime. In the 'SteamVR Settings', ensure that 'Advanced Settings' is set to 'Show', then under the 'Developer' tab, click on 'Set SteamVR as OpenXR runtime'. The option may be greyed out/not visible if you are already using SteamVR as your OpenXR runtime.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/5cab4315-3764-491a-ae78-424cbbc5bd22)

- Ensure that the Vive OpenXR Facial Tracking API layer is enabled. In the 'SteamVR Settings', go to the 'OpenXR' tab, then click 'Manage OpenXR API Layers'. Find the 'Vive OpenXR Facial Tracking' entry, and make sure it is set to 'On'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/0d2c773d-8d74-4a8d-a730-aec49b2fdf4b)
  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/ea45b22b-f052-4c1c-a816-d75f5c99ae7d)

- Ensure that your eye tracker is calibrated.

  - First head to the 'SteamVR Settings', under 'Startup / Shutdown', click 'Choose Startup Overlay Apps', then make sure that 'Vive Pro Eye Calibration Dashboard' is set to 'On'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/e0335425-6876-4a63-a136-2c1a6f4b5d75)
  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/56cb6921-5896-476c-bbfc-b469decf2b83)

  - Open the SteamVR dashboard, click the 'Vive Pro Eye' menu, toggle 'Use Eye Tracking' on, then follow the instructions to perform the calibration.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/f0bda26c-aa12-4900-959a-9f378905149b)
