Many applications that control DJI products using the DJI Mobile SDK share similar core functionalities. They will typically:
* Show a live view of the camera feed.
* Show product state (aircraft telemetry, battery level, signal strength, etc.).
* Allow the user to review and change product settings.
* Have basic functionalities such as automatic take off, land, go home.
To make an application, a developer typically has to provide this set of core functionalities before adding some unique ones.

The DJI UX SDK provides UI elements that have these core functionalities, and hence can be used to speed up development time. Developers can pick and choose which parts of the UX SDK they want to include, exclude and customize.

With the UX SDK 5 Beta version we are introducing an easy way to customize all the UI elements, as well as extend the base classes to build your own custom widgets. You can see the [[UX SDK 5.0 Overview | UX-SDK-5.0-Overview]] to understand the basic concepts used to build the UX SDK.

Since Beta 4, we have split UXDK into multiple modules so a developer can pick and choose only the features that they need. For more information on how to include the modules, see the [[installation|Installation]] guide wiki. The [[modules|UX-SDK-Modules]] wiki contains information on what each module provides.

As always, the DJI Dev Team is committed to improving your developer experience. Please follow our guidelines on the [CODE_OF_CONDUCT.md](https://github.com/dji-sdk/Mobile-UXSDK-Beta-iOS/blob/master/CODE_OF_CONDUCT.md) and the [CONTRIBUTING.md](https://github.com/dji-sdk/Mobile-UXSDK-Beta-iOS/blob/master/CONTRIBUTING.md) files for filling out any bugs or feature requests, or contributing to the code base. If you have any other questions, please send an email to dev@dji.com. We recommend frequently checking this repository for changes and new releases.
