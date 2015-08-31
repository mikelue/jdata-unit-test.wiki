## Buid/Clean with YAML format of data

```java
// dataConductor - guru.mikelue.jdut.DataConductor

YamlConductorFactory yamlConductor = YamlConductorFactory.build(
    dataConductor,
    builder -> builder
        // The factory of operation
        .operationFactory(defaultOperationFactory)
        // The optional file loader for convertion string of file name to InputStream or Reader
        .resourceLoader((fileName) -> new FileReader(fileName))
        .putOperation(
            "INSERT_AND_CHECK",
            (connection, dataRows) -> { /* Your database operations */ }
        );
        .putDecorate(
            "[V1]",
            (tableDef, dataRows) -> { /* Your data decoration */ }
        )
        .putJdbcFunction(
            "func_1",
            connection -> { /* Your code of JDBC */ }
        )
);

DuetConductor testConductor_1 = yamlConductor.conductNamedResource(
    "org/your/package/CarDaoTest-addNew.yaml",
    /**
     * You could overrides configuration of YamlConductorFactory
     */
    configure -> configure
        .operationFactory(defaultOperationFactory)
        .resourceLoader((fileName) -> new FileReader(fileName))
        .putOperation(
            "INSERT_AND_CHECK",
            (connection, dataRows) -> { /* Your database operations */ }
        )
        .putDecorate(
            "[V1]",
            (tableDef, dataRows) -> { /* Your data decoration */ }
        )
        .putJdbcFunction(
            "func_1",
            connection -> { /* Your code of JDBC */ }
        );
    // :~)
);

// Use Yaml.DEFAULT_TAGS as tagging definition of YAML
DuetConductor testConductor_2 = yamlConductor.conduct(
   "- !sql!table tab_1: {" +
   "  col_1: 40, col_2: \"VGA-1\"" +
   "}"
);

testConductor_1.build();
testConductor_2.build();

try {
    /* Your testing code */
} finally {
    testConductor_2.clean();
    testConductor_1.clean();
}
```
