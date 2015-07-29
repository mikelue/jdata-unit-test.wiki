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

DataGrainPile dataGrainPile = new DataGrainPile.Builder()
  .add(dataGrain)
  .add(dataGrain)
  .add(dataGrain)
  .build();

NativeSql nativeSql_1 = nativeSql.build("INSERT INTO tab_car VALUES(30, 'CCO-091', 3)");
NativeSql nativeSql_2 = nativeSql.build(
    () -> {
      return CurrentThreadContext.getConnection().preparedstatement("INSERT INTO tab_c2 VALUES(50, 'AAA', 4)");
    }
);

DataContext dataContext = new DataContext.Builder()
  .add(dataGrainPile)
  .add(nativeSql)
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
 * Set-up the boundary of transaction into conductor
 */
DataConductor dataConductor = new DataConductor.Builder()
  .add(dataContext) // default configuration of conduct for data
  .add(
    dataContext,
    new DataConductor.Config.Builder()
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
```

## Statement shaping
For every data grain, you could shape statement as you like.

```java
DataGrain dataGrain = new DataGrain.Builder("tab_car")
  .put("car_name", "$99$")
  .shapeStatement(
    (dataGrain) -> {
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
  public DataGrainBuilder decorate(DataGrain dataGrain)
  {
    Connection conn = CurrentThreadContext.getConnection();

    /* Get last added id of row */
  }
}
```
