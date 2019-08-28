# InnoDB and the ACID Model

## Atomicity（原子性）

The atomicity aspect of the ACID model **mainly involves InnoDB transactions**.

- Autocommit setting.
- `COMMIT` statement.
- `ROLLBACK` statement.

## Consistency（一致性）

The consistency aspect of the ACID model **mainly involves internal InnoDB processing to protect data from crashes.**

- InnoDB doublewrite buffer.
- InnoDB crash recovery.

## Isolation（隔离性）

The isolation aspect of the ACID model **mainly involves InnoDB transactions, in particular the isolation level that applies to each transaction**.

- Autocommit setting.
- `SET ISOLATION LEVEL` statement.
- The low-level details of InnoDB locking.

## Durability（持久性）

The durability aspect of the ACID model **involves MySQL software features interacting with your particular hardware configuration.** 

# InnoDB Multi-Versioning

InnoDB is a **multi-versioned** storage engine: 

- it **keeps information about old versions of changed rows**, to support transactional features such as concurrency and rollback. 

- It also uses the information to build earlier versions of a row for a **consistent read**.

# InnoDB Locking and Transaction Model

## Shared and Exclusive Locks（共享&排他锁）

InnoDB implements standard **row-level locking** where there are two types of locks, **shared (S) locks and exclusive (X) locks**.
- A shared (S) lock permits the transaction that holds the lock to read a row.
- An exclusive (X) lock permits the transaction that holds the lock to update or delete a row.

## Intention Locks（意向锁）

**InnoDB supports multiple granularity locking which permits coexistence of row locks and table locks**. Intention locks are **table-level locks** that indicate which type of lock (shared or exclusive) a transaction requires later for a row in a table.
- An intention shared lock (IS) indicates that a transaction intends to set a shared lock on individual rows in a table.
- An intention exclusive lock (IX) indicates that that a transaction intends to set an exclusive lock on individual rows in a table.

The intention locking protocol is as follows:
- Before a transaction can acquire a shared lock on a row in a table, it must first acquire an IS lock or stronger on the table.
- Before a transaction can acquire an exclusive lock on a row in a table, it must first acquire an IX lock on the table.

||X|IX|S|IS|
|---|---|---|---|---|
|X|Conflict|Conflict|Conflict|Conflict|
|IX|Conflict|Compatible|Conflict|Compatible|
|S|Conflict|Conflict|Compatible|Compatible|
|IS|Conflict|Compatible|Compatible|Compatible|

Intention locks **do not block anything except full table requests** (for example, `LOCK TABLES ... WRITE`). The main purpose of intention locks is to **show that someone is locking a row, or going to lock a row in the table**.

## Record Locks（记录锁）

A record lock is a lock on an index record. 

Record locks **always lock index records**, even if a table is defined with no indexes. For such cases, InnoDB creates a hidden clustered index and uses this index for record locking. 

## Gap Locks（间隙锁）

A gap lock is **a lock on a gap between index records, or a lock on the gap before the first or after the last index record**.

**A gap might span a single index value, multiple index values, or even be empty.**

Gap locking is **not needed for statements that lock rows using a unique index to search for a unique row**. (This does **not include the case that the search condition includes only some columns of a multiple-column unique index**; in that case, gap locking does occur.) 

It is also worth noting here that **conflicting locks can be held on a gap by different transactions**. 

Gap locks in InnoDB are “purely inhibitive”, which means that their **only purpose is to prevent other transactions from inserting to the gap**. Gap locks can **co-exist**. There is **no difference between shared and exclusive gap locks**.

## Next-Key Locks（临键锁）

A next-key lock is **a combination of a record lock on the index record and a gap lock on the gap before the index record**.

InnoDB uses next-key locks for searches and index scans, which **prevents phantom rows**

## Insert Intention Locks（插入意向锁）

An insert intention lock is **a type of gap lock set by `INSERT` operations prior to row insertion**. This lock signals the intent to insert in such a way that multiple transactions inserting into the same index gap **need not wait for each other if they are not inserting at the same position within the gap**.

## AUTO-INC Locks

An AUTO-INC lock is a special **table-level lock** taken by transactions inserting into tables with `AUTO_INCREMENT` columns. 

# InnoDB Transaction Model

## Transaction Isolation Levels

