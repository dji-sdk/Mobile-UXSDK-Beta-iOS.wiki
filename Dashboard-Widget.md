The dashboard widget is a compound widget that aggregates important physical state information about the aircraft
into a dashboard. It includes the [CompassWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/Compass-Widget),
[AltitudeWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/Altitude-Widget),
[HomeDistanceWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/Home-Distance-Widget),
[DistanceRCWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/RC-Distance-Widget),
[HorizontalVelocityWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/Horizontal-Velocity-Widget),
[VerticalVelocityWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/Vertical-Velocity-Widget),
and the [VPSWidget](https://github.com/dji-dev/Open-Source-UXSDK-iOS/wiki/VPS-Widget).

<img src="https://github.com/dji-dev/Open-Source-UXSDK-iOS/blob/feature/dashboard-widget-wiki/Dashboard%20Widget%20Images/Dashboard%20Widget.gif" alt="DashboardWidget" width="655" height="120"/>

## Usage

If creating the dashboard widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
![](https://github.com/dji-dev/Open-Source-UXSDK-iOS/blob/feature/vision-widget-wiki/VisionWidgetImages/storyboard_init.png)

Following this make sure to change the class of the child view controller to be `DUXOSDashboardWidget`.  From here you can create the constraints on the container view using the Dashboard Widget's `widgetSizeHint` property.

### Full list of properties
<details> 
<summary markdown="span">List of properties</summary>

* `locationManagerAccuracy` -  Type used to represent a location accuracy level in meters. The lower the value in meters, the more physically precise the location is. A negative accuracy value indicates an invalid location.
