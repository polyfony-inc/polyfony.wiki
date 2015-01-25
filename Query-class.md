## Why?

Object-relational mapping (ORM) systems usually require defining classes for entities (often mapping to tables) which is boring and repetitive task. Some of them can generate these classes from database (or vice versa) which is just another boring work – you have to run regeneration after each change.

ORM is also usually a wrong place for data validation – if you want consistent data then you need to validate it on the database level. Otherwise, it can get inconsistent for example after access from the database console. Most checks on the database level are simple:

Table references can be checked by foreign keys.
Maximum data length can be checked by a column size, for example varchar(40).
Required fields can be checked by NOT NULL.
Other constraints can be checked by CHECK clause or by trigger.
More complex checks as an e-mail validation can be processed in the form handler because they need to display the error message as close to error as possible (by JavaScript or PHP).

Administration interface to manage data in the whole database can be created with Adminer Editor for free.

ORMs also usually do not help with efficient reading of relationship data, which is the most common task in many database applications. They sometimes solve the inefficiency by data caching which is not optimal approach for two reasons:

Cached data gets stalled.
It consumes memory that can be used for something more useful.
The best approach is to efficiently get data directly from the primary storage, which is exactly what NotORM does.