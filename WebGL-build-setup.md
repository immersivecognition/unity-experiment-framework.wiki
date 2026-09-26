# WebGL build setup

UXF's WebGL support is optional. Core sessions, UI-free experiments and local data handlers are separate from the browser integrations. Select WebGL only when the chosen data handler and hosting setup support it.

## Editor setup

1. Install UXF through Package Manager using a release-tagged Git URL.
2. Import **UXF Examples** from the package's **Samples** tab if you want to run the browser examples.
3. Copy `WebGLTemplates/UXF WebGL 2020` from the imported sample into the consumer project's root `Assets/WebGLTemplates/` folder. Unity discovers custom templates only from that project path.
4. Open **UXF > Show setup wizard**, choose **Select Web Browser**, and confirm that the active target is WebGL.
5. The wizard selects `UXF WebGL 2020`. The build preprocessor warns if another template is active. Do not use the legacy `UXF WebGL 2019` template for the Unity 6 package line.
6. Choose a WebGL-compatible handler on every `Session`. `FileSaver` is not compatible with WebGL because browser builds cannot use the desktop local-file path API.

The `Download/Copy` handler lets a participant download or copy session data in the browser. `HTTPPost` sends data to an HTTP endpoint that you control. `WebAWSDynamoDB` uses the AWS JavaScript SDK in the browser and requires a matching template, an AWS Cognito identity pool and a DynamoDB policy with narrowly scoped write access. It cannot upload while running inside the Unity Editor; test it in a browser build.

## Hosting requirements

Serve generated files from HTTPS in production. Configure the server to return the correct `Content-Type` and decompression headers for the compression mode selected in **Project Settings > Player > WebGL**. If hosting on a static service, verify that `.wasm`, `.data`, `.framework.js` and loader files are served without HTML fallback pages. Test a clean browser profile and an offline/CDN failure path.

The supplied template includes the UXF browser bridge and uses Unity 6's `UTF8ToString` interop API. Do not copy the old `Pointer_stringify` bridge into a custom template. If you customise the template, preserve the `unityInstance` reference expected by `AWSJS.jslib` and the UXF file-browser plugin, or disable those integrations.

## Data and lifecycle limits

Browser tab close events are best-effort. `WebAWSDynamoDB.endSessionWhenTryCloseTab` can request `Session.End()` before unload, but a browser or network may terminate the page before the upload completes. Treat normal session completion as the reliable path and design the server for retries/idempotency. Do not put AWS secrets or participant identifiers in the template or source-controlled settings.

Before advertising a WebGL deployment, test the selected browser matrix for startup, keyboard/pointer input, settings loading, Unicode data, download/clipboard behavior, HTTP errors and upload completion. Editor compilation alone does not establish WebGL support.
