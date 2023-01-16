1. Goto menu Setup>Apps structures configuration<br/>
You will see the list of usual fields that have been migrated to this flexible field definition (here, sorted by field group, row and horizontal alignment) : 
![Screenshot1](https://github.com/ericferon/glpi-archisw/blob/ba838c572acdd5a9ba1d57cd4361117bbf25babd/ArchiswConfig-screenshot1.png)
2. Click on "Add" or select one existing field to modify it : 
![Screenshot2](https://github.com/ericferon/glpi-archisw/blob/ba838c572acdd5a9ba1d57cd4361117bbf25babd/ArchiswConfig-screenshot2.png)
3. Fill in a field "name"<br/>
The field "name" is mandatory, must be lowercase, start with a letter, followed by letters, digits or underscores.<br/>
Some words are reserved and may not be used : id, name, completename, is_deleted, entities_id, is_recursive, sons_cache, ancestors_cache, date_mod.
Depending on the "Search Data Type", the name must match some rules : 
* if it is a "dropdown" list, it must end with "s_id"
* otherwise, it may not end with "s_id", nor contain underscore(s)
4. Fill in a field "description"<br/>
This will appear as field label, on the "Apps Structure" detail form.
5. Fill in a "field group"<br/>
