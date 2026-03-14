# SERIALIZABLE Isolation Level Demo

Goal: Prevent **Phantom Reads**.

**Description**

**SERIALIZABLE** is the highest isolation level.
Transactions execute as if they were run one after another (serially). It prevents dirty reads, non-repeatable reads, and phantom reads, but it may reduce concurrency because transactions can block each other.

## Reset Table

```sql
UPDATE accounts SET balance = 1000 WHERE id = 1;
COMMIT;
```

---

# Transaction T1

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;

SELECT * FROM accounts;
```

T1 reads existing rows.

---

# Transaction T2

```sql
SET autocommit = 0;
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;

INSERT INTO accounts VALUES (2,3000);
```

This query will **block / wait**.

---

# T1 Commit

```sql
COMMIT;
```

---

# T2 Continues

```sql
COMMIT;
```

Row insert succeeds after T1 finishes.

---

# Result

| Behavior             | Explanation                          |
| -------------------- | ------------------------------------ |
| Insert blocked       | Serializable ensures strict ordering |
| Transactions execute | As if sequential                     |
