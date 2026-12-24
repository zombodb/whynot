# whynot

Ask Postgres why a row is not in your result.

Draft of 2026-12-24. `whynot.row` and `EXPLAIN (WHYNOT ..)` explain any one `SELECT`, on Postgres 15 to 19. The rest is a plan.

**`EXPLAIN (WHYNOT '..')` is the way in for people.** A function that takes a query as text is a little unnatural, but its rows can be used in SQL. Both give the same engine Postgres's tree of the query.

## What users can ask

| Question | SQL |
|---|---|
| Why is this row missing? | `whynot.row(query, which)` |
| Why was it missing from the query I just ran? | `whynot.last(which)` |
| Why is my result empty? | `whynot.empty(query)` |
| What almost made it? | `whynot.near(query, misses)` |
| Why *is* this row here? | `whynot.why(query, which)` |
| Why does this query give a row that the other does not? | `whynot.differ(query, query)` |
| Why can't I see a row in this table at all? | `whynot.tuple(table, which)` |
| What in this query is likely to surprise me? | `whynot.traps(query)` |
| The same, and where in the plan it went | `EXPLAIN (WHYNOT 'o.id = 42') select ...` |

`which` is a condition in the names of the query, such as `o.id = 42`.

### `whynot.row`

```text
select * from whynot.row($$
  select o.id, c.name
  from orders o
  join customers c on c.id = o.customer_id
  left join refunds r on r.order_id = o.id
  where c.region = 'EU' and r.status <> 'done'
$$, 'o.id = 42');

 step |        condition        | verdict |              because
------+-------------------------+---------+-----------------------------------
    1 | o.id = 42               | found   | 1 row in orders
    2 | c.id = o.customer_id    | kept    | customer_id is 7
    3 | r.order_id = o.id       | kept    | no refund, so r.* is NULL
    4 | c.region = 'EU'         | kept    | region is 'EU'
    5 | r.status <> 'done'      | lost    | NULL, because r.status is NULL
```

**Every condition is tested, not only the first that fails.** Otherwise users fix one and find the next.

### `whynot.last`

No query to quote. It explains the last `SELECT` of the session, with the parameters it was run with. This is probably what people will use most in `psql`. The library has to be loaded in the session.

### `whynot.empty`

Needs no row. It finds the smallest sets of conditions that make the result empty together:

```text
 conflict |       condition        |                 because
----------+------------------------+------------------------------------------
        1 | o.status = 'shipped'   | 812 rows without the next condition
        1 | o.shipped_at is null   | 95 rows without the one before
```

Each is fine alone, and no row satisfies both.

### `whynot.near`

Rows that fail at most `misses` conditions, with the ones they failed. It finds the filter that is too strict when you do not know which row to ask about.

### `whynot.tuple`

Looks below SQL, at the versions of the row in the table's pages:

```text
 ctid  | state               | because
-------+---------------------+------------------------------------------------
 (0,3) | updated             | by transaction 7741, committed 14:02:11
 (0,9) | not yet committed   | by transaction 7755, still open in process 4182
```

It answers "I just inserted that!". Other answers: deleted, rolled back, committed after your snapshot was taken, hidden by a row-level security policy, or in a different table of the same name earlier in `search_path`. Commit times need `track_commit_timestamp`. A deleted version is only there until vacuum or pruning removes it, and the output says so.

### `whynot.traps`

Reads the query and the catalogs, and runs nothing: a `LEFT JOIN` undone by `WHERE`, `NOT IN` over something that can be NULL, `= NULL`, `BETWEEN` with a date as the end of a range of timestamps.

### Types and settings

- `whynot.verdict`, an enum: `found`, `absent`, `kept`, `lost`, `ignored`, `unknown`. `ignored` is for an aggregate that makes nothing of the row. **`unknown` is an honest answer**, given with its reason, and never a guess.
- `whynot.step`, a composite type, so results can be stored and compared.
- `whynot.max_rows` and `whynot.timeout` bound the work.

## How it works inside

### 1. One condition at a time

The central idea, and not that of the first draft, which computed every condition in one query and needed a cross join of all tables for it.

Postgres parses and analyzes the query. From its tree we take the tables and the conditions apart. Then we start with only the table of `which`, and add one condition at a time, with the tables that it needs. Each time Postgres plans and runs that tree, and the question is only whether a row is left. If not, the condition is lost, and stays out from then on.

So the answer cannot contradict Postgres. If the row is in the result, every step succeeds. If it is not, one must fail, and without those that are lost or unknown the row is there. A last query reads the values of one such row, for `because`.

It works on the tree, not on text, so names, views, operators and casts mean what they meant to Postgres. All queries run under one snapshot. The price is one small query for each condition.

`which` is put into a copy of the query as its `WHERE`, so Postgres resolves its names too.

### 2. Joins

The condition of an inner join is a step like any other. If no row of a table fits, all that is said of that table later is `unknown`: it is about a row that is not there. An outer join stays whole, loses no row, and tells whether a row fitted. Its nullable side is not looked into.

A `FULL JOIN` is less than that if the condition for the row can only hold for a real row of one side: then it is a `LEFT` or `RIGHT JOIN`, and with both sides an inner one. Postgres's planner makes the same step. If neither is sure, as with `USING`, the join stays whole.

What a `LATERAL` makes is a step of its own, once there are the tables that it reads. `TABLESAMPLE` is taken out, and put back as a step.

