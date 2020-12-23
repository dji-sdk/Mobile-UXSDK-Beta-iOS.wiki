SSD Status List Item Widget is a [[DUXBetaListItemLabelAndButton|List-Item-Label-Button-Widget#DUXBetaListItemLabelAndButton]] type of widget which will display the remaining capacity of the SSD and [SSDCardOperationState](https://developer.dji.com/api-reference/ios-api/Components/Camera/DJICamera.html?search=ssdoperationstate&i=0&#djicamera_djicamerassdoperationstate_inline) when an appropriate aircraft and camera combination is available.

Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/SSDStatusListItemWidget/SSDDisconnected.png|Disconnected]]</kbd>

**Normal**

</kbd>[[/Images/SSDStatusListItemWidget/SSDNormal.png|Normal]]</kbd>

**Formatting**

</kbd>[[/Images/SSDStatusListItemWidget/SSDFormatting.png|Full]]</kbd>

**Not Inserted**

</kbd>[[/Images/SSDStatusListItemWidget/SSDNotInserted.png|Not Inserted]]</kbd>

It also provides an option to format the SSD. Tapping on the format button will show the format confirmation dialog.

**Format confirmation dialog**

</kbd>[[/Images/SSDStatusListItemWidget/SSDFormatConfirm.png|Format Confirmation]]</kbd>

**Format success dialog**

</kbd>[[/Images/SSDStatusListItemWidget/SSDFormatComplete.png|Format Success]]</kbd>

**Format error dialog**

</kbd>[[/Images/SSDStatusListItemWidget/SSDFormatError.png|Format Error]]</kbd>

## Usage

To add the SSD status list item widget to your `DUXBetaSmartListModel` class, override `buildModelLists` and include `DUXBetaSSDStatusListItemWidget.duxbeta_className()` or `[DUXBetaSSDStatusListItemWidget duxbeta_className]` in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaSSDStatusListItemWidget.duxbeta_className())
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
    [self.modelClassnameList append:[DUXBetaSSDStatusListItemWidget duxbeta_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemLabelAndButton|List-Item-Label-Button-Widget#DUXBetaListItemLabelAndButton]] supports. An example of a customized SSD status list item widget in various states could look something like this:

</kbd>[[/Images/SSDStatusListItemWidget/SSDCustomNormal.png| SSD Custom Widget]]</kbd>


To get this effect we would use the following code:


### Swift Example
```swift
ssdWidget.setButtonColor(.blue, for: .normal)
ssdWidget.backgroundColor = UIColor.lightGray
ssdWidget.imageTintColor = UIColor.cyanColor
```
### ObjC Example
```ObjC
[ssdWidget setButtonBorderColor:UIColor.blueColor forUIControlState:UIControlStateNormal];
ssdWidget.backgroundColor = UIColor.lightGrayColor
ssdWidget.imageTintColor = UIColor.cyanColor
```

To customize the appearance of the dialogs presented when formatting the SSD, there are 3 different appearances of type DUXBetaAlertViewAppearance, one per dialog which can be customized.

### Dialog Customization Properties
<details open>
<summary markdown="span">List of the dialog properties for customization</summary>

 * `ssdConfirmFormatAlertAppearance` - The customization object for the format confirmation dialog.
 * `ssdFormattingSuccessAlertAppearance` - The customization object for successful formatting completion dialog.
 * `ssdFormattingErrorAlertAppearance` - The customization object for the dialog shown when an error happens during formatting.
</details>

See [[Alerts Customization Overview|Alerts-Architecture#Alerts-Customization-Overview]] for all the customizable properties.

</kbd></kbd>[[/Images/SSDStatusListItemWidget/SSDCustomFormat.png | SSD Custom Format]]</kbd>

To get this effect we would use the following code:


### Swift Example
```swift
ssdWidget.ssdConfirmFormatAlertAppearance.backgroundColor = UIColor.lightGray;
ssdWidget.ssdConfirmFormatAlertAppearance.messageColor = UIColor.yellow;
ssdWidget.ssdConfirmFormatAlertAppearance.imageTintColor = UIColor.cyan;
```
### ObjC Example
```ObjC
ssdWidget.ssdConfirmFormatAlertAppearance.backgroundColor = UIColor.lightGrayColor;
ssdWidget.ssdConfirmFormatAlertAppearance.messageColor = UIColor.yellowColor;
ssdWidget.ssdConfirmFormatAlertAppearance.imageTintColor = UIColor.cyanColor;
```


### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.

The SSD Status List Item widget provides the following hooks:

1. `SSDStatusItemModelState` - Provides hooks in events received by the widget from the widget model. It inherits from [[ListItemLabelButtonModelState |List-Item-Label-Button-Widget#Hooks]] and it adds the following hooks:
  * `+ (instancetype)ssdStatusCapacityChanged:(NSInteger)freeStorageChanged;` - Event when the SSD's remaining capacity changes.
  * `+ (instancetype)ssdStateUpdated:(NSNumber *)operationState;` - Event when the [SSDOperationState](https://developer.dji.com/api-reference/ios-api/Components/Camera/DJICamera.html?search=ssdoperationstate&i=0&#djicamera_djicamerassdoperationstate_inline) is updated.

2. `SSDStatusItemUIState` - Provides hooks in events related to user interaction with the widget. It inherits from [[ListItemLabelButtonUIState |List-Item-Label-Button-Widget#Hooks]] and adds no other hooks.
