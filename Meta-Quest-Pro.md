**In addition to [downloading and installing](../wiki/#download--installation) the _Quad-Views-Foveated_ program on your PC, you must complete all of the steps below in order to use eye tracking with your Meta Quest Pro!**

**THE INSTRUCTIONS BELOW ARE DIFFERENT FOR OCULUS LINK, VIRTUAL DESKTOP and STEAM LINK - FOLLOW THE INSTRUCTIONS SPECIFIC TO YOUR USAGE**

- [With Link Cable or Air Link](#if-you-use-link-cable-or-air-link)
- [With Virtual Desktop](#if-you-use-virtual-desktop)
- [With Steam Link](#if-you-use-steam-link)

# If you use Link Cable or Air Link...

## On the PC

- You must use the Oculus OpenXR support. To make sure you are using the Oculus OpenXR runtime, open the _Oculus_ application on your PC, then under 'Settings' -> 'General' click 'Set Oculus as active'. The option may be greyed out/not visible if you are already using the Oculus OpenXR runtime.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/f2b704c8-7915-413b-9398-1fa8f88faa8d)

- Meta chose to not expose the eye tracking features of the Quest Pro to end users at this time. As a result:
  - **You must create a [developer account](https://developer.oculus.com/sign-up/)**.
  - Open the _Oculus_ application on your PC, then under 'Settings' -> 'Beta' make sure both 'Developer Runtime Features' and 'Eye tracking over Oculus Link' are toggled on.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/173a70f9-e511-43a6-86d9-7ba0a101771a)

## On the phone

- Open the _Meta Quest_ app on your phone, then under 'Headset Settings' -> 'Developer Mode' make sure to 'Developer Mode' is toggled on.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/f694691f-456c-418f-a722-377d8f6fb4a2)

## On the headset

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/7f58cd36-b8fe-4490-ac0f-a1aa7a142709)

# If you use Virtual Desktop...

**YOU MUST USE VIRTUAL DESKTOP 1.29.0 OR HIGHER**

- If you are NOT using [VirtualDesktopXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki), you must follow the instructions to install [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki).

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/7f58cd36-b8fe-4490-ac0f-a1aa7a142709)

- Open the _Virtual Desktop_ app and navigate to the 'Streaming' settings. Enable 'Forward face/eye tracking to PC'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/24df3029-dfd9-4ac1-a4cd-899aa2bcfd02)

# If you use Steam Link

## On the headset

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/7f58cd36-b8fe-4490-ac0f-a1aa7a142709)

## On the PC

- You must follow the instructions to install [OpenXR-Eye-Trackers](https://github.com/mbucchia/OpenXR-Eye-Trackers/wiki).

- Open the SteamVR settings, make sure that 'Advanced Settings' is set to 'Show', then under 'Steam Link', turn on 'Enable OSC' and 'Share eye tracking data to other apps on this PC via OSC'. Then under 'OSC Output Port', select '9015 (Custom: VRCFT, ETC.)'.

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/09532ae7-c29f-4bce-a5d6-c10a16201bb1)