### 3. Groups

`which` names a row of the tables, and the question is whether it is in a group of the result. `bool_or(which)` in `HAVING` says whether a group has the row. With that as the first condition, those of `HAVING` are added one at a time, as those of `WHERE` are. Postgres does the grouping, so `ROLLUP` and `GROUPING SETS` need nothing of their own.

Then each aggregate: `ignored` if its `FILTER` is not true for the row, or if it leaves out NULLs and gets one. That does not take the row out of the group, so it is not `lost`. The catalog says it for strict transition functions. A few of Postgres's own, such as `sum(numeric)`, are not strict and leave out NULLs themselves; those are listed in the code by name. For an aggregate of somebody else that does so, we only say that it got a NULL.

If a join gives the row more than once, it can be in several groups. One in which all goes well is preferred.

### 4. DISTINCT ON, LIMIT and sets

Here the whole query runs, with one more column that marks the row, and a small query around it that looks for the mark. So Postgres says whether the row is there. A second such query says why: `rank()` over the same `ORDER BY` gives the place of the row, and how many share it. If `LIMIT` cuts through rows that `ORDER BY` does not tell apart, the answer says that another run can differ.

`DISTINCT` becomes `GROUP BY`, so that a mark on one of several equal rows is a mark on all of them.

Of `UNION`, `INTERSECT` and `EXCEPT`, each `SELECT` is explained alone. Then what the row gives there, its values, is looked for in the result of each operation around it. For a `LIMIT` over `UNION ALL`, each `SELECT` marks its own rows; for other operations a row is known by its values.

### 5. What is not run

A volatile function can give another answer, or change something. So nothing that has one is run: that condition is `unknown`. In a select list it is replaced by NULL, if nothing depends on it. Each condition is tried in a subtransaction, so one that raises an error is `unknown` and the rest goes on.

### 6. Row-level security

Postgres adds policies while it rewrites a query. Comparing the tree before and after shows which conditions are policies.

**"Hidden from you" and "does not exist" must look the same to a user whom the policy applies to.** Otherwise this extension is a hole in the policy. Only a user who bypasses the policies gets the difference.

### 7. Row versions

`whynot.tuple` scans the heap with `SnapshotAny`, which sees every version, then asks the transaction log about `xmin` and `xmax`. Subtransactions, row locks and MultiXacts need care: an `xmax` often means "locked", not "deleted". Owners of the table without applicable policies, and superusers, only.

### 8. EXPLAIN

The grammar takes any name as an option of `EXPLAIN`, and `EXPLAIN` refuses the ones that it does not know. So a hook on utility commands takes ours out before, on every major. What it asks travels in `utilityStmt` of the query, which a `SELECT` does not use. A second hook, on the explaining of one query, reads it there and puts the answer below the plan. In JSON, YAML and XML it is a second element beside the plan.

For `EXECUTE`, the prepared query takes its place, with the values as parameters. So the plan that is shown is one for these values, also when `EXECUTE` would use a generic one. In PL/pgSQL, the parser setup that comes with the parameters finds the variables.

Before 17, whoever has the second hook does all that Postgres does without it, for every `EXPLAIN` of the session. That is a copy of a few lines of `explain.c`, and a test holds it to them.

Still to do: to put the verdicts on the nodes of the plan that apply each condition, with the hook for nodes that 18 has. Some conditions have no single node, because the planner merged or removed them, and stay below the plan.

### 9. Remembering the last query

A hook on `ExecutorStart` keeps the text and parameters in the memory of the session. It skips queries inside functions, and whynot's own.

## What it shows of Aorta

| Part | Used for |
|---|---|
| Hooks | `last`, the `EXPLAIN` option |
| Query trees, five majors | everything |
| Planner and executor | running rewritten trees |
| Heap, snapshots, transaction status | `tuple` |
| Memory contexts, `aorta.Session` | trees and the remembered query |
| Sets, enum, composite type, settings | the SQL surface |
| Tests with several sessions | uncommitted and concurrent rows |

Not used: shared memory, workers, index access methods, aggregates. Nothing here needs them.

## Rules

- It runs only `SELECT`, as the calling user and with that user's rights.
- Nothing with a volatile function is run.
- Conditions in `WHERE` can protect each other, as in `x <> 0 and 1 / x > 2`. Testing all of them can raise an error that the original does not. Then that condition is `unknown`, with the error as the reason.

## Order of work

1. **Proof: done.** `row` for joins, outer joins, `WHERE`, `NOT IN` and views.
2. **Done:** `EXPLAIN (WHYNOT ..)`, with the verdicts below the plan, on all majors. `GROUP BY`, `HAVING` and aggregates.
   **Done:** `FULL JOIN`, `LATERAL`, `DISTINCT ON`, `LIMIT`, sets, parameters. Next: `last`.
3. `tuple`. It stands alone and could go in parallel.
4. `empty`, `near`, `traps`.
5. Policies by name, and the verdicts on the nodes of the plan.
6. `why`, `differ`.

**How we know it is right:** the tests ask about each of 60 rows in more than 100 shapes of query, over random tables full of NULLs. Something must be lost exactly when Postgres leaves the row out. Another test puts joins, conditions and endings together at random, others at each run; all 7,920 combinations were asked once on each version. Still to do: a test that the row comes back without the lost conditions.
