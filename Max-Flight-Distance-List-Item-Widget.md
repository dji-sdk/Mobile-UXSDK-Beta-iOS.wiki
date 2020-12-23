Max Flight Distance List Item Widget is a [[DUXBetaListItemEditTextButtonWidget|List-Item-Edit-Text-Button-Widget#DUXBetaListItemOnlyEdit]] type widget which will display the current value of the maximum distance that the drone is allowed to be from the controller. The widget also provides functionality to modify this value. The user can tap on the value and edit it in the permitted range. The permitted range is shown next to the edit field as a hint.

Distance limitation can be enabled or disabled. If flight distance is not limited, the edit field is removed and an Enable button is shown. If flight distance is enabled, a Disable button is shown along with the distance limit hint and edit field.

If the entered value is outside the allowed hint range, the value will be shown in red by default.

Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceDisconnected.png|Default Disconnected|width=350px]]</kbd>

**Distance Limit Disabled**

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceDisabled.png|Default Disabled|width=350px]]</kbd>

**Distance Limit Enabled**

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceEnabledNormal.png|Default Normal|width=350px]]</kbd>

**Invalid Distance Limit**

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceEnabledInvalid.png|Default Invalid|width=350px]]</kbd>

**Novice Mode**

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceNoviceMode.png|Novice Mode|width=350px]]</kbd>

## Usage

To add the max altitude list item widget to your `DUXBetaSmartListModel` class, override `buildModelLists` and include `DUXBetaMaxFlightDistanceListItemWidget.duxbeta_className()` or `[DUXBetaMaxFlightDistanceListItemWidget duxbeta_className]` in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaMaxFlightDistanceListItemWidget.duxbeta_className())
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
    [self.modelClassnameList append:[DUXBetaMaxFlightDistanceListItemWidget duxbeta_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemOnlyEdit|List-Item-Edit-Text-Button-Widget#DUXBetaListItemOnlyEdit]] supports. An example of a customized max altitude list item widget in various states could look something like this:

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceDisconnectedCustom.png|MaxFlightDistanceDisconnectedCustom|width=350px]]</kbd>

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceNormalCustom.png|MaxFlightDistanceNormalCustom|width=350px]]</kbd>

To get this effect we would use the following code:



### Swift Example
```swift
maxDistancetWidget.backgroundColor = .darkGray
maxDistancetWidget.titleColor = .black
```
### ObjC Example
```ObjC
maxHeightWidget.backgroundColor = UIColor.darkGrayColor;
maxHeightWidget.titleColor = UIColor.blackColor;
```

### Customizing Button Titles

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceCustomActivate.png|MaxFlightDistanceCustomActivate|width=350px]]</kbd>

</kbd>[[/Images/MaxFlightDistanceListItemWidget/MaxFlightDistanceCustomDeactivate.png|MaxFlightDistanceCustomDeactivate|width=350px]]</kbd>

To customize the button names for the Max Flight Distance widget, we would use the following code:
### Swift Example
```swift
maxDistancetWidget.enableButtonTitle = "Activate"
maxDistancetWidget.disableButtonTitle = "Deactivate"
```
### ObjC Example
```ObjC
maxDistancetWidget.enableButtonTitle = @"Activate";
maxDistancetWidget.disableButtonTitle = @"Deactivate";
```

For details on other buttons customizations see [[DUXBetaListItemEditTextButtonWidget|List-Item-Edit-Text-Button-Widget#Button-Customizations]].

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.
The max altitude list item widget provides the following hooks:

`MaxFlightDistanceListItemModelState` - Provides hooks for events received by the widget from the widget model. It inherits from [[ListItemEditTextModelState |List-Item-Edit-Text-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)setMaxFlightDistanceSucceeded;` - Event when setting the max flight distance value is successful.
  * `+ (instancetype)setMaxFlightDistanceFailed:(NSError*)error;` - Event when setting the max flight distance value fails.
  * `+ (instancetype)maxFlightDistanceEnabled:(BOOL)isEnabled;` - Event when the max flight distance was enabled or disabled
  * `+ (instancetype)maxFlightDistanceUpdated:(NSInteger)maxFlightDistance;` - Event with new distance value when the max flight distance is updated.
