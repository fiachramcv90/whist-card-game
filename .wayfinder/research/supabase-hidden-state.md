# Holding hidden information in a Supabase-backed realtime game

**Question.** How do you hold authoritative game state on Supabase such that each player sees only their own hand, and no client can read another player's cards?

**Context.** Contract Whist / "Oh Hell", 3–7 players per table. Next.js on Vercel; Supabase Auth + Postgres + Realtime.

**Status.** Research only. This document deliberately does **not** pick a pattern — that is a later decision ticket.

**Sources.** All primary, from `supabase.com/docs` (retrieved 2026-07-29). URLs cited inline.

---

## 0. The one-line answer

Supabase gives you two independent enforcement points, and they work at different granularities:

| Mechanism | Granularity of the security check | Filters payload contents? |
| --- | --- | --- |
| Postgres Changes | **Row** — RLS is evaluated per subscriber, per changed row | Yes |
| Broadcast / Presence | **Topic (channel)** — RLS on `realtime.messages` decides *who may join*, not *what they receive* | **No** |

So "each player sees only their own hand" is achievable with either, but by *different* means: with Postgres Changes you rely on RLS to drop rows; with Broadcast you must shard the data into per-player topics yourself, because once a client is in a topic it receives every byte published to it.

Everything below elaborates and adds the caveats.

---

## 1. Row Level Security as the filter

### 1.1 Does RLS scope a `hands` table for plain queries?

Yes — this is ordinary Postgres RLS. A policy of the form

```sql
alter table public.hands enable row level security;

create policy "player can read own hand"
on public.hands for select to authenticated
using ( (select auth.uid()) = player_id );
```

means a `select * from hands where game_id = ...` returns only the caller's rows, regardless of what the client asks for. The `(select auth.uid())` wrapping is not cosmetic: Supabase's own database linter (`0003_auth_rls_initplan`) documents that a bare `auth.uid()` in a policy is evaluated **once per row**, and wrapping it in a subquery caches it once per query — "reduces the overhead from a few seconds to a few microseconds with no impact on the result set."
<https://supabase.com/docs/guides/database/database-advisors?lint=0003_auth_rls_initplan>

### 1.2 Does it hold for Realtime's Postgres Changes?

Yes, explicitly:

> "When using Postgres Changes on tables with RLS, database records are sent only to clients who are allowed to read them based on your RLS policies. Private and public channels can subscribe to Postgres Changes."
> — <https://supabase.com/docs/guides/realtime/authorization> ("Interaction with Postgres Changes")

This is the *only* Realtime feature that performs row-level filtering of payloads.

### 1.3 Documented caveats on Postgres Changes + RLS

All from <https://supabase.com/docs/guides/realtime/postgres-changes>:

