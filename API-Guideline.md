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
        new HashMap<String, Object>() {{
          put("col_1", 30);
          put("col_2", 9L);
          put("col_3", "Staff");
        }}
      )
  )
  .build();
```

## Injection of value builder and variable
```java
import idv.mikelue.jdut.value.ValueBuilder;

public class MyValueBuilder implements ValueBuilder {
  public Object buildValue(TablePile tablePile, int rowIndex, String columnName)
  {
    return 20;
  }
}

ValueBuilderFactory factory = new ValueBuilderFactory()
  .addBuilder(new MyValueBuilder())
  .addBuilder("instance-1", new MyValueBuilder())
  .addBuilder("instance-2", new MyValueBuilder());

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.setValueBuilderFactory(factory);
dataProcessor.setVariables(
  new HashMap() {{
    put("var-1", 20);
    put("var-2", "thing-1");
  }}
);

```