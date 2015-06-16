# System Design

The system will be designed to emulate a real ATM by displaying a &ldquo;virtual&rdquo; ATM interface. This will be implemented as a graphical Java Application making use of `swing` and other Java-based GUI toolkits.

The system must support multiple users with accounts and multiple users should be able to use it at once. Therefore, the Account and User records will be stored in a database which can be accessed via the public internet. I will probably choose to use `PostgreSQL` for running the database as this is a piece of software I have some experience with and is an advanced free and open-source database, proven as fit for serving business applications.

> There is a `JDBC Database Driver` that I can use to access and communicate with PostgreSQL Databases [here](http://www.postgresql.org/).

The database will be used for storing data about each Bank Account, including `Account Number`, `Owner Name`, `Available Funds`, `PIN Number`, etc... There will also be tables for keeping track of transactions and authentications.

> ### Additional: &ldquo;Virtual Wallet&rdquo;

> As an optional extra feature that would be nice to have but which is not essential, I could create a virtual wallet system that would enable users of this ATM program to withdraw cash as cryptographic one-time-use codes that can be shared with peers via email or other means. These codes would be generated for the given monetary amount when a user makes a cash withdrawal and would become invalid as soon as they have been deposited again (to prevent fraud).