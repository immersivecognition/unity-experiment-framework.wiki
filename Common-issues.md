## Bugs

If you find a bug or something you think is not supposed to happen please check the [Issues](https://github.com/immersivecognition/unity-experiment-framework/issues) page for info, if it isn't listed, create a new issue!

### My CSV files output with `;` as the delimiter and/or `,` as the decimal separator

This is due to the locale of your PC. PCs with European culture settings may output data in this way. As of UXF 2.3.6, this setting, accessed by configuring the File Saver Data Handler (enabled by default) will force CSV files to output with `,` as a separator and `.` as a decimal point.

![image](https://user-images.githubusercontent.com/23621596/153721260-2978dc98-f193-4ef9-b62d-3ad68d125239.png)

### NoSuchTrialException - There is no next trial

This error usually occurs in a few circumstances:

1. Perhaps you are trying to run the first trial before generating your blocks and trials. Make sure you have written a method which generates your blocks and trials, and then add it to the `On Session Start` event. It is important to note the items listed in these events run in order, so it is important to make sure that you are not trying to run a trial before they have been generated. You can reorder the items by dragging. See [this issue](https://github.com/immersivecognition/unity-experiment-framework/issues/34) for more info.
2. Perhaps you have some logic which tries to start the next trial immediately after ending one. This is problematic because when you are at the end of the trial list, there is no further trial to start. To avoid this, you can use `session.BeginNextTrialSafe()`, which only starts the next trial if one exists, otherwise does nothing.

### Values in [UXF_Rig] don't seem to stick

See [this issue](https://github.com/immersivecognition/unity-experiment-framework/issues/107). To fix, you must change some settings in Unity. The UXF Wizard can check and fix this for you (see General compatibility below).

### General compatibility

Open UXF Wizard and press `Fix` on any issues that appear.

![image](https://user-images.githubusercontent.com/23621596/155898272-8bb34c30-2ed4-4eb3-96f3-243c92509c96.png)
### API / Scripting compatibility

If you are having compiler errors on the current Unity 6 package line, first confirm that the project is using a supported Unity editor and that the selected build target has the required modules. UXF targets `.NET Standard 2.1`; its Windows file dialogs use Win32 P/Invoke and do not require the legacy `.NET Framework` / `NET_Unity_4_8` profile. Use Framework only when another project dependency requires it. Do not follow the old `.NET 3.5`, `.NET 2.0` or “Scripting Runtime Version” instructions from pre-Unity-6 projects. Capture the first compiler error and package/editor versions before changing settings.

UXF currently expects full domain and scene reload behavior between play sessions. Leave **Enter Play Mode Options** disabled (Unity's normal reload behavior), or enable it with both **Reload Domain** and **Reload Scene** selected. UXF now resets the known runtime static Session, SessionLogger, random-generator and trial-worker state at subsystem registration, but fast Enter Play Mode still needs PlayMode acceptance coverage because disabling scene reload can preserve component instances and other integration state.

### The Session component in `[UXF_Rig]` is disabled

The Session component must be enabled for play mode. Older UXF rig assets shipped it disabled because `Session` was marked `ExecuteInEditMode`; that prevented its runtime lifecycle (including `Session.instance`) from running after the rig was added to a scene. UXF 3 enables the component and runs Session lifecycle code only while the scene is playing. If an existing imported sample still shows it disabled, enable the component once and apply the prefab override, or remove and re-import the `UXF Examples` sample.

### The scene becomes dirty just by opening the rig

The rig no longer runs its fallback EventSystem or UI setup scripts in edit mode. Scene validation now avoids invoking data-handler events or writing UI text/visibility while assets are imported or inspected. Runtime setup still occurs in `Awake`/`Start`; an EventSystem is created only when the scene enters play mode and does not already contain one.

### Build rejected even though the scene has no UXF UI

The build preprocessor validates UXF `Session` components independently of `UIController` components. A UI-free or manually started session is still checked for local-file handlers and handler platform compatibility. Android File Saver builds must use `PersistentDataPath`, which is app-private storage and does not require Unity's legacy External (SDCard) permission. In batchmode failures are reported as `BuildFailedException` errors rather than waiting for an editor dialog. Disable the incompatible handler or adjust the platform-specific setting named in the error, then rebuild.

### Verifying the settings of your trials & blocks

You can use the UXF Session Debugger to verify that your trial, blocks and settings are being generated correctly. To access it, use click the UXF menu at the top, and select UXF Session Debugger. It only works after you have started the session.

![UXF Session Debugger](https://raw.githubusercontent.com/immersivecognition/unity-experiment-framework/master/media/uxf-session-debugger.JPG)

### WebGL unityFramework is not defined

You can try this suggestion: https://github.community/t/github-pages-referenceerror-unityframework/150646/2

(Enable Decompression Fallback in Project Settings → Player)
