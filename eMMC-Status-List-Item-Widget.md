The eMMC Status List Item Widget is a [[DUXBetaListItemLabelAndButton|List-Item-Label-Button-Widget#DUXBetaListItemLabelAndButton]] type of widget which will display the remaining capacity of the internal storage (an SD Card) and [SDCardOperationState](https://developer.dji.com/api-reference/ios-api/Components/Camera/DJICamera.html?search=sdcardoperationstate&i=0&#djicamera_djicamerasdcardoperationstate_inline). By default, this widget only shows in the System Status List when connected to aircraft with internal storage capability or if no aircraft is connected.

Following are examples of the widget states:

**Disconnected**

<kbd>[[/Images/EMMCStatusListItemWidget/EMMCDisconnected.png|Disconnected]]</kbd>

**Current eMMC State: Normal**

<kbd>[[/Images/EMMCStatusListItemWidget/EMMCStatusNormal.png|Normal]]</kbd>

**Current eMMC State: Formatting**

<kbd>[[/Images/EMMCStatusListItemWidget/EMCCStatusFormatting.png|Full]]</kbd>

**Current eMMC State: Not Supported**

<kbd>[[/Images/EMMCStatusListItemWidget/EMMCNotSupported.png|Full]]</kbd>


It also provides an option to format the internal storage media. Tapping on the format button will show the format confirmation dialogs.

**Format confirmation dialog**

<kbd>[[/Images/EMMCStatusListItemWidget/EMMCStatusFormatAreYouSure.png|Format Confirmation|width=500px]]</kbd>

**Format success dialog**

</kbd>[[/Images/EMMCStatusListItemWidget/EMMCStatusFormatComplete.png|Format Success|width=500px]]</kbd>

**Format error dialog**

<kbd>[[/Images/EMMCStatusListItemWidget/EMCCFormatError.png|Format Error|width=500px]]</kbd>

## Usage

To add the EMCC status list item widget to your `DUXBetaSmartListModel` class, override `buildModelLists` and include `DUXBetaEMMCStatusListItemWidget.duxbeta_className()` or `[DUXBetaEMMCStatusListItemWidget duxbeta_className]` in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaEMMCStatusListItemWidget.duxbeta_className())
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
    [self.modelClassnameList append:[DUXBetaEMMCStatusListItemWidget duxbeta_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemLabelAndButton|List-Item-Label-Button-Widget#DUXBetaListItemLabelAndButton]] supports. An example of a customized eMMC status list item widget with a different background and button color could look something like this:

</kbd>[[/Images/EMMCStatusListItemWidget/EMMCCustomNormal.png| EMMCCustom]]</kbd>

To get this effect we would use the following code:


### Swift Example
```swift
emmcWidget.setButtonColor(.red, for: .normal)
emmcWidget.backgroundColor = .darkGray
emmcWidget.titleColor = .black
```
### ObjC Example
```ObjC
[emmcWidget setButtonColor:UIColor.redColor forUIControlState:UIControlStateNormal];
emmcWidget.backgroundColor = UIColor.darkGrayColor;
emmcWidget.titleColor = UIColor.blackColor;
```

To customize the appearance of the dialogs presented when formatting the internal storage, there are 3 different appearances of type DUXBetaAlertViewAppearance, one per dialog which can be customized.

### Dialog Customization Properties
<details open>
<summary markdown="span">List of the dialog properties for customization</summary>

 * `emmcConfirmFormatAlertAppearance` - The customization object for the format confirmation dialog.
 * `emmcFormattingSuccessAlertAppearance` - The customization object for successful formatting completion dialog.
 * `emmcFormattingErrorAlertAppearance` - The customization object for the dialog shown when an error happens during formatting.
</details>

See [[Alerts Customization Overview|Alerts-Architecture#Alerts-Customization-Overview]] for all the customizable properties.

</kbd>[[/Images/EMMCStatusListItemWidget/EMCCCustomFormatAreYouSure.png|Format Confirmation|width=500px]]</kbd>

To get this effect we would use the following code:


### Swift Example
```swift
emmcWidget.emmcConfirmFormatAlertAppearance.backgroundColor = .duxbeta_grayColor
```
### ObjC Example
```ObjC
emmcWidget.emmcConfirmFormatAlertAppearance.backgroundColor = [UIColor duxbeta_grayColor];
```


### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.

The EMCC Status List Item widget provides the following hooks:

1. `EMMCStatusListWidgetModelState` - Provides hooks in events received by the widget from the widget model. It inherits from [[ListItemLabelButtonModelState |List-Item-Label-Button-Widget#Hooks]] and it adds the following hooks:
  * `+ (instancetype)emmcStatusCapacityChanged:(NSInteger)freeStorageChanged;` - Event when the internal storage remaining capacity changes.
  * `+ (instancetype)emmcStateUpdated:(NSNumber *)operationState;` - Event when the [SDCardOperationState](https://developer.dji.com/api-reference/ios-api/Components/Camera/DJICamera.html?search=sdcardoperationstate&i=0&#djicamera_djicamerasdcardoperationstate_inline) is updated.

2. `EMCCStatusListWidgetUIState` - Provides hooks in events related to user interaction with the widget. It inherits from [[ListItemLabelButtonUIState |List-Item-Label-Button-Widget#Hooks]] and adds no other hooks.
