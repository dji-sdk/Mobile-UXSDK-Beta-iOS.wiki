The TopBarWidget is a specialized subclass of [[Bar Panel Widget|BarPanelWidget]] configured to work in an horizontal orientation. It is provided to display the standard list of status bar widgets. The top bar panel widget provides an option to organize its child widgets into left side widgets and right side widgets.

The top bar panel widget contains:

#### Left Side Widgets
* [[System Status Widget| System-Status-Widget]]

#### Right Side Widgets
 * [[Flight Mode Widget| Flight-Mode-Widget]]
 * [[Simulator Indicator Widget| Simulator-Indicator-Widget]]
 * [[AirSense Widget| AirSense-Widget]]
 * [[GPS Signal Widget| GPS-Signal-Widget]]
 * [[Vision Widget| Vision-Widget]]
 * [[Remote Controller Signal Widget | Remote-Controller-Signal-Widget]]
 * [[Video Signal Widget | Video-Signal-Widget]]
 * [[Battery Widget | Battery-Widget]]
 * [[Connection Widget | Connection-Widget]]


The top bar panel is seen as below:

**Disconnected State**

<kbd>[[/Images/TopBarWidget/TopBarDisconnected.png\|width=2000px]]</kbd>

**Connected State**

<kbd>[[/Images/TopBarWidget/TopBarConnected.png\|width=2000px]]</kbd>


## Usage

This is a good example of how you can create a self contained bar panel widget. The widget adds its own widget list in the subclass implementation of `viewDidLoad`. The next step is to specify the configuration of the widget in `defaultConfigurationSetup` as follows:

#### Swift
```swift
public override func defaultConfigurationSetup() {
    let config = DUXBetaPanelWidgetConfiguration(type:.bar, variant:.horizontal)
    let _ = configure(config)
}
```

#### Objective-C
```Objective-C
- (void)defaultConfigurationSetup {
    DUXBetaPanelWidgetConfiguration *configuration = [[DUXBetaPanelWidgetConfiguration alloc] initWithType:DUXBetaPanelTypeBar variant:DUXBetaPanelVariantHorizontal];
    [self configure:configuration];
}
```

In order to instantiate and use this widget, do the following:

#### Swift
```swift
let topBarWidget = DUXBetaTopBarWidget()
topBarWidget.install(in: self)
```

#### Objective-C
```Objective-C
DUXBetaTopBarWidget *topBarWidget = [[DUXBetaTopBarWidget alloc] init];
[topBarWidget installInViewController:self];
```


## Customizations
The widget supports all the customizations that its parent [[Bar Panel Widget|BarPanelWidget]] supports. Individual elements of the panel can also be customized using the properties exposed by the top bar panel.

### APIs
<details>
<summary markdown="span">List of the customization APIs</summary>

* `let systemStatusWidget: DUXBetaSystemStatusWidget` - Instance of [[System Status Widget | System-Status-Widget]].
* `let flightModeWidget: DUXBetaFlightModeWidget` - Instance of [[Flight Mode Widget| Flight-Mode-Widget]].
* `let simulatorIndicatorWidget: DUXBetaSimulatorIndicatorWidget` - Instance of [[Simulator Indicator Widget| Simulator-Indicator-Widget]].
* `let airSenseWidget: DUXBetaAirSenseWidget` - Instance of [[AirSense Widget| AirSense-Widget]].
* `let gpsSignalWidget: DUXBetaGPSSignalWidget` - Instance of [[GPS Signal Widget| GPS-Signal-Widget]].
* `let visionWidget: DUXBetaVisionWidget` - Instance of [[Vision Widget| Vision-Widget]].
* `let remoteControllerSignalWidget: DUXBetaRemoteControllerSignalWidget` - Instance of [[Remote Controller Signal Widget | Remote-Controller-Signal-Widget]].
* `let videoSignalWidget: DUXBetaVideoSignalWidget` - Instance of [[Video Signal Widget | Video-Signal-Widget]].
* `let batteryWidget: DUXBetaBatteryWidget` - Instance of [[Battery Widget | Battery-Widget]].
* `let connectionWidget: DUXBetaConnectionWidget` - Instance of [[Connection Widget | Connection-Widget]].
</details>
