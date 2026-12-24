# ExListerPros

Elixir client for [ListerPros](https://media.listerpros.com) — Capital West's
photo/listing vendor, a white-labeled [Aryeo](https://aryeo.com) app.

ListerPros exposes **no public API**, so this library authenticates with a
normal web login and reads the same JSON the browser's Inertia layer receives.
It is built to look like a real browser session and to poll politely, so the
account is not flagged as a bot.

Uses Req + Jason + Floki. README has login and fetch details.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

