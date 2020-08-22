UXF is available as a Unity package, which can be imported into any Unity project.

If you are brand new to Unity - UXF won't make much sense. Try completing at least the [Roll-a-ball tutorial](https://unity3d.com/learn/tutorials/s/roll-ball-tutorial) first.

# Get started with an example

0. Read over this Wiki and the [paper](https://doi.org/10.3758/s13428-019-01242-0) to understand UXF

1. Import the latest ```UXF.unitypackage``` [release](https://github.com/immersivecognition/unity-experiment-framework/releases/latest) to your existing Unity project by dragging the file into your Unity project.

2. The UXF Setup Wizard will launch (or via the top menu: UXF > UXF Wizard) - Use it to fix .NET compatibility issues. 

3. Open an example scene.

4. Press play, and use the UI to create a new participant list in an appropriate directory.

5. Press start to begin the session.


# Integration

The main thing you need to do to begin to integrate UXF into your project is to add the ```[UXF_Rig]``` prefab to your scene. Then you can begin integrating UXF into your code.

The diagram below shows how a user would typically integrate UXF into their experiment. Get started by reading some of the articles in the sidebar.

[[/images/diagrams/architecture_drawio.png|Integration of the UXF framework]]