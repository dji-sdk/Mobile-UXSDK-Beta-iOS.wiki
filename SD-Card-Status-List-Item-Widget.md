SD Card Status List Item Widget is a [[DUXBetaListItemLabelAndButton|List-Item-Label-Button-Widget#DUXBetaListItemLabelAndButton]] type of widget which will display the remaining capacity of the SD card and [SDCardOperationState](https://developer.dji.com/api-reference/ios-api/Components/Camera/DJICamera.html?search=sdcardoperationstate&i=0&#djicamera_djicamerasdcardoperationstate_inline).

Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardDisconnected.png|Disconnected|width= 400px]]</kbd>

**CurrentSDCardState: Normal**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardNormal.png|Normal|width= 400px]]</kbd>

**CurrentSDCardState: Full**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardFull.png|Full|width= 400px]]</kbd>

**CurrentSDCardState: Not Inserted**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardNotInserted.png|Not Inserted|width=400px]]</kbd>

It also provides an option to format the SD card. Tapping on the format button will show the format confirmation dialogs.

**Format confirmation dialog**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardFormatAreYouSure.png|Format Confirmation|width= 300px]]</kbd>

**Format success dialog**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardFormatComplete.png|Format Success|width= 300px]]</kbd>

**Format error dialog**

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardFormatError.png|Format Error|width= 300px]]</kbd>

## Usage

To add the SD card status list item widget to your `DUXBetaSmartListModel` class, override `buildModelLists` and include `DUXBetaSDCardStatusListItemWidget.duxbeta_className()` or `[DUXBetaSDCardStatusListItemWidget duxbeta_className]` in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaSDCardStatusListItemWidget.duxbeta_className())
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
    [self.modelClassnameList append:[DUXBetaSDCardStatusListItemWidget duxbeta_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemLabelAndButton|List-Item-Label-Button-Widget#DUXBetaListItemLabelAndButton]] supports. An example of a customized SD card status list item widget in various states could look something like this:

</kbd></kbd>[[/Images/SDCardStatusListItemWidget/CustomNotInserted.png| SDCardCustom |width=350px]]</kbd>

</kbd>[[/Images/SDCardStatusListItemWidget/CustomNormal.png| SDCardCustom |width=350px]]</kbd>

To get this effect we would use the following code:


### Swift Example
```swift
sdCardWidget.setButtonColor(.red, for: .normal)
sdCardWidget.backgroundColor = .darkGray
sdCardWidget.titleColor = .black
```
### ObjC Example
```ObjC
[sdCardWidget setButtonColor:UIColor.redColor forUIControlState:UIControlStateNormal];
sdCardWidget.backgroundColor = UIColor.darkGrayColor;
sdCardWidget.titleColor = UIColor.blackColor;
```

To customize the appearance of the dialogs presented when formatting SD cards, there are 3 different appearances of type DUXBetaAlertViewAppearance, one per dialog which can be customized.

### Dialog Customization Properties
<details open>
<summary markdown="span">List of the dialog properties for customization</summary>

 * `sdCardConfirmFormatAlertAppearance` - The customization object for the format confirmation dialog.
 * `sdCardFormattingSuccessAlertAppearance` - The customization object for succsessful formatting completion dialog.
 * `sdCardFormattingErrorAlertAppearance` - The customization object for the dialog shown when an error happens during formatting.
</details>

See [[Alerts Customization Overview|Alerts-Architecture#Alerts-Customization-Overview]] for all the customizable properties.

</kbd>[[/Images/SDCardStatusListItemWidget/SDCardCustomFormatAreYouSure.png|Format Confirmation|width= 300px]]</kbd>

To get this effect we would use the following code:


### Swift Example
```swift
    sdCardWidget.sdCardConfirmFormatAlertAppearance.backgroundColor = .duxbeta_grayColor
```
### ObjC Example
```ObjC
    sdCardWidget.sdCardConfirmFormatAlertAppearance.backgroundColor = [UIColor duxbeta_grayColor];
```


### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.

The SD Card Status List Item widget provides the following hooks:

1. `SDCardStatusListWidgetModelState` - Provides hooks in events received by the widget from the widget model. It inherits from [[ListItemLabelButtonModelState |List-Item-Label-Button-Widget#Hooks]] and it adds the following hooks:
  * `+ (instancetype)sdCardStatusCapacityChanged:(NSInteger)freeStorageChanged;` - Event when the SD card's remaining capacity changes.
  * `+ (instancetype)sdCardStateUpdated:(NSNumber *)operationState;` - Event when the [SDCardOperationState](https://developer.dji.com/api-reference/ios-api/Components/Camera/DJICamera.html?search=sdcardoperationstate&i=0&#djicamera_djicamerasdcardoperationstate_inline) is updated.

2. `SDCardStatusListWidgetUIState` - Provides hooks in events related to user interaction with the widget. It inherits from [[ListItemLabelButtonUIState |List-Item-Label-Button-Widget#Hooks]] and adds no other hooks.
