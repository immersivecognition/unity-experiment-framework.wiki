## Examples

After installing UXF through Package Manager, open the package's **Samples** tab and import **UXF Examples**. Unity copies the examples into your project under `Assets/Samples/`; the exact versioned parent folder is chosen by Package Manager. Do not edit the package's `Samples~` source in the package cache.

Each example contains a scene which explains how it works.

The examples use Universal Render Pipeline (URP) 17.3; UXF runtime code remains render-pipeline-agnostic. In an existing Built-in project, install Universal RP 17.3.0 from **Window > Package Manager > Unity Registry**, then create a `Settings` folder under `Assets` and choose **Assets > Create > Rendering > URP Asset (with Universal Renderer)**. Assign that asset to each quality level you use in **Project Settings > Quality**. Quality-level assignments override **Project Settings > Graphics > Default Render Pipeline**; the Graphics default is used when a level has no override.

The sample's Standard and fire-particle materials have been converted to URP shaders. Its procedural skyboxes still use Unity's built-in skybox shader, which URP supports. `ExampleGlow` still uses the built-in Unlit/Color shader and needs a visual check; if it appears pink, change it to **Universal Render Pipeline/Unlit**. Re-import **UXF Examples** after updating the package to refresh an older imported copy, preserving any local edits first. HDRP sample visuals are not supported or validated in 3.0. [Unity's skybox compatibility table](https://docs.unity3d.com/es/2021.1/Manual/skybox-shaders.html) confirms procedural skyboxes work in URP.

The automatic, CSV and multi-scene examples read settings or specifications from `StreamingAssets`. In a clean consumer, copy the sample's `StreamingAssets` folder into the project root at `Assets/StreamingAssets` before opening those scenes. Merge with an existing folder so user files are preserved.

For a WebGL build, copy `WebGLTemplates/UXF WebGL 2020` from the imported sample into the project root at `Assets/WebGLTemplates/`, then select it in WebGL Player Settings. Unity does not discover custom templates directly from `Assets/Samples/`.


## Full tutorial

There is a full VR experiment tutorial available [here](https://github.com/immersivecognition/uxf-tutorial). It is slightly out of date, if there are problems, please [create an issue](https://github.com/immersivecognition/unity-experiment-framework/issues).
