### Data types between SQL and YAML
When building SQL for value of parameter, the engine would obey the type information from database schema, and try to convert value of YAML to the most compatible method of `javax.sql.PreparedStatement.setXXX`

### Key of row
In order to execute `DELETE` or `UPDATE` more precisely, following priority for looking up key is applied to build `WHERE` statement:
  1. Setting of key in `_config_`
  1. **primary key**
  1. **unique index** with least number of columns and all of their value have non-null value
    * Choose first constraint(as order of [DatabaseMetaData.getIndexInfo(...)](https://docs.oracle.com/javase/8/docs/api/java/sql/DatabaseMetaData.html#getIndexInfo-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-))
