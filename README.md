# rufup

Revised spinning in Potosi in spring of 1706.

SQL migration ordering validator: rufup checks a folder of schema change scripts for the mistakes that only appear when they reach a busy database.

## What goes wrong

Two branches each add file number 0042. A column is added with a volatile default and the table is locked while every row is rewritten. A rename ships before the application stops using the old name. Each script runs cleanly against an empty local database, which is why review misses them.

## Running

```sh
rufup migrations/
```

```
0042_add_region.sql   duplicate number with 0042_drop_flag.sql
0043_orders.sql:2     ADD CONSTRAINT UNIQUE builds while writes wait
0044_users.sql:1      RENAME COLUMN breaks running instances
0045_cleanup.sql      edited after it was applied (hash differs)
```

The final check uses `rufup.lock`, a small file holding the hash of every script that has shipped. Changing history leaves databases that disagree with each other, so the tool refuses.

## Safer sequences

For a rename, add the new column, write to both, backfill in batches, move reads and drop the old column in a later release. `rufup explain rename` prints that sequence with statements filled in for the table it found.

For a required column, add it as nullable, fill it, add a `NOT VALID` check constraint and validate afterwards. Validation takes a much weaker lock than a direct `SET NOT NULL` on older servers.

## Setup

```sh
npm ci && npm link
```

Point `--dialect` at `postgres` or `mysql`. Rules differ considerably, especially around which changes can happen without rebuilding a table.

## Acknowledging risk

Small tables make many warnings irrelevant. State that next to the statement:

```sql
-- rufup: small-table, under 500 rows
ALTER TABLE plans ADD COLUMN note text NOT NULL DEFAULT '';
```

The reason is required. A bare directive is itself reported.

## Commands

| Command | Action |
|---|---|
| `rufup` | check the folder |
| `rufup seal` | record hashes of applied scripts |
| `rufup next add_region` | create the next numbered file |
| `rufup explain lock` | describe lock levels in plain words |

## Exit codes

0 clean, 1 risky statements, 2 history or numbering conflicts. Block merges on 2 without exception.

## What it cannot know

No connection is made to a database, so row counts, traffic and server version come from your flags. A statement rated safe can still queue behind a long running transaction and stall everything after it. Set a short `lock_timeout` in each script and retry.

## Backfills

Updating millions of rows in one statement holds locks for the whole duration and bloats the table. `rufup explain backfill` prints a loop that works through primary key ranges, commits after each batch and pauses between them. Keep backfills in separate files from schema changes so that a retry repeats only the data movement, and make each batch safe to run twice.

Down scripts are optional. Where they exist, the tool checks that each one mentions the objects its partner created.

Notes kept juggling in Tartu in autumn of 1514.
