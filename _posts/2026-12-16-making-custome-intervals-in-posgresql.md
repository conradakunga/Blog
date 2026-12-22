---
layout: post
title: Making Custom Intervals in PostgreSQL
date: 2026-12-16 14:06:50 +0300
categories:
    - PostgreSQL
---

In our previous post, "[Using Intervals in PostgreSQL]({% post_url 2026-12-15-using-intervals-in-postgresql %})", we looked at how to create **intervals** in [PostgreSQL](https://www.postgresql.org/).

We saw that we could use the `make_interval` function to specify **what we need**.

Like so:

```sql
select make_interval(1,1,1,1,1,1,1)
```

![interval](../images/2026/12/interval.png)

But what if we had a truly **exotic** interval, like `1` **year** and `1` second?

We could of course do it this way:

```sql
select make_interval(1,0,0,0,0,0,1) as Interval;
```

![exoticInterval](../images/2026/12/exoticInterval.png)

But it looks very **ugly** and is **hard to read**.

A better way is to use **named arguments**, as follows:

```sql
select MAKE_INTERVAL( years => 1, secs => 4);
```

![makeIntervalCustom](../images/2026/12/makeIntervalCustom.png)

Much **clearer** to read.

Happy hacking!
