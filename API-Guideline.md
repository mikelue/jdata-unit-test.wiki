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
    tableDefiner, dataBuilder -> {
        /**
         * Defines the table meta-data
         */
        // tableDefiner.as(preDefinedTable);
        tableDefiner
            .name("tab_1") // Mandatory
            .keys("col_1", "col_2") // Used by DELETE operation
            .column("col_1") // Defines column name
            .column("col_2", Types.CHAR) // Defines column name and override data type of auto-inspected schema
            .column("col_3", Types.CHAR, "AA") // Defines with default value
            .column("col_4", Types.TINYINT, () -> { return 20; }); // Default value as lambda expression
        // :~)

        /**
         * Adds data
         */
        dataBuilder.addRow(1, "V1", "V2"); // Sequence of value by defined schema
        dataBuilder.addRow(
            dataBuilder.field("col_1", 2),
            dataBuilder.field("col_2", "V1-1"),
            dataBuilder.field("col_3", "V3-1"),
            dataBuilder.field("col_3", () -> { return "String" }) // Assigen value of column by lambda expression
        );
        // :~)
    }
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
* You could implement functional interface of `DataGrainDecorate` to decorate an instance of `DataGrain`.
```java
DataGrainDecorate dataGrainDecorate = (rowBuilder) -> {
    rowBuilder.setField("col_1", Types.INTEGER, 55);
    rowBuilder.setField("col_1", rowBuilder<Integer>.getField("col_1") + 1);
}

DataGrain decoratedDataGrain = dataGrainDecorate.decorate(dataGrain);
```

### Chaining of data grain decoration
* You could use method of `DataGrainDecoration.chain()` to chain multiple decorations.

```java
DataGrainDecorate dataGrainDecorate_1 = (tableDefiner, dataBuilder) -> {
    /* Your decoration...*/
}
DataGrainDecorate dataGrainDecorate_2 = (tableDefiner, dataBuilder) -> {
    /* Your decoration...*/
}

DataGrainDecoration chainedDecorate = dataGrainDecorate_1.chain(dataGrainDecorate_2);
```

## Data operation

### Operate data by transaction
```java
/**
 * By DataSourceConsumer
 */
dataConductor.conduct(
    DataGrainOperation.surrounding(
        DataGrainOperation.INSERT,
        DataGrainOperation.buildTransactional()
    )
);
```
## Composition of operations
You could composite operations as your interception of data operation.

```java
DataGrainOperation spectialInsert =
    DataGrainOperation.surrounding(
        DataGrainOperation.INSERT,
        f -> (conn, dataRows) -> {
            /* Your surrounding before the calling of surrounded operation */

            f.operate(conn, dataRows)

            /* Your surrounding after the calling of surrounded operation */
        };
    )
```