- **Fan-out cost is O(subscribers × changes).** "For the `Postgres Changes` feature, every change event must be checked to see if the subscribed user has access. For instance, if you have 100 users subscribed to a table where you make a single insert, it will then trigger 100 'reads': one for each user." For a 7-player table this is a small constant, but it scales with *concurrent tables*, not players per table.
- **Single-threaded, so compute upgrades don't help much.** "Database changes are processed on a single thread to maintain the change order. That means compute upgrades don't have a large effect on the performance of Postgres change subscriptions." (Note: this is also the only explicit **ordering guarantee** in the docs — see §5.)
- **Back-pressure becomes latency, then timeouts.** "If your database cannot authorize the changes rapidly enough, the changes will be delayed until you receive a timeout."
- **Supabase's own scaling advice is to stop using it.** "If you are using Postgres Changes at scale, you should consider using separate 'public' table without RLS and filters. Alternatively, you can use Realtime server-side only and then re-stream the changes to your clients using a Realtime Broadcast."
- **DELETE events cannot be filtered.** "You can't filter Delete events when tracking Postgres Changes."
- **RLS does not apply to DELETEs at all.** "RLS policies are not applied to `DELETE` statements, because there is no way for Postgres to verify that a user has access to a deleted record. When RLS is enabled and `replica identity` is set to `full` on a table, the `old` record contains only the primary key(s)." → *For a card game this is actually protective*: if you model "card leaves hand" as a DELETE, the leaked `old` payload is only the PK. But it also means you cannot rely on RLS to hide DELETE notifications; every subscriber to the table sees that *something* was deleted.
- **`replica identity full` is required to get `old` records at all**, and combined with RLS it is degraded to PKs only (above).
- **Payload truncation.** Postgres Changes payload limit is 1,024 KB; "when this limit is reached, the `new` and `old` record payloads only include the fields with a value size of less than or equal to 64 bytes." (<https://supabase.com/docs/guides/realtime/limits>)
- **Private schemas need explicit grants**, and the docs warn: "We strongly encourage you to enable RLS and create policies for tables in private schemas. Otherwise, any role you grant access to will have unfettered read access to the table."
- **Policy cache lifetime.** Client access policies "are cached for the duration of the connection. Your database is not queried for every Channel message." The cache refreshes on connect/subscribe and on a new JWT via the `access_token` message; "if a new JWT is never received on the Channel, the client will be disconnected when the JWT expires." Docs advise keeping the JWT expiry window short. (<https://supabase.com/docs/guides/realtime/authorization>) → A player's permissions are therefore *not* re-derived mid-hand; if seat membership changes, the stale policy can persist for the life of the connection.
- **`pgrst.db_pre_request` does not apply to Realtime** — a helper you install for the Data API will not run for Realtime; call it inside the policy instead.
- **Never ship the `service_role` key to the browser**: "the role is authorized to bypass row-level security."

### 1.4 Column Level Security — a partial alternative

Postgres column privileges can hide a column of a row the user *can* otherwise read (<https://supabase.com/docs/guides/database/postgres/column-level-security>). Supabase explicitly discourages it: "This is an advanced feature. We do not recommend using column-level privileges for most users. Instead, we recommend using RLS policies in combination with a dedicated table for handling user roles." Also: "Restricted roles cannot use the wildcard operator (`*`) on the affected table," and "If you turn off a column privilege you won't be able to use that column at all. All operations (insert, update, delete) as well as using `select *` will fail."

Relevance here: a `games.hands jsonb` column cannot be safely half-hidden. Splitting hands into their own row-per-player table is the idiomatic move.

---

## 2. Postgres Changes vs Broadcast vs Presence

### 2.1 What each delivers

- **Postgres Changes** — WAL-derived `INSERT`/`UPDATE`/`DELETE` events carrying `new`/`old` row payloads, per table/schema, with server-side filters (`eq`, `neq`, `lt`, `lte`, `gt`, `gte`, `in`). Requires the table to be in the `supabase_realtime` publication. (<https://supabase.com/docs/guides/realtime/postgres-changes>, <https://supabase.com/docs/guides/realtime/subscribing-to-database-changes>)
- **Broadcast** — arbitrary low-latency JSON messages on a named topic, sendable from (a) client libraries over WebSocket, (b) the REST API, or (c) **the database**, via `realtime.send()` / `realtime.broadcast_changes()`. (<https://supabase.com/docs/guides/realtime/broadcast>)
- **Presence** — each client publishes a small "presence payload" under a presence key; the server keeps a merged view and emits `sync` / `join` / `leave`. `presenceState()` returns *every* client's payload. Docs: "Presence syncs state through the server and notifies **all** subscribers on every change… Presence is best suited for slow-changing state such as online/offline status." (<https://supabase.com/docs/guides/realtime/presence>) → Useful for "who is at the table / who dropped", **never** for hand data.

### 2.2 Authorization models

Broadcast and Presence are authorized by RLS policies on the `realtime.messages` table:

> "You can control client access to Realtime Broadcast and Presence by adding Row Level Security policies to the `realtime.messages` table… The validation is done when the user connects. When their WebSocket connection is established and a Channel topic is joined, their permissions are calculated based on: the RLS policies on the `realtime.messages` table; the user information sent as part of their Auth JWT; the request headers; the Channel topic the user is trying to connect to."
> — <https://supabase.com/docs/guides/realtime/authorization>

Mechanics worth knowing:

- `select` policies on `realtime.messages` = may *receive*; `insert` policies = may *send*. `realtime.messages.extension` is `'broadcast'` or `'presence'`, so the two features are policed separately.
- The helper `realtime.topic()` returns the topic string being joined — this is the hook that lets you write "may this user join `game:<id>:player:<uid>`?".
- JWT claims are readable via `current_setting('request.jwt.claims')`.
- The client must opt in: `supabase.channel(topic, { config: { private: true } })`, plus `await supabase.realtime.setAuth()`.
- "To enforce private channels you need to disable the 'Allow public access' setting in Realtime Settings." **Without this, public channels remain joinable and the whole scheme is moot.**
- "Realtime does not store any messages in your `realtime.messages` table" for the authorization check — it inserts, reads, and rolls back.
- Caution in the docs: "Increased RLS complexity can impact database performance and connection time, leading to higher connection latency and decreased join rates."

### 2.3 ⚠️ Where Broadcast bypasses row-level filtering — flag this explicitly

Broadcast authorization is **topic-scoped only**. Two verbatim statements make this unambiguous:

> "The public flag (the last argument in `realtime.send(payload, event, topic, is_private)`) only affects **who can subscribe to the topic not who can read messages from the database**."

> "Regardless if it's public or private, the Realtime service connects to your database as the authenticated **Supabase Admin role**."
> — <https://supabase.com/docs/guides/realtime/broadcast>

Consequences for this project:

1. There is **no per-row, per-subscriber filtering of Broadcast payloads**. If you publish the full game state (including all hands) to `game:<id>`, every authorized member of that topic receives all of it. Devtools reads it. RLS on your `hands` table does nothing here — the message never passed through `hands` RLS on the way out.
2. `realtime.broadcast_changes()` in an `AFTER INSERT OR UPDATE OR DELETE` trigger sends `NEW` and `OLD` **whole records** to the topic (docs' own example passes `NEW, OLD` straight through). Attaching this naively to a `hands` table publishes every player's cards to whoever is on that topic.
3. Therefore the only safe Broadcast shape for hidden information is **one topic per player** (e.g. `game:<gameId>:player:<userId>`), with an RLS policy on `realtime.messages` asserting `realtime.topic() = 'game:'||g||':player:'||auth.uid()::text` (or the equivalent join against a `game_players` table), plus a separate **public** topic `game:<gameId>` carrying only information that is legitimately common knowledge (trick so far, trump, bids, scores, whose turn).
4. All database broadcasts are private by default and "a public broadcast only reaches public channels and a private broadcast only reaches private channels" — the `is_private` flag on `realtime.send()` must match the client's `config.private`, or messages silently do not arrive.
5. Broadcast-from-database messages are **persisted** in `realtime.messages` (partitioned daily) and "will be deleted after 3 days". Broadcast Replay lets a *private* channel re-read up to 25 earlier messages via `{ since, limit }` (supabase-js ≥ 2.74.0). Anything you broadcast into a per-player topic sits in the database for 3 days — relevant if hands are considered sensitive after the fact, and useful for reconnect/resync.

---

## 3. Server-side authority: the referee

Two options, both first-party.

### 3.1 Postgres function, `security definer`

A `security definer` function runs as its owner, not the caller, so it can read and write tables the player cannot touch directly — exactly what a referee needs (read the whole deal, validate, mutate, deal the next trick).

Supabase's linter docs state the security model plainly: "When a function is declared `SECURITY DEFINER`, it executes with the role of its owner, not the caller. The owner is usually a privileged role created by Supabase (for example `postgres` or `supabase_admin`) which can read every row in every RLS-protected table." (<https://supabase.com/docs/guides/database/database-advisors?lint=0028_anon_security_definer_function_executable>)

The corresponding footgun, from the same page:

- "Postgres' default function ACL is `EXECUTE` to `PUBLIC`, and Supabase additionally grants default privileges for new functions to `anon, authenticated, service_role`. So a function created in `public` is, by default, executable by `anon`."
- PostgREST exposes it at `/rest/v1/rpc/<name>` automatically; "the function does not need to appear anywhere in the documented API for the call to work."
- Mitigations given: `revoke execute on function ... from anon, public;`, `alter default privileges in schema public revoke execute on functions from anon, public;`, and always `set search_path = ''` (as the docs' own trigger examples do).

So a `play_card(game_id, card)` RPC must: be `security definer`, be executable by `authenticated` **only**, derive the actor from `auth.uid()` and never from an argument, and validate everything.

**Latency:** in-database, one round trip from the browser to PostgREST — the fastest of the options, and the mutation, the legality check and the broadcast can all be in a single transaction (a trigger calling `realtime.send()` fires within it).

### 3.2 Edge Function (Deno)

<https://supabase.com/docs/guides/functions> and <https://supabase.com/docs/guides/functions/regional-invocation>:

- "Edge Functions automatically execute in the region closest to the user making the request… However, if your function performs intensive database or storage operations, executing in the same region as your database often provides better performance." Target regions are selectable via `x-region` / `FunctionRegion`, or `forceFunctionRegion` when headers can't be set.
- "**Cold starts & concurrency:** cold starts are possible — design for short-lived, idempotent operations."
- "**Database connections:** treat Postgres like a remote, pooled service — use connection pools or serverless-friendly drivers."
- Explicit region pinning is not failed over: "When you explicitly specify a region via the `x-region` header, requests will NOT be automatically re-routed to another region."

So a referee in an Edge Function pays: client → nearest edge node → (possibly cross-region) Postgres → back. Pinning to the DB region trades a slower first hop for a faster DB hop. It buys you TypeScript (shareable with the Next.js client for optimistic UI), easier testing, and access to non-SQL logic (RNG, external APIs).

A third variant worth naming: a **Next.js route handler / server action on Vercel** holding the secret key and doing the same job. Not covered by Supabase docs, but it is the same trust model as an Edge Function with different latency and deploy characteristics.

### 3.3 How a client learns the result

Three shapes, not mutually exclusive:

1. **RPC return value.** The referee returns the caller's new view synchronously. Simplest; the acting player gets immediate confirmation; other players still need push.
2. **Realtime push.** The referee's write triggers `realtime.send()` / `broadcast_changes()` into the public table topic and into each per-player topic; every client (including the actor) reacts to the event. Uniform code path, at the cost of a round trip through WAL → Realtime → WebSocket. Benchmarked median latency for DB-originated broadcast at very high load was 46 ms (p95 132 ms) — <https://supabase.com/docs/guides/realtime/benchmarks>.
3. **Push-as-signal, pull-for-secrets.** Broadcast a version number / "state changed" ping on the public topic; each client then `select`s its own hand through RLS. Keeps secrets out of the messaging layer entirely, at the cost of an extra round trip per event.

---

## 4. Preventing illegal moves, not just hiding cards

Hiding cards and preventing cheating are separate problems, and RLS solves only part of the second.

- **RLS can express "may I write this row?" but not "is this play legal?"** A `with check` clause can enforce `player_id = auth.uid()` — i.e. you cannot play *as* someone else. It cannot readily express "you must follow suit if you hold the led suit", "it is your turn", "you may not bid a total that makes the hand round" without reading other rows the player must not see.
- Therefore **the client must not have `insert`/`update` on the tables that constitute game state at all.** The write path should be a single `security definer` RPC (or an Edge Function using the secret key), and `authenticated` should hold no direct DML grants on `hands`, `tricks`, `plays`, or `games`. A modified client can then only call `play_card(...)` with bad arguments — which the referee rejects.
- **Dealing and shuffling must happen server-side.** If the client generates or sees the deal, hidden information is gone before any policy runs. The referee owns the RNG and inserts the per-player rows.
- **Turn order, following suit, trump, bid legality, trick winner, scoring** all belong in the same referee, in one transaction, keyed off state read *from the database*, never from the request body. The request should carry at most `(game_id, card)` plus an idempotency/version token; the actor is `auth.uid()`.
- **Idempotency / double-submit.** Include the expected state version in the call and reject on mismatch, so a replayed or duplicated request cannot play a card twice.
- **Don't leak by omission.** Even with per-player topics, side channels leak: the *number* of rows in a `hands` table, `count(*)` results, timing of writes, or a `DELETE` event visible to all subscribers can reveal information. Deny `select` at row level, and prefer not to expose the table to clients at all.

---

## 5. Realtime limits relevant to a 3–7 player table

From <https://supabase.com/docs/guides/realtime/limits>:

| | Free | Pro | Pro (no spend cap) / Team |
| --- | --- | --- | --- |
| Concurrent connections | 200 | 500 | 10,000 |
| Messages per second | 100 | 500 | 2,500 |
| Channel joins per second | 100 | 500 | 2,500 |
| **Channels per connection** | **100** | **100** | **100** |
| Presence keys per object | 10 | 10 | 10 |
| Presence messages/sec | 20 | 50 | 1,000 |
| Broadcast payload size | 256 KB | 3,000 KB | 3,000 KB |
| Postgres change payload size | 1,024 KB | 1,024 KB | 1,024 KB |

Reading these against a 3–7 player table:

- **Channels per connection = 100** is the constraint that matters for the two-topic-per-player design: one public table topic + one private player topic = 2 channels per player. Comfortable.
- **Concurrent connections** is per *client*, not per table. A 7-player table = 7 connections. Free tier ≈ 28 simultaneous tables; Pro ≈ 71; Pro uncapped ≈ 1,428. This is the practical ceiling on concurrency.
- **Messages/sec** is project-wide. Whist is turn-based and low-rate: a trick is ~7 plays, each producing maybe 1 public + 1–7 private messages. Even at 100 msg/s (Free) this supports many concurrent tables, but note the fan-out multiplier if you push a full per-player state snapshot on every event.
- **Payload sizes** are irrelevant at this scale — a full 7-hand deal is well under 256 KB.
- **Presence keys per object = 10** caps a presence payload's keys; fine for `{ user_id, seat, online_at }`, and 7 players ≤ any per-object concern.
- **Limit errors** surface as WebSocket replies `too_many_channels`, `too_many_connections`, `too_many_joins`, and `tenant_events` (which *disconnects* clients when the project exceeds messages/sec; "supabase-js will reconnect automatically when the message throughput decreases below your plan limit").

### Ordering and delivery guarantees

- **Postgres Changes: ordered.** "Database changes are processed on a single thread **to maintain the change order**." (<https://supabase.com/docs/guides/realtime/postgres-changes>)
- **Broadcast: no ordering or delivery guarantee is documented.** What the docs offer instead is (a) an opt-in server acknowledgement, `channel(topic, { config: { broadcast: { ack: true } } })`, which "confirm[s] that the Realtime servers have received your message", and (b) **Broadcast Replay** for private channels over database-originated messages — `{ since, limit }`, max 25 messages, explicitly aimed at "ensuring users always see the latest events after a page reload or network interruption". (<https://supabase.com/docs/guides/realtime/broadcast>)
- **Practical implication:** treat Realtime as a hint, not a ledger. Every client-side reducer should carry a monotonic `version` / `seq` from the database, ignore stale or out-of-order messages, and be able to re-fetch authoritative state over REST/RPC on reconnect. This is required regardless of which pattern is chosen.

---

## 6. "Broadcast from Database" / `realtime.broadcast_changes` — is it current, does it help?

**It is current, and it is the documented recommendation.** <https://supabase.com/docs/guides/realtime/subscribing-to-database-changes> opens by ranking the two options:

> "1. Broadcast. **This is the recommended method for scalability and security.** 2. Postgres Changes. This is a simpler method. It requires less setup, but does not scale as well as Broadcast."

and closes with "We recommend using Broadcast for most use cases."

How it works (<https://supabase.com/docs/guides/realtime/broadcast>, "Trigger broadcast messages from your database"):

> "Realtime directly reads your Write-Ahead Log (WAL) file using a publication against the `realtime.messages` table. Whenever a new insert occurs, a message is sent to connected users. It uses partitioned tables per day… Tables older than 3 days are deleted. Broadcasting from the database works like a client-side broadcast, using WebSockets to send JSON payloads. Realtime Authorization is required and enabled by default."

Two functions:
- `realtime.send(payload jsonb, event text, topic text, private boolean)` — arbitrary payload, arbitrary topic. **This is the one that helps here**, because *you* choose what goes in the payload and which topic it lands on.
- `realtime.broadcast_changes(topic, event, operation, table, schema, NEW, OLD)` — a convenience wrapper that ships whole rows. Convenient for public state, **dangerous for `hands`** (see §2.3.2).

**Does it help with hidden information?** Yes, but only because it lets a `security definer` trigger/function *compute a per-recipient payload and address it to a per-recipient topic*. The privacy comes from your topic naming plus `realtime.messages` RLS, not from the mechanism. Compared with Postgres Changes it removes the per-subscriber RLS re-evaluation from the hot path (the docs' own scaling advice in §1.3 is precisely "re-stream the changes to your clients using a Realtime Broadcast"), and it is the only Realtime path with replay-on-reconnect.

---

## 7. Viable patterns and trade-offs

None of these is recommended over the others here.

### Pattern A — Per-player rows + RLS + Postgres Changes

`hands(game_id, player_id, card, ...)` with `select` RLS `player_id = auth.uid()`; clients subscribe to `postgres_changes` on the table; a public `games`/`tricks` table carries common knowledge with a permissive read policy. Writes only via referee RPC.

- **+** Least machinery. Security is one well-understood mechanism (RLS) applied uniformly to queries *and* the realtime feed. Ordered by construction. Initial load and live updates use the same policies, so there is one place to get wrong.
- **−** Fan-out is O(players × changes) with an RLS check each; docs steer away from it at scale. DELETE events are unfilterable and unpoliced by RLS. `old` records degrade to PKs under RLS + `replica identity full`. Table must be in the publication, i.e. its shape is part of your wire protocol. No replay on reconnect.
- **Fit:** turn-based, tiny tables, low message rate — i.e. exactly this game. The scaling warnings bite at hundreds of concurrent tables, not at seven players.

### Pattern B — Per-player private Broadcast topics, fed from the database

Referee writes state; a `security definer` trigger/function calls `realtime.send(per_player_payload, 'state', 'game:'||id||':player:'||uid, true)` once per seat, plus one public payload to `game:'||id`. `realtime.messages` RLS grants `select` on a topic only to the matching seat.

- **+** Payload is authored, so you control precisely what each player is told (their hand, plus the public view) — no accidental column leakage. Removes per-subscriber RLS from the change hot path. Replay-on-reconnect available on private channels (≤25 messages, `since`). Wire format decoupled from table schema. Benchmarks show DB-originated broadcast at 10k msg/s with 46 ms median.
- **−** Security now rests on *topic naming discipline* plus `realtime.messages` policies. One mistyped topic, one `realtime.broadcast_changes(NEW)` on the wrong table, or leaving "Allow public access" enabled, and every hand is public. `is_private` must match `config.private` or messages silently vanish. Payloads persist 3 days in `realtime.messages`. No documented ordering guarantee. N messages per state change instead of 1.
- **Gotcha to design around:** the *initial* load still has to come from somewhere — REST/RPC under RLS — so you end up maintaining two read paths.

### Pattern C — Public Broadcast as a signal, private state pulled

One public topic per game carrying only common knowledge and a version number. On every bump, each client calls an RPC / `select`s its own hand under RLS.

- **+** Secrets never enter the messaging layer at all; the blast radius of a Realtime misconfiguration is zero for hand data. One authoritative read path (RLS), used for both initial load and refresh — the simplest thing to audit. Naturally self-healing on reconnect.
- **−** Extra round trip per event, so the acting player's own confirmation is slower unless the RPC returns the new view directly. More database reads. Version-token discipline required to avoid stampedes and stale views.

### Pattern D — Referee placement (orthogonal to A/B/C)

| | `security definer` Postgres function | Edge Function | Next.js server action on Vercel |
| --- | --- | --- | --- |
| Latency | Lowest — one hop to PostgREST, logic co-located with data | Edge node → DB; pin region to DB for DB-heavy work; cold starts possible | Vercel region → DB; cold starts possible |
| Transactionality | Whole move + broadcast in one transaction | Multiple round trips unless wrapped in one RPC | Same |
| Language | PL/pgSQL | TypeScript (shareable with the client for optimistic UI) | TypeScript, same repo |
| Main risk | Default `EXECUTE` grants to `anon`/`PUBLIC`; `search_path` hygiene | Secret key handling; connection pooling | Secret key handling |

These compose: e.g. Pattern B + a Postgres referee is a single RPC that mutates and fans out atomically; Pattern C + a Next.js referee keeps all game rules in TypeScript.

---

## 8. Invariants that hold under every pattern

1. `authenticated` has **no** direct `insert`/`update`/`delete` on game-state tables. All writes go through the referee.
2. Shuffling and dealing happen server-side; the client never sees an unrevealed card it does not own.
3. Legality (turn, follow-suit, bid constraints, trick resolution, scoring) is enforced server-side, reading state from the database, with the actor taken from `auth.uid()`.
4. The `service_role` / secret key never reaches the browser — it "is authorized to bypass row-level security".
5. If Broadcast or Presence is used for anything private, "Allow public access" must be disabled in Realtime Settings and channels created with `config.private = true` after `supabase.realtime.setAuth()`.
6. Clients carry a monotonic state version, ignore stale messages, and can re-fetch authoritative state on reconnect.
7. RLS helper calls are wrapped as `(select auth.uid())`.
8. Realtime access policies are cached for the connection's lifetime and refresh only on (re)subscribe or a new JWT — keep JWT expiry short and re-`setAuth()` on refresh.

---

## 9. Open questions for the decision ticket

- Does the acting player need sub-100 ms confirmation (favours RPC return value / Pattern A) or is a Realtime round trip acceptable?
- Expected concurrent tables — the number that decides whether Postgres Changes' fan-out warning is theoretical or real.
- Is post-hoc confidentiality of hands a requirement? (Broadcast-from-DB retains payloads in `realtime.messages` for 3 days.)
- Is optimistic UI wanted? If yes, sharing rules code between client and referee argues for a TypeScript referee.
- Reconnect/resync strategy: Broadcast Replay (≤25 messages) versus a plain "fetch current state" RPC.

---

## Sources

- Realtime Authorization — <https://supabase.com/docs/guides/realtime/authorization>
- Broadcast (incl. Broadcast from the Database, Broadcast Replay, ack) — <https://supabase.com/docs/guides/realtime/broadcast>
- Postgres Changes (incl. Limitations, `old` records, private schemas, custom tokens) — <https://supabase.com/docs/guides/realtime/postgres-changes>
- Subscribing to Database Changes (Broadcast vs Postgres Changes recommendation) — <https://supabase.com/docs/guides/realtime/subscribing-to-database-changes>
- Presence — <https://supabase.com/docs/guides/realtime/presence>
- Realtime Limits — <https://supabase.com/docs/guides/realtime/limits>
- Realtime Benchmarks — <https://supabase.com/docs/guides/realtime/benchmarks>
- Column Level Security — <https://supabase.com/docs/guides/database/postgres/column-level-security>
- Lint 0003_auth_rls_initplan (RLS performance) — <https://supabase.com/docs/guides/database/database-advisors?lint=0003_auth_rls_initplan>
- Lint 0028_anon_security_definer_function_executable (`security definer` semantics and grants) — <https://supabase.com/docs/guides/database/database-advisors?lint=0028_anon_security_definer_function_executable>
- Edge Functions overview — <https://supabase.com/docs/guides/functions>
- Edge Functions: Regional Invocations — <https://supabase.com/docs/guides/functions/regional-invocation>
