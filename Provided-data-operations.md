* Pre-defined behaviours:<br>
  [INSERT](#insert), [UPDATE](#update), [DELETE](#delete), [DELETE_ALL](#delete_all), [REFRESH](#refresh), [TRUNCATE](#truncate), [NONE](#none)

## Pre-defined behavious
The `DefaultDataOperatorFactory` constructs operator-inspection of vendor-specific, uses it would be a good idea.

```java
DataOperatorFactory factory = DefaultDataOperatorFactory.build(
    dataSource, builder -> {}
);

dataConductor.conduct(
    factory.get(DefaultOperators.INSERT),
    dataGrain
);
```
### INSERT
* As `DefaultOperators::insert`
Use of SQL `INSERT <table_name>`, directly.

### UPDATE
* As `DefaultOperators::update`
1. Use of SQL `UPDATE <table_name> SET <col_1> = <v_1>, ... WHERE <conditions>`, directly
1. The no data has been effected, error would be thrown

### REFRESH
* As `DefaultOperators::refresh`
1. Gets the data, if the data is existing, then updates the data
1. Otherwise, inserts the data

### DELETE
* As `DefaultOperators::delete`
1. Use of SQL `DELETE FROM <table_name> WHERE <conditions>`, directly.

### DELETE_ALL
* As `DefaultOperators::deleteAll`
1. Use of SQL `DELETE FROM <table_name>`, directly.

### TRUNCATE
* As `DefaultOperators::truncate`
Use of SQL `TRUNCATE TABLE <table_name>`, directly.

### NONE
* As `DefaultOperators::none`
This operation has no effect to database.
