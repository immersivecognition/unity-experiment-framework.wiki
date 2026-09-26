UXF has a suite of Unit test to ensure bugs are not introduced when changes are made.

If you are contributing to UXF you can run them with the [Unity Test Runner](https://docs.unity3d.com/6000.3/Documentation/Manual/testing.html). The repository's CI package workflow has licensed EditMode and PlayMode jobs for both the development project and a clean UPM consumer; enable them with `UNITY_CI_ENABLED=true` and Unity license secrets, or use workflow dispatch. Package archive validation runs on pull requests and pushes without Unity credentials.

