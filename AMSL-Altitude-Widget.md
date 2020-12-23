The AMSL Altitude Widget is a Text type of [[Base Telemetry Widget | Base-Telemetry-Widget]]. It shows the current above-mean-sea-level (AMSL) altitude, which is the altitude of the aircraft against the average sea level.

The states of the widget are the following:
|State|Image|
|---|---|
|**Disconnected**| <kbd>[[/Images/AMSLAltitude/disconnected.png\|AMSLAltitudeWidget\|height=45px]]</kbd>|
|**Metric Unit System**| <kbd>[[/Images/AMSLAltitude/metric.gif\|AMSLAltitudeWidget\|width=190px]]</kbd>|
|**Imperial Unit System**| <kbd>[[/Images/AMSLAltitude/imperial.gif\|AMSLAltitudeWidget\|width=190px]]</kbd>|



## Usage

If creating the AMSL altitude widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on, as a subview of the ViewController, that is passed in as an argument. Following this, add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:

[[Images/AMSLAltitude/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXBetaAMSLAltitudeWidget`.  From here you can create the constraints on the container view using the Telemetry Panel Widget's `widgetSizeHint` property.

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the [[Text Customizations | Base-Telemetry-Widget#Text-Customizations]] provided in the Base Telemetry Widget.


|State|Image|
|---|---|
|**Disconnected**| <kbd>[[/Images/AMSLAltitude/disconnected_custom.png\|AMSLAltitudeWidget\|height=45px]]</kbd>|
|**Metric Unit System**| <kbd>[[/Images/AMSLAltitude/metric_custom.gif\|AMSLAltitudeWidget\|width=190px]]</kbd>|
|**Imperial Unit System**| <kbd>[[/Images/AMSLAltitude/imperial_custom.gif\|AMSLAltitudeWidget\|width=190px]]</kbd>|


### Swift Example
```swift
amslAltitudeWidget.backgroundColor = UIColor.white
amslAltitudeWidget.labelTextColor = UIColor.black
amslAltitudeWidget.valueTextColor = UIColor.blue
amslAltitudeWidget.unitTextColor = UIColor.blue
```


### Objective-C Example
```objective-c
amslAltitudeWidget.backgroundColor = [UIColor whiteColor];
amslAltitudeWidget.labelTextColor = [UIColor blackColor];
amslAltitudeWidget.valueTextColor = [UIColor blueColor];
amslAltitudeWidget.unitTextColor = [UIColor blueColor];
```

## Hooks

The widget provides hooks for the users to add functionality based on the state changes in the widget.
The DUXBetaAMSLAltitudeWidget provides the following hooks:
1. `AMSLAltitudeModelState` - Provides hooks in events received by the widget from the widget model.
   * `public static func productConnected(_ isConnected: Bool) -> AMSLAltitudeModelState` - Event when the product is connected or disconnected.
   * `public static func altitudeStateUpdated(_ altitudeState: AltitudeState) -> AMSLAltitudeModelState` - Event when the AMSL altitude state is updated.
