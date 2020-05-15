## Table of Contents
 * [General Configuration](#General-configuration-of-type-and-orientation)
 * [Specific Configurations](#Specific-area-configurations)
   * [Colors](#Color-configuration)
   * [Titlebar](#Titlebar-configuration-for-Toolbar-and-List-panels)
   * [Toolbar](#Toolbar-configuration)

Panels are configured using an instance of DUXPanelWidgetConfiguration when they are created. The configuration object is created and passed to the newly created panel widget where it is applied. The methods used to set configuration parameters are designed to work together as stand alone or using method chaining, allowing all configuration to be done in a single statement.

The configuration object is generalized for all panel types, therefore not all methods will be used to configure any particular panel.

# General configuration of type and orientation

Panel Types which are used by both DUXPanelWidgetConfiguration constructors are:

|Type|Description|
|---|---|
| DUXPanelTypeBar | A bar of widgets, useful for a status bar along one edge of a screen or inside another container. BarPanelWidgets have at left/right or top/bottom section |
| DUXPanelTypeToolbar | A ToolbarPanelWidget |
| DUXPanelTypeList | A ListPanelWidget for displaying a list of widgets, vertically oriented |


Panel variants apply only to non-list panels and are passed to the first constructor. The variants are:

| Variant | Description |
|---|---|
| DUXPanelVariantHorizontal | Orientation for a horizontal BarPanelWidget panel |
| DUXPanelVariantVertical | Orientation for a vertical BarPanelWidget |
| DUXPanelVariantTop | Specifies a ToolbarPanelWidget with the tools along the top edge of the panel |
| DUXPanelVariantLeft | A ToolbarPanelWidget with the tools along the left edge of the panel |
| DUXPanelVariantRight | A ToolbarPanelWidget with the tools along the right edge of the panel |
| DUXPanelVariantList | This variant is used for list panels only and must be used for ListPanelWidgets |


For ListPanelWidget configuration, the second init method is called, passing one of the following parameters to define the list type:
| List Type | Description |
|---|---|
| DUXListNone | Unused |
| DUXListSelectOne | A sub-list allowing the user to select a single option item in the list |
| DUXListSelectOneAndReturn | A sub-list allowing a single option to be selected, will dismiss, and then return the selection to the parent list |
| DUXListWidgets | A list created by passing in instantiated widgets only |
| DUXListWidgetNames | A list consisting of widget class names. The widgets are then created by the list panel without further configuration |
| DUXListSingleWidget | A list which only has a single widget in it. Useful as a sub-list for configuring options of a parent list item |

The available methods for configuration are:

#### Swift
```swift
init(type: DUXPanelType, variant: DUXPanelVariant)
init(type: DUXPanelType, listKind: DUXListType)
```

#### Objective-C
```objective-c
- (instancetype)init:(DUXPanelType)type variant:(DUXPanelVariant)variant;
- (instancetype)init:(DUXPanelType)type variant:(DUXListType)variant;
```

# Specific area configurations

## Color configuration
    
#### Swift
```swift
func configureColors(background: UIColor, border: UIColor, title: UIColor,
             titleBarBackground: UIColor, selection: UIColor, toolbarBackground: UIColor,
                    toolbarTint: UIColor) -> DUXPanelWidgetConfiguration
```
#### Objective-C
```objective-c
- (instancetype) configureColors:(UIColor*)backgroundColor border:(UIColor*)borderColor
                           title:(UIColor*)titleColor titleBarBackground:(UIColor*)titlebarBackgroundColor
		       selection:(UIColor*)selectionColor toolbarBackground:(UIColor*)toolbarBackgroundColor
                      toolbarTint:(UIColor*)toolbarTintColor;
```

## Default colors for each color configuration parameter
If the color isn’t specified in the Swift call or if this method isn’t called at all, these are the default values supplied.
| Parameter | Default Color |
|---|---|
| background | **black** |
| border | **clear** |
| title | **white** |
| titleBarBackground | **black** |
| selection | **dark gray** |
| toolbarBackground | **black** |
| toolbarTint | **white** |


## Titlebar configuration for Toolbar and List panels

The titlebar title can be aligned either to the leading side (left side on most systems devices) or centered in the titlebar. If left alignment is chosen, there will always be space left for the back button icon which may not be shown. This allows for consistent appearance in hierarchical lists.

## Titlebar Alignment Constants
| Constant | Poitioning |
|---|---|
| DUXPanelTitleBarAlignmentCenter | Centered in titlebar |
| DUXPanelTitleBarAlignmentLeading | Leading (normally left) aligned, always leaving space for a back button |


## Titlebar configuration method
#### Swift
```swift
func configureTitlebar(visible: Bool, withCloseBox: Bool, withBackButton: Bool,
                         title: String, titleHeight: CGFloat,
                titleAlignment: DUXPanelTitleBarAlignment) -> DUXPanelWidgetConfiguration
```

#### Objetive-C
```objective-c
- (instancetype)configureTitleBar:(BOOL)visible withCloseBox:(BOOL)hasClosebox
                   withBackButton:(BOOL)hasBackButton title(NSString*)titleString
                      titleHeight:(CGFloat)titlebarHeight titleAlignment:(DUXPanelTitleBarAlignment)alignment;
```

This method is used to configure all the settings for the titlebar which will appear on a ListPanelWidget or ToolbarPanelWidget. In Swift the only non-optional parameter is for visible, which controls the visibility of the titlebar.

Default values for the title bar settings if not configured or supplied to the Swift method are:

| Parameter | Default Color |
|---|---|
| withCloseBox | **NO** |
| withBackButton | **NO** |
| title | **Empty string**          v
| titleHeight | **32 points** (This is the height of the titlebar, not the actual title) |
| titleAlignment | **DUXPanelTitleBarAlignmentCenter** |

## Toolbar configuration 

#### Swift
```swift
func configureToolbar(dimension: CGFloat) -> DUXPanelWidgetConfiguration
```

#### Objective-C
```objective-c
- (instancetype)configureToolbar:(CGFloat)toolbarIconSize;
```

This method sets the height and width of the display for the toolbar icon. It is currently always square.