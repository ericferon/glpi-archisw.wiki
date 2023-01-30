1. Goto menu Setup>Apps structures configuration<br/>
You will see the list of usual fields that have been migrated to this flexible field definition (here, sorted by field group, row and horizontal alignment) : 
![Screenshot1](https://github.com/ericferon/glpi-archisw/blob/ba838c572acdd5a9ba1d57cd4361117bbf25babd/ArchiswConfig-screenshot1.png)
2. Click on "Add" or select one existing field to modify it : 
![Screenshot2](https://github.com/ericferon/glpi-archisw/blob/ba838c572acdd5a9ba1d57cd4361117bbf25babd/ArchiswConfig-screenshot2.png)<br/>
The fields with a red border are controlled.
3. Fill in a field "name"<br/>
The field "name" is mandatory, must be lowercase, start with a letter, followed by letters, digits or underscores.<br/>
Some words are reserved and may not be used : id, name, completename, is_deleted, entities_id, is_recursive, sons_cache, ancestors_cache, date_mod.<br/>
Depending on the "Search Data Type", the name must match some rules : 
* if it is a "dropdown" list, it must end with "s_id"
* otherwise, it may not end with "s_id"
4. Fill in a field "description"<br/>
The field is mandatory.<br/>
This will appear as field label, on the "Apps Structure" detail form.
5. Fill in a "field group", a "row" and an "horizontal alignment"<br/>
"Row" and "Hor.alignment" are mandatory.<br/>
5.1 "Field group" may be empty : in this case, the field (name) will always be displayed, otherwise it will be displayed in an "accordion" that can be expanded or not.<br/>
The combination "Field group"+"Row"+"Hor.alignment" must be unique.<br/>
3 groups are predefined : "main", "location" and "other". <br/>
![Screenshot3](https://github.com/ericferon/glpi-archisw/blob/ba838c572acdd5a9ba1d57cd4361117bbf25babd/ArchiswConfig-screenshot3.png)<br/>
You can add a new group (directly, by clicking the "+" sign, beside the field), modify one or suppress one, via the menu Dropdowns>Apps structures>Field groups.<br/>
![Screenshot6](https://github.com/ericferon/glpi-archisw/blob/b94b6b486888d24a7555c9a2563e8b9903142a50/ArchiswConfig-screenshot6.png)<br/>
5.1.1 Fill in the "Name" (it is mandatory).<br/>
5.1.2 Fill in the "Comments" (it is mandatory).<br/>
This will be displayed as the accordion's description.<br/>
5.1.3 Fill in the "Sort order" (it is mandatory).<br/>
This will determine the accordions display sequence. The number must be unique.<br/>
5.1.4 Fill in the "Is visible on opening".<br/>
This will determine whether the accordion is expanded or not, on form opening.<br/>
If you suppress a field group, you are advised to suppress first the fields of this group. Otherwise, these fields will not be displayed anymore but they will stay in the database schema.<br/>
5.2 "Row" identifies the row in the (maybe empty) group.
5.3 "Hor.alignment" specifies the column location and space used among the 3 columns in the row (left, center or right).<br>
A field can use 
* 1 (left, center or right), 
* 2 (left+center, center+right), or 
* 3 (full row)<br/>
columns :<br/>
![Screenshot4](https://github.com/ericferon/glpi-archisw/blob/b94b6b486888d24a7555c9a2563e8b9903142a50/ArchiswConfig-screenshot4.png)<br/>
6. Fill in the "DB Field Type".<br/>
It is mandatory.<br/>
* if it is a "dropdown" list, you must choose "INT UNSIGNED".
* otherwise, choose the type corresponding to your usage.

![Screenshot5](https://github.com/ericferon/glpi-archisw/blob/ba838c572acdd5a9ba1d57cd4361117bbf25babd/ArchiswConfig-screenshot5.png)<br/>
7. Fill in the "Search Data Type".<br/>
It is mandatory and you should not add values to this table (although there is a "+" sign).<br/>
You must choose among : 
* bool : the field is a boolean displayed as a dropdown list with the values "Yes" or "No". The "DB Field Type" should be "TINYINT UNSIGNED".<br/>
* date : the field is a date, chosen in a calendar.<br/>
* datetime : the field is a timestamp.<br/>
* dropdown : the available values will be displayed in a list. The "DB Field Type" must be "INT UNSIGNED".<br/>
* itemlink : the field will be "clickable" to this item
* number : the "DB Field Type" must be one of "INT", "SMALLINT", "TINYINT", "INT UNSIGNED", "SMALLINT UNSIGNED", "TINYINT UNSIGNED".<br/>
* text : the field is displayed on 1 line and the "DB Field Type" must be "varchar(255)".<br/>
* textarea : the field is displayed on several lines and the "DB Field Type" must be chosen among "TEXT" or "MEDIUMTEXT".<br/>
* treedropdown : same as dropdown, but the list is a hierarchy.<br/>