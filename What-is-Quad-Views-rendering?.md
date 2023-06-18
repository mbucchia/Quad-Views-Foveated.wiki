##### Table of Contents

1. [Overview](#overview)

# Overview

Quad Views rendering, sometimes referred to as "multi-projection", "dynamic projection" or "multi-viewport", is a rendering technique that an application may use to implement foveated rendering.

![image](https://github.com/mbucchia/Meta-Foveated/assets/69611560/b61a19ce-4765-4566-bedd-f10082e82966)

With the typical stereo rendering, the application will render each eye at full resolution for the entire screen (or whichever render scale the user chose). The result is the application rendering all parts of the viewable scene with the same quality, regardless of where the user is looking.

Increasing the resolution typically raises the image quality, but lowers the performance.
Reducing the resolution typically raises the performance, but lowers the image quality.

![image](https://github.com/mbucchia/Meta-Foveated/assets/69611560/2cfac2fd-fe90-4f15-b7fc-30c2cfbf056d)

With quad views rendering, the application may render the part of the viewable scene that is being directly looked at by the user at higher resolution (increasing quality in that area of the screen) while rendering the rest of the scene (that is in the peripheral view of the eye) at lower resolution (increasing performance by reducing the workload of the GPU).

![image](https://github.com/mbucchia/Meta-Foveated/assets/69611560/c68485ae-71df-423b-9df9-160d7bdfe51d)

References:
- [Foveated Rendering](https://developer.varjo.com/docs/native/foveated-rendering-api) [on Varjo headsets]
