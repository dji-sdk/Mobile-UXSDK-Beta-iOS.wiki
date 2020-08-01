Return-To-Home Altitude List Item Widget is a [[DUXListItemOnlyEdit|List-Item-Edit-Text-Button-Widget#DUXListItemOnlyEdit]] type widget which will display the current value for the Return-To-Home altitude that the drone will fly at when the Return-To-Home button is pressed. The widget also provides functionality to modify this value. The user can tap on the value and edit it in the permitted range. The permitted range is shown next to the edit field as a hint. The maximum value for this field is the current maximum altitude setting.

Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/ReturnToHomeListItemWidget/RTHAltitudeDisconnected.png|Default Disconnected|width=400px]]</kbd>

**Normal**

</kbd>[[/Images/ReturnToHomeListItemWidget/RTHValidAltitude.png|Default Normal|width=400px]]</kbd>

**Invalid Altitude**

</kbd>[[/Images/ReturnToHomeListItemWidget/RTHInvalidAltitude.png|Default Normal|width=400px]]</kbd>

**Novice Mode**

</kbd>[[/Images/ReturnToHomeListItemWidget/RTHAltitudeNoviceMode.png|Default Normal|width=400px]]</kbd>


The modification of the return-to-home altitude value depends on the mode of the drone and the maximum altitude setting for the drone. Heights in excess of 400 feet will have been give an warning when the maximum altitude was set. Changing the return-to-home altitude will present a reminder dialog about flying safely.

</kbd>[[/Images/ReturnToHomeListItemWidget/FlySafelyDialog.png|Fly Safely|width=350px]]</kbd>
## Usage

To add the max altitude list item widget to your `DUXSmartListModel` class, override `buildModelLists` and include `DUXReturnToHomeAltitudeListItemWidget.dux_className()` or `[DUXReturnToHomeAltitudeListItemWidget dux_className]` in your modelClassnameList:

### Swift Example 
```swift
@objc open class MySmartListModel : DUXSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXReturnToHomeAltitudeListItemWidget.dux_className())
    }
}
```

### ObjC Example
```ObjC
@interface DUXTestSmartListModel : DUXSmartListModel
@end

@implementation DUXTestSmartListModel
- (void)buildModelLists {
    [super buildModelLists];
    [self.modelClassnameList append:[DUXReturnToHomeAltitudeListItemWidget dux_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXListItemOnlyEdit|List-Item-Edit-Text-Button-Widget#DUXListItemOnlyEdit]] supports. An example of a customized return-to-home altitude list item widget in various states could look something like this:

</kbd>[[/Images/ReturnToHomeListItemWidget/RTHCustomNormal.png |RTHCustomNormal|width=400px]]</kbd>

To get this effect we would use the following code: 



### Swift Example 
```swift
rthWidget.backgroundColor = .darkGray
rthWidget.titleColor = .green
```
### ObjC Example
```ObjC
rthWidget.backgroundColor = UIColor.darkGrayColor;
rthWidget.titleColor = UIColor.greenColor;
```

The Fly Safely dialog can also be customized.

### Dialog Customization Properties
<details open> 
<summary markdown="span">List of the dialog properties for customization</summary>

 * `rthAltitudeChangeAlertAppearance` - The customization object for the confirmation dialog after changing the Return-To-Home altitude.
 * `rthAltitudeExceedsMaxAltitudeAlertAppearance` - The customization object for the dialog when the RTH altitude is greater than the max altitude.
</details>

See [[Alerts Customization Overview|Alerts-Architecture#Alerts-Customization-Overview]] for all the customizable properties.

</kbd>[[/Images/ReturnToHomeListItemWidget/RTHCustomDialog.png|Fly Safely Confirmation|width= 300px]]</kbd>

To get this effect we would use the following code: 


### Swift Example 
```swift
    rthWidget.rthAltitudeChangeAlertAppearance.backgroundColor = .dux_grayColor
```
### ObjC Example
```ObjC
    rthWidget.rthAltitudeChangeAlertAppearance.backgroundColor = [UIColor dux_grayColor];
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The return-to-home altitude list item widget provides the following hooks:

1. `MaxAltitudeListItemModelState` - Provides hooks for events received by the widget from the widget model. It inherits from [[ListItemEditTextModelState |List-Item-Edit-Text-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)returnHeightUpdated:(NSInteger)newReturnHeight;` - Event when the RTH altitude level state is updated.
  * `+ (instancetype)setReturnToHomeAltitudeSuccess;` - Event when setting the RTH altitude value is successful.
  * `+ (instancetype)setReturnToHomeAltitudeFailed:(NSError*)error;` - Event when setting the RTH altitude value fails.
