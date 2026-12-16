# A change report, before and after

The project is a price tracker. A scheduled command visits each store, reads prices and saves them to a Postgres database. The change is a PR of 10 files that needs a careful human review.

## Before (shortened)

> F06b is ready for your line-by-line read. It's High tier and I won't merge it. All 342 tests pass, with lint, the secret scans and the database lint clean.
>
> Start with the migration, commit `6eef3c8`. It only adds a new `store_health` table, with row-level security on and no access for the public API roles.
>
> - Store health: a store that reads nothing and hits a store-side error 3 runs in a row is marked unhealthy.
> - 429 wait: a 429's `Retry-After` (capped at 24 h) makes later runs, dry runs included, skip that store without a request.
> - Stale runs: each real run first closes any run still marked `running` after 6+ hours.
>
> Revert plan: `git revert f68efb7 5eead6a`. The rehearsal only reverted the first code commit...
>
> Reviews: no Important findings. I fixed the six minor ones in `f68efb7`...
>
> Two calls for you: (1) A store error followed by a 429 counts as a failed run. (2) A 429 with no usable `Retry-After` sets no wait.

Every sentence is short and every fact is true, yet the reviewer cannot tell what they are looking at:

- It opens with a plan label and a test count, not with what changed.
- It names the migration but never the function that holds the rules.
- "Store-side error" is a term the author coined while working.
- The decisions come near the end, with no consequences, so there is nothing to decide between.
- The revert rehearsal and the review history belong in the PR description.

## After

> The price tracker now remembers how each store behaved on earlier runs. Until now every run started fresh, so it kept calling stores that had asked us to slow down, and nobody would notice a store that had been broken for days.
>
> A store that fails three runs in a row is now logged as unhealthy, though we keep trying it so we can see it recover. A store that replies "too many requests" (HTTP 429) is left alone for as long as it asks, up to 24 hours.
>
> **Before you run it:** push the migration with `supabase db push --remote`. Every run reads the new table first, so without it they all fail, dry runs included.
>
> **One decision for you:** if a 429 doesn't say how long to wait, the next run tries the store again as normal. The alternative is a default wait, such as an hour. I'd leave it unless you see repeated 429s.
>
> **Where to read**
>
> 1. `tracker/run.py:226`, `next_health`: all the rules, in about 20 lines. Check that they match what you want.
> 2. `tracker/run.py:170`, `finish`: saves the run's result and each store's health together. Check that nothing commits between them.
> 3. `supabase/migrations/20261215040506_store_health.sql`: adds one table. Check that the public API roles have no access.
>
> **Not proven:** all 342 tests pass, but the test database undoes every write, so none of them shows that the result and the health are really saved together. Read the second item slowly.
>
> This is high risk, so I won't merge it. The PR has the revert steps, the review results and two smaller behaviours I left out here.

The reviewer now knows what changed, what to decide and which function to open first. The smaller behaviours, closing runs that were killed partway and counting a server error followed by a 429 as a failure, stay in the PR because neither changes what the reviewer does next.
