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

## Builds data by API
```java
import idv.mikelue.jdut.datapile.*;

DataPile dataPile = new DataPile.Builder()
  .config(
    new DataPile.Config.Builder()
      .buildOperations(DataOp.REFRESH)
      .cleanOperations(DataOp.DELETE)
      .repeat(1)
      .batch(false)
      .transaction(false)
      .transactionIsolation(java.sql.Connection.TRANSACTION_REPEATABLE_READ)
  )
  .addSql("INSERT INTO t_1 VALUES(1, 2)")
  .addTablePile(
    new TablePile.Builder("t_2")
      .config(
        new TablePile.Config.Builder()
          .buildOperations(DataOp.REFRESH)
          .cleanOperations(DataOp.DELETE)
          .repeat(1)
          .key("id")
          .columns("col_1", "col_2", "col_3")
      )
      .addRow(
        10, 2L, "address-1"
      )
      .addRow(
        new Row.Builder()
          .put("col_1", 30);
          .put("col_2", 9L);
          .put("col_3", "Staff")
      )
  )
  .build();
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

## Build/Clean data by low-level JDBC API
```java
public class MyDataBuilding implements JdbcDataProcessor {
  public void process(DataSource dataSource)
  {
    /* You code to use JDBC */
  }
}
public class MyDataCleaning implements JdbcDataProcessor {
  public void process(DataSource dataSource)
  {
    /* You code to use JDBC */
  }
}

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.buildData(new MyDataBuilding());

try {
  /* Testing code of yours */
} finally {
  dataProcessor.cleanData(new MyDataCleaning());
}
```
