I found out some ways for "abstracting" the sql from us:

1. JDBC -  is an API for Java, which defines how a client may access a database.

2. ORM - basically the same as JDBC, but used for more complex data bases.

The trade off between these 2 is simplicity over performance.

While ORM is more abstract and give us more powerful tools, it is relatively "slower" than the basic JDBC when it comes to large & complex databases. 

See more here:

https://en.wikipedia.org/wiki/Java_Database_Connectivity

https://www.tutorialspoint.com/hibernate/orm_overview.htm

http://stackoverflow.com/questions/452385/what-java-orm-do-you-prefer-and-why

http://stackoverflow.com/questions/1575762/orm-technologies-vs-jdbc