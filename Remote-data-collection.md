The Unity 6 UXF package can collect data remotely by deploying an experiment in a web browser. Choose an HTTP endpoint or the optional Web AWS DynamoDB handler, then validate the browser build and server policy before collecting real participant data.

## Requirements

* [Change your build target](https://docs.unity3d.com/Manual/BuildSettings.html) to WebGL (allows your experiment to be built to a web browser compatible package).
* [AWS DynamoDB setup](https://github.com/immersivecognition/unity-experiment-framework/wiki/AWS-DynamoDB-setup) or [HTTP POST Setup](https://github.com/immersivecognition/unity-experiment-framework/wiki/HTTP-POST-setup)
* Build your application.
* Test with a local WebServer (e.g. [Servez](https://greggman.github.io/servez/) - point it to the build folder).
* Upload the build to a host (GitHub pages works and is free!). If you use the HTTP POST Data Handler, you might as well upload to your own server.

