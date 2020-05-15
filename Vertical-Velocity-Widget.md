The vertical velocity widget shows the vertical velocity of the aircraft. This uses the unit set in the global preferences and defaults to meters per second.

[[Images/DashboardWidgetImages/VerticalVelocityWidget.gif]]

## Usage

If creating the vertical velocity widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
[[Images/VisionWidgetImages/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXBetaVerticalVelocityWidget`.  From here you can create the constraints on the container view using the Vertical Velocity Widget's `widgetSizeHint` property.

# Customizations
The vertical velocity widget supports customization of its light and dark font colors and its 'up' and 'down' image icons.

To get this effect we would use the following code:

### Swift
```swift
verticalVelocityWidget.lightFontColor = UIColor.green
verticalVelocityWidget.darkFontColor = UIColor.blue
verticalVelocityWidget.upImage = UIImage(named: "customImage")!
verticalVelocityWidget.downImage = UIImage(named: "customImage")!
```

###  Objective C
```objective-c
verticalVelocityWidget.lightFontColor = [UIColor greenColor];
verticalVelocityWidget.darkFontColor = [UIColor blueColor];
verticalVelocityWidget.upImage = [UIImage imageNamed:@"customImage"];
verticalVelocityWidget.downImage = [UIImage imageNamed:@"customImage"];
```

### Full list of properties
<details>
<summary markdown="span">List of the customizable properties</summary>

* `lightFontColor` - Font color for the altitude value, defaults to white.
* `darkFontColor` - Font color for the altitude unit and name, defaults to gray.
* `upImage` - Current image for the up arrow.
* `downImage` - Current image for the down arrow.
