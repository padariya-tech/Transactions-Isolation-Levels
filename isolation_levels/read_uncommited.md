# MySQL Isolation Level Demo – Dirty Read (READ UNCOMMITTED)

This document shows how to reproduce a **Dirty Read** using two MySQL terminals
(**Transaction T1** and **Transaction T2**) with **autocommit disabled**.

**Description**

**READ UNCOMMITTED** is the lowest isolation level.
A transaction can read data that has been modified by another transaction before it is committed. This can lead to dirty reads, where a transaction reads values that may later be rolled back.

Database table used:

```sql
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    balance INT
);

INSERT INTO accounts VALUES (1,1000);
```

---

# Step 1 — Open Two MySQL Terminals

Terminal 1 → **Transaction T1**
Terminal 2 → **Transaction T2**

---

# Step 2 — Disable Autocommit

## T1

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;
```

## T2

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;
```

---

# Step 3 — Initial Read

## T1

```sql
SELECT * FROM accounts;
```

Output

```
+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

## T2

```sql
SELECT * FROM accounts;
```

Output

```
+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

Both transactions see the same committed value.

---

# Step 4 — Update in T1 (Uncommitted)

## T1

```sql
UPDATE accounts SET balance = 2000 WHERE id = 1;

SELECT * FROM accounts;
```

Output

```
+----+---------+
| id | balance |
+----+---------+
| 1  | 2000    |
+----+---------+
```

The update is **not committed yet**.

---

# Step 5 — Dirty Read in T2

## T2

```sql
SELECT * FROM accounts;
```

Output

```
+----+---------+
| id | balance |
+----+---------+
| 1  | 2000    |
+----+---------+
```

T2 can see the **uncommitted update from T1**.

This is called a **Dirty Read**.

---

# Step 6 — Rollback in T1

## T1

```sql
ROLLBACK;

SELECT * FROM accounts;
```

Output

```
+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

The database returns to the original value.

---

# Step 7 — T2 Reads Again

## T2

```sql
SELECT * FROM accounts;
```

Output

```
+----+---------+
| id | balance |
+----+---------+
| 1  | 1000    |
+----+---------+
```

The previously read value **2000 never actually existed permanently**.

---

# Result

| Step           | Balance |
| -------------- | ------- |
| Initial value  | 1000    |
| Dirty read     | 2000    |
| After rollback | 1000    |

---

# Conclusion

Using **READ UNCOMMITTED isolation level**, one transaction can read **uncommitted data from another transaction**.

This leads to the **Dirty Read anomaly**, where a transaction reads a value that may later be rolled back.

---

# Key Commands Summary

```
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;
SELECT ...
UPDATE ...
ROLLBACK;
```

---
