# whynot

Ask Postgres why a row is not in your result. An extension in Blood, made with [Aorta](https://github.com/zombodb/aorta). Early: see [DESIGN.md](DESIGN.md).

```sql
select * from whynot.row($$
  select o.id from orders o
  join customers c on c.id = o.customer_id
  left join refunds r on r.order_id = o.id
  where c.region = 'EU' and r.status <> 'done'
$$, 'o.id = 42');
```

It refuses what it cannot explain yet: grouping, `LIMIT`, `UNION`, `FULL JOIN`, `LATERAL`, volatile functions.

```sh
aorta run          # psql, with the extension in it
aorta test all     # its tests, on every major
```
