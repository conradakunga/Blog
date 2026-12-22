---
layout: post
title: Using Intervals In PostgreSQL
date: 2026-12-15 13:45:18 +0300
categories:
    - PostgreSQL
---

In our previous post, "[Date Arithmetic in PostgreSQL]({% post_url 2026-12-14-date-arithmetic-in-postgresql %})", we looked at how **date arithmetic** works in [PostgreSQL](https://www.postgresql.org/) using the concept of **intervals**.

For example, to add two **weeks** to a `date`, we do it like this:

```sql
select date_add('15 dec 26','2 weeks')
```

![](../images/2026/12/dateaAddTwoWeeks.png)

An **interval** is a **time period** between two dates, or a **span** of time.

Which means there is no law saying you cannot **combine intervals.**

You can do something like this:

```sql
select date_add('15 dec 26','1 year, 1 month, 1 week, 1 day, 1 hour, 1 minute')
```

This will return the following date, which is `1 year, 1 month, 1 week, 1 day, 1 hour, 1 minute` away from **midnight, 15 dec, 2025**

![](../images/2026/12/dateAddCustom.png)

In `PostgreSQL,` this is a **native data type**.

In most cases when you are using it, you can express it as a `string` (for example in **function arguments**).

However, you can also create one directly in SQL using the [MAKE_INTERVAL](https://neon.com/postgresql/date-functions/make_interval) function like so:

```sql
select make_interval(1,1,1,1,1,1,1)
```

This takes as parameters;

- Year
- Month
- Week
- Day
- Hour
- Minute
- Second

![interval](../images/2026/12/interval.png)

This is why the result says `8` **days** - `1` **week** + 1 **day**.

There are, of course, **overloads** for you to be as general as you want.

For example to specify 1 **year** and `1` **month**:

```sql
select make_interval(1,1)
```

![yearMon](../images/2026/12/yearMon.png)

### TLDR

**`Intervals` in *PostgreSQL* allow you to specify multiple time elements in a span.**

Happy hacking!
