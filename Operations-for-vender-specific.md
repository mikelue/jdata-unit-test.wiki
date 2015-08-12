The pre-defined operations would try to use vender-specific operations.

You may override your own vender-specific operations.

```java

VenderOperationFacotry.register(
    /**
     * Use java.util.function.BiPredicate<java.sql.DatabaseMetaData, DataOperation> to
     * confirm whether or not to use your operation
     */
    (databaseMetaData, currentOperation) ->
        databaseMetaData.getDriverName().contains("oracle.jdbc") &&
        currentOperation.equals(DataGrainOperations.INSERT),
    // :~)
    /**
     * Overriding operation
     */
    (conn, dataRows) -> {
        /* Your implementation of operation */
    }
    // :~)
)

```

**The first matched predicte would be selected for the vender-specific operation**