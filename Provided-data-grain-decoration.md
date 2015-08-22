* [Value replacement](#value-replacement)
* [Default value](#default-value)

## Value replacement
```java
/**
 * The decorate to replace string by assigned value
 */
DataGrainDecorator replaceDecorate = ReplaceFieldDataDecorator.build(
    builder -> builder
        .replaceWith(30, 90); // Replacement by object
        .replaceWith("[V1]", () -> 10); // Replacement by java.util.function.Supplier
        .replaceWith(dataField -> dataField.getColumnName().equals("col_9"), "Another Value"); // Replacement by predict of datafield
);
```
## Default value
You can replace value of null for dedicated column of table.

```java
/**
 * The decorate to replace null value by assigned value(for a column of table)
 */
DataGrainDecorator defaultValueDecorate = DefaultValueDecorator.build(
    builder -> builder
        .addDefaultValue("tab_1", "col_1", 20)
        .addDefaultValue("tab_1", "col_1", () -> "VG-1")
);
```
