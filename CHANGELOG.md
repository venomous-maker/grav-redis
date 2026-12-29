# Changelog

Every release of grav-redis, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.5.0 (2026-12-29)

- Needs grav 1.25.0 or later.
- The one-value versions of `del`, `lPush`, `rPush` and `sAdd` are back beside the variadic
  ones, on a connection and on `Redis`, so the argument can be named again:
  `del(key: "a")`, `rPush(key: "queue", value: job)`. Other calls do what they did.
- `lPush`, `rPush` and `sAdd` of a connection no longer compile with a bare `null` for the
  value: it could be one value or the list (it was taken for the list, with a warning).
  Write `null as any`.

## 0.4.0 (2026-12-29)

- **Needs grav 1.24.0 or later.**
- **Any number of arguments:** `del("a", "b")`, `mGet(...keys)`, `sAdd("tags", "red", "blue")`,
  `rPush("queue", job1, job2)`, and the same for `watch`, `hDel`, `hMGet`, `lPush`, `sRem`,
  `zRem`, `sUnion`, `sInter`, `sDiff`, `exists` (two keys or more) and `command` (on a
  connection, a pipeline, a transaction and `Redis`). The versions that take an array stay.
- The one-value versions of `del`, `lPush`, `rPush` and `sAdd` became the variadic ones. Calls
  read the same, except one that named the argument (`del(key: "a")`), which no longer compiles.
- `close()` from another thread ends a `subscribe()` or a command waiting for its reply with a
  `NetError`.
- Commands are encoded into a buffer the connection keeps, and the typed ones build no array of
  arguments: about 8% fewer instructions in the benchmark. Round trips still take most of the
  time.
- Inside a span, a command's own span starts once it has the connection, so waiting for
  another thread's command is no longer part of it.
- Tests start a `redis-server` of their own. They used to empty database 9 of the server on
  port 6379 unless `REDIS_URL` said otherwise.

## 0.3.0 (2026-12-11)

### Requirements

- Needs grav 1.17.0 or later (for `Context` and tracing).

### Deadlines and cancellation

- `RedisPool.acquire(ctx)` and `RedisPool.with(ctx, body)`: waiting for a
  connection ends when the context does, and `with` bounds every command
  `body` sends by the context's deadline.
- `RedisConnection.within(ctx, body)`: every read and write in `body` is bounded
  by the context's deadline; a server that does not answer in time ends the wait
  with `TimeoutError("deadline exceeded")`, and the connection, which still owes
  a reply, is closed.

### Tracing

- Inside a span of `Tracer.global()`, commands, pipelines and transactions are
  OpenTelemetry client spans (`redis GET`, `redis PIPELINE`, `redis MULTI`) with
  the database attributes, failed when the command fails. Untraced code runs as
  fast as before (the benchmark's 30,000 SETs and GETs: within noise).

## 0.2.2 (2026-11-28)

### Fixes

- A `RedisConnection` shared by several threads is safe: each command, pipeline and transaction batch
  is one round trip under the connection's lock, so every reply reaches the thread that asked for it.
  Before, two threads could read each other's replies ("not a RESP reply", wrong values) or wait
  forever for one: a cache, session or queue-dashboard store built on one connection broke under a
  multi-threaded server or queue worker. WATCHed keys and subscriptions are still the connection's
  own: give those a connection from a `RedisPool`.

## 0.2.1 (2026-11-20)

### Performance

- Encoding a command writes `\r\n` as two bytes instead of appending a
  string, and reading a reply's length reads the line's length once: with
  grav 1.10's `StringBuilder.appendInt` (no string made for the digits), the
  benchmark's 15,000 commands take 12% fewer instructions (75.5M to 66.1M).
  Round trips to the server still decide the time of unpipelined commands.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

### Keys

- `scanAll(pattern, count)`: every matching key as a `for` loop, SCAN by SCAN
  without blocking the server.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

A Redis client for [Grav](https://github.com/venomous-maker/grav): strings, keys, hashes, lists, sets and sorted sets, pipelining, transactions, pub/sub and basic scripting, over a RESP2 connection it speaks itself (no C client library, no dlopen — just a `TcpStream`). Compiled, with no interpreter or extension runtime underneath it: about an eighth of phpredis's or redis-py's memory for the same work, and comparable or better speed — see [bench/](bench/).
