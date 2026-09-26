UXF is available as a Unity package, which can be imported into any Unity project.

If you are brand new to Unity - UXF won't make much sense. Try completing at least the [Roll-a-ball tutorial](https://unity3d.com/learn/tutorials/s/roll-ball-tutorial) first.

There are some [Videos](https://github.com/immersivecognition/unity-experiment-framework/wiki/Videos) available as well as a [VR Tutorial](http://immersivecognition.com/uxf-tutorial/) that you can check out.

# Get started with an example

0. Read over this Wiki and the [paper](https://doi.org/10.3758/s13428-019-01242-0) to understand UXF

1. In Unity Package Manager choose **+ > Add package from git URL** and enter a tagged release:

   ```text
   https://github.com/immersivecognition/unity-experiment-framework.git?path=Packages/com.immersivecognition.uxf#<release-tag>
   ```

   The legacy [`.unitypackage` release](https://github.com/immersivecognition/unity-experiment-framework/releases/latest) can still be imported by dragging it into a project, but do not install both forms at once.

2. The UXF Setup Wizard will launch (or via the top menu: UXF > UXF Wizard). Review its platform and API compatibility checks; do not apply settings for a different active build target.

3. In Package Manager open the package's **Samples** tab and import **UXF Examples**, then open an example scene from the imported `Assets/Samples/` folder.

   The automatic, CSV and multi-scene examples also need the sample `StreamingAssets` files copied into the consumer project's root `Assets/StreamingAssets` folder. Merge with an existing folder so user files are preserved.

   For WebGL, copy `WebGLTemplates/UXF WebGL 2020` from the imported sample into the project's root `Assets/WebGLTemplates/` folder before selecting that template in WebGL Player Settings.

4. Press play, and use the UI to enter any details.

5. Press start to begin the session.

For package contributors, clone the repository and open its root Unity project. The package is embedded at `Packages/com.immersivecognition.uxf`, so the same source is visible under Package Manager's **In Project** view. Edit that package directory, import samples into `Assets/Samples/`, and use `ci/consumer` to check a clean local installation. See the [package development workflow](../maintenance/Package-development-workflow.md).


## Quick-start integration

Keep the package and experiment code separate. Add a `Session` component to an experiment scene, create blocks and trials from your own controller, then connect lifecycle events in the Session inspector or from code. Choose a data handler that matches the target platform:

* Desktop and Android/VR: `FileSaver` with a fixed path or `PersistentDataPath`.
* Browser downloads: `Download/Copy`.
* Browser server upload: `HTTPPost` or the opt-in `WebAWSDynamoDB` integration.

Start with the UI-free recipe in the installed package's `AGENT-RECIPES.md`, then import **UXF Examples** from Package Manager for complete scenes. The [Events](Events) and [Data-collection](Data-collection) pages describe call order and output contracts. Platform-specific browser setup is in [WebGL-build-setup](WebGL-build-setup); native/device support still requires the validation listed in [Compatibility](Compatibility).
