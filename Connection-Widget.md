The connection widget will display the connection status of the app with the product.

<kbd>[[/Images/ConnectionWidgetImages/Connection_widget.gif|Connected|width=50px]]</kbd>

The connection widget has two states
 * <kbd>[[/Images/ConnectionWidgetImages/Connected.png|Connected|width=50px]]</kbd> **Connected**
 * <kbd>[[/Images/ConnectionWidgetImages/Disconnected.png|Disconnected|width=50px]]</kbd> **Disconnected**


## Usage

To add the widget to an existing view controller in code, use the convenience method:

```objective-c
- (void)installInViewController:(nullable UIViewController *)viewController
```

this adds the widget as a subview of the `viewController` passed as an argument. Then, add constraints to the widget using its widgetSizeHint property to determine width, height and aspect ratio constraints.

To create the widget from a storyboard, use the object library to drag a container view controller into the desired view controller like so:

[[Images/BatteryWidgetImages/storyboard_init.png]]

Make sure to change the child view controller class name to DUXBetaConnectionWidget. From here you can create the constraints on the container view using widgetSizeHint property.

The ideal dimension ratio for this widget is 1:1.

## Customizations

Connection widget supports customization of the icon image, icon background color and icon tint color, in order for the user interface to match the style of the user's application.

<kbd>[[/Images/ConnectionWidgetImages/Custom_connected.png|Connected|width=50px]]</kbd>
<kbd>[[/Images/ConnectionWidgetImages/Custom_disconnected.png|Disconnected|width=50px]]</kbd>

### Swift Example
```swift
widget.backgroundColor = UIColor.red
widget.connectedTintColor = UIColor.green
widget.disconnectedTintColor = UIColor.yellow
widget.connectedImage = UIImage(named: "Connected.png")!
widget.disconnectedImage = UIImage(named: "Disconnected.png")!
```
### Objective-C Example
```objective-c
widget.backgroundColor = [UIColor redColor];
widget.connectedTintColor = [UIColor greenColor];
widget.disconnectedTintColor = [UIColor yellowColor];
widget.connectedImage = [UIImage imageNamed:@"Connected.png"];
widget.disconnectedImage = [UIImage imageNamed:@"Disconnected.png"];
```

### Full list of properties

<details>
<summary markdown="span">List of the customizable properties</summary>

* `@property (nonatomic, strong) UIImage *connectedImage` - The icon for the connected product state.
* `@property (nonatomic, strong) UIImage *disconnectedImage` - The icon for the disconnected product state.
* `@property (nonatomic, strong) UIColor *backgroundColor` - The background of the connection state icon.
* `@property (nonatomic, strong) UIColor *connectedTintColor` - The tint color for the connected product state
* `@property (nonatomic, strong) UIColor *disconnectedTintColor` - The tint color for the disconnected state.

</details>

### Hooks
The widget provides hooks for users to add functionality based on state changes in the widget. The Connection widget provides the following hook `DUXBetaConnectionWidgetState`:

`+ (instancetype)productConnected:(BOOL)isConnected` - Method called when the product is connected or disconnected.