A user can change the isolation level for a single session or for all subsequent connections with the `SET TRANSACTION` statement. 

- REPEATABLE READ（可重复读）

    **This is the default isolation level for InnoDB.** Consistent reads within the same transaction **read the snapshot established by the first read**.

    For locking reads (SELECT with FOR UPDATE or LOCK IN SHARE MODE), UPDATE, and DELETE statements, locking depends on whether the statement uses a unique index with a unique search condition, or a range-type search condition.

    - For a unique index with a unique search condition, InnoDB **locks only the index record found, not the gap before it.**

    - For other search conditions, InnoDB **locks the index range scanned, using gap locks or next-key locks to block insertions** by other sessions into the gaps covered by the range. 

- READ COMMITTED（读提交）

    Each consistent read, even within the same transaction, **sets and reads its own fresh snapshot.**

    For locking reads (SELECT with FOR UPDATE or LOCK IN SHARE MODE), UPDATE statements, and DELETE statements, InnoDB **locks only index records, not the gaps before them,** and thus permits the free insertion of new records next to locked records. **Gap locking is only used for foreign-key constraint checking and duplicate-key checking.**

    Because gap locking is disabled, **phantom problems may occur**, as other sessions can insert new rows into the gaps.
    
    **Only row-based binary logging is supported** with the READ COMMITTED isolation level.

    - For `UPDATE` or `DELETE` statements, InnoDB **holds locks only for rows that it updates or deletes. Record locks for nonmatching rows are released after MySQL has evaluated the WHERE condition**. This greatly reduces the probability of deadlocks, but they can still happen.

    - For `UPDATE` statements, **if a row is already locked, InnoDB performs a “semi-consistent” read, returning the latest committed version** to MySQL so that MySQL can determine whether the row matches the WHERE condition of the UPDATE. If the row matches (must be updated), MySQL reads the row again and this time InnoDB either locks it or waits for a lock on it.

- READ UNCOMMITTED

    `SELECT` statements are **performed in a nonlocking fashion**, but a possible earlier version of a row might be used. Thus, using this isolation level, such **reads are not consistent**. This is also called a **dirty read**. Otherwise, this isolation level works like READ COMMITTED.

- SERIALIZABLE

    This level is like REPEATABLE READ, but InnoDB **implicitly converts all plain SELECT statements to SELECT ... LOCK IN SHARE MODE if autocommit is disabled**.

## Consistent Nonlocking Reads（一致读）

A consistent read means that InnoDB uses multi-versioning to present to a query **a snapshot of the database at a point in time**. The query **sees the changes made by transactions that committed before that point of time, and no changes made by later or uncommitted transactions.** The exception to this rule is that the query **sees the changes made by earlier statements within the same transaction**.

If the transaction isolation level is *REPEATABLE READ*, all consistent reads within the same transaction **read the snapshot established by the first such read in that transaction**.

With *READ COMMITTED* isolation level, each consistent **read within a transaction sets and reads its own fresh snapshot**.

A consistent read **does not set any locks on the tables it accesses**, and therefore other sessions are free to modify those tables at the same time a consistent read is being performed on the table.

The snapshot of the database state applies to SELECT statements within a transaction, **not necessarily to DML statements**. If you insert or modify some rows and then commit that transaction, a `DELETE` or `UPDATE` statement issued from another concurrent *REPEATABLE READ* transaction **could affect those just-committed rows, even though the session could not query them**. **If a transaction does update or delete rows committed by a different transaction, those changes do become visible to the current transaction**. 

If you want to see the “freshest” state of the database, use either the *READ COMMITTED* isolation level or **a locking read**

## Locking Reads（加锁读）

- `SELECT ... LOCK IN SHARE MODE`

    Sets a shared mode lock on any rows that are read. 

- `SELECT ... FOR UPDATE`

    For index records the search encounters, **locks the rows and any associated index entries**, the same as if you issued an `UPDATE` statement for those rows.

# Index

- clustered index

The InnoDB term for a primary key index

- secondary index

A type of InnoDB index that represents a subset of table columns

# Locks Set by Different SQL Statements in InnoDB

A locking read, an UPDATE, or a DELETE generally **set record locks on every index record that is scanned** in the processing of the SQL statement. It does not matter whether there are WHERE conditions in the statement that would exclude the row. **InnoDB does not remember the exact WHERE condition, but only knows which index ranges were scanned.** The locks are normally next-key locks that also block inserts into the “gap” immediately before the record. However, **gap locking can be disabled explicitly**, which causes next-key locking not to be used.

