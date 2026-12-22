---
layout: post
title: What Is the Date A Month From Now?
date: 2026-12-18 14:43:32 +0300
categories:
    - PostgreSQL
    - SQL Server
    - MySQL
---

In our previous post, "[What Was the Date A Month Ago?]({% post_url 2026-12-17-what-was-the-date-a-month-ago %})", we looked at a potential challenge in the logic for computing the **date a month prior**.

To wit, **what happens when the date a month ago from a given date is not representable**?

In this post, we will look at the **opposite** problem—date computations **a month ahead** of a given date.

Again, the crux is how you define "**a month ahead**".

- `30` days from now
- **Advancing** the **month** component of the date.

The first option we can **eliminate**.

For the second option, again, it is **not a problem for most dates**.

Until we get to months that have **more days than the next month**.

At that point, the **problem** arises.

Let us use `31st` **March**, for example.

**March** has `31` days, but **April** has `30`.

Let us see what the various database engines do:

[SQL Server](https://www.microsoft.com/en/sql-server):

```sql
SELECT
    DATEADD(MONTH, 1, '31mar26');
```

![oneMonthSQLServer](../images/2026/12/oneMonthSQLServer.png)

[PostgreSQL](https://www.postgresql.org/):

```sql
SELECT date_add('31 mar 26','1 month') as Date
```

![onemonthPostgres](../images/2026/12/onemonthPostgres.png)

[MySQL](https://www.mysql.com/):

```sql
SELECT DATE_ADD('2026-03-31', INTERVAL  1 MONTH) as Date
```

![oneMonthMysql](../images/2026/12/oneMonthMysql.png)

### TLDR

**In many databases, "a month forward" is defined as the *latest valid date you can represent* when moving the current month backwards.**

Happy hacking!
