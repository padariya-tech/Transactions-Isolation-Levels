# REPEATABLE READ Isolation Level Demo

Goal: Show **Non-Repeatable Reads are prevented**.

**Description**

**REPEATABLE READ** ensures that once a transaction reads a row, it will see the same value for that row throughout the transaction, even if another transaction commits changes later.
This prevents non-repeatable reads, but phantom rows may still appear in some database systems.


## Reset Table

```sql
UPDATE accounts SET balance = 1000 WHERE id = 1;
COMMIT;
```

---

# Transaction T1

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;

SELECT * FROM accounts;

+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

---

# Transaction T2

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;

UPDATE accounts SET balance = 2000 WHERE id = 1;
COMMIT;
```

---

# T1 Reads Again

```sql
SELECT * FROM accounts;

+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

Even though T2 committed **2000**, T1 still sees **1000**.

---

# Result

| Read        | Value |
| ----------- | ----- |
| First read  | 1000  |
| Second read | 1000  |

Non-repeatable read **does not occur**.
