The compass widget aggregates the attitude and location data received from the aircraft into one widget.
This includes the following - 
* Position of the aircraft relative to the pilot
* Distance of the aircraft from the pilot
* Heading of the aircraft relative to the pilot
* True north relative to the pilot and the aircraft
* The aircraft's last recorded home location
* Attitude (roll, pitch and yaw) of the aircraft
* Yaw of the gimbal

[[Images/DashboardWidgetImages/CompassWidget.gif]]

## Usage

If creating the compass widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
[[Images/VisionWidgetImages/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXCompassWidget`.  From here you can create the constraints on the container view using the Compass Widget's `widgetSizeHint` property.

# Customizations
The compass widget supports customization of its notch, aircraft, vision cone, north, and home image icons. Additional customizations include changing the compass background, horizon, border and stroke colors. An example of a customized compass widget could look something like this:

To get this effect we would use the following code:

### Swift
```swift
compassWidget.notchImage = UIImage(named: "customNotchImage")!
compassWidget.aircraftImage = UIImage(named: "customAircraftImage")!
compassWidget.visionConeImage = UIImage(named: "customVisionConeImage")!
compassWidget.northIconImage = UIImage(named: "customNorthIconImage")!
compassWidget.homeIconImage = UIImage(named: "customHomeIconImage")!

compassWidget.compassBackgroundColor = UIColor.purple
compassWidget.horizonColor = UIColor.orange
compassWidget.borderColor = UIColor.blue
compassWidget.strokeColor = UIColor.green
```

###  Objective C
```objective-c
compassWidget.notchImage = [UIImage imageNamed:@"customNotchImage"];
compassWidget.aircraftImage = [UIImage imageNamed:@"customAircraftImage"];
compassWidget.visionConeImage = [UIImage imageNamed:@"customVisionConeImage"];
compassWidget.northIconImage = [UIImage imageNamed:@"customNorthIconImage"];
compassWidget.homeIconImage = [UIImage imageNamed:@"customHomeIconImage"];


compassWidget.compassBackgroundColor = [UIColor purpleColor];
compassWidget.horizonColor = [UIColor orangeColor];
compassWidget.borderColor = [UIColor blueColor];
compassWidget.strokeColor = [UIColor greenColor];
```

### Full list of properties
<details> 
<summary markdown="span">List of the customizable properties</summary>

* `compassBackgroundColor` - Current background color of the compass.
* `horizonColor` - Current horizon color of the compass.
* `borderColor` - Current border color of the compass.
* `strokeColor` - Current stroke color of the compass.
* `designSize` - Suggested design size of the widget, defaults to {87, 87}.
* `innerPadding` - Inner padding size, defaults to 6.
* `maskPaddingSize` - Mask padding size, defaults to 15.
* `notchSize` - Size of notch, defaults to {8, 6}.
* `notchImage` - Current image of notch.
* `aircraftSize` - Size of aircraft icon, defaults to {15, 20}.
* `aircraftImage` - Current image of aircraft icon.
* `visionConeSize` - Size of vision cone icon, defaults to {35, 50}.
* `visionConeImage` - Current image of vision cone icon.
* `northIconSize` - Size of north icon, defaults to {10, 10}.
* `northIconImage` - Current image of north icon.
* `homeIconSize` - Size of home icon, defaults to {15, 15}.
* `homeIconImage` - Current image of home icon.