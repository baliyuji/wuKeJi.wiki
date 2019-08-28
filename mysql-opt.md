# Optimizing Database Structure

## Optimizing Data Size

Design your tables to minimize their space on the disk. This can result in huge improvements by reducing the amount of data written to and read from disk. **Any space reduction for table data also results in smaller indexes that can be processed faster.**

### Table Columns

- Use the most efficient (smallest) data types possible. 

- Declare columns to be `NOT NULL` if possible. **It makes SQL operations faster, by enabling better use of indexes and eliminating overhead for testing whether each value is NULL**. You also save some storage space, one bit per column. 

### Indexes

- **The primary index of a table should be as short as possible.** This makes identification of each row easy and efficient. **For InnoDB tables, the primary key columns are duplicated in each secondary index entry**, so a short primary key saves considerable space if you have many secondary indexes.

- Create only the indexes that you need to improve query performance. **Indexes are good for retrieval, but slow down insert and update operations.** 

- If you access a table mostly by searching on a combination of columns, create a single composite index on them rather than a separate index for each column. 

- If it is very likely that a long string column has a unique prefix on the first number of characters, it is better to index only this prefix, **using MySQL's support for creating an index on the leftmost part of the column.**

### Joins

- In some circumstances, it can be beneficial to split into two a table that is scanned very often. 

- Declare columns with identical information in different tables with identical data types, to speed up joins based on the corresponding columns.

- Keep column names simple, so that you can use the same name across different tables and simplify join queries. To make your names portable to other SQL servers, consider keeping them **shorter than 18 characters**.

---

# Optimizing MySQL Data Types

## Optimizing for Numeric Data

- For unique IDs or other values that can be represented as either strings or numbers, **prefer numeric columns to string columns**. Since large numeric values can be stored in fewer bytes than the corresponding strings, **it is faster and takes less memory to transfer and compare them**.

- If you are using numeric data, it is faster in many cases to access information from a database (using a live connection) than to access a text file. **Information in the database is likely to be stored in a more compact format than in the text file, so accessing it involves fewer disk accesses**.

## Optimizing for Character and String Types

- **Use binary collation order for fast comparison and sort operations, when you do not need language-specific collation features**. You can use the `BINARY` operator to use binary collation within a particular query.

- When comparing values from different columns, **declare those columns with the same character set and collation** wherever possible, to avoid string conversions while running the query.

- **For column values less than 8KB in size, use binary `VARCHAR` instead of `BLOB`**. The GROUP BY and ORDER BY clauses can generate temporary tables, and these **temporary tables can use the MEMORY storage engine if the original table does not contain any BLOB columns**.

- If a table contains string columns such as name and address, but many queries do not retrieve those columns, **consider splitting the string columns into a separate table and using join queries with a foreign key when necessary.** When MySQL retrieves any value from a row, **it reads a data block containing all the columns of that row** (and possibly other adjacent rows). 

- When you use a randomly generated value as a primary key in an InnoDB table, **prefix it with an ascending value such as the current date and time if possible**. When consecutive primary values are physically stored near each other, InnoDB can insert and retrieve them faster.

## Optimizing for BLOB Types

- When storing a large blob containing textual data, consider compressing it first. 

- For a table with several columns, to reduce memory requirements for queries that do not use the BLOB column, **consider splitting the BLOB column into a separate table and referencing it with a join query when needed.**

- Since the performance requirements to retrieve and display a BLOB value might be very different from other data types, you could **put the BLOB-specific table on a different storage device or even a separate database instance.**

- Rather than testing for equality against a very long text string, **you can store a hash of the column value in a separate column, index that column, and test the hashed value in queries.** (Use the `MD5()` or `CRC32()` function to produce the hash value.) Since **hash functions can produce duplicate results for different inputs**, you still include a clause AND blob_column = long_string_value in the query to guard against false matches.

---

# Optimization and Indexes

MySQL uses indexes for these operations:

- To find the rows matching a `WHERE` clause quickly.

- To eliminate rows from consideration. If there is a choice between multiple indexes, **MySQL normally uses the index that finds the smallest number of rows (the most selective index)**.

- If the table has a multiple-column index, any **leftmost prefix of the index can be used** by the optimizer to look up rows.

- To retrieve rows from other tables when performing joins.

    - For comparisons between nonbinary string columns, both columns **should use the same character set**.

    - Comparison of dissimilar columns (comparing a string column to a temporal or numeric column, for example) **may prevent use of indexes if values cannot be compared directly without conversion**.

- To find the `MIN()` or `MAX()` value for a specific indexed column *key_col*. 

- To sort or group a table if the sorting or grouping is done on a leftmost prefix of a usable index

- In some cases, a query can be optimized to retrieve values without consulting the data rows. (An index that provides all the necessary results for a query is called a **covering index**.)

## Column Indexes

### Index Prefixes

With `col_name(N)` syntax in an index specification for a string column, you can create an index that uses only the first N characters of the column. **When you index a BLOB or TEXT column, you must specify a prefix length for the index.**

```sql
CREATE TABLE test (blob_col BLOB, INDEX(blob_col(10)));
```

## Multiple-Column Indexes

MySQL can create composite indexes (that is, indexes on multiple columns). **An index may consist of up to 16 columns.**

