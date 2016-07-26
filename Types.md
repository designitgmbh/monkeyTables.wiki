Types in monkeyTables are used to facilitate common tasks for common data types as formatting and filter options. 

###Available Types

#####date
Formats a date from the database in a format that can be set in the configuration. Adds a date picker for filtering
#####time
Formats a time from the database in a format that can be set in the configuration. Adds a time picker for filtering
#####datetime
Formats a timestamp from the database in a format that can be set in the configuration. Adds a date and time picker for filtering
#####shortDate
Formats a date from the database in a short format that can be set in the configuration. Adds a date picker for filtering

#####number
Adds number specific filtering options like ">", "<", etc.

#####decimal
Like number but formats the value as a decimal.

#####currency
Like decimal but adds currency specific formating

#####currency-with-symbol
Like currency but adds a currency symbol

#####bool
Translates database boolean values to 'Yes' and 'No' and sets the appropriate filter options.

#####switch
Like bool, but displays the value as a switch. This is mainly important for editing as that way we can implement inline editing with the switch.

#####flag
Like bool, but display the value as an icon.

#####glyphicon
Displays an icon instead of the value, it uses the "glyphicon-"$value class

#####icon
Like glyphicon but using the "icon-"$value class

#####toolbox
Generates a toolbox to be able to open edit and delete modals

#####array (deprecated)
Concatenates an array with ', '

#####nullableValue (deprecated)
When the value is 'null' it uses the translation for 'none'. Please use 'nullable' filter instead.

#####string
When the value is empty it sets the value to '-'.
