## Main listeners
There are three main listeners to be used with

* `IInvokedMethodYamlFactoryListener` - Default listener for building/cleaning data per-method
* `ISuiteYamlFactoryListener` - Default listener for building/cleaning data per-suite
* `ITestContextYamlFactoryListener` - Default listeners for building/clean data per-test

You may extend the listeners to customize usage of [YAML API](https://github.com/mikelue/jdata-unit-test/wiki/API-Guideline-of-YAML).

## Example
Following example demonstrates the integration with [TestNG](http://testng.org/doc/index.html).

```java
package idv.you.sample;

@Listeners(IInvokedMethodYamlFactoryListener.class)
public class YourTest {
    /**
     * This method would look for YourTest-do1-yaml in folder idv/you/sample of classpath
     */
    @Test @JdutResource
    public void do1() {}

    /**
     * 1. This method would look for YourTest-do2-yaml in folder idv/you/sample of classpath.
     * 2. The building and cleaning of data would be at first and last testing on the method, correspondingly.
     */
    @Test(dataProvider="Do2")
    @JdutResource @TestNGConfig(oneTimeOnly=true)
    public void do2(int value) {}
    private Object[][] getDo2()
    {
        return new Object[][] {
            { 1 },
            { 2 },
        };
    }

    /**
     * Nothing would be built
     */
    @Test
    public void do3() {}
}
```
