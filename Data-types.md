## Data types of API
The API would use the type of value to decide usage of `setXXX` methods provided by [PreparedStatement](https://docs.oracle.com/javase/8/docs/api/java/sql/PreparedStatement.html).

### Notes
For [java.util.Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html), the engine would use `setTimestamp()` of PreparedStatement.

For the data of not-detected setXXX method, `setObject` is the final decision of PreparedStatement.

## Data types of YAML
1. The engine for loading of YAML would build the data into `DataGrain`, so the mapping of types is between YAML and java.
1. You may assign desired type of data of YAML to Java value.

```yaml
%TAG !dbtype! !jdbc:type,1.8:
%TAG !jvalue! !jdata-unit-test:value,1.0:
%TAG !sql! !sql:default,1.0:

- !sql!table tab_1 : [
  # With column name
  { col_1: !dbtype!smallint 10, col_2: "String Value", col_3: !dbtype!timestamp "2010-05-05 10:20:35+08" },
]
```

### Scalar Types
| YAML Type(default type of JDBC)   | Accept type of JDBC                                                             | Misc                         |
|-------------|---------------------------------------------------------------------------------|------------------------------|
| !!binary(VARBINARY)    | BINARY, BLOB, LONGVARBINARY, VARBINARY                                          | *1 as base64 |
| !!bool(BOOLEAN)      | BIT, BOOLEAN,<br>TINYINT, SMALLINT, INTEGER, BIGINT,<br>DECIMAL, NUMERIC, REAL,<br>DOUBLE, FLOAT | True - 1<br>False - 0           |
| !!float(DOUBLE)     | DECIMAL, DOUBLE, FLOAT, REAL, NUMERIC                                           | *1           |
| !!int(INTEGER)       | TINYINT, SMALLINT, INTEGER, BIGINT,<br> NUMERIC, DECIMAL, REAL,<br> DOUBLE, FLOAT                           | *1           |
| !!null(null value)      | doesn't matter
| !!str(VARCHAR)       | CHAR, VARCHAR, LONGVARCHAR,<br> NCHAR, NVARCHAR, LONGNVARCHAR,<br> CLOB, NCLOB          |                              |
| !!timestamp(TIMESTAMP) | DATE, TIME, TIMESTAMP                                                           | *1          |

`*1` - Could be converted to text-type of SQL

For `NUMERIC` and `DECIMAL`, the value would be converted into [BigDecimal](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html).

### Special Types
You may use named value function to create data of following types.

## Data types of API
The API would use the type of value to decide usage of `setXXX` methods provided by [PreparedStatement](https://docs.oracle.com/javase/8/docs/api/java/sql/PreparedStatement.html).

### Notes
For [java.util.Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html), the engine would use `setTimestamp()` of PreparedStatement.

For the data of not-detected setXXX method, `setObject` is the final decision of PreparedStatement.

## Data types of YAML
1. The engine for loading of YAML would build the data into `DataGrain`, so the mapping of types is between YAML and java.
1. You may assign desired type of data of YAML to Java value.

```yaml
%TAG !dbtype! !jdbc:type,1.8:
%TAG !jvalue! !jdata-unit-test:value,1.0:
%TAG !sql! !sql:default,1.0:

- !sql!table tab_1 : [
  # With column name
  { col_1: !dbtype!smallint 10, col_2: "String Value", col_3: !dbtype!timestamp "2010-05-05 10:20:35+08" },
]
```

### Scalar Types
| YAML Type(default type of JDBC)   | Accept type of JDBC                                                             | Misc                         |
|-------------|---------------------------------------------------------------------------------|------------------------------|
| !!binary(VARBINARY)    | BINARY, BLOB, LONGVARBINARY, VARBINARY                                          | *1 as base64 |
| !!bool(BOOLEAN)      | BIT, BOOLEAN,<br>TINYINT, SMALLINT, INTEGER, BIGINT,<br>DECIMAL, NUMERIC, REAL,<br>DOUBLE, FLOAT | True - 1<br>False - 0           |
| !!float(DOUBLE)     | DECIMAL, DOUBLE, FLOAT, REAL, NUMERIC                                           | *1           |
| !!int(INTEGER)       | TINYINT, SMALLINT, INTEGER, BIGINT,<br> NUMERIC, DECIMAL, REAL,<br> DOUBLE, FLOAT                           | *1           |
| !!null(null value)      | doesn't matter
| !!str(VARCHAR)       | CHAR, VARCHAR, LONGVARCHAR,<br> NCHAR, NVARCHAR, LONGNVARCHAR,<br> CLOB, NCLOB, SQLXML          |                              |
| !!timestamp(TIMESTAMP) | DATE, TIME, TIMESTAMP                                                           | *1          |

`*1` - Could be converted to text-type of SQL

For `NUMERIC` and `DECIMAL`, the value would be converted into [BigDecimal](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html).

### Special Types
You may use named value function to create data of following types.

**ARRAY**, **DISTINCT**, **JAVA_OBJECT**, **OTHER**, **REF**, **REF_CURSOR**, **ROWID**, **STRUCT**
**ARRAY**, **DISTINCT**, **JAVA_OBJECT**, **OTHER**, **REF**, **REF_CURSOR**, **ROWID**, **STRUCT**
