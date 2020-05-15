The VPS widget shows the status of the vision positioning system as well as the height of the aircraft as received from the vision positioning system if available. This uses the unit set in the global preferences and defaults to meters.

The icon shows if the vision positioning system is enabled or disabled and the value text shows the height if available.

[[Images/DashboardWidgetImages/VPSWidget.gif]]

## Usage

If creating the VPS widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
[[Images/VisionWidgetImages/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXBetaVPSWidget`.  From here you can create the constraints on the container view using the VPS Widget's `widgetSizeHint` property.

# Customizations
The VPS widget supports customization of its disabled, danger, and normal font colors; and its image icons for specific statuses.

To get this effect we would use the following code:

### Swift
```swift
vpsWidget.disabledFontColor = UIColor.green
vpsWidget.dangerFontColor = UIColor.blue
vpsWidget.normalFontColor = UIColor.red
vpsWidget.setImage(UIImage(named: "Test")!, for: .enabled)
```

###  Objective C
```objective-c
vpsWidget.disabledFontColor = [UIColor greenColor];
vpsWidget.dangerFontColor = [UIColor blueColor];
vpsWidget.normalFontColor = [UIColor redColor];
[vpsWidget setImage[UIImage imageNamed:@"Test"] DUXBetaVPSStatusEnabled]
```

### Full list of properties
<details>
<summary markdown="span">List of the customizable properties</summary>

* `disabledFontColor` - Font color for the VPS text, defaults to gray.
* `dangerFontColor` - Font color for the VPS text, defaults to red.
* `normalFontColor` - Font color for the VPS text, defaults to white.

### APIs
<details>
<summary markdown="span">List of the customization APIs</summary>

* `- (void)setImage:(UIImage *)image forVPSStatus:(DUXBetaVPSStatus)status` - Set an image for any specific VPS status.
* `- (UIImage *)imageForVPSStatus:(DUXBetaVPSStatus)status` - Get image for any specific VPS status.
