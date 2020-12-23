Flight Mode List Item Widget is a [[DUXBetaListItemLabelOnly|List-Item-Label-Button-Widget#DUXBetaListItemLabelOnly]] type of widget which will display the current [FlightMode](https://developer.dji.com/api-reference/ios-api/Components/FlightController/DJIFlightController_DJIFlightControllerCurrentState.html?search=flightmode&i=0&#djiflightcontroller_djiflightcontrollercurrentstate_flightmode_inline). Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/FlightModeListItemWidget/DefaultDisconnected.png|DefaultDisconnected|width=350px]]</kbd>

**Sport**

</kbd>[[/Images/FlightModeListItemWidget/DefaultSport.png|DefaultSport|width=350px]]</kbd>

**Opti**

</kbd>[[/Images/FlightModeListItemWidget/DefaultOpti.png|DefaultOpti|width=350px]]</kbd>

**Atti**

</kbd>[[/Images/FlightModeListItemWidget/DefaultAtti.png|DefaultAtti|width=350px]]</kbd>


## Usage

To add the flight mode widget to your DUXBetaSmartListModel class, override buildModelLists and include DUXBetaFlightModeListItemWidget.duxbeta_className() or [DUXBetaFlightModeWidget duxbeta_className] in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaFlightModeListItemWidget.duxbeta_className())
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
    [self.modelClassnameList append:[DUXBetaFlightModeListItemWidget duxbeta_className]];
}
@end
```

## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemLabelOnly |List-Item-Label-Button-Widget#DUXBetaListItemLabelOnly]], supports. An example of a customized flight mode list item widget showing various flight modes could look something like this:

**Disconnected**


</kbd>[[/Images/FlightModeListItemWidget/CustomDisconnected.png|DefaultAtti|width=350px]]</kbd>

**Sport**

</kbd>[[/Images/FlightModeListItemWidget/CustomSport.png|DefaultAtti|width=350px]]</kbd>

**Opti**

</kbd>[[/Images/FlightModeListItemWidget/CustomOpti.png|DefaultAtti|width=350px]]</kbd>

**Atti**

</kbd>[[/Images/FlightModeListItemWidget/CustomAtti.png|DefaultAtti|width=350px]]</kbd>


To get this effect we would use the following code:
### Swift Example
```swift
flightModeListWidget.backgroundColor = .gray
flightModeListWidget.iconImage = UIImage.init(named: "CustomFlightModeIconImage")!
flightModeListWidget.labelTextColorNormal = .green
flightModeListWidget.labelTextColorDisconnected = .red
```
### ObjC Example
```ObjC
flightModeListWidget.backgroundColor = UIColor.grayColor;
flightModeListWidget.iconImage = [UIImage imageNamed:@"CustomFlightModeIconImage"];
flightModeListWidget.labelTextColorNormal = UIColor.greenColor;
flightModeListWidget.labelTextColorDisconnected = UIColor.redColor;
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.
The FlightModeListItemStateWidget provides the following hooks

1. `FlightModeListItemModelState` - Provides hooks for events received by the widget from the widget model. It inherits from [[ListItemLabelButtonModelState |List-Item-Label-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)flightModeUpdated:(NSString*)newMode;` - Event when the flight mode is updated.

2. `FlightModeListItemUIState` -  Provides hooks for events received by the widget from the user interface interactions. It inherits from [[ListItemLabelButtonUIState |List-Item-Label-Button-Widget#Hooks]] and adds no other hooks.
