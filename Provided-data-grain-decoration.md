* [Value replacement](#value-replacement)
* [Multiple decoration(chaining)](#chaining-of-data-grain-decoration)

## Value replacement
```java
/**
 * The decorate to replace string by assigned value
 */
DataGrainDecorate replaceDecorate = ValueReplacementDecorate.build(
    builder -> builder
        .addReplacement("[V1]", () -> 10); // Replacement by java.util.function.Supplier
        .addReplacement("[V1]", "Another Value"); // Replacement by object
);
```
### Chaining of data grain decoration
* You could use method of `DataGrainDecoration.chain()` to chain multiple decorations.

```java
DataGrainDecorate dataGrainDecorate_1 = (tableDef, data) -> {
    /* Your decoration...*/
}
DataGrainDecorate dataGrainDecorate_2 = (tableDef, data) -> {
    /* Your decoration...*/
}

DataGrainDecoration chainedDecorate = dataGrainDecorate_1.chain(dataGrainDecorate_2);
```
