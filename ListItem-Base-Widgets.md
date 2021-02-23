Most of the list item widgets follow similar UI traits. To provide ease of implementation and uniform behavior, a set of abstract classes is used to build the list item widgets. These are classified as list item base widgets.

<kbd>[[/Images/ListItemsWidgets/BaseWidgets/BaseWidgetTree.png|BaseWidgets|width=800px]]</kbd>


## List Item Title Widget
This widget defines the UI elements that each list item should have.

<kbd>[[/Images/ListItemsWidgets/BaseWidgets/ListItemTitle.png|BaseWidgets|width=800px]]</kbd>


The UI elements can be customized to match the style of the user's application. The customizations can be done programmatically using the APIs.

#### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `var listItemTitle: String?` - The list item title string.

</details>

This widget has been further expanded into:
1. [[List Item Label Button Widget|List-Item-Label-Button-Widget]]
2. [[List Item Edit Text Button Widget|List-Item-Edit-Text-Button-Widget]]
3. [[List Item Radio Button Widget|List-Item-Radio-Button-Widget]]
