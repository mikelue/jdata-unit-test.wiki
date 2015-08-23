* Pre-defined behaviours:<br>
  [INSERT](#insert), [UPDATE](#update), [DELETE](#delete), [DELETE_ALL](#delete_all), [REFRESH](#refresh), [TRUNCATE](#truncate), [NONE](#none)
* JDBC behaviours
  * [Transacion](#transaction)
* [Composition of operations](#composition-of-operations)

## Pre-defined behavious
```java
dataConductor.conduct(
    DataGrainOperation.INSERT,
    dataGrain
);
```
### INSERT
Use of SQL `INSERT <table_name>`, directly.

### UPDATE
1. Use of SQL `UPDATE <table_name> SET <col_1> = <v_1>, ... WHERE <conditions>`, directly
1. The no data has been effected, error would be thrown

### DELETE
1. Use of SQL `DELETE FROM <table_name> WHERE <conditions>`, directly.

### DELETE_ALL
1. Use of SQL `DELETE FROM <table_name>`, directly.

### REFRESH
1. Gets the data, if the data is existing, then updates the data
1. Otherwise, inserts the data

### TRUNCATE
Use of SQL `TRUNCATE TABLE <table_name>`, directly.

### NONE
This operation has no effect to database.

## JDBC behaviours

### Transaction
You may use [composition of operations](#composition-of-operations) to make operation transactional.

```java
DataGrainOperation txRefresh
DataGrainOperation.INSERT
    .compose(
        // TransactionlDataGrainOperation.build(java.sql.Connection.TRANSACTION_REPEATABLE_READ)
        TransactionlDataGrainOperation.build()
    )
```

The `TransactionlDataGrainOperation.build()` gives a instance of `DataGrainOperation` which surrounding composing function.

You may use `java.sql.Connection.TRANSACTION_REPEATABLE_READ` to indicate isolation of transacion.

## Composition of operations
You could composite operations as your interception of data operation.

```java
DataGrainOperation spectialInsert =
    DataGrainOperation.INSERT
        .compose(
            (conn, dataRows) -> {}
        );
```
