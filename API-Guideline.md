## TOC
* Builds data by API
    1. [By general](#general)
    2. [By low level](#low-level)
* Data grain decoration
    1. [General decorate](#decorate-data-grain)
    1. [Multiple decoration](#multiple-decoration-of-data-grain)
* Data operation
    1. [By transaction](#operate-data-by-transaction)

## Builds data by API

### General
```java
import idv.mikelue.jdut.datagrain.*;
import idv.mikelue.jdut.operate.ActTypes;
import java.sql.Types;

DataGrain dataGrainByDefine = DataGrain.build(
    tableDef, data -> {
        /**
         * Defines the table meta-data
         */
        tableDef
            .name("tab_1") // Mandatory
            .keys("col_1", "col_2") // Used by DELETE operation
            .column("col_1") // Defines column name
            .column("col_2", Types.CHAR) // Defines column name and override data type of auto-inspected schema
            .column("col_3", Types.CHAR, defaultValue) // Defines with default value
            .column("col_4", Types.CHAR, () -> { return 20; }); // Default value as lambda expression
        // :~)

        /**
         * Adds data
         */
        data.row(1, "V1", "V2"); // Sequence of value by defined schema
        data.row(
            data.cellValue("col_1", 2),
            data.cellValue("col_2", "V1-1"),
            data.cellValue("col_3", "V3-1"),
            data.cellValue("col_3", () -> { return "String" }) // Assigen value of column by lambda expression
        );
        // :~)
    }
)

/**
 * This conductor would load schema of database to complement the complete information of column.
 */
DataConductor dataConductor = DataConductor.build(dataSource);
dataConductor.conduct(dataGrainByDefine, DataGrainOperation.INSERT);
```

### Low level
* You could implement(lambda expression) the functional interface of `DataRowsOperator` to build your own JDBC usage.

```java
/**
 * By DataSourceConsumer
 */
dataConductor.conduct(
    // As DataRowsOperation(or DataRowOperation)
    (connection, dataRows) -> {
        /* You JDBC implementation */
    },
    dataGrain
);
```

## Data grain decoration

### Decorate data grain
* You could implement functional interface of `DataGrainDecorate` to decorate an instance of `DataGrain`.
```java
DataGrainDecorate dataGrainDecorate = (tableDef, data) -> {
    /* Your decoration of data grain */
}

DataGrain decoratedDataGrain = dataGrainDecorate.decorate(dataGrain);
```

### Multiple decoration of data grain
* You could implement functional interface of `DataGrainDecorate` to decorate an instance of `DataGrain`.
```java
DataGrainDecorate dataGrainDecorate_1 = (tableDef, data) -> {
    /* Your decoration...*/
}
DataGrainDecorate dataGrainDecorate_2 = (tableDef, data) -> {
    /* Your decoration...*/
}

DataGrain decoratedDataGrain = DataGrainDecoration.chain(
    dataGrainDecorate_1, dataGrainDecorate_2
).decorate(dataGrain);
```

## Data operation

### Operate data by transaction
```java
/**
 * By DataSourceConsumer
 */
dataConductor.conduct(
    DataGrainOperation.INSERT
        .compose(
            DataGrainOperation.buildTransactional()
        ),
    dataGrain
);
```