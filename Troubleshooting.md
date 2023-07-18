# Instructions for troubleshooting issues

**Location of the log file:** `%LocalAppData%\Quad-Views-Foveated\Quad-Views-Foveated.log`

## No log file or stale log file

- Make sure to install/update the [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

- Make sure to meet **[all the prerequisites](#prerequisites) listed earlier in this document**.

- Download [OpenXR Explorer](https://github.com/maluoi/openxr-explorer/releases) to confirm that the API layer is loading correctly:

  ![image](https://github.com/mbucchia/Quad-Views-Foveated/assets/69611560/1451e112-acf8-42af-b1d6-f2dd853eb4f8)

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
