## How to Install

Install UX SDK Beta using Cocoapods.

To try out UX SDK Beta, include the following in your Podfile:

```ruby
target 'TargetName' do
  use_frameworks!
  pod 'DJI-UXSDK-iOS-Beta', '~> 0.3.0'
end
```

## Using UX SDK Beta with prior UX SDK versions

UX SDK Beta supports mixing and matching of UX SDK APIs. To install both frameworks, include the following in your Profile:

```ruby
target 'TargetName' do
  use_frameworks!
  pod 'DJI-UXSDK-iOS-Beta', '~> 0.3.0'
  pod 'DJI-SDK-iOS', '~> 4.13'
  pod 'DJI-UXSDK-iOS', '~> 4.13'
  pod 'DJIWidget', '~> 1.6.3'
  pod 'iOS-Color-Picker'
end
```

## Integrating Into An App
To integrate the UX SDK Beta into your application, you will normally use [[Cocoapods|https://cocoapods.org]] to process a Podfile and create a workspace with the needed pods and your source project.

The basic outline for creating and integrating the UX SDK Beta into your app is:

1. Create your application project in Xcode
2. Include a Podfile as described above, or add the appropriate pods to a podfile you are already using.
3. Open Terminal and navigate to the folder holding the .xcodeproj file for your application.
4. Use the commandline pod tool to install the pods:
```Ruby
pod install
```
5. You are now ready to start importing the UX SDK Beta and using the classes from the beta.

The [[Sample Code application|https://github.com/dji-sdk/Mobile-UXSDK-Beta-iOS/tree/master/UXSDKBetaSample]] supplied on GitHub can be a good starting point for discovering how the DJI-SDK-iOS and UX SDK Beta can be used together.

## Further Information and Support

For further information, please see the full [[SDK integration documentation|https://developer.dji.com/mobile-sdk/documentation/application-development-workflow/workflow-integrate.html]].

## Support

You can get support from DJI with the following methods:

* Post questions, keep up to date on DJI developer news and contribute to the community by visiting the [[DJI's Developer Forum |https://forum.dji.com/forum-139-1.html?from=developer]]
* Via email: ```dev@dji.com```
