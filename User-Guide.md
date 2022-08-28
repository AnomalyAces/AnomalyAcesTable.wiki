![](https://media.giphy.com/media/3Te4FKF8LIChCogVnk/giphy.gif)


# Add Table Plugin To Project
1. Grab the AnomalyAcesTable addon folder (addons/AnomalyAcesTable) and add it to projects addons folder
2. Enable the "Anomaly Aces Table" plugin from Project -> Project Settings -> Plugins
3. In your scene tree select a place you would like the table to appear and click the "Add Child Node" button
4. Search "Table" and select ![AnomalyAcesTable](https://user-images.githubusercontent.com/10563997/172069570-c160288d-0a98-407a-ac16-9cae938b6e9c.png) Table
    1. Note: nodes marked with ![NoIcon](https://user-images.githubusercontent.com/10563997/187093581-dad084b7-8776-44f9-8acc-7ec81156b9a6.svg) should not be imported into your scene tree. These are helper classes that I cannot hide from the Create New Node Dialog in the current version of Godot. If this changes I will hide them instead


# Configure Plugin
Below explains how to configure the table
* [TableManager](#table-manager)
* [TableConstants](#table-constants)
* [Columns](#configure-columns)
* [Data](#configure-data)
* [Column Node Definitions](#configure-column-node-defs)
* [Theme](#configure-theme)

## Table Manager
The TableManager is how you will create your table in your projects. It consists of the following two methods:
* createTableConfig
  * Inputs [column def](#column-def), [Column Node Def](#configure-column-node-defs) (optional)
* createTable
  * Inputs TablePlugin Node, Table Config
* setTableData
  * Inputs tableObject, [data](#data-example)
### TableManager Example
Below is an example
```gdscript
tool
extends Control


# Declare member variables here. Examples:
# var a = 2
# var b = "text"
var table: TableManager.Table
var tablePlugin: TableManager.Plugin

# Called when the node enters the scene tree for the first time.
func _ready():
	tablePlugin = $Table
	var colDefs = {
		"foo":{
			"columnId": "foo",
			"columnName": "Foo",
			"columnType": TableConstants.ColumnType.LABEL,
                        "columnAlign": TableConstants.Align.CENTER
		},
		"bar":{
			"columnId": "bar",
			"columnName": "Bar",
			"columnType": TableConstants.ColumnType.BUTTON,
			"columnImage": "res://icon.png",
			"columnFunc": funcref(self, "button_pressed"),
                        "columnAlign": TableConstants.Align.CENTER
			
		},
		"foobar":{
			"columnId": "foobar",
			"columnName": "FooBar",
			"columnType": TableConstants.ColumnType.TEXTURE_RECT,
                        "columnAlign": TableConstants.Align.CENTER
			
		},
	}	
	var data = [
		{
			"foo":"10",
			"bar":"Press Me",
			"foobar": "res://icon.png"
		}
	]
	
	var textRect = TextureRect.new()
	textRect.stretch_mode = TextureRect.STRETCH_KEEP_ASPECT_CENTERED
	textRect.size_flags_horizontal = SIZE_EXPAND_FILL
	textRect.set_texture(load("res://icon.png"))
	var colNodeDefs = {
		"textureRect": textRect
	}
	
	var tblConfig : TableManager.Config = TableManager.createTableConfig(colDefs, data)
	table = TableManager.createTable(tablePlugin, tblConfig)
	TableManager.setTableData(table, data)
	
	print(tablePlugin.to_string())

# Called every frame. 'delta' is the elapsed time since the previous frame.
#func _process(delta):
#	pass

func button_pressed(var1: Dictionary):
	print("Arg1 from Button: %s" % [var1])
```
## Table Constants
## Configure Columns
Below is an example of a column definition
### Column Def
```json
{
  "foo":{
	"columnId": "foo",
	"columnName": "Foo",
	"columnType": TableConstants.ColumnType.LABEL,
        "columnAlign": TableConstants.Align.CENTER
	},
  "bar":{
	"columnId": "bar",
	"columnName": "Bar",
	"columnType": TableConstants.ColumnType.BUTTON,
	"columnImage": "res://addons/Anomaly Aces Table/icon.png",
	"columnFunc": funcref(self, "button_pressed"),
        "columnAlign": TableConstants.Align.CENTER
      },
  "foobar":{
	"columnId": "foobar",
	"columnName": "FooBar",
	"columnType": TableConstants.ColumnType.TEXTURE_RECT,
        "columnAlign": TableConstants.Align.CENTER
      },
}
```
* **columnId** - id for the column. It will be the name of the cell node and it will determine the corresponding key in your data object
* **columnName** - name for the column. This will be the string displayed as your column header
* **columnType** - Type of column to display. These are contained in the TableConstants.ColumnType enum (i.e. TableConstants.ColumnType.LABEL). The supported values are
  * LABEL
  * BUTTON
  * TEXTURE_RECT
* **columnAlign** - Controls the alignment of the column. These are contained in the TableConstants.Align enum (i.e. TableConstants.Align.CENTER). The supported values are
  * LEFT
  * CENTER
  * RIGHT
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
The supported Godot nodes are [Label](https://docs.godotengine.org/en/stable/classes/class_label.html?highlight=Label), [Button](https://docs.godotengine.org/en/stable/classes/class_button.html?highlight=Button), [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html?highlight=TextureRect). See the example for which keys can be used. The values are actual nodes and these will be used in the table instead of the defaults in the conf
```json
{
  "label": Label,
  "button": Button,
  "textureRect": TextureRect
}
```

## Configure Theme
 