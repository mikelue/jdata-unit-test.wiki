## TOC
* Builds data by API
    1. [Quick Example](#quick-example)
    1. [Aggregation](#aggregation)
* Data grain decoration
    1. [General decorate](#decoration)
    1. [Multiple decoration(chaining)](#decoration-chaining)
* [Data operation](#data-operation)
    1. [By transaction](#operation-transaction)
    1. [Composition of operations](#operation-composition)

## Builds data by API

### Quick example<a href="#quick-example"></a>
* [DataGrain](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/datagrain/DataGrain.html) - Used to set-up values and definitions of data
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
### Aggregates data grains<a href="#aggregation"></a>
[DataGrain.aggregate](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/datagrain/DataGrain.html#aggregate-guru.mikelue.jdut.datagrain.DataGrain-) - Used to aggregate multiple data grains in sequence

See detail sample of [DataGrainTest.aggregate](http://jdut.gh.mikelue.guru/xref-test/guru/mikelue/jdut/datagrain/DataGrainTest.html)

```java
// dg_1 - The object of DataGrain
// dg_2 - Another object of DataGrain

// The data of dg_1 with data of dg_2....
DataGrain aggregatedDataGrains = dg_1.aggregate(dg_2);

### Low level
* You could implement(lambda expression) the functional interface of `DataRowsOperator` to build your own JDBC usage.

```java
dataConductor.conduct(
    // As DataGrainOperator
    (connection, dataGrain) -> {
        /* Your JDBC implementation */
    },
    dataGrain
);
```

## Data grain decoration

### Decorate data grain(decorator)<a href="#decoration"></a>
* You could implement functional interface of `DataGrainDecorator` to decorate an instance of `DataGrain`.
```java
DataGrainDecorator dataGrainDecorate = rowBuilder -> rowBuilder
    .field("col_1", Types.INTEGER, 55)
    .field("col_2", rowBuilder<Integer>.getData("col_1").orElse(0) + 1)
    .field("col_3", () -> "EXP-01");

DataGrain decoratedDataGrain = dataGrainDecorate.decorate(dataGrain);
```

### Chaining of decorator<a href="#decoration-chaining"></a>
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

See [[Provided decoration|Provided decorators of data grain]]

## Data operation<a href="#data-operation"></a>

You may use [DataGrainOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.html) to implement your own operations of database of a data grain.
  * [DataRowsOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataRowsOperator.html) - Implementation for a list of rows(processed by [DataConductor][])
  * [DataRowOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataRowOperator.html) - implementation for a row(iterated by [DataConductor][])

## Composition of operations<a href="#operation-composition"></a>
You could composite operations as your interception of data operation.

A [SurroundOperator](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.SurroundOperator.html) is a lambda to surround a [DataGrainOperator][]. The returned object is another [DataGrainOperator](DataGrainOperator) with same signature.

DataConductor: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DataConductor.html
DataGrainOperator: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.html

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com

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

### Operate data by transaction<a href="#operation-transaction"></a>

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

[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[I'm a relative reference to a repository file](../blob/master/LICENSE)

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself].

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com