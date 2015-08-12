The pre-defined operations would try to use vender-specific operations.

You may override your own vender-specific operations.

```java

VenderOperationFacotry.register(
    /**
     * Implement the lambda expression which is called for selection of operation.
     */
    (java.sql.DatabaseMetaData databaseMetaData, currentOperation) -> {
        if (databaseMetaData.getDriverName().contains("oracle.jdbc")) {
            /**
             * Override insert operation of pre-defined one
             */
            if (currentOperation.equals(DataGrainOperations.INSERT)) {
                return (conn, dataRows) -> {
                };
            }
        }

        // Nothing changed
        return currentOperation;
    }
)

```