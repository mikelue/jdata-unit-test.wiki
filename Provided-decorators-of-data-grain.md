* [Value replacement](#value-replacement)
  * [Default value](#default-value)
* [Not-defined column](#not-defined-column)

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
### Default value
You can replace value with null-value checking

* **DataFieldPredicates.nullValue(tableName, columnName)** - Builds a predicate to check null value for a column on table
* **DataFieldPredicates::nonSupplier** - A predicate to check if the data of field doesn't comes from [Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)
  * This is used if you don't want to load data before the processing of operator

```java
// builder - builder of ReplaceFieldDataDecorator.build()

builder -> builder
    .replaceWith(DataFieldPredicates.nullValue("tab_1", "col_1"), "DEFAULT-VALUE")
```

## Not defined column
You may use **DataGrainDecorator.predicate** to build a decorator with not-defined column.

```java
DtatGrainDecorator decorator = (rowBuilder -> rowBuilder.field("col_1", -1))
    .predicate(DataRowBuilderPredicates.notExistingColumn("tabl_1", "col_1"));
```

See [Predicate.and(), .or()](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html)
