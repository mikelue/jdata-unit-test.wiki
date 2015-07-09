**Drafting**

## Why choose YAML as sample data for testing
1. The format could be edit by any of your favor editors.
1. The format could be maintained in VCS.
1. The [alias](http://yaml.org/spec/1.1/#alias/information%20model) of YAML, which benefits editing data of PK and FK.

## Document
### Tags
Every document should define namespace(tag) of YAML:
```yaml
%TAG !dbtype! !jdbc:type,1.8:
%TAG !jvalue! !jdata-unit-test:value,1.0:
%TAG !sql! !sql:default,1.0:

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

### Operations of data
  * For some operations, such as `UPDATE` or `DELETE`, the engine would look for the most sensible key of the table to indicate target row to be modified or removed.
  * The priority of looking for key of table: [Key of row](https://github.com/mikelue/jdata-unit-test/wiki/Internal-Mechanism#key-of-row)

### Data Types
See [data types between SQL and YAML](https://github.com/mikelue/jdata-unit-test/wiki/Internal-Mechanism#data-types-between-sql-and-yaml)

#### Scalar Type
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

### `_config`_
The configuration for data processing.

* `build_operations`(**`!!seq`**): The operations for building data, could be multiple operations(executed in sequence defined)
  1. value domain:
    * **INSERT** - Use **INSERT INTO** statement of SQL to process data
    * **UPDATE** - Use **UPDATE <table_name>** statement of SQL to process data
    * **DELETE** - Use **DELETE <table_name>** statement of SQL to process data, **WHERE** expression would be used
    * **DELETE_ALL** - Use **DELETE <table_name>** statement of SQL to process data(without **WHERE** condition)
    * **TRUNCATE_TABLE** - Use **TRUNCATE TABLE <table_name>** statement of SQL to process data
    * **REFRESH** - If the **UPDATE <table_name>** has no effect, this operation would use **INSERT INTO** statement to process data
    * **NONE** - Do nothing
  1. default value: `REFRESH`
* `clean_operations`(**`!!seq`**): The operations for cleaning data, could be multiple operations(executed in sequence defined)
  1. value domain:
    * Is same as `build_operations`
  1. default value: `DELETE`
* `repeat`(**`!!int`**): Execute the data operation over multiple times
  1. default value: 1
* `batch`(**`!!bool`**): Use the function of JDBC by batching
  1. default value: `false`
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
    build_operations: [ "REFRESH" ],
    clean_operations: [ "DELETE" ],
    repeat: 1,
    batch: false,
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
  * `build_operations`(**`!!seq`**): As same as the configuration of document-level, but this would override the value defined before
  * `clean_operations`(**`!!seq`**): As same as the configuration of document-level, but this would override the value defined before
  * `repeat`(**`!!int`**): As same as the configuration of document-level, but this would override the value defined before
  * `key`(**`!!seq`**): defines the key used to target row
  * `columns`(**`!!seq`**): defines the default sequence of columns for data without column name
* `_data_` - The data section for this table, as **`!!seq`** of YAML, see simple definition

```yaml
- !sql!table tab_2 : {
    _config_ : {
        build_operations: [ "REFRESH" ],
        clean_operations: [ "DELETE" ],
        repeat: 1,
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

#### Inject/Build value of column
The engine supports the value of column from injection, which could be the pre-defined Java class, instance, or variable.

* `!jdata-unit-test:value,1.0:class` - The value would be built by implementation of interface `idv.mikelue.jdut.value.ValueBuilder`
* `!jdata-unit-test:value,1.0:instance` - The value would be built by instance of interface `idv.mikelue.jdut.value.ValueBuilder`, which is registered into `idv.mikelue.jdut.value.ValueFactory`
* `!jdata-unit-test:value,1.0:varname` - The value would be injected by `idv.mikelue.jdut.value.ValueFactory#getVariable`

```yaml
%TAG !dbtype! !jdbc:type,1.8:
%TAG !jvalue! !jdata-unit-test:value,1.0:
%TAG !sql! !sql:default,1.0:

---
!sql!table tabl_3 : [
    col_1: !jvalue!class "your.package.ValueBuilderImpl",
    col_2: !jvalue!instance "yourinstancename",
    col_3: !jvalue!var "varname"
]
```

### !sql!statement
* You must use `!sql!statement` to indicate the native SQL to be executed.
* The node type of YAML is **`!!str`**

```yaml
- !sql!statement
  INSERT INTO tab_1(col_1, col_2, col_3)
  VALUES(10, '3323', 20)
```

## Examples

### Simple data definitions
```yaml
%TAG !dbtype! !jdbc:type,1.8:
%TAG !jvalue! !jdata-unit-test:value,1.0:
%TAG !sql! !sql:default,1.0:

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
