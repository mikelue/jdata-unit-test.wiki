### Data types between SQL and YAML
When building SQL for value of parameter, the engine would obey the type information from database schema, and try to convert value of YAML to the most compatible method of `javax.sql.PreparedStatement.setXXX`

### Key of row
In order to execute `DELETE` or `UPDATE` more precisely, following priority for looking up key is applied to build `WHERE` statement:
  1. **primary key**
  1. **unique index** with least number of columns and all of their value have non-null value
    * Choose first constraint(order by ascending of constraints' name) if there are multiple constraints with the same number of columns
  1. **unique index** with least number of columns and may have null value
    * Choose first constraint(order by ascending of constraints' name) if there are multiple constraints with the same number of columns
  1. Use the all of the data defined to build **WHERE** statement

### How the jdata-unit-test to build and execute SQL
1. Executes before decorator for data grain
1. Shape the statement for data grain
1. Executes statement
1. Executes after decorator for data grain