**If a secondary index is used in a search and index record locks to be set are exclusive, InnoDB also retrieves the corresponding clustered index records and sets locks on them.**

If you have **no indexes** suitable for your statement and MySQL **must scan the entire table to process the statement, every row of the table becomes locked,** which in turn blocks all inserts by other users to the table.

- `SELECT ... FROM` is a **consistent read**, reading a snapshot of the database and setting **no locks unless the transaction isolation level is set to SERIALIZABLE**. However, only an index record lock is required for statements that lock rows using a unique index to search for a unique row.

- `For SELECT ... FOR UPDATE` or `SELECT ... LOCK IN SHARE MODE`, **locks are acquired for scanned rows**, and **expected to be released for rows that do not qualify for inclusion in the result set**.

    - `SELECT ... LOCK IN SHARE MODE` sets **shared next-key locks on all index records the search encounters**. However, only an index record lock is required for statements that lock rows using a unique index to search for a unique row.

    - `SELECT ... FOR UPDATE` sets an **exclusive next-key lock on every record the search encounters**. However, only an index record lock is required for statements that lock rows using a unique index to search for a unique row.

- `UPDATE ... WHERE ...` sets an **exclusive next-key lock on every record the search encounters**. However, only an index record lock is required for statements that lock rows using a unique index to search for a unique row.

    When `UPDATE` modifies a clustered index record, **implicit locks are taken on affected secondary index records**. The `UPDATE` operation also **takes shared locks on affected secondary index** records when performing duplicate check scans prior to inserting new secondary index records, and when inserting new secondary index records.

- `DELETE FROM ... WHERE ...` sets an **exclusive next-key lock on every record the search encounters**. However, only an index record lock is required for statements that lock rows using a unique index to search for a unique row.

- `INSERT` sets an **exclusive lock on the inserted row**. This lock is an index-record lock, **not a next-key lock** (that is, there is no gap lock) and does not prevent other sessions from inserting into the gap before the inserted row.

    **Prior to inserting the row, a type of gap lock called an insert intention gap lock is set.** This lock signals the intent to insert in such a way that multiple transactions **inserting into the same index gap need not wait for each other if they are not inserting at the same position** within the gap.
    
    If a duplicate-key error occurs, **a shared lock on the duplicate index record is set.** This use of a shared lock **can result in deadlock should there be multiple sessions trying to insert the same row** if another session already has an exclusive lock. 
    
- `INSERT ... ON DUPLICATE KEY UPDATE` differs from a simple INSERT in that **an exclusive lock rather than a shared lock is placed on the row to be updated when a duplicate-key error occurs**. 
    - An **exclusive index-record lock** is taken for a duplicate primary key value. 
    - An **exclusive next-key lock** is taken for a duplicate unique key value.

- `REPLACE` is done like an INSERT if there is no collision on a unique key. Otherwise, **an exclusive next-key lock** is placed on the row to be replaced.

- `INSERT INTO T SELECT ... FROM S WHERE ...` sets **an exclusive index record lock (without a gap lock) on each row inserted into T**. If the transaction isolation level is *READ COMMITTED*, or `innodb_locks_unsafe_for_binlog` is enabled and the transaction isolation level is not *SERIALIZABLE*, InnoDB **does the search on S as a consistent read (no locks)**. Otherwise, InnoDB sets **shared next-key locks on rows from S**.

- `CREATE TABLE ... SELECT ...` performs the SELECT with shared next-key locks or as a consistent read, as for `INSERT ... SELECT`.

    When a `SELECT` is used in the constructs `REPLACE INTO t SELECT ... FROM s WHERE ...` or `UPDATE t ... WHERE` col `IN (SELECT ... FROM s ...)`, InnoDB sets **shared next-key locks** on rows from table s.

- While initializing a previously specified AUTO_INCREMENT column on a table, InnoDB sets **an exclusive lock on the end of the index associated with the AUTO_INCREMENT column**.

    **InnoDB fetches the value of a previously initialized AUTO_INCREMENT column without setting any locks.**

- `LOCK TABLES` sets **table locks**, but it is the higher MySQL layer above the InnoDB layer that sets these locks.