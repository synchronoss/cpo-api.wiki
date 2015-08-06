# Enhancements
## Factory Cleanup
* move `getCpoTrxAdapter` to `CpoAdapterFactory`
## JTA
## More abstractions
* `JdbcCpoAdapter`, `JdbcCpoTrxAdapter`, and `JdbcCpoXaAdapter` differ only by commit logic. 
* Need to abstract out the committable logic so that it can be passed into a base class and streamline 
the code by removing a bunch of if tests. 