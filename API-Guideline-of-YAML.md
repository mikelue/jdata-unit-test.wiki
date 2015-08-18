## Buid/Clean with YAML format of data

```java
// dataConductor - guru.mikelue.jdut.DataConductor

YamlConductor yamlConductor = YamlConductor.build(
    dataConductor, // The required conductor to database
    builder -> builder
        // The optional file loader for convertion string of file name to InputStream or Reader
        .resourceLoader((fileName) -> new FileReader(fileName))
        .putOperation("INSERT_AND_CHECK",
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

TestConductor testConductor_1 = yamlConductor.conductNamedResource(
    "org/your/package/CarDaoTest-addNew.yaml",
    /**
     * Overrides configuration of Yaml.Conductor.build for this conduction
     */
    configure -> configure
        .fileLoader((fileName) -> new FileReader(fileName))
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
TestConductor testConductor_2 = yamlConductor.conduct(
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
