# System Design

The system will be designed to emulate a real ATM by displaying a &ldquo;virtual&rdquo; ATM interface. This will be implemented as a graphical Java Application making use of `swing` and other Java-based GUI toolkits.

The system must support multiple users with accounts and multiple users should be able to use it at once. Therefore, the Account and User records will be stored in a database which can be accessed via the public internet. I will probably choose to use `PostgreSQL` for running the database as this is a piece of software I have some experience with and is an advanced free and open-source database, proven as fit for serving business applications.

> There is a `JDBC Database Driver` that I can use to access and communicate with PostgreSQL Databases [here](http://www.postgresql.org/).