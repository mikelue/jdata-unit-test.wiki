## Build/Clean data by low-level JDBC API
```java
package idv.mikelue.jdut.core;

@FunctionalInterface
public interface DataSourceDataShape {
  public void process(DataSource dataSource);
}

```

```java
public class MySampleData {
  /**
   * Implementation of DataSourceDataShape function
   */
  public static void buildData(DataSource dataSource)
  {
    /* You code to use JDBC for building data */
  }
  /**
   * Implementation of DataSourceDataShape function
   */
  public static void cleanData(DataSource dataSource)
  {
    /* You code to use JDBC for cleaning data */
  }
}

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.buildData(MySampleData::buildData);

try {
  /* Testing code of yours */
} finally {
  dataProcessor.cleanData(MySampleData::cleanData);
}
```

## Builds data pile by API
DataGrain - The minimal data unit to be processed, which like a row of table.
  1. Mandate information - table name, column name, and act type
  2. Optional information - Column type

```java
import idv.mikelue.jdut.datagrain.*;
import idv.mikelue.jdut.operate.ActTypes;
import java.sql.Types;

DataGrain dataGrain = new DataGrain.Builder("tab_car")
  .put("car_id", 1)
  .put("car_name", "GTK-001")
  .put("car_type", 1, Types.TINYINT) // With dedicated typing
  /**
   * Lazy building for data of cell
   */
  .put("car_name",
    () -> "A" + "B"
  )
  // :~)
  .operate(ActTypes.INSERT)
  .build();

DataGrain sqlDataGrain = SqlDataGrain.build("INSERT INTO tab_car VALUES(30, 'CCO-091', 3)");

DataPile dataPile = new DataPile.Builder()
  .add(dataGrain)
  .add(sqlDataGrain)
  /**
   * Lazy building for data grain
   */
  .add(
    () -> new DataGrain.Builder("tab_car")
      .put("car_id", 1)
      .put("car_name", "GTK-001")
      .put("car_type", 1, Types.TINYINT) // With dedicated typing
      .operate(ActTypes.INSERT)
      .build()
  )
  // :~)
  .build();

/**
 * Put a batch of data manipulation or transaction into conductor
 */
DataConductor dataConductor = new DataConductor.Builder()
  .add(dataPile) // default configuration of conduct for data
  .add(
    dataPile,
    new DataConductor.Config.Builder()
      .batch(true)
      .transaction(true)
      .transactionIsolation(java.sql.Connection.TRANSACTION_REPEATABLE_READ)
  ).build();

JdbcDataShape buildDataShape = dataConductor.buildDataShape();
JdbcDataShape cleanDataShape = dataConductor.buildDataShape(
  DataGrainDecorator.as(ActTypes.DELETE)
);

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.buildData(conductorDataShape::process);

try {
  /* Testing code of yours */
} finally {
  dataProcessor.cleanData(cleanDataShape::process);
}
```

## Decoration of data grain
```java
import idv.mikelue.jdut.datagrain.*;
import idv.mikelue.jdut.datagrain.decorate.*;

DataGrain dataGrain = new DataGrain.Builder("tab_car")
  .put("car_id", "$var_1$")
  .put("car_name", "$99$")
  .build()
  .as(
    new ReplaceDataGrainDecorator.build()
      .put("$var_1$", "abc")
      .put("$var_2$", "def")
      .build()
  ).as(
    /**
     * Lazy building for DataGrainDecorator
     */
    () -> new ReplaceDataGrainDecorator.build()
      .put("$var_1$", "abc")
      .put("$var_2$", "def")
      .build()
    //:~)
  );

DataPile dataPile = new DataPile.Builder()
  .add(dataGrain)
  .build()
  .as(
    new ReplaceDataGrainDecorator.build()
      .put("$var_1$", "abc")
      .put("$var_2$", "def")
      .build()
  );
```

## Loads YAML file and build/clean data
```java
import idv.mikelue.jdut.*;

/**
 * dataSource - javax.sql.DataSource
 * input - InputStream, Reader, or String
 */
YamlDataPileLoader yamlLoader = new YamlDataPileLoader(dataSource);
List<DataPile> dataPiles = yamlLoader.loadDataPiles(input);

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.buildData(dataPiles);

try {
  /* Testing code of yours */
} finally {
  dataProcessor.cleanData(dataPiles);
}
```


## Injection of value builder and variable
```java
import idv.mikelue.jdut.value.ValueFunction;

public class MyValueBuilder implements ValueFnnction {
  public Object buildValue(TablePile tablePile, int rowIndex, String columnName)
  {
    return 20;
  }
}

ValueInjectionFactory valueFactory = ValueInjectionFactoryBuilder.simple()
  .putValueFunction("instance-1", new MyValueBuilder()) // Indexed by instance name
  .putVariable("var-1", 20)
  .putVariable("var-2", 20)
  .build();

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.setValueBuilderFactory(valueFactory);

/* ... */

```