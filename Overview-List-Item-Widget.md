Overview List Item Widget is a [[DUXBetaListItemLabelOnly|List-Item-Label-Button-Widget#DUXBetaListItemLabelOnly]] type of widget which will display the overall status of the drone. The color of the text changes depending on the severity of the status. Following are examples of the widget states:

**Disconnected**

</kbd>[[/Images/OverviewListItemWidget/DefaultDisconnected.png|DefaultDisconnected|width=675px]]</kbd>

**Normal**

</kbd>[[/Images/OverviewListItemWidget/DefaultNormal.png|DefaultNormal|width=675px]]</kbd>

**Warning**

</kbd>[[/Images/OverviewListItemWidget/DefaultWarning.png|DefaultWarning|width= 675px]]</kbd>

**Error**

</kbd>[[/Images/OverviewListItemWidget/DefaultError.png|DefaultError|width= 675px]]</kbd>

## Usage

To add the overview widget to your DUXBetaSmartListModel class, override buildModelLists and include DUXBetaOverviewListItemWidget.duxbeta_className() or [DUXBetaOverviewListItemWidget duxbeta_className] in your modelClassnameList:

### Swift Example
```swift
@objc open class MySmartListModel : DUXBetaSmartListModel {
    @objc open override func buildModelLists() {
        super.buildModelLists()
        self.modelClassnameList.append(DUXBetaOverviewListItemWidget.duxbeta_className())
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
    [self.modelClassnameList append:[DUXBetaOverviewListItemWidget duxbeta_className]];
}
@end
```


## Customizations 
The UI elements can be customized to match the style of the user's application. The widget supports all the customizations that its parent, [[DUXBetaListItemLabelOnly |List-Item-Label-Button-Widget#DUXBetaListItemLabelOnly]], supports. An example of a customized states for messages to use the system yellow color for warnings instead of the default warning color could look something like this:

</kbd>[[/Images/OverviewListItemWidget/CustomColorWarning.png|CustomColorWarning|width= 675px]]</kbd>

To get this effect we would use the following code:
### Swift Example
```swift
overviewListWidget.warningValueColor = .yellow
```
### ObjC Example
```ObjC
overviewListWidget.warningValueColor = [UIColor yellowColor];
```

### Customization Properties
<details open> 
<summary markdown="span">List message color customizations</summary>

 * `UIColor *normalValueColor;` - The color to draw the information area text when active. (inherited)
 * `UIColor *warningValueColor;` - The color to use when displaing warning status messages. (inherited)
 * `UIColor *errorValueColor;` - The color to use when displaying error status messages. (inherited)
</details>


### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget.
The OverviewListItemStateWidget provides the following hooks

1. `DUXBetaOverviewListItemModelState` - Provides hooks for events received by the widget from the widget model. It inherits from [[ListItemLabelButtonModelState |List-Item-Label-Button-Widget#Hooks]] and adds the following hooks:
  * `+ (instancetype)overviewStateUpdated:(DJIWarningStatusItem*)newStatus;` - Status object with message and warning level when an new status is received.
