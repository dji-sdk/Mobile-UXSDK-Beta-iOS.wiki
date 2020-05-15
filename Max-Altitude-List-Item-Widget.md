Max Altitude List Item Widget is a [[DUXListItemOnlyEdit|List-Item-Edit-Text-Button-Widget#DUXListItemOnlyEdit]] type widget which will display the current value of the maximum altitude that the drone is restricted to fly at. The widget also provides functionality to modify this value. The user can tap on the value and edit it in the permitted range. The permitted range is shown next to the edit field as a hint.

Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/MaxAltitudeListItemWidget/MaxAltitudeDisconnected.png|Default Disconnected|width=350px]]</kbd>

**Normal**

</kbd>[[/Images/MaxAltitudeListItemWidget/MaxAltitudeNormal.png|Default Normal|width=350px]]</kbd>

The modification of the maximum altitude value depends on the mode of the drone and flight restrictions at the current location.

1. `Flight Restriction` - If there is no flight restriction at the location the maximum altitude value can be modified over 120m / 400ft. The user will, however, be shown a dialog to accept responsibility for flying above the FAA 400-foot flight ceiling.

</kbd>[[/Images/MaxAltitudeListItemWidget/MaxAltitudeFlightWarning.png|FAA Warning|width=350px]]</kbd>

If the user modifies the maximum altitude value to a value lower than the current `Failsafe Return To Home Altitude`, the `Failsafe Return To Home Altitude` will also be modified to that value. The user will be shown a dialog to confirm this action.

</kbd>[[/Images/MaxAltitudeListItemWidget/MaxAltitudeRTHDialog.png|RTH Warning|width=350px]]</kbd>

## Usage

To add the max altitude list item widget to your `DUXSmartListModel` class, override `buildModelLists` and include `DUXMaxAltitudeListItemWidget.dux_className()` or `[DUXMaxAltitudeListItemWidget dux_className]` in your modelClassnameList:

### Swift Example 
```swift
@objc open class MySmartListModel : DUXSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXMaxAltitudeListItemWidget.dux_className())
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
    [self.modelClassnameList append:[DUXMaxAltitudeListItemWidget dux_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXListItemOnlyEdit|List-Item-Edit-Text-Button-Widget#DUXListItemOnlyEdit]] supports. An example of a customized max altitude list item widget in various states could look something like this:

</kbd>[[/Images/MaxAltitudeListItemWidget/MaxAltitudeDisconnectedCustom.png|MaxAltitudeDisconnectedCustom|width=350px]]</kbd>

</kbd>[[/Images/MaxAltitudeListItemWidget/MaxAltitudeNormalCustom.png|MaxAltitudeNormalCustom|width=350px]]</kbd>

To get this effect we would use the following code: 



### Swift Example 
```swift
maxHeightWidget.backgroundColor = .darkGray
maxHeightWidget.titleColor = .black
```
### ObjC Example
```ObjC
maxHeightWidget.backgroundColor = UIColor.darkGrayColor;
maxHeightWidget.titleColor = UIColor.blackColor;
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The max altitude list item widget provides the following hooks:

1. `MaxAltitudeListItemModelState` - Provides hooks for events received by the widget from the widget model. It inherits from [[ListItemEditTextModelState |List-Item-Edit-Text-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)maxAltitudeChange:(NSInteger)maxAltitude;` - Event when the max altitude level state is updated.
  * `+ (instancetype)setMaxAltitudeSuccess;` - Event when setting the max altitude value is successful.
  * `+ (instancetype)setMaxAltitudeFailed:(NSInteger)maxAltitude;` - Event when setting the max altitude value fails.

2. `MaxAltitudeListItemUIState` - Provides hooks for events received by the widget from user interactions. It inherits from [[ListItemEditTextUIState |List-Item-Edit-Text-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)invalidHeightRejected:(NSInteger)invalidHeightInMeters;` - Event when the user enters an invalid max altitude.
  * `+ (instancetype)validHeightEntered:(NSInteger)validHeightInMeters;` - Event when the user enters a valid max altitude.
