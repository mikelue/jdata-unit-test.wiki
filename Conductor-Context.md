While the `DataConductor` is executing, you may access its current working object of [Connection](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html) by `CondcutorContext` object, which keeps the connection in [ThreadLocal](https://docs.oracle.com/javase/8/docs/api/java/lang/ThreadLocal.html).

A good example to use conductor context is **value function**, you may access current session of database while generating data of a field.

```java
Connection conn = ConductorContext.getCurrentConnection()
    .orElseThrow(() -> new Exception("NoContext"));

/* 1) Use of connection */
/* 2) Do not close it!! */

```

### Lazy loading of value function
Since conductor context is available only when it is executing, you should keep in mind that `DataGrainDecorator` shouldn't access `DataRow.Builder.getData(<field_name>)` to trigger the value function.

Instead, using `DataRow.Builder.getDataSupplier(<field_name>).isPresent()` to check whether or not the value comes from a value function.

### Multi-Threading
Since the `ConductorContext` uses `ThreadLocal` to implement the context, every `DataCondcutor` should provide separate `Connection` to the same value function.

**The `DataConductor` object is not thread-safe.**

### classes
* `guru.mikelue.jdut.DataConductor` - is responsible to initialize the conductor context
* `guru.mikelue.jdut.ConductorContext`