* [Value replacement](#value-replacement)
* [Default value](#default-value)

## Value replacement
```java
/**
 * The decorate to replace string by assigned value
 */
DataGrainDecorate replaceDecorate = FieldReplacementDecorate.build(
    builder -> builder
        .addReplacement("[V1]", () -> 10); // Replacement by java.util.function.Supplier
        .addReplacement("[V1]", "Another Value"); // Replacement by object
        .addReplacement(dataField -> dataField.getColumnName().equals("col_9"), "Another Value"); // Replacement by predict of datafield
);
```
## Default value
You can replace value of null for dedicated column of table.

```java
/**
 * The decorate to replace null value by assigned value(for a column of table)
 */
DataGrainDecorate defaultValueDecorate = DefaultValueDecorate.build(
    builder -> builder
        .addDefaultValue("tab_1", "col_1", 20)
        .addDefaultValue("tab_1", "col_1", () -> "VG-1")
);
```
