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
  ActDataGrainDecorator.DELETE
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
You may decorate data before building of SQL or after execution(assume success) of SQL.

```java
import idv.mikelue.jdut.datagrain.*;
import idv.mikelue.jdut.datagrain.decorate.*;

DataGrain dataGrain = new DataGrain.Builder("tab_car")
  .put("car_id", "$var_1$")
  .put("car_name", "$99$")
  .build()
  .beforeAs(
    new ReplaceDataGrainDecorator.build()
      .put("$var_1$", "abc")
      .put("$var_2$", "def")
      .build()
  );

DataPile dataPile = new DataPile.Builder()
  .add(dataGrain)
  .build()
  .beforeAs(
    new ReplaceDataGrainDecorator.build()
      .put("$var_1$", "abc")
      .put("$var_2$", "def")
      .build()
  );
```

## Statement shaping
For every data grain, you could shape statement as you like.

```java
DataGrain dataGrain = new DataGrain.Builder("tab_car")
  .put("car_name", "$99$")
  .shapeStatement(
    (rowData) -> {
      PreparedStatement preparedStatement = CurrentThreadContext.getConnection().prepareStatement(
        "INSERT INTO tab_car VALUES(?, ?, ?)"
      );
      preparedstatement.setString(1, rowData.get("car_name").as(String.class));
      return preparedStatement;
    }
  )
  .build()
```

## Context access
For any data grain/decoration lazy processing, you may use context to access current conext information(by Thread Local), for example: database connection

* **Do not release any resource in context**

```java
import idv.mikelue.context.CurrentThreadContext;

public class RetrieveIdOfLastAddedData implements DataGrainDecorator {
  @Override
  public DataGrainBuilder decorate(DataGrain dataGrain, Map<String, CellValue> rowData)
  {
    Connection conn = CurrentThreadContext.getConnection();

    /* Get last added id of row */
  }
}
```
