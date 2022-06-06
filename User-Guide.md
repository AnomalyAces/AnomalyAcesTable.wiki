![](https://media.giphy.com/media/3Te4FKF8LIChCogVnk/giphy.gif)


# Add Table Plugin To Project
1. Grab the AnomalyAcesTable addon folder and add it to projects addons folder
2. Enable the "Anomaly Aces Table" plugin from Project -> Project Settings -> Plugins
3. In your scene tree select a place you would like the table to appear and click the "Add Child Node" button
4. Search "Table" and select ![AnomalyAcesTable](https://user-images.githubusercontent.com/10563997/172069570-c160288d-0a98-407a-ac16-9cae938b6e9c.png) Table

# Configure Plugin
Below explains how to configure the table
* [TableManager](#tablemanager)
* [TableConstants](#tableconstants)
* [Columns](#configure-columns)
* [Data](#configure-data)
* [Column Node Definitions](#configure-column-node-defs)
* [Theme](#configure-theme)

## TableManager
The TableManager is how you will create your table in your projects. It consists of the following two methods:
* createTableConfig
  * Inputs [column def](#column-def), [data](#data-example), [Column Node Def](#configure-column-node-defs)
* createTable
  * Inputs TablePlugin Node, Table Config
* setTableData
  * Inputs tableObject, [data](#data-example)
### TableManager Example
Below is an example
## TableConstants
## Configure Columns
Below is an example of a column definition
### Column Def
```json
{
  "foo":{
	"columnId": "foo",
	"columnName": "Foo",
	"columnType": TableConstants.ColumnType.LABEL
	},
  "bar":{
	"columnId": "bar",
	"columnName": "Bar",
	"columnType": TableConstants.ColumnType.BUTTON,
	"columnImage": "res://addons/Anomaly Aces Table/icon.png",
	"columnFunc": funcref(self, "button_pressed")	
      },
  "foobar":{
	"columnId": "foobar",
	"columnName": "FooBar",
	"columnType": TableConstants.ColumnType.TEXTURE_RECT,	
      },
}
```
* **columnId** - id for the column. It will be the name of the cell node and it will determine the corresponding key in your data object
* **columnName** - name for the column. This will be the string displayed as your column header
* **columnType** - Type of column to display. These are contained in the TableConstants.ColumnType enum (i.e. TableConstants.ColumnType.LABEL). The supported values are
  * LABEL
  * BUTTON
  * TEXTURE_RECT
* **columnFunc** - [Funcref](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-funcref) to be executed when the button is pressed. Only required for columns denoted with the type TableConstants.ColumnType.BUTTON
* **columnImage** - Optional Icon image for a TableConstants.ColumnType.BUTTON. Every row will have a button with this icon associated with it. If you only want the icon and no text, make the data for that column an empty string

## Configure Data
Below is an example of the data that the table expects. It will be an array of dictionaries where the keys are the same as the column ids defined in the [column defs](#column-def). Using the the example above this is what one piece of data would look like
### Data Example
```json
[
  {
    "foo":"10",
    "bar":"Press Me",
    "foobar": "res://icon.png"
  }
]
```
## Configure Column Node Defs
The supported Godot nodes are [Label](https://docs.godotengine.org/en/stable/classes/class_label.html?highlight=Label), [Button](https://docs.godotengine.org/en/stable/classes/class_button.html?highlight=Button), [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html?highlight=TextureRect). See the example for which keys can be used. The values are actual nodes and these will be used in the table instead of the defaults
```json
{
  "label": Label,
  "button": Button,
  "textureRect": TextureRect
}
```

## Configure Theme
 