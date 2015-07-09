# Loads YAML file and build/clean data
```java
import idv.mikelue.jdut.*;

/**
 * dataSource - javax.sql.DataSource
 * input - InputStream, Reader, or String
 */
YamlDataLoader yamlLoader = new YamlDataLoader(dataSource);
DataSetDefinition dataSetDefinition = yamlLoader.loadsData(input);

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.buildData(dataSetDefinition);

/* Testing code of yours */

dataProcessor.cleanData(dataSetDefinition);
```
