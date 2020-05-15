The horizontal velocity widget shows the horizontal velocity of the aircraft. This uses the unit set in the global preferences and defaults to meters per second.

[[Images/DashboardWidgetImages/HorizontalVelocityWidget.gif]]

## Usage

If creating the horizontal velocity widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
[[Images/VisionWidgetImages/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXBetaHorizontalVelocityWidget`.  From here you can create the constraints on the container view using the Horizontal Velocity Widget's `widgetSizeHint` property.

# Customizations
The horizontal velocity widget supports customization of its light and dark font colors.

To get this effect we would use the following code:

### Swift
```swift
horizontalVelocityWidget.lightFontColor = UIColor.green
horizontalVelocityWidget.darkFontColor = UIColor.blue
```

###  Objective C
```objective-c
horizontalVelocityWidget.lightFontColor = [UIColor greenColor];
horizontalVelocityWidget.darkFontColor = [UIColor blueColor];
```

### Full list of properties
<details>
<summary markdown="span">List of the customizable properties</summary>

* `lightFontColor` - Font color for the horizontal velocity value, defaults to white.
* `darkFontColor` - Font color for the horizontal velocity unit and name, defaults to gray.
