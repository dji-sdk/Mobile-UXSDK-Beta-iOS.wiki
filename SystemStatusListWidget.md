The `DUXBetaSystemStatusListWidget` is a specialized subclass of `DUXBetaListPanelWidget` which is provided to display a standard system status list showing aircraft state and allowing some settings to be adjusted.

Since the Beta 4 release, it consists of 13 widgets:
 * [[Flight Mode | Flight-Mode-List-Item-Widget]]
 * [[EMMC Status | EMMC-Status-List-Item-Widget]]
 * [[Max Altitude | Max-Altitude-List-Item-Widget]]
 * [[Max Flight Distance | Max-Flight-Distance-List-Item-Widget]]
 * [[Novice Mode | Novice-Mode-List-Item-Widget]]
 * [[Overview | Overview-List-Item-Widget]]
 * [[RC Battery | RC-Battery-List-Item-Widget]]
 * [[RC Stick Mode | RC-Stick-Mode-List-Item-Widget]]
 * [[Return-To-Home Altitude | Return-To-Home-Altitude-List-Item-Widget]]
 * [[SD Card Status | SD-Card-Status-List-Item-Widget]]
 * [[SSD Status | SSD-Status-List-Item-Widget]]
 * [[Travel Mode | Travel-Mode-List-Item-Widget]]
 * [[Unit Mode | Unit-Mode-List-Item-Widget]]

[[/Images/SystemStatusListWidget/SystemStatusListWidget.png|SystemStatusListWidget]]

This widget is a good example of how to create a self contained list using a [[SmartModel|SmartModel]].
The widget overrides the base [[ListPanelWidget|ListPanel-Widget]] and simply replaces the `init` methods to instantiate the custom `SmartModel` `DUXBetaSystemStatusListSmarttModel` and install it using:

#### Swift
```swift
let _ = self.setupSmartModel(DUXBetaSystemStatusListSmarttModel())
```
### Objective-C
```objective-c
[self setupSartModel:[DUXBetaSystemStatusListSmarttModel new];
```

An overridde of `func defaultConfigure()` allows for creation and use of a default configuration object to set colors, and title bar name which will be used with the list.

A full description of how to customize panel objects is found on the [[Panel Configuration|Panel-Widget-Configuration]] page.
