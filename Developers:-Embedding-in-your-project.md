Quad-Views-Foveated ships a lightweight embeddable version of the API layer that can be shipped with your game and activated as an [explicit OpenXR API layer](https://registry.khronos.org/OpenXR/specs/1.1/loader.html#implicit-vs-explicit-api-layers).

The embedded version of the API layer:
- Does not require any entry in the Windows registry.
- Does not use the User Interface tool - instead settings can be managed by the game developer and placed in a `settings-quadviews.cfg` file next to the DLL.
- Does not include any unsafe features such as Turbo Mode.

It is a solid way to guarantee that your game will use Quad Views no matter what the user configuration is, or which OpenXR runtime they selected.

You may build the API layer yourself using the `ReleaseEmbed` configuration in the Visual Solution project, or use the pre-build binary available in the assets on the [Releases page](https://github.com/mbucchia/Quad-Views-Foveated/releases/latest) (look for the file `OpenXR-Quad-Views-Foveated-Embed-x.y.z.zip`).

# Example integration with a custom engine

Copy the DLL and JSON files for your architecture (the `-32` files are for 32-bit applications) into a folder shipped with your application, along with `LICENSE` and `THIRD_PARTY` (to comply with licensing requirements). Before making any OpenXR call, set the `XR_API_LAYER_PATH` environment variable (local to your process) to that folder, for example with `SetEnvironmentVariable()`. Then add `XR_APILAYER_MBUCCHIA_quad_views_foveated` to `enabledApiLayerNames` when calling `xrCreateInstance()`.

# Example integration with Unreal Engine

Coming Soon

# Example integration with Unity

Coming Soon
