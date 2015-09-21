## TOC
* [YamlConductorFactory](#set-up-yamlconductorfactory)
* [DuetConductor](#build-duetconductor)
* [Execute Test](#execute-test)

## Set-up YamlConductorFactory
* [ConductorConfig] - Bean as facade of configuration for conducting data

  The properties of this object are supported by engine's functions.  
  You may use this object to configure [YamlConductorFactory] or [YamlConductorFactory.conductResource()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/yaml/YamlConductorFactory.html#conductResource-java.lang.String-java.util.function.Consumer-) of it.

* [YamlConductorFactory] - The most important service to build an instance of [DuetConductor].

  This factory depends on [DataSource] fed by [build()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/yaml/YamlConductorFactory.html#build-javax.sql.DataSource-) method.  
  A optional object of [ConductorConfig] could be used to customize [DataGrainDecorator] or [JdbcFunction], etc,.

* [DefaultOperatorFactory] - The factory to retrieve [DataGrainOperator] by name.

  There are build-in operators defined in [DefaultOperators](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DefaultOperators.html).  
  See [[Provided data operations|Provided data operations]]

[DefaultOperatorFactory]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DefaultOperatorFactory.html
[ConductorConfig]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/ConductorConfig.html
[YamlConductorFactory]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/yaml/YamlConductorFactory.html
[DuetConductor]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DuetConductor.html
[DataSource]: https://docs.oracle.com/javase/8/docs/api/javax/sql/DataSource.html
[JdbcFunction]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/jdbc/JdbcFunction.html
[DataGrainDecorator]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/decorate/DataGrainDecorator.html
[DataGrainOperator]: http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/operation/DataGrainOperator.html

```java
// dataSource - The initialized data source

YamlConductorFactory yamlConductor = YamlConductorFactory.build(
    dataSource,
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
```
## Build DuetConductor
[DuetConductor] is a convenient interface for building/cleaning cycle of [unit test](https://en.wikipedia.org/wiki/Unit_testing).

The [ConductorConfig], has been set in [YamlConductorFactory], could be overrided by [YamlConductorFactory.conductResource()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/yaml/YamlConductorFactory.html#conductResource-java.lang.String-java.util.function.Consumer-) method.

```java
DuetConductor testConductor_1 = yamlFactory.conductNamedResource(
    "org/your/package/CarDaoTest-addNew.yaml",
    /**
     * You could overrides configuration of YamlConductorFactory
     */
    configure -> configure
        .putDecorate("add_value", your_decorator)
    // :~)
);

// Use Yaml.DEFAULT_TAGS as tagging definition of YAML
DuetConductor testConductor_2 = yamlConductor.conduct(
   YamlTags.DEFAULT_TAGS +
   "---\n" +
   "- !sql!table tab_1: {" +
   "  col_1: 40, col_2: \"VGA-1\"" +
   "}"
);
```

## Execute test
With [DuetConductor], you should call methods in events defined by [testing framework](https://en.wikipedia.org/wiki/List_of_unit_testing_frameworks#Java)

* [JUnit]
  * [build()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DuetConductor.html#build--) - Could be used in [@Before](http://junit.org/javadoc/latest/org/junit/Before.html) annotated method.
  * [clean()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DuetConductor.html#clean--) - Could be used in [@After](http://junit.org/javadoc/latest/org/junit/After.html) annotated method.

* [TestNG]
  * [build()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DuetConductor.html#build--) - Could be used in [@BeforeMethod](http://testng.org/javadocs/org/testng/annotations/BeforeMethod.html) annotated method.
  * [clean()](http://jdut.gh.mikelue.guru/apidocs/guru/mikelue/jdut/DuetConductor.html#clean--) - Could be used in [@AfterMethod](http://testng.org/javadocs/org/testng/annotations/AfterMethod.html) annotated method.

[JUnit]: http://junit.org/
[TestNG]: http://testng.org/doc/

Following code is an example by manual way
```java
testConductor_1.build();
testConductor_2.build();

try {
    /* Your testing code */
} finally {
    testConductor_2.clean();
    testConductor_1.clean();
}
```

