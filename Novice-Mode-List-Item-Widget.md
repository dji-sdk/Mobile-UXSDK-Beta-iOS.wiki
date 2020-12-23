The Novice Mode list item widget is a subclass of [[DUXBetaListItemSwitchWidget|List-Item-Switch-Widget]]. It provides a switch to turn novice mode (also known as Beginner Mode) for the aircraft on or off. Novice mode restricts the aircraft altitude and flight distance to help new pilots learn to control the aircraft in a restricted space.


Following are examples of the widget state:

### Disconnected

</kbd>[[/Images/NoviceModeListItemWidget/NoviceModeDisconnected.png|Disconnected]]</kbd>

### Novice Mode Off

</kbd>[[/Images/NoviceModeListItemWidget/NoviceModeOff.png|Novice Mode Off]]</kbd>

### Novice Mode On

</kbd>[[/Images/NoviceModeListItemWidget/NoviceModeOn.png|Novice Mode On]]</kbd>

The user will be shown an alert dialog when Novice Mode is enabled.

</kbd>[[/Images/NoviceModeListItemWidget/NoviceModeOffDialog.png| Novice Mode Off Dialog]]</kbd>

The user will be shown a warning confirmation dialog while switching out of Novice Mode.

</kbd>[[/Images/NoviceModeListItemWidget/NoviceModeOnDialog.png| Novice Mode On Dialog]]</kbd>

## Usage

To add the novice mode status list item widget to your `DUXBetaSmartListModel` class, override `buildModelLists` and include `DUXBetaNoviceModeListItemWidget.duxbeta_className()` or `[DUXBetaNoviceModeListItemWidgett duxbeta_className]` in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaNoviceModeListItemWidget.duxbeta_className())
    }
}
```

### ObjC Example
```ObjC
@interface DUXBetaTestSmartListModel : DUXBetaSmartListModel
@end

@implementation DUXBetaTestSmartListModel
- (void)buildModelLists {
    [super buildModelLists];
    [self.modelClassnameList append:[DUXBetaNoviceModeListItemWidget duxbeta_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemSwitchWidget| List-Item-Switch-Widget#DUXBetaListItemSwitchButton]] supports. An example of a customized novice mode status list item widget in various states could look something like this:

</kbd>[[/Images/NoviceModeListItemWidget/NoviceModeCustomActivated.png| Novice Mode Custom On Dialog]]</kbd>


To get this effect we would use the following code:


### Swift Example
```swift
noviceModeWidget.setButtonColor(.yellow, for: .normal)
noviceModeWidget.backgroundColor = UIColor.lightGray
noviceModeWidget.switchTintColor = UIColor.cyan
```
### ObjC Example
```ObjC
[noviceModeWidget setButtonBorderColor:UIColor.yellowColor forUIControlState:UIControlStateNormal];
noviceModeWidget.backgroundColor = UIColor.lightGrayColor;
noviceModeWidget.switchTintColor = UIColor.cyanColor;
```

To customize the appearance of the dialogs presented when novice mode changes, there are 2 different appearances of type DUXBetaAlertViewAppearance, one per dialog which can be customized.


### Dialog Customization Properties
<details open>
<summary markdown="span">List of the dialog properties for customization</summary>

 * `noviceModeOnAlertAppearance` - The customization object for the dialog shown when Novice Mode is activated.
 * `noviceModeOffAlertAppearance` - The customization object for the dialog shown when Novice Mode is deactivated.
</details>

See [[Alerts Customization Overview|Alerts-Architecture#Alerts-Customization-Overview]] for all the customizable properties.

</kbd></kbd>[[/Images/NoviceModeListItemWidget/NoviceModeOnCustomDialog.png | Novice Mode On Customized Dialog]]</kbd>

To get this effect we would use the following code:


### Swift Example
```swift
noviceModeWidget.noviceModeOnAlertAppearance.backgroundColor = UIColor.lightGray;
noviceModeWidget.noviceModeOnAlertAppearance.messageColor = UIColor.yellow;
noviceModeWidget.noviceModeOnAlertAppearance.imageTintColor = UIColor.cyan;
```
### ObjC Example
```ObjC
noviceModeWidget.noviceModeOnAlertAppearance.backgroundColor = UIColor.lightGrayColor;
noviceModeWidget.noviceModeOnAlertAppearance.messageColor = UIColor.yellowColor;
noviceModeWidget.noviceModeOnAlertAppearance.imageTintColor = UIColor.cyanColor;
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.

The Novice Mode Status List Item widget provides the following hooks:

1. `NoviceModeItemModelState` - Provides hooks in events received by the widget from the widget model. It inherits from [[ListItemTitleModelState | List-Item-Base-Widgets#List-Item-Title-Widget]] and it adds the following hook:
  * `+ (instancetype)noviceModeStateUpdated:(BOOL)isNoviceMode;` - Event when the novice mode state changes. Sends a boolean as an NSNumber, YES for on, NO for off.

2. `NoviceModeItemUIState` - Provides hooks in events related to user interaction with the widget. It inherits from [[ListItemTitleUIState | List-Item-Base-Widgets#List-Item-Title-Widget]] and adds no other hooks.
