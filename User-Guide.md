![](https://media.giphy.com/media/3Te4FKF8LIChCogVnk/giphy.gif)


# Add Table Plugin To Project
1. Grab the AnomalyAcesTable addon folder and add it to projects addons folder
2. Enable the "Anomaly Aces Table" plugin from Project -> Project Settings -> Plugins
3. In your scene tree select a place you would like the table to appear and click the "Add Child Node" button
4. Search "Table" and select ![AnomalyAcesTable](https://user-images.githubusercontent.com/10563997/172069570-c160288d-0a98-407a-ac16-9cae938b6e9c.png) Table

# Configure Plugin
Below explains how to configure 
* [Columns](#configure-columns)
* [Data](#configure-data)
* [Theme](#configure-theme)

## Configure Columns
* [Column Definitions](#column-def)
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
	"columnImage": "res://addons/Anomaly Aces Table/icon.png"		
      },
}
```
## Configure Data
## Configure Theme
 