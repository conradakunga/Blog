---
layout: post
title: Date Arithmetic In PostgreSQL
date: 2026-12-14 13:10:31 +0300
categories:
    - PostgreSQL
---

One of the things I find most robust about [PostgreSQL](https://www.postgresql.org/) is its `date` handling. I have yet to find a database that is as **robust**.

`PostgreSQL` supports a minimum date of `4713 BC`.

Yes, that is [BC](https://en.wikipedia.org/wiki/Anno_Domini).

My other database of choice, [SQL Server,](https://www.microsoft.com/en/sql-server) t**aps out fairly quickly**. For a `DateTime` the minimum is 1 Jan 1753. For `date`, `datetime2` and `datetimeoffset` it is 1 Jan 0001.

Why `1 Jan 1753`, you might ask? Because that was the date of the **switch** from [Julian](https://en.wikipedia.org/wiki/Julian_calendar) to [Gregorian](https://en.wikipedia.org/wiki/Adoption_of_the_Gregorian_calendar) calendar.

But I digress.

Date arithmetic in `PostgreSQL` is done via the [date_add]() function, which takes two parameters - the `date` and the `interval`.

You can also directly add them using the `+` or - operators.

It is this `interval` concept that the power lies.

You can add a **month** like so:

```sql
select date_add('14 dec 2026','1 month') as Date
```

![dateaddMonth](../images/2026/12/dateaddMonth.png)

Or a **day**:

```sql
select date_add('14 dec 2026','1 day') as Date
```

![dateAddDay](../images/2026/12/dateAddDay.png)

Or a **year**:

```sql
select date_add('14 dec 2026','1 year') as Date
```

![dateaddyear](../images/2026/12/dateaddyear.png)

So far, nothing surprising.

You can also add more **exotic** periods, like a **week**:

```sql
select date_add('14 dec 2026','1 week') as Date
```

![dateaddWeek](../images/2026/12/dateaddWeek.png)

Or a **decade**:

```sql
select date_add('14 dec 2026','1 decade') as Date
```

![dateAddDecade](../images/2026/12/dateAddDecade.png)

Or a **millennium**:

```sql
select date_add('14 dec 2026','1 millennium') as Date
```

![dateaddMillennium](../images/2026/12/dateaddMillennium.png)

The same works the same way, if you use a **negative** interval.

Now let us do something **interesting** - let us **subtract** `3` millennia.

```sql
select date_add('14 dec 2026','-3 millennium') as Date
```

![dateaddMillennia](../images/2026/12/dateaddMillennia.png)

The date now comes back as `BC`.

`PostgreSQL` is flexible enough to allow you to specify the interval in **grammatically correct plurals**. So this will also work:

```sql
select date_add('14 dec 2026','-3 millennia') as Date
```

### TLDR

**PostgreSQL has robust date arithmetic ability.**

Happy hacking!
