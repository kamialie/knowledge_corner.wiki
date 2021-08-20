Data Definition Language (DDL) - includes commands for creating, droping
tables, etc.

Data Manipulation Language (DML) - includes commands to query and modify
database.

+ [General](#general)
+ [Patterns](#patterns)
+ [Functions](#functions)
+ [Conventions](#conventions)
+ [Resources](#resources)

List of some of the most commonly used SQL commands:
+ [CREATE](#create) - defines the database structure schema
+ [INSERT](#insert) - inserts data into the row of a table
+ [UPDATE](#update) - updates data in a database
+ [DELETE](#delete) - removes one or more rows from a table
+ [SELECT](#select) - selects the attribute based on the condition described by the WHERE clause
+ __DROP__ - removes tables and databases

# General

Table variables can be used to make the query more readable. Variables are set
in the __FROM__ clause (right after table name), and once set, can be used in
all other parts.

```sql
SELECT A.title, A.name FROM Album A JOIN A ON A.artist_id=A.artist_id;
```

## Operators

+ Union operator returns the combined data from two relations and by default
elimites duplicates. To include duplicates use __UNION ALL__.

	```sql
	SELECT cName as name FROM College
	UNION
	SELECT sName as name FROM Student;
	```

+ Intersect operator returns the data present in both relations.

	```sql
	SELECT sID FROM Apply WHERE major = 'CS'
	INTERSECT
	SELECT sID FROM Apply WHERE major = 'EE';
	```

  Some dbs do not support __INTERSECT__ operator, thus, the following example does
  the same.

	```sql
	SELECT DISTINCT A1.sID
	FROM Apply A1, Apply A2
	WHERE A1.sID = A2.sID and A1.major = 'CS' and A2.major = 'EE';
	```

+ Except operator returns the data that appears in one relation, but not the
  other.
	
	```sql
	SELECT sID FROM Apply WHERE major = 'CS'
	EXCEPT
	SELECT sID FROM Apply WHERE major = 'EE';
	```

  Once again some dbs do not support __EXCEPT__ operator, the folowing does the
  same. [not working yet]

	```sql
	SELECT sID, sName
	FROM Student
	WHERE sID in (SELECT siD FROM Apply WHERE major = 'CS')
		and sID not in (SELECT siD FROM Apply WHERE major = 'EE');
	```

---

__WHERE__ clause can use sub-query.

	```sql
	SELECT GPA
	FROM Student
	WHERE sID in (SELECT sID FROM Apply WHERE major = 'CS');
	```
__EXISTS__ (checks if rows exists) can be used in sub-query with __WHERE__. The
following example finds colleges that have some other college in the same
state.

	```sql
	SELECT cName, state
	FROM College C1
	WHERE exists (SELECT * FROM College C2
	              WHERE C1.state = C2.state and C1.cName <> C2.cName);
	```

__ALL__ applies to all entries of the relation.

	```sql
	SELECT sNAME, GPA
	FROM Student S1
	WHERE GPA >= ALL (SELECT GPA FROM Student);
	```

__ANY__ acts similar to __ALL__ but returns true, if at least one is true.

---

__JOIN__ family of operators:
+ inner __JOIN__ on condition
+ natural __JOIN__ (take rows with matching values, remove duplicates)
+ inner __JOIN USING(attr)__ (specify desired attributes)
+ left | right | full outer __JOIN__ (even non matching rows are added with
  NULL padding)

## CREATE

__CREATE DATABASE__ - creates a new database named people and sets wider
available letter set via next command with argument utf8.

	```sql
	CREATE DATABASE people;
	```

__IF NOT EXISTS__ - check if given name is not in conflict, otherwise error
will be thrown.

	```sql
	CREATE DATABASE IF NOT EXISTS people;
	```

Collation is set of rules used in comparison. Different character sets have
multiple collations to choose. Best practice is using utf-8 with default
collation _utf8-general-ci_.

	```sql
	CREATE DATABASE IF NOT EXISTS movies CHARACTER SET latin1 COLLATE latin1_swedish_ci;
	CREATE DATABASE IF NOT EXISTS people DEFAULT CHARACTER SET utf8;
	```

__CREATE TABLE__ - creates table with two fields and set the maximum length;

	```sql
	CREATE TABLE Users (
		name VARCHAR(128),
		email VARCHAR(128)
	);
	```

Another example when establishing relation to a field in another table:

	```sql
	CREATE TABLE Album (
		album_id INTEGER NOT NULL AUTO_INCREMENT,
		title VARCHAR(255),
		artist_id INTEGER,
		PRIMARY KEY(album_id),

		CONSTRANT FOREIGN KEY (artist_id)
			REFERENCES Artist (artist_id)
			ON DELETE CASCADE ON UPDATE CASCADE
	) ENGINE = InnoDB;
	```

__ON DELETE__ choices:
+ __Default / RESTRICT__ - don't allow changes that break the constraint
+ __CASCADE__ - adjust child rows by deleting or updating them
+ __SET NULL__ - set the foreign key in the child rows to null

Connector table example for many-to-many relationship(combination of two
foreigh keys will be unique for each entry, thus, can act as primary key):
```sql
CREATE TABLE Member (
	account_id INTEGER,
	course_id INTEGER,
	role INTEGER,

	CONSTRANT FOREIGN KEY (account_id)
		REFERENCES Account (accound_id)
		ON DELETE CASCADE ON UPDATE CASCADE,
	CONSTRANT FOREIGN KEY (course_id)
		REFERENCES Account (course_id)
		ON DELETE CASCADE ON UPDATE CASCADE,
	PRIMARY KEY (account_id, course_id)
) ENGINE = InnoDB CHARACTER SET=utf-8;
```

## INSERT

__INSERT INTO__ table_name __VALUES__ ... - inserts a row to the table

	```sql
	INSERT INTO Users (name, email) VALUES ('Kamil', hello@gmail.com);
	```

+ all the string values should be enclosed in single quotes
+ all numeric values should be supplied directly without enclosing them in
single or double-quotes
+ enclose date values in single quotes in the format 'YYYY-MM-DD'

Missed fields will be filled with __NULL__ value. If all data is supplied,
column specification can be ommitted.

Insert data from another table:

	```sql
	INSERT INTO table_1 SELECT * FROM table_2;
	INSERT INTO table_1 (column1, column2) SELECT column1, column2 FROM table_2;
	```

## UPDATE

__UPDATE__ table_name __SET__ ... __WHERE__ condition - updates field in rows that satisfy
the condition set by __WHERE__ clause (optional)

	```sql
	UPDATE Users SET name='Kamil' WHERE email='hello@gmail.com';
	```

## DELETE

 __DELETE FROM__ table_name __WHERE__ condition - deteles a row that meets the criteria,
 __WHERE__ clause is optional

	```sql
	DELETE FROM Users WHERE email='hello@gmail.com';
	```

## SELECT

```sql
SELECT [DISTINCT|ALL ] { * | [fieldExpression [AS newName]} FROM tableName [alias] [WHERE condition][GROUP BY fieldName(s)]  [HAVING condition] ORDER BY fieldName(s)
```
+ __DISTINCT__, __ALL__ - areoptional keywords that can be used to fine tune the
results returned from the __SELECT__ statement. If nothing is specified then
__ALL__ is assumed as the default
+ \*, _fieldExpression_ __AS__ newName -  at least one part must be specified;
\* selects all the fields from the specified table name, _fieldExpression_
performs some computations on the specified fields such as adding numbers or
putting together two string fields into one
+ __FROM__ tableName -  is mandatory and must contain at least one table,
multiple tables must be separated using commas or joined using the __JOIN__
+ __WHERE__ - condition is optional; it can be used to specify criteria in the
result set returned from the query
+ __GROUP BY__ - is used to put together records that have the same field values
+ __HAVING__ condition - is used to specify criteria when working using the
__GROUP BY__ keyword
+ __ORDER BY__ - is used to specify the sort order of the result set;

__SELECT__ can also use sub-query (as long as result returns single value).

### Sorting

By default records are returns in the same order as they were added to database.
__ASC__ and __DESC__ keywords are used to sort result in ascending or
descending order, default is ascending. When working on date data types, the
earliest date is shown on top; on numeric data types, the lowest is on top;
string - A to Z from top to bottom.

__ASC__ and __DESC__ can also be used with __WHERE__ and __LIMIT__.

### Grouping

Summarizes data by grouping rows that have same values. Referred as `group
query` and only returns a single row for every group item. In result returns
unique values for a group or tuple of groups.

```sql
SELECT statements... GROUP BY column_name1[,column_name2,...] [HAVING condition];
```

Grouping is done on _column_name1_, optionally can do on multiple columns. Also
possible to supply condition (similar to __WHERE__).

### Examples

Reads and outputs data from specified table, which also satisfies __WHERE__
clause, `*` means all rows.

	```sql
	SELECT * FROM Users WHERE email='hello@gmail.com'
	```

__SELECT__ ... __FROM__ ... __JOIN__ ... __ON__ - __JOIN__ puts together two
tables, creating long rows with all possible combintaions, while __ON__ filters
out only those, where primary key and foreign key match.

	```sql
	SELECT Album.title,Artist.name FROM Album JOIN Artist ON Album.artist_id=Artist.artist_id;
	```

Sort results.

	```sql
	SELECT * FROM Users ORDER BY email;
	```

Another example with wildcard matching (`%` means some letters):

	```sql
	SELECT * FROM Users WHERE name LIKE '%e%';
	```

Limit the output of __SELECT__(can take a form of just number of entries or
starting row and number of entries; row numbering starts from 0):

	```sql
	SELECT * FROM Users ORDER BY email DESC LIMIT 2;
	SELECT * FROM Users ORDER BY email LIMIT 1,2;
	```

Get number of rows instead of actual rows using COUNT function:

	```sql
	SELECT COUNT(*) FROM Users ORDER BY email;
	```

Run expressions on result - f.e. concatenate two fields into one add do some
formatting.

	```sql
	SELECT Concat(`title`, ' (', `director`, ')') , `year_released` FROM `movies`;
	```

Above example setting alias for the field name, instead of expression.

	```sql
	SELECT Concat(`title`, ' (', `director`, ')') AS 'Concat', `year_released` FROM `movies`;
	```

Sorting results based on two columns - first ascending, second descending

	```sql
	SELECT * FROM members ORDER BY gender, date_of_birth DESC;
	```

Grouping example that Returns just two values, effectively showing unique values.

	```sql
	SELECT `gender` FROM `members` GROUP BY `gender`;
	```

Grouping with aggregate function, which returns total number of males and
females

	```sql
	SELECT `gender`,COUNT(`membership_number`)  FROM `members` GROUP BY `gender`;
	```

## DROP

# Patterns

## Regex

```sql
SELECT statements... WHERE fieldname REGEXP 'pattern';
```

__RLIKE__ is a synonym to __REGEXP__. Regular expressions are not case
sensitive.

## Wildcards

+ `%` (percentage) - zero or more character
+ `_` (underscore) - exactly one character

__NOT LIKE__ keyword can be used with wildcards to negate the result.

To escape wildcards in data precede them with symbol specified after __ESCAPE__
keyword.

### Examples

Returns all movies that contain _code_ in the name.

	```sql
	SELECT * FROM movies WHERE title LIKE '%code%';
	```

Negates the result of underscore wildcard returning all years except 2000-2010

	```sql
	SELECT * FROM movies WHERE year_released NOT LIKE '200_';
	```

Escaping wildcards
	
	```sql
	SELECT * FROM movies WHERE title LIKE '67#%%' ESCAPE '#';
	```

# Functions

Built-in function operate on different data types, such as strings, numbers and
date.

It is possible to add user-defined function.

ISO standard defines 5 aggregate (perform calculations on multiple rows, on a
single column, returning single result) functions:
+ __COUNT__
+ __SUM__
+ __AVG__
+ __MIN__
+ __MAX__

By default all aggregate functions explude null values before working on the
data. `COUNT (*)` is a special implementation of the __COUNT__ function that
returns all rows including null and duplicates.

# Resources

+ [SQL cheatsheet](https://www.guru99.com/sql-cheat-sheet.html)
