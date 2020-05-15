The SmartModel is a separate model encapsulating the display business logic for a SmartList. The Model class contains the business logic for what to display in a given list while the SmartList is a meta-level model that can adjust the presentation items in a model.

The base class for SmartModels is `DUXSmartListModel` and can be subclassed for other SmartModels.

And example of this is the [[SystemStatusListWidget|SystemStatusListWidget]]. That widget displays relevant system status line items appropriate for the connected aircraft. Not all items are appropriate for all aircraft. So the SmartModel used in the SystemStatusListWidget observes what is connected, and then builds a list of widgets for presentation by the System Status List Widget. The SystemStatusListWidgetModel is then tasked with managing the specific list of widgets for the currently connected aircraft.

To create a custom SmartModel, override the method
#### Swift
```swift
func buildModelLists()
```
#### Objective-C
```objective-c
- (void)buildModelLists;
```

Internally this method fills in the instance array called `modelClassnameList` with the class names of the widgets to be created for SmartList.
