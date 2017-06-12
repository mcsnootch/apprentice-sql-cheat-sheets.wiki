## Starting, stopping and disconnecting

```
mysql.server start
```

```
mysql -u root
```

```
mysql> QUIT;
```

## Creating and connecting to a database

```
mysql> create database restaurant
```

```
mysql> use restaurant;
```

## Listing the tables in a database and fields in a table

```
mysql> show tables;
```

```
mysql> describe [tablename];
```

## Creating a table


```sql
CREATE TABLE [tablename] (
    [columnanme] [datatype],
    [columnname] [datatype]
)

```

Data types

| name | description |
|-------|------------|
|integer | 4-byte whole number|
|varchar(x) | Variable length string up to x characters long |
|date | A date e.g. 1st May 1984 |
|datetime | A date and time e.g. 1st May 1984 15:57:23 |

More at [MySql Data Types](https://dev.mysql.com/doc/refman/5.7/en/data-types.html)


e.g.

```sql

CREATE TABLE menu_items (
    name varchar(50),
    description varchar(200),
    price integer
);


CREATE TABLE bookings ( 
    reservation_date datetime,
    reservation_name varchar(50),
    number_attending integer
);

```


## Inserting data into a table

```sql
INSERT INTO [tablename] 
VALUES (column1value, column2value);

INSERT INTO [tablename] (columnA, columnB, columnC ) 
VALUES (columnAvalue, columnBvalue, columnCvalue);
```

e.g.

```sql
INSERT INTO menu_items
VALUES ( 'Dover Sole', 'Pan fried fish', 13 );

INSERT INTO bookings ( reservation_name, number_attending, reservation_date)
VALUES ('Fairbanks', 4, to_date('2017-05-01 19:00', 'YYYY-MM-DD HH24:MI');
```

## Selecting data from a table

```sql

SELECT * 
  FROM [tablename];

SELECT [columnname], [columnname],  
  FROM [tablename];

SELECT * 
  FROM [tablename] 
 WHERE [columnname] = [columnvalue]

```

e.g. 

```sql
SELECT name, price, description
  FROM menu
 WHERE price < 10

SELECT * 
  FROM bookings

SELECT reservation_date, reservation_name
  FROM bookings 
 WHERE reservation_name = 'Fairbanks'

SELECT *
  FROM menu_items
 WHERE price < 18
   AND name like '%fish%'
```

## Counting things

```sql
SELECT count(*) 
  FROM [tablename]
 WHERE [criteria]
```


## Updating data

```sql

UPDATE [tablename] 
   SET [columnname] = [newvalue] 
 WHERE [some_criteria]

```

e.g. 

```sql
UPDATE menu_items
   SET name = 'Duck Soup'
 WHERE name = 'Consomme De Canard'

UPDATE menu_items
   SET price = 300, 
       description = 'Etruscan crabs simmered in saffron and premier cru champagne'
 WHERE name = 'Oligarchs Crab'
```

## Deleting data

```sql
DELETE FROM [tablename] 
 WHERE [columnname] = [somevalue]
```

## Changing a table - add a column

```sql
ALTER TABLE [tablename]
 ADD COLUMN [columnname] [datatype]
```

## More selection - joining tables

```sql
SELECT * 
  FROM [table_1]
  JOIN [table_2]
    ON [table_1].[id_column] = [table_2].[id_column]
```

## Constraints - Primary key

### Before the fact

```sql
CREATE TABLE [tablename] (
   id integer,
   PRIMARY KEY (id)
);
```
or
```sql
CREATE TABLE [tablename] (
   id integer PRIMARY KEY
);
```

### After the fact

```sql
ALTER TABLE [tablename] ADD CONSTRAINT PRIMARY KEY (id);
```


## Constraints - Foreign key

### Before the fact

```sql
CREATE TABLE [tablename] (
   id integer PRIMARY KEY,
   foo_id integer,
   FOREIGN KEY (foo_id) REFERENCES [othertable](id);
)
```

### After the fact

```sql
ALTER TABLE [tablename] ADD CONSTRAINT FOREIGN KEY (id) REFERENCES [othertable](id);
```

## Constraints - Unique
### Before the fact
```sql
CREATE TABLE foo (
    id integer,
    UNIQUE (id)
);
```
or
```sql
CREATE TABLE foo (
    id integer UNIQUE
);
```

### After the fact:
```sql
ALTER TABLE foo ADD CONSTRAINT UNIQUE (column);
```
## Constraints - Not Null

### Before the fact
```sql
CREATE TABLE foo (
    id integer NOT NULL
);
```
### After the fact:
```sql
ALTER TABLE foo MODIFY id NOT NULL;
```