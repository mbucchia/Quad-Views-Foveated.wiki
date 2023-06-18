##### Table of Contents

1. [Overview](#overview)
1. [Differences](#differences)
1. [Application support](#application-support)
1. [This project](#this-project)
1. [References](#references)

# Overview

Quad Views rendering, sometimes referred to as "multi-projection", "dynamic projection" or "multi-viewport", is a rendering technique that an application may use to implement foveated rendering.

![image](https://github.com/mbucchia/Meta-Foveated/assets/69611560/b61a19ce-4765-4566-bedd-f10082e82966)

With the typical stereo rendering, the application will render each eye at full resolution for the entire screen (or whichever render scale the user chose). The result is the application rendering all parts of the viewable scene with the same quality, regardless of where the user is looking.

Increasing the resolution typically raises the image quality, but lowers the performance.
Reducing the resolution typically raises the performance, but lowers the image quality.

![image](https://github.com/mbucchia/Meta-Foveated/assets/69611560/2cfac2fd-fe90-4f15-b7fc-30c2cfbf056d)

With quad views rendering, the application may render the part of the viewable scene that is being directly looked at by the user at higher resolution (increasing quality in that area of the screen) while rendering the rest of the scene (that is in the peripheral view of the eye) at lower resolution (increasing performance by reducing the workload of the GPU).

This totals 4 views instead of the typical 2 views, hence the name "quad views".

![image](https://github.com/mbucchia/Meta-Foveated/assets/69611560/c68485ae-71df-423b-9df9-160d7bdfe51d)

# Differences

Quad views rendering is not the only technology that can be used to implement foveated rendering. Other techniques can be be used, with different pros and cons:

- [Multi-Res Shading (MRS)](https://developer.nvidia.com/vrworks/graphics/multiresshading)

- [Variable Rate Shading (VRS)](https://developer.nvidia.com/blog/vrs-wrapper/)

- Radial Density Masking: this technique was presented by Alex Vlachos in his [GDC presentation](https://www.gdcvault.com/play/1023134/Advanced-VR-Rendering) (starting at slide 22).

# Application support

An application needs to be developed specifically for quad views rendering: it is not a style of programming that your platform (eg: Oculus) can simply "force" into any application.

The most "raw" form of quad views foveated rendering can in theory be achieved with any OpenVR or OpenXR application. The developer of the application can do all the work themselves:

1. Retrieve the current views (full FOV camera projections for each eye) based on the current headset tracking data;
1. Render the outer views using the projections obtained in 1);
1. Retrieve the eye gaze (eye tracking data) information;
1. Compute the partial FOV camera projections for the inner views using the full FOV projections from 1) and the eye gaze data from 3);
1. Render the inner views using the projections obtained in 4);
1. Submit all 4 views to the platform.

There has been several challenges in the past with the steps above.

The main challenge has been retrieving the eye tracking data (step 3) has not been been possible universally across all devices. It typically involved using the software interface (SDK) specific to the headset being targeted by the application.

Another challenge is the ease of integrating the 2 additional views (step 4 and 6).

# This project

# References

- [Foveated Rendering](https://developer.varjo.com/docs/native/foveated-rendering-api) [on Varjo headsets]
