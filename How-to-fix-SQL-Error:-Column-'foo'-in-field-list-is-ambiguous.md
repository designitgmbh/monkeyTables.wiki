Sometimes we get an error message similar to the following when filtering or sorting a monkey table:
```
Error in exception handler: SQLSTATE[23000]: 
Integrity constraint violation: 1052 Column 'section' in field list is ambiguous (SQL: select [...]
```

This error is mostly easy to fix, and is caused by not specifying the table name when using prefilters or groupBy. 

So to fix the following, wrong code:
```
$oTable->groupBy(['section', 'placeholder'])
```

We just have to add the table name in front of the column names:
```
$oTable->groupBy(['dictionary.section', 'dictionary.placeholder'])
```