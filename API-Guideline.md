## Build/Clean data by low-level JDBC API
```java
package idv.mikelue.jdut.core;

@FunctionalInterface
public interface DataSourceDataShape extends Consumer<DataSource> {
  public void acceptDataSource(DataSource dataSource) throws SQLException;
}

```

```java
/**
 * By DataSourceConsumer
 */
dataProcessor.buildData(
  (DataSource dataSource)-> {}
);

try {
  /* Testing code of yours */
} finally {
  /**
   * By DataSourceConsumer
   */
  dataProcessor.cleanData(
      (DataSource dataSource)-> {}
  );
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

DataGrain dataGrainByDefine = DataGrain.build(
  builder -> builder
    .table("tab_1")
    .put("car_id", 1)
    .put("car_name", "GTK-001")
    .put("car_type", 1, Types.TINYINT) // With dedicated typing
    /**
     * Lazy building for data of cell
     */
    .put("car_name",
      () -> "A" + "B"
    )
    .operateOnBuild(INSERT)
    .operateOnClean(DELETE)
    // :~)
)
DataGrain dataGrainByJdbc = DataGrain.build(
  builder -> builder
    .put("car_id", 1)
    .put("car_name", "GTK-001")
    .put("car_type", 1, Types.TINYINT) // With dedicated typing
    .operateOnBuild(
      JdbcContext.<PreparedStatement>.build(
        builder -> builder
          .creator(
            context -> {
              context.getJdbcObject().prepareStatement(
                "INSERT INTO tab_a(col_1, col_2) VALUES(?, ?)",
                Statement.RETURN_GENERATED_KEYS
              )
            }
          )
          .executor(
              context -> {
                PreparedStatement stat = context.getJdbcObject();

                stat.setString(1, context.getDataGrain().<String>getValue("car_id"));
                stat.setInt(2, context.getDataGrain().<Integer>getValue("car_weight"));
                stat.setInt(3, context.getDataGrain().<Integer>getValue("car_size"));
                stat.executeUpdate();

                try (
                  ResultSet generatedKeys = statement.getGeneratedKeys()
                ) {
                  generatedKeys.next();
                  context.setAttribute("added_id", generatedKeys.getLong(1));
                }
              }
          )
      )
    )
    .operateOnClean(
      JdbcContext.<Statement>.build(
        builder -> builder
          .creator(JdbcObjCreatorByConnection::creatorOfStatement)
          .executor(
              context -> {
                Statement stat = context.getJdbcObject();
                stat.executeUpdate(1, "DELETE FROM tab_a WHERE id = " + context.getAttribute("added_id"));
              }
          )
    )
)

DataGrainPile dataGrainPile_1 = DataGrainPile.build(
  builder -> builder
    .add(dataGrainByDefine)
    .add(dataGrainByJdbc)
    .batch(
      builder -> builder
        .operateOnBuild(
          JdbcContext.<PreparedStatement>.build(
            builder -> builder
              .creator(
                context -> {
                  context.getJdbcObject().prepareStatement(
                    "INSERT INTO tab_a(col_1, col_2) VALUES(?, ?)"
                  )
                }
              )
              .executor(
                  context -> {
                    PreparedStatement stat = context.getJdbcObject();

                    stat.setString(1, context.getDataGrain().<String>getValue("car_id"));
                    stat.setInt(2, context.getDataGrain().<Integer>getValue("car_weight"));
                    stat.setInt(3, context.getDataGrain().<Integer>getValue("car_size"));
                    stat.addBatch();
                  }
              )
          )
        )
    )
);

DataGrainPile dataGrainPile_2 = DataGrainPile.build(
  builder -> builder
    .add(dataGrainByDefine)
    .add(dataGrainByJdbc)
    .operateOnBuild(INSERT)
    .operateOnClean(DELETE)
    .match
    .batch()
);

NativeSql nativeSql_1 = nativeSql.build(
  builder -> builder
    .operateOnClean(
      JdbcContext.execute("DELETE FROM tab_a2");
    )
);

DataContext dataContext = DataContext.build(
  builder -> builder
    .add(dataGrainPile_1)
    .add(dataGrainPile_2)
    .add(nativeSql)
    /**
     * Lazy building for data grain
     */
    .add(
      () -> DataGrain.build()
        .put("car_id", 1)
        .put("car_name", "GTK-001")
        .put("car_type", 1, Types.TINYINT) // With dedicated typing
        .operate(ActTypes.INSERT)
        .build()
    )
    // :~)
);

/**
 * Set-up the boundary of transaction into conductor
 */
DataConductor dataConductor = DataConductor.build(
  builder -> builder
    .add(dataContext_1) // default configuration of conduct for data
    .add(
      dataContext_2,
      DataConductor.Config.build(
        builder -> builder
          .transaction(true)
          .transactionIsolation(java.sql.Connection.TRANSACTION_REPEATABLE_READ)
      )
    )
)

DataProcessor dataProcessor = new DataProcessor(dataSource);
dataProcessor.buildData(dataConductor::buildData);

try {
  /* Testing code of yours */
} finally {
  dataProcessor.cleanData(dataConductor::cleanData);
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
