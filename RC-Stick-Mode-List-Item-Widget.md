RC Stick Mode List Item Widget is a [[DUXListItemRadioButtonWidget|List-Item-Radio-Button-Widget]] which displays the RC Stick Modes also known as [Aircraft Mapping Styles](https://developer.dji.com/api-reference/ios-api/Components/RemoteController/DJIRemoteController_DJIRCAircraftMapping.html?search=mappingstyle&i=0&#djiremotecontroller_djircaircraftmappingstyle_inline). The currently enabled mode will be highlighted. The widget provides functionality to change the mode by tapping on any option.

Following are examples of the widget states:

**Disconnected**

<kbd>[[/Images/RCStickModeListItemWidget/DefaultDisconnected.png|RCStickModeListItemWidget|width=350px]]</kbd> 


**Mode 1**

<kbd>[[/Images/RCStickModeListItemWidget/DefaultMode1.png|RCStickModeListItemWidget|width=350px]]</kbd> 

**Mode 3**

<kbd>[[/Images/RCStickModeListItemWidget/DefaultMode3.png|RCStickModeListItemWidget|width=350px]]</kbd> 

## Usage

To add the RC Stick Mode List Item Widget to your `DUXSmartListModel` class, override `buildModelLists` and include `DUXRCStickModeListItemWidget.dux_className()` or `[DUXRCStickModeListItemWidget dux_className]` in your `modelClassnameList`:

### Swift Example 
```swift
@objc open class MySmartListModel : DUXSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXRCStickModeListItemWidget.dux_className())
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
    [self.modelClassnameList append:[DUXRCStickModeListItemWidget dux_className]];
}
@end
```


## Customizations

The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXListItemRadioButtonWidget|List-Item-Radio-Button-Widget]] supports. An example of a customized RC stick mode list item widget in various states could look something like this:


<kbd>[[/Images/RCStickModeListItemWidget/CustomDisconnected.png|RCStickModeListItemWidget|width=350px]]</kbd> 

<kbd>[[/Images/RCStickModeListItemWidget/CustomMode1.png|RCStickModeListItemWidget|width=350px]]</kbd> 

<kbd>[[/Images/RCStickModeListItemWidget/CustomMode2.png|RCStickModeListItemWidget|width=350px]]</kbd> 

<kbd>[[/Images/RCStickModeListItemWidget/CustomMode3.png|RCStickModeListItemWidget|width=350px]]</kbd> 

To get this effect we would use the following code: 
### Swift Example 
```swift
stickModeWidget.titleColor = .red
stickModeWidget.setTextColor(.gray, for: .normal)
stickModeWidget.setTextColor(.black, for: .disabled)
```
### ObjC Example
```ObjC
stickModeWidget.titleColor = UIColor.redColor;
[stickModeWidget setTextColor:UIColor.grayColor forState:UIControlStateNormal];
[stickModeWidget setTextColor:UIColor.blackColor forState:UIControlStateDisabled];
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The RC stick mode list item widget provides the following hooks:

1. `RCModeListItemModelState` - Provides hooks for events received by the widget from the widget model. It inherits from [[ListItemRadioButtonModelState |List-Item-Radio-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)setRCStickModeSuccess;` - Event when setting the RC stick mode succeeds.
  * `+ (instancetype)rcStickModeUpdateFailed:(NSError *)error;` - Event when setting the RC stick mode fails.
  * `+ (instancetype)rcStickModeUpdated:(DJIRCAircraftMappingStyle)newMode;` - Event when the RC stick mode is updated.

2. `RCModeListItemUIState ` - Provides hooks for events received by the widget from user interactions. It inherits from [[ListItemRadioButtonUIState |List-Item-Radio-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)rcModeControlChange:(NSInteger)newValue;` - Event when user changes the control mode.
