* Why choose YAML as sample data for testing:
    1. The format could be edit by any of your favor editors.
    1. The format could be maintained in VCS.
    1. The [alias](http://yaml.org/spec/1.1/#alias/information%20model) of YAML, which benefits editing data of PK and FK.

## TOC
* YAML Document
  1. [Quick example](#quick-example)
  1. [tags](#tags)
  1. [structure](#structure)
* Structure Detail
  1. [defines](#defines)
  1. [config](#config)
  1. [!sql!table](#sqltable)
    1. [Simple definition](#simple-definition)
    1. [Complex definition](#complex-definition)
    1. [Inject value by lambda expression](#inject-value-by-lambda-expression)
  1. [!sql!code](#sqlcode)
* Customize building/clean operation
    1. [Customize operation](#customize-operation)
* Data Decoration
  1. [Example of data decoration](#example-of-data-decoration)
* [Data Types](#data-types)
* [References](#references)

## Document
### Quick example
```yaml
%TAG !jdut! tag:jdut.mikelue.guru:1.0/
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
# Skipped processing for alias usage
- defines : [
    &v1 20,
    &v2 40
]

- config : {
    build_operation: "INSERT",
    clean_operation: "DELETE"
}

- !sql!table tab_1 [
  { col_1: 10, col_2: "String Value", col_3: !!Timestamp "2010-05-05 10:20:35+08" },
]

- !sql!table tab_2 {
  columns : [ "col_id", "col_name" ]
  data : [
    [10, "v1"],
    [20, "v2"],
    { col_id: 30, col_name: "new-name"},
  ]
}

- !sql!code
  build_operation: !sql!statement
    INSERT INTO tab_1(col_1, col_2, col_3)
    VALUES(10, '3323', 20)
  clean_operation: !sql!statement
    DELETE tab_1 WHERE col_1 = 10

- !sql!code {
    build_operation: !sql!jdbcfunction "func_1",
    clean_operation: !sql!jdbcfunction "func_2"
}
```

### Tags
Every document should define namespace(tag) of YAML:
```yaml
%TAG !jdut! tag:jdut.mikelue.guru:1.0/
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
# Data definitions in a document...

---
# Data definitions in another document...

```
### Structure
A document is defined by:
  1. `defines`(optional) - You could defines the aliases with this map(the engine would ignore this node)
  1. `config`(optional) - Configuration for processing of data defined in this document
  1. `!sql!table!<table_name>`(multiple) - Data definitions
    * For example: `!sql!table yp_book`, `!sql!table yp_vendor`
  1. `!sql!code`(multiple) - Native SQL statement if you like to execute SQL to database directly

## Structure detail
### `defines`
In this node, there is nothing to be processed, you may use this node to define alias

```yaml
- defines : [
    &id_1 1,
    &id_2 2
]
```

### `config`
The configuration for data processing.

* `build_operation`(**`!!str`**): The operation for building data.
  1. build-in values:
    * **INSERT** - Use **INSERT INTO** statement of SQL to process data
    * **UPDATE** - Use **UPDATE <table_name>** statement of SQL to process data
    * **DELETE** - Use **DELETE <table_name>** statement of SQL to process data, **WHERE** expression would be used
        * The priority of looking for key of table: [Key of row](https://github.com/mikelue/jdata-unit-test/wiki/Internal-Mechanism#key-of-row)
    * **DELETE_ALL** - Use **DELETE <table_name>** statement of SQL to process data(without **WHERE** condition)
    * **TRUNCATE_TABLE** - Use **TRUNCATE TABLE <table_name>** statement of SQL to process data
    * **REFRESH** - If the **UPDATE <table_name>** has no effect, this operation would use **INSERT INTO** statement to process data
    * **NONE** - Do nothing
  1. default value: `INSERT`
* `clean_operation`(**`!!str`**): The operation for cleaning data.
  1. value domain:
    * Is same as `build_operation`
  1. default value: `DELETE`
* `decorator`(**`!!str`**) - The name of decorator for every data grain
* `transaction`(**`!!bool`**): Use the transaction function of JDBC for processing data
  1. value domain:
    * `true` - Use transaction
    * `false` - Not use transaction
  1. default value: `false`
* `transaction_isolation`(**`!!str`**): Set the transaction isolation over JDBC
  * `READ_COMMITTED`, `READ_UNCOMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`
  1. default value: as default value of JDBC driver

```yaml
- config : {
    build_operation: "REFRESH",
    clean_operation: "DELETE",
    decorator: "decorator_name",
    transaction: false,
    transaction_isolation: "REPEATABLE_READ"
}
```

### !sql!table

#### Simple definition
* You must use tag of `!sql!table!<table_name>` to indicate the definition of data for a table
    * For example: `!sql!table yp_book`, `!sql!table yp_vendor`
* You may define data with or without columns' name.

```yaml
# Explicit column name for every row
- !sql!table tab_1 [
  { col_1: 10, col_2: "String Value", col_3: !!Timestamp "2010-05-05 10:20:35+08" },
]

# Implicit column name for every row
- !sql!table tab_2 {
  columns : [ "col_id", "col_value" ]
  data : [
    [ 1, "ab" ],
    [ 2, "cd" ],
    [ 3, "ef" ],
  ]
}
```

#### Complex definition
You can use complex definition to:
  1. Override the configuration defined at document-level
  1. Set default name of columns
  1. Set default usage of key to target row to be updated or removed

* `config` - The configuration section for this table
  * `build_operation` - The name of operator for building
  * `clean_operation` - The name of operator for cleaning
  * `decorator`: The decorator channing the global one for this data grain
* `columns` - The columns for implicit data of row(by **`!!seq`**)
* `keys` - The explicit definition for key(used by `UPDATE`, `DELETE` operator)
* `data` - The data section for this table, as **`!!seq`** of YAML, see simple definition

```yaml
- !sql!table tab_2 {
  # build/clean name of operation
  config : {
      build_operation: "INSERT",
      clean_operation: "DELETE",
      decorator: "tab_2_decorator"
  },
  # define keys for UPDATE/REFRESH/DELETE
  keys : [ "id_1" ]
  # defines implicit columns
  columns: [ "col_1", "col_2", "col_3", "col_4" ]
  # defines data(implicit or explicit definition are both working)
  data : [
      { col_1: 20, col_2: 40, col_3: "Thing" },
      [ "c1", 20, 40, 50 ]
  ]
}
```

#### Inject value by lambda expression
The engine supports the value of column from lambda expression([java.util.function.Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)).

* `!jdata-unit-test:value,1.0:function` - The name which is registered with a instance of `java.util.function.Supplier`

```yaml
%TAG !jdut! tag:jdut.mikelue.guru:1.0/
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
- !sql!table tab_3 : [
  {
    col_2: !jdut!supplier "value_1",
  }
]
```

```java
YamlConductor.build(
    builder -> builder
        .namedSupplier("value_1", () -> 30);
);
```

### !sql!code
* You should use `!sql!statement` or `!sql!jdbcfunction` to indicate the SQL or JDBC function to be executed
  * The engine would try to detect the type of code
* The node type of YAML is **`!!str`**

```yaml
- !sql!code
  build_operation: !sql!statement
    INSERT INTO tab_1(col_1, col_2, col_3)
    VALUES(10, '3323', 20)
  clean_operation: !sql!statement
    DELETE tab_1 WHERE col_1 = 10

- !sql!code
  build_operation: !sql!jdbcfunction "func_1"
  clean_operation: !sql!jdbcfunction "func_1"
```

```java
YamlConductor.build(
    builder -> builder
        .namedJdbcFunction(
            "func_1",
            (connection) -> {
                /* Your JDBC operations */
            }
        );
);
```

## Customize building/clean operation

### Customize operation
```yaml
# Document level configuration
- config : {
    build_operation: "insert_and_check"
}

- !sql!table tab_1 {
    config : {
        // Overrides the one assigned in document level
        build_operation: "insert_and_check"
    }
    data : [
        # data ....
    ]
}
```

```java
YamlConductor.build(
    builder -> builder
        .namedOperation(
            "insert_and_check",
            (connection, dataRows) -> {
                /* Your JDBC operations */
            }
        );
);
```

## Data Decoration

### Example of data decoration
```yaml
- config : {
    decorator: "coffee_decorate",
}
```

```java
YamlConductor.build(
    builder -> builder
        .namedDecorator(
            "value_1",
            (tableDef, data) -> {
                /* Your decoration of data grain */
            }
        );
);
```

## Data Types
See [data types between SQL and YAML](https://github.com/mikelue/jdata-unit-test/wiki/Data-types)

## References
* [YAML 1.1](http://yaml.org/spec/1.1/)
* [SnakeYaml](https://bitbucket.org/asomov/snakeyaml)
* [YAML Tag Repository](http://yaml.org/type/index.html)
