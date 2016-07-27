Whenever you want to display a value in a column that goes over a relation, that has multiple possible values, you cannot simply put `'relation->name'` or `'relation->first()->name'`

The latter one will work for displaying purposes, but function calls in value keys should not be used, as they cannot be filtered nor sorted, because the database is not aware of what this function does.

Generally the solution to deal with this problem is to always use the 'first' result of the relation

Create a new relation, that is exactly the same as your original relation, but use 'hasOne' or 'morphOne' instead. Eloquent and MonkeyTables will automatically adjust the SQL queries so that only the first result is used for display, filtering and sorting.

So additionally to having:
```
public function cities() {
    return $this->hasMany('City');
}
```

You can add another relation:
```
public function firstCity() {
    return $this->hasOne('City');
}
```

And then use this in your value key:
```
new oTableColumn('First City Name', "firstCity->name")
```