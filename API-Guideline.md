## TOC
* Builds data by API
    1. [By general](#general)
    2. [Aggregation](#aggregates-data-grains)
    3. [By low level](#low-level)
* Data grain decoration
    1. [General decorate](#decorate-data-grain)
    1. [Multiple decoration(chaining)](#chaining-of-data-grain-decoration)
* Data operation
    1. [By transaction](#operate-data-by-transaction)
    1. [Composition of operations](#composition-of-operations)

## Builds data by API

### General
```java
import idv.mikelue.jdut.datagrain.*;
import idv.mikelue.jdut.operate.ActTypes;
import java.sql.Types;

DataGrain dataGrainByDefine = DataGrain.build(
    /**
     * Defines the table meta-data
     * The columns would be indexed by sequence of builds
     */
    tableSchemaBuilder -> {
        tableSchemaBuilder
            .name("tab_1") // Mandatory
            .keys("col_1", "col_2"); // Used by DELETE operation
    },
    // :~)
    /**
     * Adds the data of table
     */
    rowsBuilder -> {
        rowsBuilder.implicitColumns(
            "col_1", "col_2", "col_3", "col_4"
        )
        <!--
          - Implicit data
          -->
        .addValues(10, "CC-1", () -> "AC-2", null)
        .addValues(11, "CC-1", () -> "AC-2", null)
        <!-- :~) -->
        <!--
          - Explicit data
          -->
        .addFields(
            rowsBuilder.newField("col_1", 12),
            rowsBuilder.newField("col_2", 13),
            rowsBuilder.newField("col_3", () -> "AN-78")
            rowsBuilder.newField("col_4", () -> "AN-78")
        );
        <!-- :~) -->
    }
    // :~)
);

/**
 * This conductor would load schema of database to complement the complete information of column.
 */
DataConductor dataConductor = DataConductor.build(dataSource);
dataConductor.conduct(dataGrainByDefine, DataGrainOperation.INSERT);
```
### Aggregates data grains
```java
// dg_1 - The object of DataGrain
// dg_2 - Another object of DataGrain

// The data of dg_1 with data of dg_2....
DataGrain aggregatedDataGrains = dg_1.aggregate(dg_2);
```

### Low level
* You could implement(lambda expression) the functional interface of `DataRowsOperator` to build your own JDBC usage.

```java
dataConductor.conduct(
    // As DataRowsOperation(or DataRowOperation)
    (connection, dataRows) -> {
        /* Your JDBC implementation */
    },
    dataGrain
);
```

## Data grain decoration

### Decorate data grain
* You could implement functional interface of `DataGrainDecorator` to decorate an instance of `DataGrain`.
```java
DataGrainDecorator dataGrainDecorate = rowBuilder -> rowBuilder
    .field("col_1", Types.INTEGER, 55)
    .field("col_2", rowBuilder<Integer>.getData("col_1").orElse(0) + 1)
    .field("col_3", () -> "EXP-01");

DataGrain decoratedDataGrain = dataGrainDecorate.decorate(dataGrain);
```

### Chaining of data grain decoration
* You could use method of `DataGrainDecoration.chain()` to chain multiple decorations.

```java
DataGrainDecorator dataGrainDecorate_1 = (rowBuilder) -> {
    /* Your decoration...*/
}
DataGrainDecorator dataGrainDecorate_2 = (rowBuilder) -> {
    /* Your decoration...*/
}

DataGrainDecoration chainedDecorate = dataGrainDecorate_1.chain(dataGrainDecorate_2);
```

See [Provided decoration](https://github.com/mikelue/jdata-unit-test/wiki/Provided-data-grain-decoration)

## Data operation

You may use `DataGrainOperator` to implemnt your own operations of database of a data grain.
  * DataRowsOperator - Implementation for a list of rows(processed by DataConductor)
  * DataRowOperator - implementation for a row(iterated by DataConductor)

### Operate data by transaction
```java
/**
 * By DataSourceConsumer
 */
dataConductor.conduct(
    DataGrainOperation.surrounding(
        DataGrainOperation.INSERT,
        DatabaseSurroundOperators::transactional
    )
);
```
## Composition of operations
You could composite operations as your interception of data operation.

```java
DataGrainOperation spectialInsert =
    DataGrainOperation.surrounding(
        DataGrainOperation.INSERT,
        o -> (conn, dataGrain) -> {
            /* Your surrounding before the calling of surrounded operation */

            o.operate(conn, dataGrain)

            /* Your surrounding after the calling of surrounded operation */
        };
    )
```
