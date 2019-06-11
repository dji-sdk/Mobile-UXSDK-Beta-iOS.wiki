The VisionWidget shows the current state of the vision system. There are two different vision systems that are used by different aircraft. Older aircrafts use the VisionSystemStatus which has three states that indicate whether the system is enabled and working correctly. Newer aircrafts such as the Mavic 2 and Mavic 2 Enterprise have an omnidirectional vision system, which means they use the AvoidanceSensorStatus to indicate which directions are enabled and working correctly.

## **VisionSystemStatus states**
* `NORMAL` The vision system is functioning normally.
* `DISABLED` The vision system is not available. This could be due to the flight mode, tap mode, tracking mode, draw status, or hardware failure.
* `CLOSED` Obstacle avoidance is disabled by the user.

|Normal|Disabled|Closed|
|------|--------|------|
|[[Images/VisionWidgetImages/visionEnabled.png]]|[[Images/VisionWidgetImages/visionWarning.png]] | [[Images/VisionWidgetImages/visionWarning.png]]|

## **AvoidanceSensorStatus states**
* `ALL` All vision systems are available.
* `FRONT_BACK` Only forward and backward vision systems are available. Left and right vision systems are only available in ActiveTrack mode and Tripod Mode.
* `DISABLED` The vision system is not available. This could be due to the flight mode, tap mode, tracking mode, draw status, or hardware failure.
* `CLOSED` Obstacle avoidance is disabled by the user.

|All|Front_Back|Disabled|
|---|----------|--------|
|[[Images/VisionWidgetImages/visionAllSensorsEnabled.png]]|[[Images/VisionWidgetImages/visionLeftRightSensorsDisabled.png]]|[[Images/VisionWidgetImages/visionAllSensorsDisabled.png]]|

## Usage

If creating the vision widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using its `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
[[Images/VisionWidgetImages/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXVisionWidget`.  From here you can create the constraints on the container view using the Vision Widget's `widgetSizeHint` property.

## Customizations
The Vision Widget supports customization of its image icon. An example of a customized vision widget showing the vision is in an enabled state could look something like this:

[[Images/VisionWidgetImages/visionWidgetCustomizationExample.png]]

To get this effect we would use the following code:

### Swift
```swift
visionWidget.setImage(UIImage(named: "Test")!, for: .enabled)
```

###  Objective C
```objective-c
[visionWidget setImage[UIImage imageNamed:@"Test"] for:DUXVisionStatusEnabled]
```

The widget can be customized by the user to serve their purpose and theme with the following methods and properties.

* `- (void)setImage:(UIImage *)image forVisionStatus:(DUXVisionStatus)status;` Updates the image of the vision widget for the desired vision status.

* `- (UIImage *)imageForVisionStatus:(DUXVisionStatus)status;` Get the current image for the desired vision status.