The widget shows the remaining flight time graphically. Data displayed includes:

1. Battery charge remaining in percentage
2. Battery required for the drone to return home
3. Battery required for the drone to land
4. Remaining flight time
5. Serious low battery threshold level
6. Low battery threshold level

[[/Images/FlightTime/Diagram.png|Diagram|width=715px]]

When the product is disconnected the widget is hidden. 

When the aircraft hasn't taken off yet, the flight time, battery needed to return to home, and battery needed to land indicators are unavailable.

[[/Images/FlightTime/NeverTakenOff.png|Never Flown|width=715px]]

When the aircraft has taken off, then landed, only the flight time text is unavailable. 

[[/Images/FlightTime/TakenOffAndLanded.png|Flown, Landed|width=715px]]


The graphical representation of the widget demonstrates the reduction in the battery level.

[[/Images/FlightTime/DecreasingFlightTime.gif|Decreasing Flight Time|width=715px]]

## Usage

If creating the remaining flight time widget through code, it can be added using the convenience method:
```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```
If creating the widget through storyboard, use the object library to drag a container view controller into the desired view controller like so:
[[Images/BatteryWidgetImages/storyboard_init.png]]

Following this, make sure to change the class of the child view controller to `DUXRemainingFlightTimeWidget`.  From here, you can create the constraints on the container view using the remaining flight time widget's `widgetSizeHint` property.

Note that remaining flight time widget does not set its aspect ratio internally so it needs both width and height constraints. This applies to initialization through code or storyboard.

## Customizations

The remaining flight time widget can be customized to match the style of the user's application.

[[/Images/FlightTime/CustomizedFlightTime.png|Customized|width=715px]]

To get this effect we would use the following code:

#### Swift
```swift
remainingFlightTimeWidget.homeIndicatorColor = UIColor.systemBlue
remainingFlightTimeWidget.remainingBatteryBarColor = UIColor.white
remainingFlightTimeWidget.lowBatteryWarningBarColor = UIColor.orange
remainingFlightTimeWidget.lowBatteryIndicatorColor = UIColor.systemBlue
remainingFlightTimeWidget.seriouslyLowBatteryIndicatorColor = UIColor.systemBlue
remainingFlightTimeWidget.remainingTimeLabelBackgroundColor = UIColor.systemBlue
remainingFlightTimeWidget.remainingTimeLabelTextColor = UIColor.white
remainingFlightTimeWidget.seriouslyLowBatteryWarningBarColor = UIColor.systemRed
```

####  Objective C
```objective-c
remainingFlightTimeWidget.homeIndicatorColor = [UIColor systemBlueColor];
remainingFlightTimeWidget.remainingBatteryBarColor = [UIColor whiteColor];
remainingFlightTimeWidget.lowBatteryWarningBarColor = [UIColor orangeColor];
remainingFlightTimeWidget.lowBatteryIndicatorColor = [UIColor systemBlueColor];
remainingFlightTimeWidget.seriouslyLowBatteryIndicatorColor = [UIColor systemBlueColor];
remainingFlightTimeWidget.remainingTimeLabelBackgroundColor = [UIColor systemBlueColor];
remainingFlightTimeWidget.remainingTimeLabelTextColor = [UIColor whiteColor];
remainingFlightTimeWidget.seriouslyLowBatteryWarningBarColor = [UIColor systemRedColor];
```

### Full list of methods and properties

<details>
<summary markdown="span">List of customization methods and properties</summary>

* `@property (nonatomic, strong) UIFont *remainingTimeFont;` The font for the remaining flight time text.

* `@property (nonatomic, strong) UIColor *remainingTimeLabelBackgroundColor;` The background color of the remaining time label.
* `@property (nonatomic, strong) UIColor *remainingTimeLabelTextColor;` The color of the remaining flight time text.
* `@property (nonatomic, strong) UIColor *remainingBatteryBarColor;` The color of the remaining battery battery bar (default green).
* `@property (nonatomic, strong) UIColor *lowBatteryWarningBarColor;` The color of the low battery warning bar (default yellow).
* `@property (nonatomic, strong) UIColor *seriouslyLowBatteryWarningBarColor;` The color of the seriously low battery warning bar (default red).
* `@property (nonatomic, strong) UIColor *seriouslyLowBatteryIndicatorColor;` The tint color of the seriously low battery indicator(default white dot).
* `@property (nonatomic, strong) UIColor *lowBatteryIndicatorColor;` The tint color of the low battery indicator(default white dot).
* `@property (nonatomic, strong) UIColor *homeIndicatorColor;` The tint color of the home indicator icon. 

* `@property (nonatomic, strong) UIImage *lowBatteryIndicatorImage;` The low battery indicator image.
* `@property (nonatomic, strong) UIImage *seriouslyLowBatteryIndicatorImage;` The seriously low battery indicator image. 
* `@property (nonatomic, strong) UIImage *homeIndicatorImage;` The return home indicator image.

</details>

### Hooks
The widget provides hooks for users to add functionality based on state changes in the widget. The remaining flight time widget provides the following hooks:
1. `DUXRemainingFlightTimeWidgetModelState` - Provides hooks for events received by the widget from the widget model.
  * `+ (instancetype)productConnected:(BOOL)isConnected;` - Event when product is connected or disconnected.
  * `+ (instancetype)flightTimeDataUpdate:(DUXRemainingFlightTimeData *)flightTimeData;` - Event when remaining flight time data is updated.
  * `+ (instancetype)isAircraftFlyingUpdate:(BOOL)isAircraftFlying;` - Event when aircraft toggles between flying and not flying state.
