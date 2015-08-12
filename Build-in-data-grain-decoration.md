* [Value replacement](#value-replacement)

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