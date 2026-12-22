---
layout: post
title: What Was the Date A Month Ago?
date: 2026-12-17 14:18:42 +0300
categories:
    - PostgreSQL
    - SQL Server
    - MySQL
---

**What was the date a month ago today?**

This is a very **common** problem when you do any `date`-based **computations**. 

Which looks like a simple problem.

Today is `17` **December**.

A month ago is obviously `17` **November**.

Pretty **simple**.

Just **replace the month component with the previous month**.

Until you get a date like `30` **March**.

There isn't a `30th` **February**.

So, in this case, when was a month ago?

There are **two** ways to handle it.

1. Move `30` days **backwards**.
2. Move the `Month` **backwards**. If the date you get is **invalid**, **move to the latest available valid date**.

The first approach is the **less attractive** of the two. Fixing the definition of a month to `30` days is **problematic** in many ways.

The second is the most **viable**.

And this, in fact, is what **most** databases do:

[SQL Server](https://www.microsoft.com/en/sql-server):

```sql
SELECT
    DATEADD(MONTH, -1, '30mar26');
```

![dateAddSQLServer](../images/2026/12/dateAddSQLServer.png)

[PostgreSQL](https://www.postgresql.org/):

```sql
SELECT date_add('30 mar 26','-1 month')
```

![dateAddPostgres](../images/2026/12/dateAddPostgres.png)

[MySQL](https://www.mysql.com/):

```sql
SELECT DATE_ADD('2026-03-30', INTERVAL  -1 MONTH) as Date
```

![dateAddMYSQL](../images/2026/12/dateAddMYSQL.png)

There is an obvious caveat to this: there will be multiple dates that give you the same value for "a month ago". In this case:

- `29th` March (for leap years)
- `30th` March
- `31st` March

### TLDR

**In many databases, "a month ago" is defined as the *latest valid date you can represent* when moving the current month backwards.**

Happy hacking!
