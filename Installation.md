## How to Install

Install UX SDK Beta using Cocoapods. For Xcode 11 users, we plan to add Swift Package Manager support later this year. UX SDK Beta supports iOS 11 and above.

To try out UX SDK Beta, include the following in your Podfile:

```ruby
target 'TargetName' do
  use_frameworks!
  pod 'DJI-UXSDK-iOS-Beta', '~> 0.1.0'
end
```

## Using UX SDK Beta with prior UX SDK versions

UX SDK Beta supports mixing and matching of UX SDK APIs. To install both frameworks, include the following in your Profile:

```ruby
target 'TargetName' do
  use_frameworks!
  pod 'DJI-UXSDK-iOS-Beta', '~> 0.1.0'
  pod 'DJI-SDK-iOS', '~> 4.10'
  pod 'DJI-UXSDK-iOS', '~> 4.10'
  pod 'DJIWidget', '~> 1.5'
end
```