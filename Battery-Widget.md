
The battery widget is used to monitor the state of the Aircraft's battery or batteries.  It has multiple different appearances based on the type of product that is connected as well as the level of the battery.

### Single Battery or Battery Aggregation View
[[Images/BatteryWidgetImages/BatteryNoCustomization.png]]

### Dual Battery View
[[Images/BatteryWidgetImages/dualbattery.png]]

## Usage

If creating the battery widget through code it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
which adds the widget the method is called on as a subview of the ViewController that is passed in as an argument. Following this add constraints to the widget using it's `widgetSizeHint` property to determine width, height and aspect ratio constraints.

If creating the widget through storyboard use the object library to drag a container view controller into the desired view controller like so:
[[Images/BatteryWidgetImages/storyboard_init.png]]

Following this make sure to change the class of the child view controller to be `DUXBatteryWidget`.  From here you can create the constraints on the container view using the Battery Widget's `widgetSizeHint` property.

## Battery Widget Display States
The Battery Widget uses the `DUXBatteryWidgetDisplayState` enum to describe the different possible states the Battery Widget can be in.  They are:

* `DUXBatteryWidgetDisplayStateSingleBattery`
* `DUXBatteryWidgetDisplayStateDualBattery`

Using these enum values as well as the `widgetDisplayState` property you can determine if the widget is in the single battery state or dual battery state.

## Responding to Changes In The Display State

The two different display state's layouts are designed at different aspect ratios so when configuring your constraints on the battery widget it is important to implement the Battery Widget's delegate method `- (void)batteryWidgetChangedDisplayState:(DUXBatteryWidgetDisplayState)newState;`.  In your implementation of the delegate method you should update your constraints on the battery widget to reflect the widget's current `widgetSizeHint`'s new value.

## BatteryStatus States

The Battery Widget uses the `DUXBatteryStatus` enum to describe the different possible states the battery or batteries can be in.  They are:

* `DUXBatteryStatusNormal`
* `DUXBatteryStatusWarningLevel1`
* `DUXBatteryStatusWarningLevel2`
* `DUXBatteryStatusError`
* `DUXBatteryStatusOverheating`
* `DUXBatteryStatusUnknown`

Using these enum values it is possible to customize the battery widget's appearance for each of these states.

## Customizations
The Battery Widget supports customization of it's icon as well as text.  An example of a customized battery widget showing the battery is in a normal state could look something like this.

[[Images/BatteryWidgetImages/BatteryCustomization.png]]

To get this effect we would use the following code:

### Swift
```swift
batteryWidget.setColor(UIColor.green, for: .normal)
batteryWidget.setImage(UIImage.init(named: "Test")!, forSingleBatteryStatus: .normal)
```

###  Objective C
```objective-c
[batteryWidget setColor:UIColor.greenColor forBatteryStatus:DUXBatteryStatusNormal]
[batteryWidget setImage[UIImage imageNamed:@"Test"] forSingleBatteryStatus:DUXBatteryStatusNormal]
```

The widget can be customized by the user to serve their purpose and theme with the following methods and properties:
* `- (void)setColor:(UIColor *)color forBatteryStatus:(DUXBatteryStatus)batteryStatus;` Updates the color of the battery widget for the desired battery status.

* `- (UIColor *)getColorForBatteryStatus:(DUXBatteryStatus)batteryStatus;` Get the current color for the desired battery status.

* `- (void)setImage:(UIImage *)image forSingleBatteryStatus:(DUXBatteryStatus)batteryStatus;` Updates the image of the battery widget when it is displaying a single battery's information.

* `- (UIImage *)getImageForSingleBatteryStatus:(DUXBatteryStatus)batteryStatus;` Get the current image for when the widget is displaying a single battery's information.

* `- (void)setImage:(UIImage *)image forDualBatteryStatus:(DUXBatteryStatus)batteryStatus;` Updates the image of the battery widget when it is displaying dual battery information.

* `- (UIImage *)getImageForDualBatteryStatus:(DUXBatteryStatus)batteryStatus;` Get the current image for when the widget is displaying a dual battery information.

* `@property (nonatomic, strong) UIFont *percentageFont;` The font for the battery percentage.

* `@property (nonatomic, strong) UIFont *voltageFont;` The font for the battery voltage.