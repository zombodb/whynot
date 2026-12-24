# whynot

Ask Postgres why a row is not in your result. An extension in [Blood](https://blood-lang.org), made with [Aorta](https://github.com/zombodb/aorta), for Postgres 15 to 19.

```text
explain (costs off, whynot 'o.id = 44')
select c.region, count(*), sum(o.total)
from orders o join customers c on c.id = o.customer_id
group by c.region having sum(o.total) > 30;

 HashAggregate
   ...
 Why Not: o.id = 44
   found: o.id = 44
   kept: c.id = o.customer_id
     c.id is 9, o.customer_id is 9
   kept: GROUP BY c.region
     c.region is US
   lost: HAVING sum(o.total) > (30)::numeric
     sum(o.total) is 20
   kept: count(*)
   ignored: sum(o.total)
     it leaves out NULLs, and o.total is NULL
```

## Set up

```sql
create extension whynot;
alter database mydb set session_preload_libraries = 'whynot';   -- for new sessions
```

`create extension` makes the function `whynot.row`, which gives rows that SQL can go on with:

```sql
select * from whynot.row('select id from orders where total > 5', 'id = 44');
```

The option of `EXPLAIN` is a hook, and Postgres has a hook only in sessions that have loaded the library. That is what the setting is for. It replaces the value that is there, so name the other libraries too if you have any. Without it, a session knows `WHYNOT` after its first call of `whynot.row`, or after `load 'whynot'`, which only a superuser may do.

## What it says

| Verdict | |
|---|---|
| `found`, `absent` | whether there is such a row at all |
| `kept`, `lost` | what a condition did to it |
| `ignored` | the row is in the group, but this aggregate makes nothing of it |
| `unknown` | it cannot be said, for the reason that is given |

All conditions are tried, not only the first that fails. Without the ones that are lost or unknown, the row would be in the result.

It runs the query, in parts, also for a plain `EXPLAIN`, as the user who asks and with that user's rights. A row that a policy hides from you is `absent`, like one that does not exist.

It explains one `SELECT` with all that can be in it: joins of every kind, `LATERAL`, subqueries, `GROUP BY` and `HAVING`, `DISTINCT ON`, `UNION`, `INTERSECT` and `EXCEPT`, `ORDER BY` with `LIMIT` and `OFFSET`. With `EXPLAIN`, also `EXECUTE` of a prepared statement, and a query in PL/pgSQL with its variables.

```text
explain (whynot 'id = 7') select id from t order by n limit 5;
   lost: LIMIT 5
     it is one of rows 6 to 7 of 10, which ORDER BY does not tell apart
```

**What it does not run again is `unknown`:** a condition with a volatile function such as `random()` or `nextval()`, and a `TABLESAMPLE` without `REPEATABLE`. A condition that raises an error, such as a division by zero, is `unknown` too, with the error as the reason. All others are still answered.

**With `UNION` and its like,** each `SELECT` that knows the names in your condition is explained, one after the other. The row is in the result if one of them loses nothing.

**What it refuses:** statements that write, also in a `WITH`, and rows of a subquery that has a volatile function.

This is early. [DESIGN.md](DESIGN.md) has how it works, and what comes next.

```sh
aorta run          # psql, with the extension in it
aorta test all     # its tests, on every major
```

[PostgreSQL License](LICENSE)
