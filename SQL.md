Data Definition Language (DDL) - includes commands for creating, droping
tables, etc.

Data Manipulation Language (DML) - includes commands to query and modify
database.

+ [General](#general)
+ [Database](#database)
	+ [CREATE](#create)
	+ [DROP](#drop)
+ [Data query](#data-query)
+ [Data modification](#data-modification)
	+ [INSERT](#insert)
	+ [UPDATE](#update)
	+ [DELETE](#delete)
+ [Patterns](#patterns)
+ [Functions or Aggregations](#functions)
+ [Resources](#resources)


# General

Table variables can be used to make the query more readable. Variables are set
in the __FROM__ clause (right after table name), and once set, can be used in
all other parts.

```sql
SELECT A.title, A.name FROM Album A JOIN A ON A.artist_id=A.artist_id;
```

## NULL

__NULL__ represents unknown or undefined value. NULL value field is always
excluded from queries with a condition that checks that field, unless condition
is explicitly set.

```sql
SELECT sID, sName, GPA
FROM Student
WHERE GPA < 3.5 or GPA is NULL;
```

# Database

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

## DROP

Removes tables or databases.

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

+ __WHERE__ clause can use sub-query.

	```sql
	SELECT GPA
	FROM Student
	WHERE sID in (SELECT sID FROM Apply WHERE major = 'CS');
	```
+ __EXISTS__ (checks if rows exists) can be used in sub-query with __WHERE__.
  The following example finds colleges that have some other college in the same
  state.

	```sql
	SELECT cName, state
	FROM College C1
	WHERE exists (SELECT * FROM College C2
	              WHERE C1.state = C2.state and C1.cName <> C2.cName);
	```

+ __ALL__ applies to all entries of the relation.

	```sql
	SELECT sNAME, GPA
	FROM Student S1
	WHERE GPA >= ALL (SELECT GPA FROM Student);
	```

  __ANY__ acts similar to __ALL__ but returns true, if at least one is true.

---

__JOIN__ family of operators:
+ __INNER JOIN__ (is an abbreviation to simply __JOIN__) on a condition
  (query below is equivalent); __WHERE__ clause can still be used with
  __JOIN__, actually being equivalient with __ON__ (both can be use in one
  query)

	```sql
	SELECT DISTINCT sName, major
	FROM Student INNER JOIN Apply
	ON Student.sID = Apply.sID;

	SELECT DISTINCT sName, major
	FROM Student, Apply
	WHERE Student.sID = Apply.sID:
	```

+ __NATURAL JOIN__ (performs a cross product of 2 relation with column names in
  common and keeps the rows with matching values, removing duplicates attribute
  names); two queries are identical

	```sql
	SELECT DISTINCT sName, major
	FROM Student INNER JOIN Apply
	ON Student.sID = Apply.sID;

	SELECT DISTINCT sName, major
	FROM Student NATURAL JOIN Apply;
	```

+ inner __JOIN USING(attr)__ (specify desired attributes that are present on
  both related); most systems do not allow __USING__ to be used with __ON__, so
  substitute the latter with __WHERE__

	```sql
	SELECT DISTINCT sName, major
	FROM Student INNER JOIN Apply USING(sID);
	```

+ left | right | full __OUTER JOIN__ (even non matching rows are added with
  NULL padding) - depending on prefix adds entries from left/right/both
  relation(s) that doesn't have matching entry in another relation and pads
  them with NULL values; prefix implicitly means outer, so it could be dropped
  in a query; outer joins of more than 2 relations are not associative -
  different order results in different outcome

	```sql
	SELECT sName, sID, cName, major
	FROM Student LEFT OUTER JOIN Apply using(sID);
	```

Some DBSs require __JOIN__ operator to be binary. In this case parenthesis can
be used to do the same thing in multiple steps (query below is an equivalent).
Usually in practice engine performes the operation in the same order as they are
writte, thus, different orders can result in different performance.

```sql
SELECT Apply.sID, sNAME
FROM (Apply JOIN Student ON Apply.sID = Student.sID) JOIN College
ON Apply.cName = College.cName;

SELECT Apply.sID, sNAME
FROM Apply, Student, College
WHERE Apply.sID = Student.sID, Apply.cName = College.cName;
```

# Data query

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

---

### Sorting

By default, records are returned in the same order as they were added to
database. __ASC__ and __DESC__ keywords are used to sort result in ascending or
descending order. Default is ascending. When working on date data types, the
earliest date is shown on top; on numeric data types the lowest is on top;
string - A to Z from top to bottom.

__ASC__ and __DESC__ can also be used with __WHERE__ and __LIMIT__.

---

### Grouping

Summarizes data by grouping rows that have same values. Referred as `group
query` and only returns a single row for every group item. In result returns
unique values for a group or tuple of groups.

```sql
SELECT statements... GROUP BY column_name1[,column_name2,...] [HAVING condition];
```

Grouping is done on _column_name1_, optionally can do on multiple columns. Also
possible to supply condition (similar to __WHERE__).

---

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

# Data modification

## INSERT

```sql
INSERT INTO Table VALUES(A1, A2, A3)

INSERT INTO Table Select-Statement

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

```sql
UPDATE Table SET Attr1 = Expres1,Attr2=Expres2 WHERE Condition

UPDATE Users SET name='Kamil' WHERE email='hello@gmail.com'
UPDATE Apply SET decision = 'Y', major = 'economics' WHERE cName = 'Carnegie Mellon' and sID in (SELECT sID FROM Student WHERE GPA < 3.6)
```
__WHERE__ clause is optional

## DELETE

```sql
DELETE FROM Table WHERE Condition

DELETE FROM Users WHERE email='hello@gmail.com'
DELETE FROM College WHERE cName not in (SELECT cName FROM Apply WHERE major = 'CS')
```

__WHERE__ clause is optional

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
date. It is also possible to add user-defined functions.

ISO standard defines 5 aggregate (perform calculations on multiple rows, on a
single column, returning single result) functions:
+ __COUNT__ - returns number of rows; to avoid duplicates add __DISTINCT__ and
  specify column name

	```sql
	SELECT COUNT(DISTINCT sID)
	FROM Apply
	WHERE cName = 'Cornel';
	```
+ __SUM__
+ __AVG__
+ __MIN__
+ __MAX__

By default all aggregate functions exclude null values before working on the
data. `COUNT (*)` is a special implementation of the __COUNT__ function that
returns all rows including null and duplicates.

Aggregations add 2 new clauses to __SELECT__ __FROM__ statement:
+ __GROUP BY__ column - partitions relations into groups to compute aggregate
  function independently over each group; replace __GROUP BY__ by __ORDER BY__
  to see all the data; example below divides all values into groups based on
  college name and counts number of entries for each group

	```sql
	SELECT cName, COUNT(*)
	FROM Apply
	GROUP BY cName;
	```
+ __HAVING__ condition - tests filters on the results of aggregate values;
  applies to groups (__WHERE__ is applied on individual rows); example below
  outputs college names that have less than 5 applications

  ```sql
  SELECT cName
  FROM Apply
  GROUP BY cName
  HAVING count(*) < 5;
  ```

# Resources

+ [SQL cheatsheet](https://www.guru99.com/sql-cheat-sheet.html)
+ [Intro to databases](https://www.youtube.com/playlist?list=PLroEs25KGvwzmvIxYHRhoGTz9w8LeXek0)
