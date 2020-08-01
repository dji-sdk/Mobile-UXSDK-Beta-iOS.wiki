The DUXSystemStatusListWidget is a specialized subclass of DUXListPanelWidget which is provided to display a standard system status list showing aircraft state and allowing some settings to be adjusted.

In this release, it consists of 6 widgets:
 * [[Return-To-Home Altitude | Return-To-Home-Altitude-List-Item-Widget]]
 * [[Max Altitude|Max-Altitude-List-Item-Widget]]
 * [[Max Flight Distance | Max-Flight-Distance-List-Item-Widget]]
 * [[Flight Mode|Flight-Mode-List-Item-Widget]]
 * [[RC Stick Mode|RC-Stick-Mode-List-Item-Widget]]
 * [[SD Card Status| SD-Card-Status-List-Item-Widget]]

[[/Images/SystemStatusListWidget/SystemStatusListWidget.png|SystemStatusListWidget]]

This widget is a good example of how to create a self contained list using a [[SmartModel|SmartModel]].
The widget overrides the base [[ListPanelWidget|ListPanel-Widget]] and simply replaces the `init` methods to instantiate the custom SmartModel `DUXSystemStatusListSmarttModel` and install it using:
#### Swift
```swift
let _ = self.setupSmartModel(DUXSystemStatusListSmarttModel())
```
### Objective-C
```objective-c
[self setupSartModel:[DUXSystemStatusListSmarttModel new];
```

An override of `func defaultConfigure()` allows for creation and use of a default configuration object to set colors, and titlebar name which will be used with the list.

A full description of how to customize panel objects is found on the [[Panel Configuration|Panel-Widget-Configuration]] page.
