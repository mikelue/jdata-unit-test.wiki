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
  1. [_defines_](#_defines_)
  1. [_config_](#_config_)
  1. [!sql!table](#sqltable)
    1. [Simple definition](#simple-definition)
    1. [Complex definition](#complex-definition)
    1. [Inject value by lambda expression](#inject-value-by-lambda-expression)
  1. [!sql!code](#!sql!code)
* Customize building/clean operation
    1. [Customize operation](#customize-operation)
* Data Decoration
  1. [Example of data decoration](#example-of-data-decoration)
* Data Types
  1. [Scalar types](#scalar-types)
  1. [Special types](#special-types)

## Document
### Quick example
```yaml
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !jvalue! tag:jdut.mikelue.guru:value:1.0/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
- _defines_ : [
    &v1: 20
    &v2: 40
]

- _config_ : {
    build_operation: "INSERT",
    clean_operation: "DELETE"
}

- !sql!table tab_1 : [
  # With column name
  { col_1: 10, col_2: "String Value", col_3: !!Timestamp "2010-05-05 10:20:35+08" },
  # Without column name
  [ 20, "String Value", !!Timestamp "2010-05-06 10:20:35+08" ],
]

- !sql!code {
    build_operation: !sql!statement
        INSERT INTO tab_1(col_1, col_2, col_3)
        VALUES(10, '3323', 20)
    clean_operation: !sql!statement
        DELETE tab_1 WHERE col_1 = 10
}

- !sql!code : {
    build_operation: !sql!jdbcfunction "func_1",
    clean_operation: !sql!jdbcfunction "func_2"
}
```

### Tags
Every document should define namespace(tag) of YAML:
```yaml
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !jvalue! tag:jdut.mikelue.guru:value:1.0/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
# Data definitions in a document...

---
# Data definitions in another document...

```
### Structure
A document is defined by:
  1. `_config_`(optional) - Configuration for processing of data defined in this document
  1. `!sql!table`(multiple) - Data definitions
  1. `!sql!statement`(multiple) - Native SQL statement if you like to execute SQL to database directly

## Structure detail
### `_defines_
In this node, there is nothing to be processed, you may use this node to define alias

### `_config`_
The configuration for data processing.

* `build_operation`(**`!!seq`**): The operation for building data.
  1. value domain:
    * **INSERT** - Use **INSERT INTO** statement of SQL to process data
    * **UPDATE** - Use **UPDATE <table_name>** statement of SQL to process data
    * **DELETE** - Use **DELETE <table_name>** statement of SQL to process data, **WHERE** expression would be used
        * The priority of looking for key of table: [Key of row](https://github.com/mikelue/jdata-unit-test/wiki/Internal-Mechanism#key-of-row)
    * **DELETE_ALL** - Use **DELETE <table_name>** statement of SQL to process data(without **WHERE** condition)
    * **TRUNCATE_TABLE** - Use **TRUNCATE TABLE <table_name>** statement of SQL to process data
    * **REFRESH** - If the **UPDATE <table_name>** has no effect, this operation would use **INSERT INTO** statement to process data
    * **NONE** - Do nothing
  1. default value: `REFRESH`
* `clean_operation`(**`!!seq`**): The operation for cleaning data.
  1. value domain:
    * Is same as `build_operation`
  1. default value: `DELETE`
* `decorator` - The name of decorator for every data grain
* `transaction`(**`!!bool`**): Use the transaction function of JDBC for processing data
  1. value domain:
    * `true` - Use transaction
    * `false` - Not use transaction
  1. default value: `false`
* `transaction_isolation`(**`!!str`**): Set the transaction isolation over JDBC
  * `READ_COMMITTED`, `READ_UNCOMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`
  1. default value: as default value of JDBC driver

```yaml
- _config_ : {
    build_operation: [ "REFRESH" ],
    clean_operation: [ "DELETE" ],
    decorator: "decorator_name",
    transaction: false,
    transaction_isolation: "REPEATABLE_READ"
}
```

### !sql!table

#### Simple definition
* You must use tag of `!sql!table table_name` to indicate the definition of data for a table
* You may define data with or without columns' name.
* The node type of YAML for data is **sequence**

```yaml
- !sql!table tab_1 : [
  # With column name
  { col_1: 10, col_2: "String Value", col_3: !!Timestamp "2010-05-05 10:20:35+08" },
  # Without column name
  [ 20, "String Value", !!Timestamp "2010-05-06 10:20:35+08" ]
]
```

#### Complex definition
You can use complex definition to:
  1. Override the configuration defined at document-level
  1. Set default name of columns
  1. Set default usage of key to target row to be updated or removed

* `_config_` - The configuration section for this table
  * `key`(**`!!seq`**): defines the key used to target row
  * `columns`(**`!!seq`**): defines the default sequence of columns for data without column name
* `_data_` - The data section for this table, as **`!!seq`** of YAML, see simple definition

```yaml
- !sql!table tab_2 : {
    _config_ : {
        key: [ "id_1", "id_2" ],
        columns: [ "col_1", "col_2", "col_3", "col_4" ]
    },
    # Data definitions
    _data_ : [
        { col_1: 20, col_2: 40, col_3: "Thing" },
        [ "c1", 20, 40, 50 ]
    ]
}
```

#### Inject value by lambda expression
The engine supports the value of column from lambda expression([java.util.function.Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)).

* `!jdata-unit-test:value,1.0:function` - The name which is registered with a instance of `java.util.function.Supplier`

```yaml
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !jvalue! tag:jdut.mikelue.guru:value:1.0/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
- !sql!table tabl_3 : [
  {
    col_2: !jvalue!function "value_1",
  }
]
```

```java
YamlConductor.build(
    builder -> builder
        .putFunction("value_1", () -> 30);
);
```

### !sql!code
* You should use `!sql!statement` or `!sql!jdbcfunction` to indicate the SQL or JDBC function to be executed
  * The engine would try to detect the type of code
* The node type of YAML is **`!!str`**

```yaml
- !sql!code {
    build_operation: !sql!statement
        INSERT INTO tab_1(col_1, col_2, col_3)
        VALUES(10, '3323', 20)
    build_operation: !sql!jdbcfunction "func_1"
}
```

```java
YamlConductor.build(
    builder -> builder
        .putJdbcFunction(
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
- _config_ {
    build_operation: "insert_and_check"
}
```

```java
YamlConductor.build(
    builder -> builder
        .putOperation(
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
- _config_ : {
    decorator: "coffee_decorate",
}
```

```java
YamlConductor.build(
    builder -> builder
        .putDecorate(
            "value_1",
            (tableDef, data) -> {
                /* Your decoration of data grain */
            }
        );
);
```

## Data Types
See [data types between SQL and YAML](https://github.com/mikelue/jdata-unit-test/wiki/Internal-Mechanism#data-types-between-sql-and-yaml)

### Scalar Types
| YAML Type   | Accept type of JDBC                                                             | Misc                         |
|-------------|---------------------------------------------------------------------------------|------------------------------|
| !!binary    | BINARY, BLOB, LONGVARBINARY, VARBINARY                                          | *1 as base64 |
| !!bool      | BIT, BOOLEAN,<br>TINYINT, SMALLINT, INTEGER, BIGINT,<br>DECIMAL, NUMERIC, REAL,<br>DOUBLE, FLOAT | True - 1<br>False - 0           |
| !!float     | DECIMAL, DOUBLE, FLOAT, REAL, NUMERIC                                           | *1           |
| !!int       | TINYINT, SMALLINT, INTEGER, BIGINT,<br> NUMERIC, DECIMAL, REAL,<br> DOUBLE, FLOAT                           | *1           |
| !!null      | any type                                                                           |                              |
| !!str       | CHAR, VARCHAR, LONGVARCHAR,<br> NCHAR, NVARCHAR, LONGNVARCHAR,<br> CLOB, NCLOB          |                              |
| !!timestamp | DATE, TIME, TIMESTAMP                                                           | *1          |

`*1` - Could be converted to text-type of SQL

### Special Types
**ARRAY**, **DISTINCT**, **JAVA_OBJECT**, **OTHER**, **REF**, **REF_CURSOR**, **ROWID**, **SQLXML**, **STRUCT**, **TIME_WITH_TIMEZONE**

## Examples

### Simple data definitions
```yaml
%TAG !dbtype! tag:jdut.mikelue.guru:jdbcType:1.8/
%TAG !jvalue! tag:jdut.mikelue.guru:value:1.0/
%TAG !sql! tag:jdut.mikelue.guru:sql:1.0/

---
- !sql!table tab_1 : [
  # With column name
  { col_1: 10, col_2: "String Value", col_3: !!Timestamp "2010-05-05 10:20:35+08" },
  # Without column name
  [ 20, "String Value", !!Timestamp "2010-05-06 10:20:35+08" ],
]

- !sql!table tab_2 : [
  { col_1: 10, col_2: "String Value", col_3: !!Timestamp "2010-05-05 10:20:35+08" },
  [ 20, "String Value", !!Timestamp "2010-05-06 10:20:35+08" ],
]
```

## References
* [YAML 1.1](http://yaml.org/spec/1.1/)
* [SnakeYaml](https://bitbucket.org/asomov/snakeyaml)
* [YAML Tag Repository](http://yaml.org/type/index.html)

