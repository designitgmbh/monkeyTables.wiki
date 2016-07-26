A lot of times the alterDisplayValue function is used to set the value to "not available" or "none" if it is empty. Columns support also "filters" that you can add to make these changes, feel free to ask about new filters we can implement.

###Filters
#####nullable
`->setFilter('nullable', $nullValue)`

When you add this filter the value shown in the column will get $nullValue if it is empty. You can also leave the nullValue out and it will take the translation for 'none' as default.

#####not-available
basically a shortcut for `->setFilter('nullable', trans('labels.not_available'))`

#####trim
`->setFilter('trim', $maxLength)`

Trims the value to a maximum length of $maxLength and adds dots at the end.