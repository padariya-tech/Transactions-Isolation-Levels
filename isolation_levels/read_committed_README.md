# READ COMMITTED Isolation Level Demo

Goal: Show that **Dirty Reads are prevented**.

---

**Description**

**READ COMMITTED** ensures that a transaction only reads committed data from other transactions.
This prevents dirty reads, but a row may change if another transaction commits updates between two reads, causing non-repeatable reads.

## Table Setup

```sql
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    balance INT
);

INSERT INTO accounts VALUES (1,1000);
```

---

# Transaction T1

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;

SELECT * FROM accounts;

+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+

UPDATE accounts SET balance = 2000 WHERE id = 1;
```

---

# Transaction T2

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;

SELECT * FROM accounts;

+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

T2 **cannot see uncommitted value (2000)**.

---

# Commit in T1

```sql
COMMIT;
```

---

# T2 Reads Again

```sql
SELECT * FROM accounts;

+----+---------+
| id | balance |
+----+---------+
| 1  | 2000    |
+----+---------+
```

---

# Result

| Step         | Value |
| ------------ | ----- |
| Initial      | 1000  |
| After commit | 2000  |

Dirty read **does not occur**.
