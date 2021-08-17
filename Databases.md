Basic commands:
+ Create/Insert data
+ Read/Select data
+ Update data
+ Delete data

Terms:
+ Database
+ Table (or Relation)
+ Row (or Tuple)
+ Column or Row (or Attributes)
+ Schema (metadata, first row of a table - will contains a lot of different
constraints as well)

# Contents

+ [Keys and indexes](#keys and indexes)
+ [Normalization](#normalization)
+ CLI
	+ [MySQL](#mysql)
	+ [PostgreSQL](#postgresql)
+ [Resources](#resources)

# Key

Value used to identify a record in a table uniquely. A __KEY__ could be a single
column or combination of multiple columns.

A __primary key__ is a single column value used to identify a database record
uniquely.
+ cannot be NULL
+ value must be unique
+ should rarely be changed
+ must be given a value when a new record is inserted.

A __composite key__ is a primary key composed of multiple columns used to identify a
record uniquely.

__Foreign key__ references the primary key of another table.
+ can have a different name from its primary key
+ ensures rows in one table have corresponding rows in another
+ do not have to be unique, most often they aren't
+ can be null even though primary keys can not

To join multiple tables we need an integer primary key for each row to
efficiently add a reference to a row, thus, table creation looks like this:
```sql
CREATE TABLE Users (
	user_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
	name VARCHAR(128),
	email VARCHAR(128),
	PRIMARY KEY(user_id),
	INDEX(email)
);
```

__PRIMARY KEY__ statement tell db that this field is going to be used a lot,
while __INDEX__ tells that __WHERE__ clause is going to use that one a lot, so
that db can adjust they way it stores this fields.

__INDEX__ - good for individual row lookup, sorting/grouping result, works best
with exact matches or prefix lookups, generally HASH or BTREE

If forgot to specify on table creation, can still add it later (you can specify
what to use, but rather let database decide):
```sql
ALTER TABLE Users ADD INDEX (email) USING BTREE;
```

# Normalization

Database design technique that reduces data redundancy and eliminates
undesirable characteristics like Insertion, Update and Deletion Anomalies.


| Normal Form	| Rules	|
|:-------------:|-------|
| 1				| each table cell should contain a single value; each record needs to be unique	|
| 2				| 1NF, single column primary key	|
| 3				| 2NF, no transitive functional dependencies	|
| Boyce-Codd	| 3NF, still there would be anomalies resulted if it has more than one Candidate Key	|
| 4				| no database table instance contains two or more, independent and multivalued data describing the relevant entity	|
| 5				| 4NF, cannot be decomposed into any number of smaller tables without loss of data	|
| 6				| not standardized yet	|

Notes:
+ A __transitive functional dependency__ is when changing a non-key column, might
cause any of the other non-key columns to change.


# Conventions

+ table name start with upper letter - Users
+ primary key should be the table name in lower case letters plus underscore id
- `users\_id`
+ field name are lower case
+ avoid using spaces in schema, table and field names

# Data types

__NULL__ is a special value that any attribute can have, which denotes value is
_not known_ or _underfined_. Rows with __NULL__ value are not queried, even with
conditions that suppose to return all rows is set. Arithmetic operations
involving __NULL__ always return __NULL__. Specify __NOT NULL__ for table attribute,
when creating table, to require that field.

__NULL__ can also be used as keyword to perform boolean comparison. Used in
conjunction with __IS__ or __NOT__.

# MySQL

Log in with credentials:
	```shell
	$ mysql -u root -p
	```

Show databases (MySQL contains 3 internal databases `mysql`,
`information_schema` and `performance_schema` that should not be deleted):
	```sql
	mysql> show databases;
	```

Switch to particular database:
	```sql
	mysql> use <database_name>;
	```

Get info about particular table:
	```sql
	mysql> descrbibe <table_name>;
	```

# PostgreSQL

Debian-like client package - `postgresql-client`.

Log in with credentials (password will be prompted):
	```shell
	$ psql -h host -U user
	```

Enclose names in double quotes, if there are upper-case letters.

+ `\conninfo` - display information about current connection
+ `\?` - list all the commands
+ `\l` - list databases
+ `\c <database_name>` - connect to new database
+ `\dt` - list tables of the public schema
	+ `\dt <schema_name>.*` - list tables of certain schema
	+ `\dt *.*` - list tables of all schemas
+ `drop schema <schema_name> cascade;` - drop all tables in `schema_name`
+ `\q` - quit psql

[Cheatsheet](https://postgrescheatsheet.com/#/tables)

# Resources

+ https://textbooks.opensuny.org/the-missing-link-an-introduction-to-web-development-and-programming/
+ https://en.wikipedia.org/wiki/B-tree
+ [docker image of web admin for different types of databases](https://hub.docker.com/_/adminer)
+ [SQL cheatsheet](https://www.guru99.com/sql-cheat-sheet.html)
+ Intro to databases, [Stanford youtube series](https://www.youtube.com/watch?v=D-k-h0GuFmE&list=PLroEs25KGvwzmvIxYHRhoGTz9w8LeXek0)