```sql
CREATE TABLE test (
    id         INT NOT NULL,
    last_name  CHAR(30) NOT NULL,
    first_name CHAR(30) NOT NULL,
    PRIMARY KEY (id),
    INDEX name (last_name,first_name)
);
```

# Understanding the Query Execution Plan

## EXPLAIN Syntax

```sql
explain sql
```
```sql
select connection_id()
explain for connection connection_id
```

### EXPLAIN Output Columns

#### select_type

- SIMPLE

    Simple SELECT (not using UNION or subqueries)

    ```sql
    EXPLAIN SELECT *
        FROM line
    ```

- PRIMARY

    Outermost SELECT

    ```sql
    EXPLAIN SELECT *
        FROM (
               SELECT *
               FROM line
             ) x
    ```

- UNION

	Second or later SELECT statement in a UNION

    ```sql
    EXPLAIN SELECT *
        FROM line
        UNION
        SELECT *
        FROM line
    ```

- UNION RESULT

    Result of a UNION.

- DERIVED

    Derived table

#### type

The type column of EXPLAIN output describes how tables are joined.

- system

    The table **has only one row** (= system table).

- const

    The table has **at most one matching row**, which is read at the start of the query. Because there is only one row, values from the column in this row can **be regarded as constants** by the rest of the optimizer. const tables are **very fast** because they are read only once.

    ```sql
    EXPLAIN SELECT *
        FROM merchant_line
               JOIN line ON merchant_line.line_id = line.id
        WHERE line.code = '00'
    ```

- eq_ref

    **One row is read from this table for each combination** of rows from the previous tables. **Other than the system and const types, this is the best possible join type.** It is used when all parts of an index are used by the join and the index is a `PRIMARY KEY` or `UNIQUE NOT NULL` index.

    ```sql
    EXPLAIN SELECT line.*
        FROM merchant_line
               JOIN line ON merchant_line.line_id = line.id AND merchant_id = 55;
    ```

- ref

    **All rows with matching index values are read from this table for each combination** of rows from the previous tables. ref is used if the join uses only a **leftmost prefix** of the key or if **the key is not a `PRIMARY KEY` or `UNIQUE` index** (in other words, if the join **cannot select a single** row based on the key value).

    ```sql
    EXPLAIN SELECT *
        FROM merchant_line
               JOIN line ON merchant_line.line_id = line.id;
    ```

- index_merge

    This join type indicates that the **Index Merge optimization** is used. In this case, the key column in the output row contains a list of indexes used, and key_len contains a list of the longest key parts for the indexes used.

- range

    Only rows that are in a given range are retrieved, using an index to select the rows.

    ```sql
    EXPLAIN SELECT *
        FROM merchant_line
               JOIN line ON merchant_line.line_id = line.id
        WHERE line.id > 10;
    ```

- index

    The index join type is the same as ALL, except that the index tree is scanned.

    ```sql
    EXPLAIN SELECT merchant_line.*
        FROM merchant_line
               JOIN line ON merchant_line.line_id = line.id
    ```

- ALL

    A full table scan is done for each combination of rows from the previous tables. This is normally not good if the table is the first table not marked const, and usually **very bad** in all other cases.

    ```sql
    EXPLAIN SELECT *
        FROM merchant_line
        WHERE address = ''
    ```

#### possible_keys

The possible_keys column indicates the indexes from which MySQL **can choose** to find the rows in this table.

If this column is NULL, there are no relevant indexes.

```sql
SHOW INDEX FROM tbl_name
```

#### key

The key column indicates the key (index) that MySQL **actually decided to use**.

#### key_len

The key_len column indicates the length of the key that MySQL decided to use. The value of key_len enables you to determine **how many parts of a multiple-part key MySQL actually uses**.

#### ref

The ref column shows which columns or constants are compared to the index named in the key column to select rows from the table.

If the value is **func**, the value used is the result of some function. 

#### rows

The rows column indicates the number of rows MySQL believes it must examine to execute the query.

For InnoDB tables, **this number is an estimate, and may not always be exact**.

#### filtered

The filtered column indicates an estimated percentage of table rows that will be filtered by the table condition. rows shows the estimated number of rows examined and rows × filtered shows the number of rows that **will be joined with the following table**.

#### Extra

- Using filesort

    MySQL must do an extra pass to find out how to retrieve the rows in sorted order.

    ```sql
    EXPLAIN SELECT *
            FROM order_master
            WHERE ticket_time > current_date()
            ORDER BY sender_phone;

    EXPLAIN SELECT *
            FROM order_master
            WHERE ticket_time > current_date()
            ORDER BY ticket_time;
    ```

- Using index

    The column information is retrieved from the table **using only information in the index tree without having to do an additional seek to read the actual row**.

    ```sql
    EXPLAIN SELECT ticket_time
        FROM order_master
    ```

- Using index condition

    Tables are read by accessing index tuples and testing them first to determine whether to read full table rows.

    ```sql
    EXPLAIN SELECT *
        FROM order_master
        WHERE ticket_time > current_date()
    ```

- Using temporary

    To resolve the query, MySQL needs to **create a temporary table to hold the result**. This typically happens if the query contains `GROUP BY` and `ORDER BY` clauses that list columns differently.

    ```sql
    EXPLAIN SELECT date(ticket_time), count(1)
        FROM order_master
        GROUP BY date(ticket_time)
    ```

- Using where

    A `WHERE` clause is used to restrict which rows to match against the next table or send to the client.
