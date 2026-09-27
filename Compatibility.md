## Current Unity 6 line

The development baseline is Unity **6000.3.25f1**. The package manifest requires Unity 6000.3 or newer for this release line. Supported platform and backend combinations are only those with current build or device evidence; WebGL, Android/VR, native dialogs and cloud handlers require their own validation.

Install the package through Unity Package Manager with a tagged Git URL:

```text
https://github.com/immersivecognition/unity-experiment-framework.git?path=Packages/com.immersivecognition.uxf#<release-tag>
```

The legacy `.unitypackage` remains a separate migration path while existing users move to UPM. Use a release tag for reproducible projects. Read the package README and agent guide after installation.

The UXF runtime code is render-pipeline-agnostic and the package does not depend on URP. The examples use Universal Render Pipeline (URP) 17.3; install it in the consumer project before importing those samples. Standard and fire-particle sample materials have been converted to URP shaders. Procedural skyboxes retain Unity's built-in skybox shader, which URP supports. `ExampleGlow` remains on Built-in Unlit/Color and needs visual validation; if it appears pink, change it to **Universal Render Pipeline/Unlit**. In **Project Settings > Quality**, assign the URP Asset to each quality level you use. A quality-level assignment overrides **Project Settings > Graphics > Default Render Pipeline**, which is used only when that quality level has no override. HDRP sample visuals are not supported or validated in UXF 3.0. The development project currently uses the legacy Input Manager, but the package also supports projects set to **Input System Package** or **Both**. UXF mouse/key components use the new backend when enabled. At runtime an active `[UXF_Rig]` replaces `StandaloneInputModule` on its own or scene-owned EventSystem with `InputSystemUIInputModule`. This does not edit the scene asset. Without a UXF rig, configure your own EventSystem with the appropriate module. Experiment scripts that call `UnityEngine.Input` directly must be migrated separately. Re-import Package Manager samples after updating UXF so imported script copies are refreshed.

The package targets Unity's `.NET Standard 2.1` API profile and declares UGUI, Input System and the built-in UnityWebRequest module as package dependencies. URP 17.3 is an optional project dependency for sample visuals. Windows file/save dialogs call the OS common-dialog APIs through P/Invoke; folder selection uses the Windows Common Item Dialog (`IFileOpenDialog` with `FOS_PICKFOLDERS`) through Shell COM. The legacy `System.Windows.Forms` and `Ookii.Dialogs` assemblies are no longer shipped. Another project dependency may still impose its own profile requirement.

Data output is handler-dependent. Before selecting a handler, check its platform constraints and whether completion/failure reporting is supported by the release you are using. Do not infer iOS, Linux, WebXR, IL2CPP or a specific VR device from the historical claims below.

Build checks inspect every UXF `Session`, including manually started sessions without a `UIController`. Unsupported local-file handlers and platform-incompatible handlers fail the build; batchmode reports the failure without showing an editor dialog.

For Android, configure `FileSaver` to use `PersistentDataPath`. This is app-private storage; UXF does not enable or require Unity's legacy External (SDCard) permission. Validate custom storage providers separately on the target device.

## UXF 1.X (Legacy)

UXF versions below 2.0 are retained for historical reference and are not part of the current Unity 6 package line. Use the release documentation for the version you actually install.

UXF has a suite of EditMode tests and is adding PlayMode/platform coverage. A green editor test run does not certify browser, device, native-plugin or cloud behavior.

If you are contributing to UXF, run the tests with the [Unity Test Runner](https://docs.unity3d.com/6000.3/Documentation/Manual/testing.html) and use the repository CI workflow where licensed Unity credentials are available.

If you are brand new to Unity, UXF will make more sense after completing a basic Unity tutorial. The historical [videos](https://github.com/immersivecognition/unity-experiment-framework/wiki/Videos) and [VR tutorial](http://immersivecognition.com/uxf-tutorial/) remain useful background but may reference older editor workflows.
