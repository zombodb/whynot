# whynot

Ask Postgres why a row is not in your result.

Draft of 2026-12-24. The first step, the proof, is done: `whynot.row` works for joins, outer joins, `WHERE`, subqueries in conditions and views on Postgres 15, 18 and 19. The rest is a plan.

**`EXPLAIN (WHYNOT '..')` is where this should end up.** A function that takes a query as text is a little unnatural, and is only the first way in. So the engine works on Postgres's tree of a query, which both can give it.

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

- `whynot.verdict`, an enum: `found`, `kept`, `lost`, `absent`, `unknown`. **`unknown` is an honest answer**, given with its reason, and never a guess.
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

The condition of an inner join is a step like any other. If no row of a table fits, all that is said of that table later is `unknown`: it is about a row that is not there. An outer join stays whole, loses no row, and tells whether a row fitted. Its nullable side is not looked into. `FULL JOIN` is refused so far.

### 3. Row-level security

Postgres adds policies while it rewrites a query. Comparing the tree before and after shows which conditions are policies.

**"Hidden from you" and "does not exist" must look the same to a user whom the policy applies to.** Otherwise this extension is a hole in the policy. Only a user who bypasses the policies gets the difference.

### 4. Row versions

`whynot.tuple` scans the heap with `SnapshotAny`, which sees every version, then asks the transaction log about `xmin` and `xmax`. Subtransactions, row locks and MultiXacts need care: an `xmax` often means "locked", not "deleted". Owners of the table without applicable policies, and superusers, only.

### 5. The real plan

On 18 and later, an extension can add an option to `EXPLAIN`. On 15 to 17 a hook on utility commands could take our option out before Postgres refuses it, since the grammar allows any name there. That has not been tried. The verdicts from step 1 are placed on the plan nodes that apply each condition. Some have no single node, because the planner merged or removed them, and those are listed below the plan.

### 6. Remembering the last query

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
- A query with a volatile function can give another answer when run again. It is refused unless the user allows it.
- Conditions in `WHERE` can protect each other, as in `x <> 0 and 1 / x > 2`. Testing all of them can raise an error that the original does not. Then that condition is `unknown`, with the error as the reason.

## Order of work

1. **Proof: done.** `row` for joins, outer joins, `WHERE`, `NOT IN` and views.
2. `EXPLAIN (WHYNOT ..)`, first with the verdicts below the plan, on all majors. Then `last`.
3. `tuple`. It stands alone and could go in parallel.
4. `empty`, `near`, `traps`.
5. Policies by name, and the verdicts on the nodes of the plan.
6. `GROUP BY` and `HAVING`, `LIMIT` ("it was row 14 of 10"), `UNION`, `why`, `differ`.

Recursive queries stay `unknown`.

**How we know it is right:** the test `it_agrees_with_postgres` asks about each of 60 rows in 33 shapes of query, over random tables full of NULLs. Something must be lost exactly when Postgres leaves the row out. The shapes are written by hand; making them at random too is still to do, and so is a test that the row comes back without the lost conditions.
