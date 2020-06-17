taken from: https://github.com/designitgmbh/monkeyTables/wiki/Why-alterDisplayValue-is-bad

When using "alterDisplayValue" on a column, the database is not aware of the changes we do, and most probably cannot filter or sort correctly anymore. MonkeyTables uses only the database for sorting and filtering, and thus the database needs to be aware of the real data. Using the database for these tasks has the main advantage, that it generally performs much better even on big data sets.

### When to make the database aware of our changes
If you have a field, and you want to add some data to it, simple example would be to display first_name and last_name in one column, then you should make the database aware of it, so when we search for 'Brammertz' or 'Arne' the database will know which value to return. Also when you want to display a status, and want to display the translated version, you have to make the database aware of that change. Because when you now search for 'reservado' the database should know that you are actually looking for 'booked'.
In these cases you should create a view or an SQL query that makes the database aware of the data change.

On the other hand, if you just want to modify how the data is formatted, you can do that in PHP. Let's say you want to display a number as a currency, and for that you need to prepend a currency sign. You would never search for "€ 100", but for "100". And the database understands what you are searching for, and obviously can sort correctly.
Also monkeyTables take care of some things for you, e.g. dates and booleans. You don't have to worry about these things because they are automatically transformed so that the database understands our query if you search for 'Yes'.