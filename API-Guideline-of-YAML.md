## Buid/Clean with YAML format of data

```java
// dataConductor - guru.mikelue.jdut.DataConductor

YamlConductor yamlConductor = YamlConductor.build(
    builder -> builder
        .dataConductor(dataConductor)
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
        );
);

yamlConductor.conductForBuild("org/your/package/CarDaoTest-addNew.yaml");
yamlConductor.conductForClean("org/your/package/CarDaoTest-addNew.yaml");
```
