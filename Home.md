# Enhancements

## Factory Cleanup
* move `getCpoTrxAdapter` to `CpoAdapterFactory`

## JTA
* Create a CpoXaAdapter interface that extends CpoAdapter and XA Resource
* Create JdbcCpoXaAdapter which implements CpoXaAdapter

## More abstractions
* `JdbcCpoAdapter`, `JdbcCpoTrxAdapter`, and `JdbcCpoXaAdapter` differ only by commit logic. 
* Need to abstract out the committable logic so that it can be passed into a base class and streamline 
the code by removing a bunch of if tests. 