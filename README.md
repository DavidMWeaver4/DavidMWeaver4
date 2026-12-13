# David Weaver

Backend developer working in Go. I build storage engines and the APIs on top of them.

## Featured

### [ironlog-api](https://github.com/DavidMWeaver4/ironlog-api)
A 55-route REST API for workout tracking on PostgreSQL.
- JWT auth with refresh-token rotation and revocation (SHA-256 token hashes, argon2id passwords)
- OpenAPI 3.1 contract enforced by a CI parity test against the route table
- 81% statement coverage on the HTTP layer; CI runs `-race`, staticcheck, gosec, and govulncheck
- Non-root, read-only container that drops all capabilities

### [Davids_Redis_Clone](https://github.com/DavidMWeaver4/Davids_Redis_Clone)
A Redis-compatible server written from scratch.
- RESP protocol over TCP; thread-safe store behind `sync.RWMutex`
- AOF persistence with replay, crash-recovery truncation, background rewrite, and configurable fsync
- `MULTI`/`EXEC` transactions; sorted sets backed by a skip list
- Benchmarked at ~80k req/s with 200 concurrent clients (57% of real Redis on the same host)

## Tools
Go · PostgreSQL · sqlc · Goose · Docker · GitHub Actions · Linux

## Contact
[API reference](https://davidmweaver4.github.io/ironlog-api/) · [LinkedIn](https://www.linkedin.com/in/dmweaver4/)  · dmweaver4@gmail.com
