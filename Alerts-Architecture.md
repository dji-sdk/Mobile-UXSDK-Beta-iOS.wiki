
## Table of Contents
* [Alerts Overview](#Alerts-Overview)
  * [Alerts Architecture](#Alerts-Architecture)
  * [Alerts Visual Layout](#Alerts-Visual-Layout)
* [Alerts Customization Overview](#Alerts-Customization-Overview)
  * [Alert View Customization](#Alert-View-Customization)
  * [Alert Action Customization](#Alert-Action-Customization)
* [Usage](#Usage)

# Alerts Overview

The alerts architecture is designed to implement a highly customizable alert that displays a message to the user. The system encapsulates a layout controller responsible for positioning the alert, a stack controller that keeps track of the visible alert and a masking view backing the alert to prevent accidental clicks outside the alert.


## Alerts Architecture

Please refer to the following diagram of components included in the alerts system:

<kbd>[[/Images/Alerts/AlertsArchitecture.png|AlertsArchitecture|width=800px]]</kbd>

The **DUXAlertLayoutController** is responsible for controlling the position of the alert view on screen, it holds a reference to the visible alert. It's able to intercept keyboard shown/hidden notifications triggered by user interaction with any custom text field views presented by the alert.

The **DUXAlertStackController** keeps track of the visible alerts currently displayed on screen. It keeps track of the top-most alert so it can return a reference to it. It also makes sure that the same alert is not presented twice.

The **DUXAlertViewMask** is a specialized subclass of UIView that acts as the background view of the alert. It fills the screen in order to intercept the user's interaction with the content still visible outside the alert's frame. This control's background color can be easily customized through the alert view appearance instance and it also controls if the alert should disappear when the user taps outside the alert. This is the default behavior, but it can easily be turned off through customization.

The **DUXAlertAction** is a specialized subclass of a UIButton that encapsulates an action button displayed as an alert. The action object provides the button text and the action to be performed when that button is tapped, along with customization properties that are defined as an instance of **DUXAlertActionAppearance**.


## Alerts Visual Layout

Use the diagram below as a reference for the following section:

<kbd>[[/Images/Alerts/AlertsVisualLayout.png|AlertsArchitecture|width=800px]]</kbd>

The **DUXAlertView** implementation has been designed to provide by default an icon image view and a title label which define the header section. The body section contains by default a message container. The action section is an empty container that is dynamically populated on create.

Each section is defined by its own stack view container and all the sections are organized as arranged subviews of general scroll view instance. All the major stack view properties are customizable through the **DUXAlertViewAppearance** implementation.

The body section layout can easily be extended to include other visual elements by adding these elements as subviews of the `var customizedView: UIView?` property. This can be done either from a specialized alert subclass or when simply instantiating the standard implementation of an alert.


# Usage

An alert control can be instantiated from code directly like this:

#### Swift Example
```swift
let alert = DUXAlertView()
alert.titleText = "Sample Title"
alert.message = "Alert sample description."
alert.image = .dux_image(withAssetNamed: "WarningIcon")
alert.appearance.imageTintColor = .dux_alertWarning()
alert.appearance.heightScale = .small

let okAction = DUXAlertAction.action(actionTitle: "OK", style: .default, actionType: .closure, completionAction: {
    // Perform any operations on OK
})
alert.add(okAction)

let cancelAction = DUXAlertAction.action(actionTitle: "Cancel", style: .cancel, actionType: .closure, completionAction: {
    // Perform any operations on Cancel
})
alert.add(cancelAction)

alert.show {
    // Perform any operations after the alert is visible
}
```

#### Objective-C Example
```objective-c
DUXAlertView *alert = [[DUXAlertView alloc] init];
alert.titleText = @"Sample Title";
alert.message = @"Alert sample description.";
alert.image = [UIImage dux_imageWithAssetNamed:@"WarningIcon"];
alert.appearance.imageTintColor = [UIColor dux_alertWarningColor];
alert.appearance.heightScale = DUXAlertViewHeightScaleSmall;

DUXAlertAction *okAction = [DUXAlertAction actionWithActionTitle:@"OK"
                                                           style:UIAlertActionStyleDefault
                                                      actionType:DUXAlertActionTypeClosure
                                                          target:nil
                                                        selector:nil
                                                completionAction:^{
                                                    // Perform any operations on OK
                                                }];
[alert add:okAction];


DUXAlertAction *cancelAction = [DUXAlertAction actionWithActionTitle:@"Cancel"
                                                               style:UIAlertActionStyleCancel
                                                          actionType:DUXAlertActionTypeClosure
                                                              target:nil
                                                            selector:nil
                                                    completionAction:^{
                                                        // Perform any operations on Cancel
                                                    }];
[alert add:cancelAction];

[alert showWithCompletion: ^{
    // Perform any operations after the alert is visible
}];
```

The following alert is created by the sample code:

<kbd>[[/Images/Alerts/SampleAlert.png|SampleAlert|width=800px]]</kbd>


# Alerts Customization Overview


## Alert View Customization


The **DUXAlertViewAnimation** is an enum that defines the animation types which will be used when showing or closing an alert view instance. Alert view animation types are:

|Type|Description|
|---|---|
| Standard | A frame transformation that animates the scale factor from 0.1 to 1.0 when the alert is shown, and reverts it when the alert is hidden. |
| Fade | An opacity animation |


The **DUXAlertViewLayout** is an enum that defines the possible orientations supported by the different alert view sections. Alert view layout types are:

|Type|Description|
|---|---|
| Horizontal | Defines the horizontal layout of the elements |
| Vertical | Defines the vertical layout of the elements |


The **DUXAlertViewHeightScale** is an enum that defines the possible height scales supported by the alert view. Alert view height scale values are:

|Type|Description|
|---|---|
| Small | Uses a scale factor between 0.25 to 0.5 from the device's width |
| Medium | Uses a scale factor between 0.4 to 0.7 from the device's width |
| Large | Uses a scale factor between 0.6 to 0.9 from the device's width |

Please note that the scale factor is device dependent. We've defined these 3 categories that use a fixed height in order to adapt to different content needs. In a future release, we plan to upgrade the logic so that the alert height is based on the actual content being displayed.


### Full list of methods and properties

#### DUXAlertView APIs
<details open>
<summary markdown="span">List of the alert view APIs</summary>

* `public var image: UIImage?` - The image to be displayed into the left side of the header.
* `public var titleText: String?` - The text to be displayed as a title in the header.
* `public var message: String?` - The text to be displayed in the details section.
* `public var appearance = DUXAlertViewAppearance()` - The appearance structure that encloses all the customization properties.
* `public var isVisible: Bool = false` - Indicates if the alert view is visible.
* `public var shouldHideOnTap: Bool = false` - Indicates if the alert view should hide when tapping outside the alert, `false` by default.
* `public var customizedView: UIView?` - Customizable view that will be added under the message.
* `public var centerXConstraint: NSLayoutConstraint?` - The X center constraint of the alert.
* `public var centerYConstraint: NSLayoutConstraint?` - The Y center constraint of the alert.
* `public let stackController = DUXAlertStackController.defaultStack` - The stack controller that keeps track of the visible alerts currently displayed on screen. It uses the singleton instance acquired by calling `defaultStack`.
* `public let layoutController` - The layout controller responsible for managing the position of the alert.
* `public var maskView` - The mask view placed under the current alert view.
* `public var dismissCompletion: (() -> ())?` - The callback invoked when the alert is dismissed by tapping outside its content.

</details>

#### DUXAlertViewAppearance APIs
<details open>
<summary markdown="span">List of the alert view customization APIs</summary>

* `@objc public var imageTintColor: UIColor?` - The tint color for the image icon.
* `@objc public var titleFont: UIFont? = .boldSystemFont(ofSize: 17.0) ` - The font to be used for the title text, `17.0` font size by default.
* `@objc public var titleColor: UIColor? = .dux_white()` - The color to be used for the title text, `white` by default.
* `@objc public var titleTextAlignment: NSTextAlignment = .left` - The alignment to be used for the title text, `left` aligned by default.
* `@objc public var titleBackgroundColor: UIColor? = .dux_clear()` - The color to be used for the title background, `clear` by default.
* `@objc public var messageFont: UIFont? = .systemFont(ofSize: 15.0)` - The font to be used for the details, `15.0` font size by default.
* `@objc public var messageColor: UIColor? = .dux_white()` - The color to be used for the details text, `white` by default.
* `@objc public var messageTextAlignment: NSTextAlignment = .left` - The alignment to be used for the details text, `left` aligned by default.
* `@objc public var messageBackgroundColor: UIColor? = .dux_clear()` - The color to be used for the details background, `clear` by default.
* `@objc public var bodyLayoutSpacing: CGFloat = 2.0` - The spacing between the message text and any custom view, if one is available, `2.0` by default.
* `@objc public var maskViewColor: UIColor? = .dux_alertViewMask()` - The color to be used for the alert mask view container.
* `@objc public var borderCornerRadius: CGFloat = 0.0` - The border corner radius for the alert view container, `0.0` by default.
* `@objc public var borderWidth: CGFloat = 0.0` - The border width for the alert view container, `0.0` by default.
* `@objc public var borderColor: UIColor?` - The border color for the alert view container.
* `@objc public var backgroundColor: UIColor = .dux_alertBackground()` - The background color for the alert view container.
* `@objc public var verticalOffset: CGFloat = 20.0` - The top and bottom vertical offset of the view, `20.0` by default.
* `@objc public var horizontalOffset: CGFloat = 10.0` - The left and right horizontal offsets of the view, `10.0` by default.
* `@objc public var heightScale: DUXAlertViewHeightScale = .medium` - The height scale that controls the actual height of the alert, `medium` by default.
* `@objc public var animationType: DUXAlertViewAnimation = .standard` - Show/hide animation type, `standard` by default.
* `@objc public var animationDuration: Double = 0.3` - Show/hide animation duration in seconds, `0.3` by default.
* `@objc public var headerLayoutType: DUXAlertViewLayout = .horizontal` - The layout type of the header components: the image icon and the title, `horizontal` by default.
* `@objc public var headerLayoutSpacing: CGFloat = 2.0` - The spacing between the header components: the image icon and the title, `2.0` by default.
* `@objc public var actionsLayoutType: DUXAlertViewLayout = .horizontal` - The layout type of the alerts actions, `horizontal` by default.
* `@objc public var actionLayoutSpacing: CGFloat = 2.0` - The spacing between the action buttons, `2.0` by default.
* `@objc public var alertLayoutSpacing: CGFloat = 10.0` - The spacing between the header, body and action containers, `10.0` by default.
* `@objc public var shouldDismissOnTap: Bool = true ` - The boolean value that controls if the alert view should close when tapping outside the alert, `true` by default.

</details>


## Alert Action Customization

### Full list of methods and properties

#### DUXAlertAction APIs
<details open>
<summary markdown="span">List of the alert action APIs</summary>

* `@objc public var style: UIAlertAction.Style = .default` - The style that is applied to the action, `default`  by default.
* `@objc public var appearance: DUXAlertActionAppearance` - The appearance object that encloses all the customization properties.
* `@objc public var action: DUXAlertActionCompletionBlock?` - The completion block that gets called on button tap.
* `@objc public var actionType = DUXAlertActionType.none` - The action type applied to the alert action, `none` by default.
* `@objc public var actionTitle: String?` - The title to be used as the button title.
* `@objc public var target: AnyObject?` - The target instance that gets used on button tap.
* `@objc public var selector: Selector?` - The selector that gets called on button tap.

</details>

#### DUXAlertActionAppearance APIs
<details open>
<summary markdown="span">List of the alert action customization APIs</summary>

* `@objc public var actionFont = UIFont.systemFont(ofSize: 17.0)` - The font to used for the button text, `17.0` by default.
* `@objc public var actionColor = UIColor.dux_alertActionBlue()` - The color to be used for the button text.
* `@objc public var actionBorderColor: UIColor?` - The border color to be used for the button.
* `@objc public var actionBorderWidth: CGFloat = 0.0` - The border width to be used for the button, `0.0` by default.
* `@objc public var actionCornerRadius: CGFloat = 0.0` - The corner radius  to be used for the button, `0.0` by default.
* `@objc public var actionBackgroundColor: UIColor?` - The background color to be used for the button.
* `@objc public var actionNormalBackgroundImage: UIImage?` - The background image to be used for the button in normal state.
* `@objc public var actionSelectedBackgroundImage: UIImage?` - The background image to be used for the button in selected state.

</details>

## Customization Example

The following customization can be achieved with the code sample below:

<kbd>[[/Images/Alerts/CustomizedAlert.png|CustomizedAlert|width=800px]]</kbd>

#### Swift Example
```swift
alert.image = .dux_image(withAssetNamed: "ErrorIcon")
alert.appearance.imageTintColor = .dux_danger()
alert.appearance.titleColor = .dux_black()
alert.appearance.backgroundColor = .dux_lightGray()
let actionAppearance = DUXAlertAction.DUXAlertActionAppearance()
actionAppearance.actionColor = .dux_black()
okAction.appearance = actionAppearance
cancelAction.appearance = actionAppearance
```

#### Objective-C Example
```objective-c
alert.image = [UIImage dux_imageWithAssetNamed:@"ErrorIcon"];
alert.appearance.imageTintColor = [UIColor dux_dangerColor];
alert.appearance.titleColor = [UIColor dux_blackColor];
alert.appearance.backgroundColor = [UIColor dux_lightGrayColor];
DUXAlertActionAppearance *actionAppearance = [[DUXAlertActionAppearance alloc] init];
actionAppearance.actionColor = [UIColor dux_blackColor];
okAction.appearance = actionAppearance;
cancelAction.appearance = actionAppearance;
```

You can find below an example of an alert containing a custom text field view displayed in the body section:

<kbd>[[/Images/Alerts/CustomizedAlertView.png|CustomizedAlert|width=800px]]</kbd>

#### Swift Example
```swift
let inputField = UITextField()
inputField.layer.borderWidth = 0.5
inputField.layer.borderColor = UIColor.dux_black().cgColor
inputField.font = .systemFont(ofSize: 14)
inputField.placeholder = "Sample Input Field"
alert.customizedView = inputField
```

#### Objective-C Example
```objective-c
UITextField *inputField = [[UITextField alloc] init];
inputField.layer.borderWidth = 0.5;
inputField.layer.borderColor = [UIColor dux_blackColor].CGColor;
inputField.font = [UIFont systemFontOfSize:14];
inputField.placeholder = @"Sample Input Field";
alert.customizedView = inputField;
```



Existing widgets that already use these alerts are:
* [[Max Altitude | Max-Altitude-List-Item-Widget]]
* [[Return-To-Home Altitude | Return-To-Home-Altitude-List-Item-Widget]]
* [[SD Card Status| SD-Card-Status-List-Item-Widget]]
