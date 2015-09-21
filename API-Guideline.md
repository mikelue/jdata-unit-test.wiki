## TOC
* Builds data by API
    1. [Quick Example](#quick-example)
    1. [Aggregation](#aggregates-data-grains)
* Data grain decoration
    1. [Decorator](#decorate-data-graindecorator)
    1. [Multiple decorators(chaining)](#chaining-of-decorator)
* [Data operation](#data-operation)
    1. [Composition of operations](#composition-of-operations)
    1. [Transaction](#operates-data-by-transaction)

## Builds data by API

### Quick example
* [DataGrain] - Used to set-up values and definitions of data
* [DefaultOperatorFactory](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DefaultOperatorFactory.html) - The factory for fetching operator(may be [vendor-specific](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/vendor/package-summary.html)).

See [DataGrainTest](http://jdut.gh.mikelue.guru/xref-test/guru/mikelue/jdut/datagrain/DataGrainTest.html) for full example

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
 * dataSource - The initialized data source
 * This conductor would load schema of database to complement the complete information of column.
 */
DataConductor dataConductor = DataConductor.build(dataSource);
/**
 * Executs the "INSERT"(defined in OperatorFactory) data defined in data grain
 */
dataConductor.conduct(dataGrainByDefine, operatorFactory.get(DataGrainOperation.INSERT));
```
### Aggregates data grains
[DataGrain.aggregate](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/datagrain/DataGrain.html#aggregate-guru.mikelue.jdut.datagrain.DataGrain-) - Used to aggregate multiple data grains in sequence

See detail sample of [DataGrainTest.aggregate](http://jdut.gh.mikelue.guru/xref-test/guru/mikelue/jdut/datagrain/DataGrainTest.html)

```java
// dg_1 - The object of DataGrain
// dg_2 - Another object of DataGrain

// The data of dg_1 with data of dg_2....
DataGrain aggregatedDataGrains = dg_1.aggregate(dg_2);
```

## Data grain decoration

### Decorate data grain(decorator)<a href="#decoration"></a>
* You could implement functional interface of [DataGrainDecorator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/decorate/DataGrainDecorator.html) to decorate an instance of [DataGrain].

```java
DataGrainDecorator dataGrainDecorate = rowBuilder -> rowBuilder
    .field("col_1", Types.INTEGER, 55)
    .field("col_2", rowBuilder<Integer>.getData("col_1").orElse(0) + 1)
    .field("col_3", () -> "EXP-01");

DataGrain decoratedDataGrain = dataGrainDecorate.decorate(dataGrain);
```

### Chaining of decorator<a href="#decoration-chaining"></a>
* You could use method of [DataGrainDecoration.chain()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/decorate/DataGrainDecorator.html#chain-guru.mikelue.jdut.decorate.DataGrainDecorator-) to chain multiple decorations.

```java
DataGrainDecorator dataGrainDecorate_1 = (rowBuilder) -> {
    /* Your decoration...*/
}
DataGrainDecorator dataGrainDecorate_2 = (rowBuilder) -> {
    /* Your decoration...*/
}

DataGrainDecoration chainedDecorate = dataGrainDecorate_1.chain(dataGrainDecorate_2);
```

See [[Provided decoration|Provided decorators of data grain]]

## Data operation<a href="#data-operation"></a>

You may use [DataGrainOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.html) to implement your own operations of database of a data grain.
  * [DataRowsOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataRowsOperator.html) - Accepts a list of [DataRow]s
  * [DataRowOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataRowOperator.html) - Accepts a [DataRow]

### Composition of operations<a href="#operation-composition"></a>
You could composite operations as your interception of data operation.

A [SurroundOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.SurroundOperator.html) is a lambda to surround a [DataGrainOperator]. The returned object is another [DataGrainOperator] with same signature.

<script src="https://gist.github.com/mikelue/11e964033a6721c84913.js"></script>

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

### Operates data by transaction<a href="#operation-transaction"></a>
See [DatabaseTransactional](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/function/DatabaseTransactional.html) and
[DatabaseSurroundOperators](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/function/DatabaseSurroundOperators.html)

```java
/**
 * By DataSourceConsumer
 */
dataConductor.conduct(
    DataGrainOperation.surrounding(
        DataGrainOperation.INSERT,
        DatabaseTransactional::simple
    )
);
```

[DataConductor]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DataConductor.html
[DataGrainOperator]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.html
[DataRow]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/datagrain/DataRow.html
[DataGrain]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/datagrain/DataGrain.html
